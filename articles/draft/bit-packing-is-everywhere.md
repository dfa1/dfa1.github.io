# Bit packing is everywhere

*28 November 2026*

*A single `long` can hold a timestamp, a disk address or a route through the page tables. This is a quick look at where bit packing shows up, why it keeps paying off, and how to write it in Java, from static helpers to a Valhalla value class.*

## One long, several fields

A 64-bit integer can carry several independent fields. Each field gets a fixed range of bits: you read it with a shift and a mask, and write it with a mask and an OR.

I use it a lot at work. Sometimes, in discussions with other devs, we joke that there are two kinds of programmers: those who do bit packing and those who don't. A LinkedIn post[^linkedin] listing three classic examples made me want to write down why it keeps showing up. The short version: it removes lookups, saves memory, keeps related data in one cache line, and lets one compare-and-swap update several fields at once.

## Snowflake IDs: time-sortable without coordination

Twitter's Snowflake ID packs a timestamp, a machine id and a counter into 63 bits:

```
| 1 unused | 41 bits timestamp | 10 bits machine | 12 bits sequence |
```

The timestamp sits in the high bits, so numeric order is creation order. The machine bits keep nodes from colliding, so nobody has to coordinate, and 12 bits give each machine 4096 IDs per millisecond. The unused top bit keeps the value positive as a signed `long`.

## XFS inode numbers: the number is the address

An XFS inode number encodes where the inode lives on disk:

```
| allocation group | block within the group | inode within the block |
```

Shifts and masks give the location, so there is no inode table to search. The field widths come from the geometry mkfs stores in the superblock, which is why large filesystems need the `inode64` mount option: their inode numbers outgrow 32 bits.

## Virtual addresses: a path through the page tables

On x86-64 with 4 KB pages, a 48-bit virtual address is a route through four levels of page tables:

```
| 9 bits PML4 | 9 bits PDPT | 9 bits PD | 9 bits PT | 12 bits page offset |
```

Each 9-bit index picks one of 512 8-byte entries, so a table fills exactly one page. The low 12 bits pass through untranslated as the offset. The entries are packed too: a physical frame number next to flags such as present, writable, dirty and NX.

## Same trick, elsewhere

| Format | Layout | What the packing buys |
|---|---|---|
| IEEE 754 `double` | 1 sign, 11 exponent, 52 fraction bits | positive doubles sort the same as their bits read as a `long` |
| UTF-8[^utf8] | lead byte starts with `0`, `110`, `1110` or `11110` to give the length; continuation bytes start with `10` | a decoder can resync from any byte |
| UUIDv7[^uuidv7] | 48-bit Unix millisecond timestamp in the high bits, then version, variant and 74 random bits | Snowflake without machine ids: sortable by time, no coordination |
| IPv4 with CIDR | a `/24` network is the top 24 bits of the address | a subnet check is `(addr & mask) == network` |
| TCP flags | SYN, ACK, FIN, RST and friends are one bit each in a header byte | the connection-state check is a single mask |
| Unix permissions | `rwx` for user, group and other, 3 bits each | `0755` is just those bits written in octal |

## Why it works

Four properties explain most of the appeal.

- **No pointer indirection.** When the value is the data, there is nothing to chase. An inode number gives you the disk location and a Snowflake ID gives you its creation time, each without a lookup. This only holds while the information fits in the bits; anything variable-sized still needs a pointer.
- **Memory.** Every language charges something for keeping fields separate. Take a Snowflake ID stored the obvious way, as a 64-bit timestamp plus two 16-bit fields, compared with the packed 8 bytes:

  | Language | Separate fields | Packed |
  |---|---|---|
  | Java | `record Id(long, short, short)` in an `Id[]`: 24-byte object + 4-byte reference = 28 bytes | 8 bytes in a `long[]` |
  | C, Rust, Go | `struct { uint64_t; uint16_t; uint16_t; }`: 12 bytes of data, padded to 16 | 8 bytes |
  | Python | `(millis, machine, sequence)` tuple: 72 bytes, plus 32 for the large `int` | 32 bytes as an `int`, 8 in an `array('q')` |

  The Java figure is measured on JDK 25 (10 million records, 28.09 bytes per element). Compact object headers[^compact-headers] shrink the header to 8 bytes but not this record: padding to 8-byte alignment brings it back to 24. C does have bitfields, and `uint64_t millis:41, machine:10, sequence:12` fits in 8 bytes, but the standard leaves the bit order to the implementation[^c-bitfields], so anything that leaves the process still needs explicit shifts.
- **Locality.** Several fields in one 8-byte word live in one cache line, so reading all of them costs one memory access, and a dense array keeps more of them in cache.
- **Atomic updates of several fields.** A compare-and-swap on one 64-bit word is a single instruction, so two fields in that word change together without a lock. The JDK's `ThreadPoolExecutor` does this with an `AtomicInteger` that holds the run state in the top 3 bits and the worker count in the low 29:

```java
private static final int COUNT_BITS = Integer.SIZE - 3;
private static final int COUNT_MASK = (1 << COUNT_BITS) - 1;

private static int runStateOf(int c)    { return c & ~COUNT_MASK; }
private static int workerCountOf(int c) { return c & COUNT_MASK; }
```

The CAS can still fail and retry under contention, and you can never atomically update more than one word this way.

## A small Java codec

Java has no bitfields, so the discipline has to come from the code. Keep the whole layout in one class, name every width, shift and mask, and fail fast when a field is out of range instead of letting it bleed into its neighbor.

```java
public final class SnowflakeId {
    private static final int SEQUENCE_BITS = 12;
    private static final int MACHINE_BITS = 10;
    private static final int TIME_BITS = 41;

    private static final int MACHINE_SHIFT = SEQUENCE_BITS;
    private static final int TIME_SHIFT = SEQUENCE_BITS + MACHINE_BITS;

    private static final long SEQUENCE_MASK = (1L << SEQUENCE_BITS) - 1;
    private static final long MACHINE_MASK = (1L << MACHINE_BITS) - 1;
    private static final long TIME_MASK = (1L << TIME_BITS) - 1;

    private SnowflakeId() {}

    public static long encode(long millis, long machine, long sequence) {
        requireFits("millis", millis, TIME_MASK);
        requireFits("machine", machine, MACHINE_MASK);
        requireFits("sequence", sequence, SEQUENCE_MASK);
        return millis << TIME_SHIFT | machine << MACHINE_SHIFT | sequence;
    }

    public static long millis(long id)    { return id >>> TIME_SHIFT; }
    public static long machine(long id)   { return (id >>> MACHINE_SHIFT) & MACHINE_MASK; }
    public static long sequence(long id)  { return id & SEQUENCE_MASK; }

    private static void requireFits(String name, long value, long mask) {
        if ((value & ~mask) != 0) {
            throw new IllegalArgumentException(name + " out of range: " + value);
        }
    }
}
```

The test that matters is the round trip at the boundaries of every field:

```java
@Test
void roundTripsBoundaryValues() {
    long[] millis = {0, 1, (1L << 41) - 1};
    long[] machines = {0, 1, 1023};
    long[] sequences = {0, 1, 4095};
    for (long t : millis) for (long m : machines) for (long s : sequences) {
        long id = SnowflakeId.encode(t, m, s);
        assertEquals(t, SnowflakeId.millis(id));
        assertEquals(m, SnowflakeId.machine(id));
        assertEquals(s, SnowflakeId.sequence(id));
    }
}

@Test
void rejectsOutOfRangeFields() {
    assertThrows(IllegalArgumentException.class, () -> SnowflakeId.encode(0, 1024, 0));
}
```

Decode with `>>>`, not `>>`. Here the top bit is always zero, but the habit saves you the day a layout uses all 64 bits.

## Give the bits a type with Valhalla

The codec above is a bag of static methods over a raw `long`. Nothing stops you from passing an inode number to `SnowflakeId.machine(...)`: the compiler sees a `long` either way. A wrapper class would fix that, which is the domain-primitive argument from [Your Compiler Is Already Part of Your Security Team](https://dfa1.github.io/articles/your-compiler-is-already-part-of-your-security-team.html), but today it costs a header and a pointer per ID, which is exactly what packing was meant to avoid.

A value class[^jep401] removes that trade-off:

```java
public value class SnowflakeId implements Comparable<SnowflakeId> {
    // same widths, shifts, masks and requireFits as above
    private final long bits;

    public SnowflakeId(long millis, long machine, long sequence) {
        requireFits("millis", millis, TIME_MASK);
        requireFits("machine", machine, MACHINE_MASK);
        requireFits("sequence", sequence, SEQUENCE_MASK);
        this.bits = millis << TIME_SHIFT | machine << MACHINE_SHIFT | sequence;
    }

    public long millis()   { return bits >>> TIME_SHIFT; }
    public long machine()  { return (bits >>> MACHINE_SHIFT) & MACHINE_MASK; }
    public long sequence() { return bits & SEQUENCE_MASK; }

    @Override
    public int compareTo(SnowflakeId that) {
        return Long.compare(bits, that.bits);
    }
}
```

The layout stays the same; only the API changes. Without identity, the JVM can keep a `SnowflakeId` in a register on hot paths, and `==` compares the bits. Validation runs once, in the constructor, so every `SnowflakeId` in the program is in range.

There's one caveat. Heap flattening has to stay atomic, and 64 bits of payload plus a null flag don't fit in one 64-bit word. A `SnowflakeId[]` as dense as a `long[]` needs null-restricted types, which are still being designed (see [Rethink Domain Primitives with Valhalla](https://dfa1.github.io/articles/rethink-domain-primitives-with-valhalla.html)).

## When not to pack

Packing buys speed and compactness, and you pay for it in flexibility.

- **Fixed capacity.** Once the 12-bit sequence or the 41-bit timestamp is full, widening it means a format migration.
- **Opaque values.** A raw `long` in a log tells you nothing unless you also ship a decoder.
- **Everyone must agree on the layout.** Producers and consumers share an unwritten contract, so keep it in one class and version it if it can ever change.

Pack when the layout is stable and the value sits on a hot path or is stored millions of times. If the data is variable-sized or likely to evolve, a plain object or a proper schema will age better.

Bit packing is worth knowing because the same few operations (shift, mask and OR) explain how a kernel finds an inode, how a CPU finds a page, and how a distributed system hands out IDs with no coordination.

[^linkedin]: The [LinkedIn post](https://lnkd.in/p/e4gcNXPD) covers Snowflake IDs, XFS inode numbers and virtual address translation.
[^utf8]: [RFC 3629: UTF-8, a transformation format of ISO 10646](https://www.rfc-editor.org/rfc/rfc3629).
[^uuidv7]: [RFC 9562, section 5.7: UUID Version 7](https://www.rfc-editor.org/rfc/rfc9562#section-5.7).
[^compact-headers]: [JEP 519: Compact Object Headers](https://openjdk.org/jeps/519), a product feature since JDK 25, enabled with `-XX:+UseCompactObjectHeaders`.
[^c-bitfields]: C11, section 6.7.2.1, paragraph 11: "The order of allocation of bit-fields within a unit (high-order to low-order or low-order to high-order) is implementation-defined."
[^jep401]: [JEP 401: Value Classes and Objects](https://openjdk.org/jeps/401), in preview on the Valhalla early-access builds targeting JDK 27.

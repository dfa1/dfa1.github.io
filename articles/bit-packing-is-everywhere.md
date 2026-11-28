# Bit Packing Is Everywhere: Java Edition

*28 November 2026*

*Sometimes, in discussions with other developers, we joke that there are two kinds of programmers: those who do bit packing and those who don't. A LinkedIn post[^linkedin] listing three classic examples made me want to write down why it keeps showing up.*

## One long, several fields

A 64-bit integer can carry several independent fields. Each field gets a fixed range of bits: you read it with a shift and a mask, and write it with a mask and an OR. That removes lookups, saves memory, keeps related data in one cache line, and lets one compare-and-swap update several fields at once.

## Where it shows up

In a 64-bit word:

| Format | Layout | What the packing buys |
|---|---|---|
| Snowflake ID[^linkedin] | 1 unused bit, 41-bit millisecond timestamp, 10-bit machine ID, 12-bit sequence | IDs sort by creation time, and each machine mints 4096 per millisecond with no coordination |
| XFS inode number[^linkedin] | allocation group, block within the group, inode within the block | the number is the disk address, so there is no inode table to search |
| x86-64 virtual address[^linkedin] | four 9-bit page-table indices, then a 12-bit page offset | each index picks one of 512 8-byte entries, so a table fills exactly one 4 KB page |
| IEEE 754 `double` | 1 sign, 11 exponent, 52 fraction bits | positive doubles sort the same as their bits read as a `long` |

The same trick at other widths:

| Format | Width | Layout | What the packing buys |
|---|---|---|---|
| UTF-8[^utf8] | 8 bits per byte | lead byte starts with `0`, `110`, `1110`, or `11110` to give the length; continuation bytes start with `10` | a decoder can resync from any byte |
| UUIDv7[^uuidv7] | 128 bits | 48-bit Unix millisecond timestamp in the high bits, then version, variant, and 74 random bits | Snowflake without machine IDs: sortable by time, no coordination |
| IPv4 with CIDR | 32 bits | a `/24` network is the top 24 bits of the address | a subnet check is `(addr & mask) == network` |
| TCP flags | 8 bits | SYN, ACK, FIN, RST, and friends are one bit each in a header byte | the connection-state check is a single mask |
| Unix permissions | 12 bits | `rwx` for user, group, and other, 3 bits each, plus setuid, setgid, and sticky | `0755` is just those bits written in octal |

## Why it works

Four properties explain most of the appeal.

- **No pointer indirection.** When the value is the data, there is nothing to chase. An inode number gives you the disk location and a Snowflake ID gives you its creation time, each without a lookup. This only holds while the information fits in the bits; anything variable-sized still needs a pointer.
- **Memory.** Every language charges something for keeping fields separate. Take a Snowflake ID stored the obvious way, as a 64-bit timestamp plus two 16-bit fields, compared with the packed 8 bytes:

  | Language | Separate fields | Packed |
  |---|---|---|
  | Java | `record Id(long, short, short)` in an `Id[]`: 24-byte object + 4-byte reference = 28 bytes | 8 bytes in a `long[]` |
  | C, Rust, Go | `struct { uint64_t; uint16_t; uint16_t; }`: 12 bytes of data, padded to 16 | 8 bytes |
  | Python | `(millis, machine, sequence)` tuple: 72 bytes, plus 28 to 32 for each `int` above 256 | 36 bytes as an `int`, 8 in an `array('q')` |

  The Java figure is measured on JDK 25 (10 million records, 28.09 bytes per element). Compact object headers[^compact-headers] shrink the header to 8 bytes but not this record: padding to 8-byte alignment brings it back to 24. C does have bitfields, and `uint64_t millis:41, machine:10, sequence:12` fits in 8 bytes, but the standard leaves the bit order to the implementation[^c-bitfields], so anything that leaves the process still needs explicit shifts.
- **Locality.** Several fields in one 8-byte word live in one cache line, so reading all of them costs one memory access, and a dense array keeps more of them in cache.
- **Atomic updates of several fields.** A compare-and-swap on one word is a single instruction, so two fields in that word change together without a lock. The JDK's `ThreadPoolExecutor` does this with an `AtomicInteger` that holds the run state in the top 3 bits and the worker count in the low 29:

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

The test that matters is the round trip at the boundaries of every field. Each field at its maximum, with the others at zero, catches a field bleeding into its neighbor:

```java
@ParameterizedTest
@CsvSource({
    "0,             0,    0",
    "2199023255551, 0,    0",
    "0,             1023, 0",
    "0,             0,    4095",
    "2199023255551, 1023, 4095",
})
void roundTripsBoundaryValues(long millis, long machine, long sequence) {
    long id = SnowflakeId.encode(millis, machine, sequence);
    assertEquals(millis, SnowflakeId.millis(id));
    assertEquals(machine, SnowflakeId.machine(id));
    assertEquals(sequence, SnowflakeId.sequence(id));
}

@Test
void rejectsOutOfRangeFields() {
    assertThrows(IllegalArgumentException.class, () -> SnowflakeId.encode(0, 1024, 0));
}
```

Decode with `>>>`, not `>>`. Here the top bit is always zero, but the habit saves you the day a layout uses all 64 bits.

## Give the bits a type with Valhalla

The codec above is a bag of static methods over raw `long`s. Nothing stops you from passing an inode number to `SnowflakeId.machine(...)`, or from swapping machine and sequence in `encode(millis, sequence, machine)`: the compiler sees `long`s either way. Wrapper classes would fix that (the domain-primitive argument from [Your Compiler Is Already Part of Your Security Team](https://dfa1.github.io/articles/your-compiler-is-already-part-of-your-security-team.html)), but today each one costs a header and a pointer, which is exactly what packing was meant to avoid.

Value classes[^jep401] remove that trade-off, for the ID and for each field. Each field becomes a nested `value record` that owns its range check, and the ID keeps the same constants:

```java
public value class SnowflakeId implements Comparable<SnowflakeId> {
    private static final int SEQUENCE_BITS = 12;
    private static final int MACHINE_BITS = 10;
    private static final int TIME_BITS = 41;

    private static final int MACHINE_SHIFT = SEQUENCE_BITS;
    private static final int TIME_SHIFT = SEQUENCE_BITS + MACHINE_BITS;

    private static final long SEQUENCE_MASK = (1L << SEQUENCE_BITS) - 1;
    private static final long MACHINE_MASK = (1L << MACHINE_BITS) - 1;
    private static final long TIME_MASK = (1L << TIME_BITS) - 1;

    public value record EpochMillis(long value) {
        public EpochMillis { requireFits("millis", value, TIME_MASK); }
    }

    public value record MachineId(int value) {
        public MachineId { requireFits("machine", value, MACHINE_MASK); }
    }

    public value record Sequence(int value) {
        public Sequence { requireFits("sequence", value, SEQUENCE_MASK); }
    }

    private final long bits;

    public SnowflakeId(long bits) {
        requireFits("bits", bits, Long.MAX_VALUE); // the top bit stays zero
        this.bits = bits;
    }

    public SnowflakeId(EpochMillis millis, MachineId machine, Sequence sequence) {
        this(millis.value() << TIME_SHIFT
             | (long) machine.value() << MACHINE_SHIFT
             | sequence.value());
    }

    public long bits()          { return bits; }
    public EpochMillis millis() { return new EpochMillis(bits >>> TIME_SHIFT); }
    public MachineId machine()  { return new MachineId((int) (bits >>> MACHINE_SHIFT & MACHINE_MASK)); }
    public Sequence sequence()  { return new Sequence((int) (bits & SEQUENCE_MASK)); }

    @Override
    public int compareTo(SnowflakeId that) {
        return Long.compare(bits, that.bits);
    }

    private static void requireFits(String name, long value, long mask) {
        if ((value & ~mask) != 0) {
            throw new IllegalArgumentException(name + " out of range: " + value);
        }
    }
}
```

The layout stays the same; only the API changes. Swapping two arguments is now a compile error, and every `MachineId` in the program is in range because the only way to get one is through its constructor. The raw-bits constructor and `bits()` are the way in and out of storage and the wire: a `long` read from a database column becomes a `SnowflakeId` after one sign check, with no decoding. Without identity, the JVM can keep each of these values in a register on hot paths, so the accessors don't have to allocate, and `==` compares the bits.

There's one caveat. Heap flattening has to stay atomic, and 64 bits of payload plus a null flag don't fit in one 64-bit word. A `SnowflakeId[]` as dense as a `long[]` needs null-restricted types, which are still being designed (see [Rethink Domain Primitives with Valhalla](https://dfa1.github.io/articles/rethink-domain-primitives-with-valhalla.html)).

## When not to pack

Packing buys speed and compactness, and you pay for it in flexibility.

- **Fixed capacity.** Once the 12-bit sequence or the 41-bit timestamp is full, widening it means a format migration.
- **Opaque values.** A raw `long` in a log tells you nothing unless you also ship a decoder.
- **Shared layout.** Producers and consumers share an unwritten contract, so keep it in one class and version it if it can ever change.

Pack when the layout is stable and the value sits on a hot path or is stored millions of times. If the data is variable-sized or likely to evolve, a plain object or a proper schema will age better.

Bit packing is worth knowing because the same few operations (shift, mask, and OR) explain how a kernel finds an inode, how a CPU finds a page, and how a distributed system hands out IDs with no coordination.

---

[^linkedin]: The [LinkedIn post](https://lnkd.in/p/e4gcNXPD) covers Snowflake IDs, XFS inode numbers, and virtual address translation.

[^utf8]: [RFC 3629: UTF-8, a transformation format of ISO 10646](https://www.rfc-editor.org/rfc/rfc3629).

[^uuidv7]: [RFC 9562, section 5.7: UUID Version 7](https://www.rfc-editor.org/rfc/rfc9562#section-5.7).

[^compact-headers]: [JEP 519: Compact Object Headers](https://openjdk.org/jeps/519), a product feature since JDK 25, enabled with `-XX:+UseCompactObjectHeaders`.

[^c-bitfields]: C11, section 6.7.2.1, paragraph 11: "The order of allocation of bit-fields within a unit (high-order to low-order or low-order to high-order) is implementation-defined." Even a `uint64_t` bit-field is a compiler extension: paragraph 5 only guarantees `_Bool`, `signed int`, and `unsigned int`, and leaves any other type implementation-defined.

[^jep401]: [JEP 401: Value Classes and Objects](https://openjdk.org/jeps/401), in preview on the Valhalla early-access builds targeting JDK 27.

# FFM Design Patterns

{% comment %}
Editorial notes, stripped by Jekyll at build time and never shipped.
- Versioning: edit in place, one URL. Minor bump for new or split items, patch for wording, major only if
  item numbers or advice change in a way that invalidates earlier citations. Keep item numbers stable.
- Never reuse or renumber an item; the `{#item-N}` anchor is a permanent ID. Remove an item by tombstone: keep the
  heading and anchor, add one line saying why and linking the replacement. On a merge or split, the original
  anchor stays on the part that keeps the advice, and the other part links to its new number.
- On a minor or major bump: update the version line below, add a changelog line, bump <updated> in feed.xml.
- Open design notes: Item 8 refcount is a design, not code; Item 7 cursor issue is lmdb-ffm #4.
{% endcomment %}

*24 November 2026, version 0.9.2 (draft, living document)*

*Java's Foreign Function & Memory API came out of [Project Panama](https://openjdk.org/projects/panama/). The API
itself is well documented. Wrapping a real C library with it is a different problem. Who owns each pointer, who
frees it, and when: that part is up to you. These are the patterns I use.*

These are notes toward a design-pattern proposal, not a finished catalog. Some items are known practice with a
name. Others are rules I kept running into, with no name yet. So the titles are working labels and may change.

The format of the items is not final. For now, each item has a title that states the rule, an opening that says
why, an example from real code, and the caveats. Most examples come with the C prototype they bind, copied from
`zstd.h`, `lmdb.h` or RocksDB's `c.h`. Half of FFM is reading a header correctly. A Java snippet without its
prototype hides the half that goes wrong. Code that shows a mistake is marked `// WRONG:`, and the fix that follows
is marked `// RIGHT:`.

The material comes from three projects: [rocksdb-ffm](https://github.com/dfa1/rocksdb-ffm) (FFM bindings for
[RocksDB](https://rocksdb.org/)), [zstd-ffm](https://github.com/dfa1/zstd-ffm) (FFM bindings for
[Zstandard](https://facebook.github.io/zstd/)), and [lmdb-ffm](https://github.com/dfa1/lmdb-ffm) (FFM bindings for
[LMDB](https://www.lmdb.tech/)). They are useful together because their C APIs disagree on almost everything: how
they report errors, who owns a buffer, whether calls keep state, how transactions work. Yet the Java side kept
ending up with the same few rules. That is why these read as patterns, not one-off fixes.

You should know `Arena`, `MemorySegment`, `Linker`, `FunctionDescriptor` and `MethodHandle`. If they are new to
you, start with [dev.java's FFM tutorials](https://dev.java/learn/ffm/). [JEP 454](https://openjdk.org/jeps/454)
explains the design clearly. Maurizio Cimadamore's [Project Panama design
notes](https://cr.openjdk.org/~mcimadamore/panama/) are where the hard trade-offs were argued: confinement, arenas,
and how segments address memory.

Snippets assume this plumbing and a static import of `ValueLayout.*`. The plumbing is the same in all three
projects:

```java
public class NativeLibrary {

    static final MemoryLayout SIZE_T = Linker.nativeLinker().canonicalLayouts().get("size_t");

    private static final Linker LINKER = Linker.nativeLinker();
    private static final SymbolLookup LIB = SymbolLookup.libraryLookup(resolveLibPath(), Arena.ofAuto());

    static MethodHandle lookup(String name, FunctionDescriptor fd, Linker.Option... options) {
        return LINKER.downcallHandle(
                LIB.find(name).orElseThrow(() ->
                        new UnsatisfiedLinkError("Symbol not found: " + name)),
                fd, options);
    }
}
```

`resolveLibPath()` is [Item 19](#item-19) and `SIZE_T` is [Item 2](#item-2).

---

## Contents

**[Memory and arenas](#memory)**

- [Item 1: Prefer a confined arena per operation](#item-1)
- [Item 2: Size out-params from the platform's own C types](#item-2)
- [Item 3: Give a borrowed native buffer a Java lifetime with `reinterpret`](#item-3)

**[Ownership](#ownership)**

- [Item 4: Free a native pointer exactly once, from any thread](#item-4)
- [Item 5: Drop the pointer when C takes ownership of it](#item-5)
- [Item 6: Close children before their parent](#item-6)
- [Item 7: Refuse to close what is still in use](#item-7)
- [Item 8: Share ownership when a borrower can outlive its owner](#item-8)
- [Item 9: Give a handle its own arena when it owns buffers or stubs](#item-9)
- [Item 10: Scope an upcall stub to the life of the object that uses it](#item-10)

**[API shape](#api-shape)**

- [Item 11: Keep the generated raw layer out of the public API](#item-11)
- [Item 12: Give a bitmask its own enum, and fold it back at one boundary](#item-12)
- [Item 13: Expose zero-copy as a declared tier, never as a leak](#item-13)
- [Item 14: Hold downcall handles in `static final` fields](#item-14)
- [Item 15: Link a downcall as `critical` only if it never blocks and never calls back](#item-15)

**[Errors](#errors)**

- [Item 16: Translate every C error convention at a single boundary](#item-16)
- [Item 17: Never let an exception escape an upcall](#item-17)

**[Build, loading, and testing](#build)**

- [Item 18: Let the caller grant native access](#item-18)
- [Item 19: Extract the bundled library once, into a directory only you can write](#item-19)
- [Item 20: Test the ownership rules, not just the happy path](#item-20)

**[Implementation notes](#implementation-notes)**

- [Item 21: Ship one Java artifact and cross-compile the native library with Zig](#item-21)

## Memory and arenas {#memory}

### Item 1: Prefer a confined arena per operation {#item-1}

Most calls need a few bytes of native memory for the duration of the call, and nothing after. The default is
usually right: one arena, one thread, try-with-resources, and the memory is freed at the closing brace. The
smallest example reads a zstd frame header: one buffer in, one number out.

```c
unsigned long long ZSTD_getFrameContentSize(const void* src, size_t srcSize);
```

```java
static long frameContentSize(byte[] compressed) throws Throwable {
    try (Arena arena = Arena.ofConfined()) {
        MemorySegment in = arena.allocate(compressed.length);
        MemorySegment.copy(compressed, 0, in, JAVA_BYTE, 0, compressed.length);
        return (long) Bindings.GET_FRAME_CONTENT_SIZE.invokeExact(in, (long) compressed.length);
    }
}
```

The copy of `compressed` lives exactly as long as the call. Only a `long` comes back, so nothing is left to own
when the block ends. Most of a binding is this simple, or simpler. In rocksdb-ffm, about 455 of the 835 bound
symbols are plain getters and setters, mostly on the `*Options` classes. They take or return an `int`, a `long` or
a `boolean`, and need no arena at all. The ones that take a buffer follow the shape above. I got that count with
grep, so it is rough, but the ratio is the point. Most of the mapping work is mechanical. The rest of this article
is about the other half.

The same shape with buffers in both directions is zstd-ffm's one-shot compression:

```c
size_t ZSTD_compressBound(size_t srcSize);
size_t ZSTD_compress(void* dst, size_t dstCapacity,
                     const void* src, size_t srcSize, int compressionLevel);
```

In C, the caller allocates the output buffer. `ZSTD_compressBound` returns the worst-case compressed size for
an input of that length, so one allocation is always enough:

```c
size_t bound = ZSTD_compressBound(srcSize);
void* dst = malloc(bound);
size_t written = ZSTD_compress(dst, bound, src, srcSize, level);
/* ... use the first `written` bytes of dst ... */
free(dst);
```

**Ownership:** all on the caller's side. Java allocates both `src` and `dst`. `ZSTD_compress` only reads one and
writes the other. C allocates nothing here, so there is nothing to free. The arena replaces the `malloc`/`free`
pair:

```java
public static byte[] compress(byte[] src, ZstdCompressionLevel level) throws Throwable {
    Objects.requireNonNull(src, "src");
    try (Arena arena = Arena.ofConfined()) {
        MemorySegment in = copyIn(arena, src);
        MemorySegment out = arena.allocate(compressBound(src.length));
        long written = (long) Bindings.COMPRESS.invokeExact(
                out, out.byteSize(), in, (long) src.length, level.value());
        // handle error if written < 0
        return copyOut(out, written);
    }
}
```

`copyIn` and `copyOut` are plain `MemorySegment.copy` calls, one per direction. They are the only two copies in the
path.

Everything allocated inside the block dies with it. There is no lifetime to track, no ownership to document, and no
leak to find. Every other item in this part moves away from this default, and each one has to earn it.

Prefer confined over shared. `Arena.ofShared()` lets segments cross threads, but closing it costs much more: every
thread has to see that the memory is gone. Use it only when more than one thread really must use the segment.

**Sources and examples**

- [`Zstd.frameContentSize`](https://github.com/dfa1/zstd-ffm/blob/main/zstd/src/main/java/io/github/dfa1/zstd/Zstd.java), zstd-ffm. Simplified above; the real method also checks the returned value for zstd's "unknown size" and error sentinels.
- [`Zstd.compress`](https://github.com/dfa1/zstd-ffm/blob/main/zstd/src/main/java/io/github/dfa1/zstd/Zstd.java), zstd-ffm. Simplified above; the real method wraps the call in `NativeCall.checkReturnValue` ([Item 16](#item-16)).

### Item 2: Size out-params from the platform's own C types {#item-2}

C returns extra values through pointer arguments. On the Java side, allocate those slots in the same confined arena
as everything else. Never let them escape it.

```c
char* rocksdb_get(rocksdb_t* db, const rocksdb_readoptions_t* options,
                  const char* key, size_t keylen, size_t* vallen, char** errptr);
```

**Ownership:** the caller allocates `vallen` and `errptr` as scratch, and the arena frees them. The returned value
and any error message written to `errptr` are a different story. C allocates both and hands them to the caller. The
value is released with `rocksdb_free`. The error message is covered in [Item 16](#item-16).

The obvious way to size that scratch is also the wrong one:

```java
// WRONG: JAVA_LONG is a guess for size_t
try (Arena arena = Arena.ofConfined()) {
    MemorySegment vallen = arena.allocate(JAVA_LONG);   // size_t*
    MemorySegment errptr = arena.allocate(ADDRESS);     // char**
    MemorySegment value  = (MemorySegment)
            rocksdb_get.invokeExact(db, readOptions, key, keyLen, vallen, errptr);
    // ...
}
```

`JAVA_LONG` for `size_t*` works because `size_t` is 8 bytes on every common 64-bit platform. But nothing in the
code says so. The same guess for C's `long` breaks on Windows, where `long` is 32 bits even in a 64-bit process. A
binding written on Linux then fails there without warning. `Linker` already knows the answer, keyed by the C type's
name:

```java
// RIGHT: ask the Linker for the platform's size_t
MemorySegment vallen = arena.allocate(SIZE_T);
```

`SIZE_T` is the plumbing's `Linker.nativeLinker().canonicalLayouts().get("size_t")`.

`canonicalLayouts()` returns the C types of the target platform (`"size_t"`, `"long"`, `"wchar_t"`, and the rest),
as seen by the same `Linker` that makes the call. Look each type up once in the raw layer. Every out-param sized
from it is then right on every platform.

**Sources and examples**

- [`Linker.canonicalLayouts`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/foreign/Linker.html#canonicalLayouts()) javadoc, JDK 25.

### Item 3: Give a borrowed native buffer a Java lifetime with `reinterpret` {#item-3}

`rocksdb_get` ([Item 2](#item-2)) copies the value out, into memory the caller must free:

```c
size_t vallen;
char* err = NULL;
char* value = rocksdb_get(db, readoptions, key, keylen, &vallen, &err);
/* ... read vallen bytes from value ... */
rocksdb_free(value);
```

`rocksdb_get_pinned` skips the copy. It hands back a pointer into memory that RocksDB still owns:

```c
rocksdb_pinnableslice_t* rocksdb_get_pinned(rocksdb_t* db, const rocksdb_readoptions_t* options,
                                            const char* key, size_t keylen, char** errptr);
const char* rocksdb_pinnableslice_value(const rocksdb_pinnableslice_t* t, size_t* vlen);
void rocksdb_pinnableslice_destroy(rocksdb_pinnableslice_t* v);
```

```c
rocksdb_pinnableslice_t* slice = rocksdb_get_pinned(db, readoptions, key, keylen, &err);
size_t vlen;
const char* data = rocksdb_pinnableslice_value(slice, &vlen);
/* ... read vlen bytes from data; do not free it ... */
rocksdb_pinnableslice_destroy(slice);
```

The slice pins the value in the block cache. So `rocksdb_pinnableslice_value` returns a `const char*` that stays
valid until `rocksdb_pinnableslice_destroy`, and that is not yours to free. To read it without a copy, use the
three-argument `reinterpret`:

```java
<R> R map(Arena arena, Mapper<R> fn, MemorySegment vallenOut) {
    MemorySegment data = value(vallenOut);   // rocksdb_pinnableslice_value(ptr(), vallenOut)
    long vlen = vallenOut.get(SIZE_T, 0);
    // The `null` cleanup is deliberate: this view borrows from the slice, it does
    // not own the memory, so closing `arena` must not attempt to free it.
    MemorySegment view = data.reinterpret(vlen, arena, null).asReadOnly();
    return fn.map(view);
}
```

`reinterpret(long, Arena, Consumer<MemorySegment>)` does three separate things:

1. **Sets the size.** The segment now knows it is `vlen` bytes long.
2. **Ties the lifetime to `arena`.** The segment dies when the arena closes. Reading it after that throws, instead
   of touching freed memory.
3. **Registers a cleanup action.** The consumer runs when the arena closes. Use it only for a buffer that really is
   yours to free, such as `rocksdb_free` on a `rocksdb_get` result. Use it only with a short-lived arena, too. It
   runs on whichever thread closes the arena, and on an arena that lives forever it never runs.

A zero-copy read is built on steps 1 and 2. Who frees the memory is a separate question from how long Java may look
at it. So pinned data takes the first two steps, and `null` for the third.

Two ways to get it wrong:

- **A wrong length cannot be caught.** You have told FFM the size, so `IndexOutOfBoundsException` won't save
  you. Read the length from the out-param (`vlen`), never guess it.
- **The slice must outlive the arena.** The view dies with its arena, not with the slice. Destroy
  the slice first and the still-open arena lets Java read freed memory.

**Sources and examples**

- [`PinnableSlice.map`](https://github.com/dfa1/rocksdb-ffm/blob/main/core/src/main/java/io/github/dfa1/rocksdbffm/PinnableSlice.java), rocksdb-ffm.
- Inside.java, [*FFM vs. Unsafe. Safety (Sometimes) Has a Cost*](https://inside.java/2025/06/12/ffm-vs-unsafe/): builds a segment from a raw address with `MemorySegment.ofAddress(...).reinterpret(size)` and compares the cost of FFM's bounds checks with `Unsafe`.

## Ownership {#ownership}

Wrapping a native pointer in a Java object raises questions that no C header answers. Who frees it, and how many
times? Can ownership move to someone else without a free? Can this object be released while something else still
depends on it? The answers fall into three shapes:

| Shape | Class | Closing it | C++ equivalent |
|---|---|---|---|
| unique | `NativeObject` ([Item 4](#item-4)) | frees the pointer exactly once | `std::unique_ptr` |
| parent | `NativeObjectParent` ([Item 6](#item-6)) | closes every child first, then frees | none |
| shared | refcounted ([Item 8](#item-8)) | frees when the last owner lets go | `std::shared_ptr` |

The parent shape has no match in the C++ STL or in Rust's standard library. The closest earlier design is Qt's
`QObject` parent/child ownership.

### Item 4: Free a native pointer exactly once, from any thread {#item-4}

`close()` must run its cleanup exactly once, however many times it is called and from however many threads. All
three projects ended up with a small base class like this one before any of them called it a pattern. Here is zstd-ffm's
version, with a constructor check added:

```java
public abstract class NativeObject implements AutoCloseable {

    private final AtomicReference<MemorySegment> ptr;

    protected NativeObject(MemorySegment owningPointer) {
        Objects.requireNonNull(owningPointer, "owningPointer");
        if (MemorySegment.NULL.equals(owningPointer)) {
            throw new IllegalArgumentException("owningPointer is NULL");
        }
        this.ptr = new AtomicReference<>(owningPointer);
    }

    protected final MemorySegment ptr() {
        MemorySegment p = ptr.get();
        if (MemorySegment.NULL.equals(p)) {
            throw new IllegalStateException("native object is closed");
        }
        return p;
    }

    @Override
    public final void close() {
        MemorySegment p = ptr.getAndSet(MemorySegment.NULL);
        if (!MemorySegment.NULL.equals(p)) {
            try {
                tryClose(p);
            } catch (Throwable _) {
                // destructors must not throw
            }
        }
    }

    protected abstract void tryClose(MemorySegment ptr) throws Throwable;
}
```

A wrapper is then just a constructor and a `tryClose`. Here is zstd-ffm's decompression context, without its
settings and the dictionary reference it also drops ([Item 8](#item-8)):

```java
public final class ZstdDecompressContext extends NativeObject {

    ZstdDecompressContext() {                                   // callers use Zstd.newDecompressContext()
        super(createNative());                                  // ZSTD_createDCtx, checked for NULL
    }

    @Override
    protected void tryClose(MemorySegment ptr) throws Throwable {
        var _ = (long) Bindings.FREE_DCTX.invokeExact(ptr);     // ZSTD_freeDCtx
    }
}
```

The projects don't have the constructor check yet. Without it, a wrapper built around `MemorySegment.NULL` is born
closed. The first `ptr()` call then reports "native object is closed" for an object nobody closed. Refusing at
construction moves the error to the code that produced the bad pointer.

This gives two things that a hand-written `close()` in each wrapper doesn't:

- **One atomic swap handles both "called twice" and "called from two threads at once".** A `boolean closed`
  flag that is checked and then set is a race. Here the pointer *is* the flag, so there is no second field
  to fall out of sync.
- **`tryClose` runs exactly once, with a pointer that is known to be non-NULL.** No subclass has to repeat the null check.

`close()` is `final`, and only `tryClose(MemorySegment)` is abstract. So the thread-safety argument is made once,
here. It doesn't have to be checked again in every subclass. lmdb-ffm does the same. rocksdb-ffm leaves `close()`
open, because its database overrides it to refuse a close from inside a callback ([Item 7](#item-7)).

Two smaller choices in that snippet:

- **`MemorySegment.NULL.equals(p)`, not `==`.** `equals` compares addresses. A NULL returned from a downcall is a
  different object at address zero, and `equals` still matches it. `==` compares object identity and misses it. Use
  `equals` for every NULL check in the binding.
- **No `Cleaner` safety net for a caller who forgets `close()`.** A cleaner runs on its own thread, not the
  caller's. That is the same caveat [Item 3](#item-3) gives for cleanup actions. A cleaner would trade a leak,
  which shows up in monitoring, for a background thread that quietly makes native calls nobody asked for.

**Sources and examples**

- [`NativeObject`](https://github.com/dfa1/zstd-ffm/blob/main/zstd/src/main/java/io/github/dfa1/zstd/NativeObject.java), zstd-ffm.
- [`ZstdDecompressContext`](https://github.com/dfa1/zstd-ffm/blob/main/zstd/src/main/java/io/github/dfa1/zstd/ZstdDecompressContext.java), zstd-ffm.

### Item 5: Drop the pointer when C takes ownership of it {#item-5}

Not every pointer a wrapper holds dies in that wrapper's `close()`. Sometimes a later native call takes
ownership instead:

```c
void rocksdb_block_based_options_set_filter_policy(
    rocksdb_block_based_table_options_t* options,
    rocksdb_filterpolicy_t* filter_policy);
void rocksdb_filterpolicy_destroy(rocksdb_filterpolicy_t*);
```

**Ownership:** `set_filter_policy` moves `filter_policy` into `options`. RocksDB's `c.cc` implements it as
`options->rep.filter_policy.reset(filter_policy)`. From then on, the destructor of `options` frees it. Calling
`rocksdb_filterpolicy_destroy` on it afterward is a double free.

rocksdb-ffm's `NativeObject` is close to [Item 4](#item-4)'s; its field is named `owningPointer`. It has a second,
package-private way to reach `MemorySegment.NULL`, one that skips `tryClose` entirely:

```java
public abstract class NativeObject implements AutoCloseable {
    // ... as in Item 4 ...

    void transferOwnership() {
        owningPointer.set(MemorySegment.NULL);
    }
}
```

The setter calls it right after the native call that took the pointer:

```java
public BlockBasedTableOptions setFilterPolicy(FilterPolicy policy) {
    try {
        MH_SET_FILTER_POLICY.invokeExact(ptr(), policy.ptr());
    } catch (Throwable t) {
        throw NativeCalls.wrapInvokeFailure("setFilterPolicy failed", t);
    }
    policy.transferOwnership();   // options frees it from now on; policy.close() becomes a no-op
    return this;
}
```

The hard part isn't the method. It's knowing when to call it, because nothing in a C signature says "takes
ownership." The class's javadoc lists where to find out:

- read the C source, and check whether the destructor calls `delete` on what you passed in;
- check the API docs, in the rare case they say so;
- copy what the official JNI binding already worked out.

After `transferOwnership()`, `close()` does nothing, since the pointer is already NULL. That is the point. The
object still gets closed; it just owns nothing by then. Reusing the same NULL marker has one flaw. Afterward,
`ptr()` throws "native object is closed", which is wrong: the object gave its pointer away, it wasn't closed. The
message was written for the close path and never updated for this one.

**Sources and examples**

- [`BlockBasedTableOptions.setFilterPolicy`](https://github.com/dfa1/rocksdb-ffm/blob/main/core/src/main/java/io/github/dfa1/rocksdbffm/BlockBasedTableOptions.java), rocksdb-ffm.
- [`NativeObject.transferOwnership`](https://github.com/dfa1/rocksdb-ffm/blob/main/core/src/main/java/io/github/dfa1/rocksdbffm/NativeObject.java), rocksdb-ffm. Its javadoc lists where to find out whether a C call takes ownership.

### Item 6: Close children before their parent {#item-6}

An object that borrows native memory from another object is that object's child. Children are released before their
parent. The rule sounds obvious, but the failure is easy to miss in review, because the mistake and the crash
happen in different places. `mdb_env_close`, `mdb_txn_abort`, and `mdb_cursor_close` all return nothing:

```c
void mdb_env_close(MDB_env *env);
void mdb_txn_abort(MDB_txn *txn);
void mdb_cursor_close(MDB_cursor *cursor);
```

**Ownership:** nothing here looks like a handoff. The danger is the *hierarchy*. An `MDB_env*` owns every
`MDB_txn*` opened on it, and each of those owns any `MDB_cursor*` opened on it. Closing the environment while one
of its transactions is still open is undefined behavior. Cursors have their own rules. A cursor in a read-only
transaction must be closed explicitly. A cursor in a write transaction is closed with it. All of this is in LMDB's
documentation, not in these signatures.

```java
// WRONG: closes the environment while a transaction is still open
LmdbTxn txn = env.beginTxn(EnumSet.of(LmdbEnvFlag.RDONLY));
LmdbDbi dbi = txn.openDatabase(Set.of());
txn.get(dbi, "key000042".getBytes(UTF_8));   // fine

env.close();                                 // a plain binding frees the env here; lmdb-ffm now throws

txn.get(dbi, "key000043".getBytes(UTF_8));   // SIGSEGV — mdb_page_search_root+0x2c
```

```java
// RIGHT: children first, parent last
try (LmdbTxn txn = env.beginTxn(EnumSet.of(LmdbEnvFlag.RDONLY))) {
    LmdbDbi dbi = txn.openDatabase(Set.of());
    txn.get(dbi, "key000042".getBytes(UTF_8));
}
env.close();
```

The early close and the crash are two different call sites, often two different stack traces, sometimes two
different threads. A rule that lives only in documentation will be broken.

rocksdb-ffm enforces the rule in code. `NativeObjectParent` keeps a set of registered children, backed by a
`ConcurrentHashMap`. Its `tryClose` starts with `releaseChildren()`, which closes every child still registered, and
only then frees its own pointer. A child registers with its parent as the last step of its constructor. It
unregisters after its own release, so a long-lived parent doesn't collect dead children. Cascading is safe here
because a snapshot, an iterator or a transaction can be released from any thread, including the one closing the
`DB`. LMDB's transactions don't allow that; [Item 7](#item-7) covers the alternative.

Everything built on that base applies the same rule:

```
Database
├── ColumnFamilyHandle    kept by the database; close() is a no-op (see below)
├── RocksIterator
├── Snapshot
└── Transaction           TransactionDB and OptimisticTransactionDB only
    ├── RocksIterator
    └── Snapshot
```

The two rows under `Transaction` are worth a look, because they used to be missing. A transaction hands out an
iterator and a snapshot, and for a long time neither was registered with anything:

```c
const rocksdb_snapshot_t* rocksdb_transaction_get_snapshot(rocksdb_transaction_t* txn);
```

**Ownership:** `c.cc` returns a `malloc`'d wrapper whose `rep` is `txn->rep->GetSnapshot()`. That snapshot belongs
to the *transaction*, so the wrapper is valid exactly as long as the transaction is. The Java `Snapshot` only knew
to `rocksdb_free` its wrapper. Close the transaction, call `snapshot.sequenceNumber()`, and it reads freed memory.
`Transaction.newIterator` had the same problem: an iterator with no owner at all. The gap showed up while making
`Transaction` itself a child of its database. Closing the database would now destroy transactions, and with them
any iterator or snapshot still alive. The fix is the same registration, one level down. The transaction became a
`NativeObjectParent`, and its iterator and snapshot became its children. **A borrowed object with no owner is
the bug**, however harmless the method that creates it looks.

**Handed out, not handed over.** The caller creates and closes most children, and the parent's close is the safety
net. A rocksdb-ffm `ColumnFamilyHandle` is the other kind. The database opens every handle itself, and
`db.getColumnFamily(name)` gives the *same* object to every caller. It returns an `AutoCloseable`, so IDEs push you
to write `try (var cf = db.getColumnFamily(name))`. If `close()` really closed it, that would destroy the handle
for every other user of the database. So `close()` on it does nothing. Only the owner frees it, through a separate
package-private `release()` that the parent calls when it closes. That makes three ways for rocksdb-ffm's `close()`
not to free:

- `transferOwnership()` ([Item 5](#item-5)) sets the pointer to NULL;
- `makeImmortal()` keeps a shared default alive for the whole process;
- a handed-out child is freed exactly once, by its parent.

**Sources and examples**

- [`NativeObjectParent`](https://github.com/dfa1/rocksdb-ffm/blob/main/core/src/main/java/io/github/dfa1/rocksdbffm/NativeObjectParent.java) and [`NativeObjectChild`](https://github.com/dfa1/rocksdb-ffm/blob/main/core/src/main/java/io/github/dfa1/rocksdbffm/NativeObjectChild.java), rocksdb-ffm.
- [`rocksdb_transaction_get_snapshot`](https://github.com/facebook/rocksdb/blob/main/db/c.cc), RocksDB `db/c.cc`: the wrapper is `malloc`'d, but the `rep` it points at belongs to the transaction.
- [ADR 0009: the database owns its column family handles](https://github.com/dfa1/rocksdb-ffm/blob/main/docs/adr/0009-db-owned-column-family-handles.md), rocksdb-ffm.

### Item 7: Refuse to close what is still in use {#item-7}

[Item 6](#item-6) closes children for the parent. That works when the borrower is an object the parent can release.
It doesn't work when the borrower is a *call in progress*: a callback running inside a native call that still uses
the parent. There is nothing to release, only a stack frame to return to.

```c
void rocksdb_close(rocksdb_t* db);
```

**Ownership:** `rocksdb_close` deletes the `DB`. The signature doesn't say what happens to native calls still
running inside it, including the one running this callback. They are left holding freed memory.

```java
// WRONG: closes the database under the read that is running this callback
try (var db = RocksDB.openReadWrite(dir, opts)) {
    db.get(key, value -> {
        db.close();
        return value.get(ValueLayout.JAVA_BYTE, 0);
    });   // SIGSEGV — CachableEntry<Block>::ReleaseCacheHandle
}
```

The pinned value points into the block cache. When the callback returns, the read releases it into a cache that the
close already destroyed. I reproduced this in rocksdb-ffm, in a forked JVM. A merge operator during a `get` gives
the same SIGSEGV, and so does a logger during a `flush`. From a background thread (merge operator, compaction
filter, event listener), it hangs instead: `rocksdb_close` waits for the job that is running the callback.

Cascading cannot help, so the database refuses:

```java
// RIGHT: NativeDB, the base of every database type
private static final Set<Class<?>> CALLBACK_HOSTS = Set.of(
        EventNotifierBridge.class, MergeOperator.Custom.class, CompactionFilter.class,
        CompactionFilterFactory.class, Logger.class,                  // the upcall dispatchers
        PinnableHandle.class, PinnableSlice.class, RocksIterator.class);   // the scoped zero-copy readers

private static final StackWalker STACK = StackWalker.getInstance(StackWalker.Option.RETAIN_CLASS_REFERENCE);

@Override
public void close() {
    if (inCallback()) {
        throw new IllegalStateException("a database cannot be closed from inside a callback: ...");
    }
    super.close();
}

private static boolean inCallback() {
    return STACK.walk(frames -> frames.anyMatch(frame -> CALLBACK_HOSTS.contains(frame.getDeclaringClass())));
}
```

- **It refuses before anything is released.** The check runs before [Item 4](#item-4)'s pointer swap, so the
  database stays open. The read finishes, and the caller can close it after the callback returns.
- **It pays only on the cold path.** The alternative, a `ScopedValue` set around every callback, costs about 6.5 ns
  in a rough loop. That cost lands on every pinned get and every merge or filter call. A stack walk costs about 1
  µs at 10 frames and 9 µs at 200, but only inside `close()`.
- **The list is kept by hand.** Forget a new callback type, and the crash comes back for that callback. One test
  per callback type keeps the list honest.
- **It guards the database, not everything.** A mapper that closes the *iterator* it is reading from still leaves
  its view pointing at freed memory. Another thread closing the database during a callback is the usual
  close-versus-call race. None of these libraries protect against it.

**Refuse before you release, not after.** LMDB has a similar problem. An `MDB_txn` belongs to the thread that began
it. So `env.close()` on another thread can't abort it without corrupting the reader table or racing a running call.
lmdb-ffm's `LmdbEnv` counts open transactions and refuses. But it refuses in `tryClose`, after [Item 4](#item-4)'s
`close()` has already swapped the pointer. The wrapper now thinks it is closed, whatever `tryClose` decides.
`mdb_env_close` can never be called, and the environment and its upcall-stub arena leak until the process exits.
The caller learns about their bug and gets a second one. Refusing before the swap fixes it:

```java
// RIGHT: the environment stays open and can be closed later
@Override
public void close() {
    if (openTransactions.get() != 0) {
        throw new LmdbContractException(/* … */);
    }
    super.close();
}
```

This needs a `close()` that a subclass can override. lmdb-ffm's `close()` is `final`, so for now it still ships the
`tryClose` version. Neither version is fully safe. `mdb_txn_begin` returns before the transaction is added to the
count, so a `beginTxn()` that races `close()` can slip through.

**Sources and examples**

- [`NativeDB#close`](https://github.com/dfa1/rocksdb-ffm/pull/342), rocksdb-ffm PR #342; the first, listener-only version is [PR #341](https://github.com/dfa1/rocksdb-ffm/pull/341).
- [Closing from inside a callback](https://github.com/dfa1/rocksdb-ffm/blob/main/docs/explanation.md#closing-from-inside-a-callback), rocksdb-ffm `docs/explanation.md`.
- [`LmdbEnv#tryClose`](https://github.com/dfa1/lmdb-ffm/pull/15), lmdb-ffm PR #15.
- [Cursor outlives its transaction](https://github.com/dfa1/lmdb-ffm/issues/4), lmdb-ffm issue #4: the same problem one level down, still open.

### Item 8: Share ownership when a borrower can outlive its owner {#item-8}

`NativeObject` answers one question: how does a wrapper free its own pointer exactly once? It doesn't say what
happens when a *second* wrapper depends on that pointer without owning it.

zstd-ffm's `ZstdCompressContext#refDictionary` attaches a pre-digested dictionary by reference. Until
[PR #119](https://github.com/dfa1/zstd-ffm/pull/119), its javadoc said so:

```java
/// The reference is borrowed: `dict` must stay open for as long as this
/// context uses it. The reference is dropped by a parameter
/// [#reset(ZstdResetDirective)] or by passing `null`.
public ZstdCompressContext refDictionary(ZstdCompressDictionary dict) { /* ... */ }
```

Nothing enforces that sentence. Closing the dictionary under a live context crashes in two lines. I found it while
fixing mutation gaps that pitest reported in the dictionary tests. The round-trip tests passed even with
`refDictionary` changed to do nothing. Catching that is exactly what mutation testing is for.

```java
// WRONG (before PR #119): closes the dictionary while the context still references it
ZstdCompressDictionary cdict = Zstd.newCompressDictionary(dict);
ZstdCompressContext cctx = Zstd.newCompressContext();
cctx.refDictionary(cdict);

cdict.close();          // frees the native cdict — cctx now holds a dangling pointer
cctx.compress(payload); // SIGSEGV, ZSTD_buildSeqStore+0x280
```

```java
// RIGHT: the dictionary outlives the context that borrows it
try (ZstdCompressDictionary cdict = Zstd.newCompressDictionary(dict);
     ZstdCompressContext cctx = Zstd.newCompressContext()) {
    cctx.refDictionary(cdict);
    cctx.compress(payload);
}
```

**Why FFM's own safety net doesn't catch this.** `Arena` and `MemorySegment` checks protect a segment passed
directly to *this* downcall. `refDictionary` gives zstd a raw pointer, and zstd stores it in its own `ZSTD_CCtx`
struct for later. Once the call returns, Java has no say. The next `compress()` reads whatever zstd remembers,
freed or not. It is a plain native use-after-free.

**Which fix applies.** "A depends on B's native pointer" comes in two shapes in these bindings, and they need
opposite fixes:

- **The child can't exist without the parent.** rocksdb-ffm's `Snapshot` needs its `DB`'s pointer just to release
  itself with `rocksdb_release_snapshot`. The fix: cascade-close, [Item 6](#item-6).
- **The borrower only uses one reference and is fine without it.** `ZstdCompressContext` borrows a
  `ZstdCompressDictionary`. It stays usable for everything else even if that reference breaks. Cascading here would
  kill a context that still works. The fix: repair the reference, not the object.

The second shape is shared ownership: more than one object holds the pointer, and the last to let go frees it.
`refDictionary` needed exactly that, and PR #119 added it.

A liveness flag sounds like the obvious fix: check that the dependency is still open right before use, and throw if
not. It isn't a fix. It only works if the borrower's own thread is the only one that can break the reference.
`ZstdCompressDictionary` is documented as immutable once built and safe to share across threads. So a *different*
thread can call `close()` between the check and the call. The crash becomes a race that is a little easier to read,
but still a race.

Shared ownership closes the window instead of narrowing it. Build it with a reference count. The borrower stops
borrowing and becomes a co-owner. While it holds its reference, the native memory can't be freed under it. The last
release frees it.

```java
private final AtomicInteger refCount = new AtomicInteger(1);   // the constructor's own reference

void retain() {
    if (refCount.getAndUpdate(c -> c == 0 ? 0 : c + 1) == 0) {
        throw new IllegalStateException("native object is closed");
    }
}

void release() {
    if (refCount.decrementAndGet() == 0) {
        tryClose(ptr);   // exceptions swallowed, as in NativeObject.close()
    }
}
```

Use compare-and-increment, not a blind `incrementAndGet()`. Bringing a count back from zero is the classic
refcounting bug. Public `close()` now means "release the constructor's reference", not "free now". `refDictionary`
calls `retain()` when it attaches. It must call `release()` in four places: on replacement, on an explicit clear,
on a parameter `reset()` that drops the dictionary, and on the context's own close.

**The cost.** The caller can no longer predict when `close()` frees. Calling it while a context still holds a
reference frees nothing; it just lowers a count. That breaks "`close()` frees now", the rule everywhere else in the
codebase. And the bookkeeping doesn't go away, it moves. Every path that acquires must release, or the crash turns
into a leak. That is safer, but it still depends on discipline, just like the child registration in [Item
6](#item-6).

**One idea, three opt-in shapes.** The refcount gets its own base class, `NativePointerWithRefCount`, which only
the two digested dictionaries extend. The children `Set`
goes on the class that needs to be a parent. Neither goes into `NativeObject` itself. Every plain wrapper extends
it, and shouldn't carry weight it never uses.

Status: the reproduction above is real, from before PR #119. The refcount shipped there. Two documents frame it. One
is Maurizio Cimadamore's note on why FFM is built around lifetimes rather than pointers. The other is `Arena`'s
javadoc promise that access after close is always a clean `IllegalStateException`. That promise covers only what
the arena itself tracks. A pointer that `refDictionary` copies into a C struct is never one of those.

**Sources and examples**

- [`ZstdCompressContext#refDictionary`](https://github.com/dfa1/zstd-ffm/blob/main/zstd/src/main/java/io/github/dfa1/zstd/ZstdCompressContext.java), zstd-ffm: the borrowed-reference contract, and since PR #119 its four `release()` calls.
- [`NativePointerWithRefCount`](https://github.com/dfa1/zstd-ffm/blob/main/zstd/src/main/java/io/github/dfa1/zstd/NativePointerWithRefCount.java), zstd-ffm: the shipped refcount.
- Maurizio Cimadamore, [*Lifetimes in the Foreign Function & Memory API*](https://cr.openjdk.org/~mcimadamore/panama/why_lifetimes.html): a design note from before `Arena`, written when the API still used the name `SegmentScope`. It argues that FFM should be built around lifetimes, not pointers: allocate related resources from one shared scope, so they are freed together. Its examples (an array of C strings sharing its elements' scope, `dlopen`/`dlsym` symbols sharing their library handle's scope) are the JDK's own answer to the parent shape ([Item 6](#item-6)). It doesn't cover many independent borrowers.
- [`Arena` javadoc, JDK 25](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/foreign/Arena.html): access after close is always a clean `IllegalStateException`, for a segment the arena itself tracks.

### Item 9: Give a handle its own arena when it owns buffers or stubs {#item-9}

Between "lives for one call" and "lives forever" sits the common case. A native object is expensive to create,
reused across many calls, and freed explicitly. `ZSTD_CCtx` is the classic example, and `rocksdb_t` and
`rocksdb_iterator_t` have the same shape. [Item 4](#item-4)'s `NativeObject` already owns the pointer. For a handle
that owns nothing else, that is enough. When the wrapper also owns Java-side buffers or upcall stubs, it needs a
second resource next to the pointer: an arena, with its own lifetime.

```c
ZSTD_CCtx* ZSTD_createCCtx(void);
size_t     ZSTD_freeCCtx(ZSTD_CCtx* cctx);   /* compatible with NULL pointer */
```

**Ownership:** `ZSTD_createCCtx` returns a pointer that C no longer tracks. The caller owns it at once.
`ZSTD_freeCCtx` is the other half: call it exactly once, which `NativeObject` ([Item 4](#item-4)) guarantees.

```java
public final class ZstdCompressStream extends NativeObject {

    private final Arena arena;
    private final ZstdStreamBuffer in;    // backed by `arena`
    private final ZstdStreamBuffer out;   // backed by `arena`

    ZstdCompressStream() {                // callers use Zstd.newCompressStream()
        super(createCctx());              // NativeObject owns the CCtx pointer, freed by tryClose below
        this.arena = Arena.ofConfined();  // this wrapper's own resource, independent of the pointer above
        this.in = new ZstdStreamBuffer(arena);
        this.out = new ZstdStreamBuffer(arena);
    }

    private static MemorySegment createCctx() {
        MemorySegment p;
        try {
            p = (MemorySegment) Bindings.CREATE_CCTX.invokeExact();
        } catch (Throwable t) {
            throw NativeCall.rethrow(t);
        }
        if (MemorySegment.NULL.equals(p)) {
            throw new ZstdException("ZSTD_createCCtx returned NULL");   // allocation failure
        }
        return p;
    }

    @Override
    protected void tryClose(MemorySegment ptr) throws Throwable {
        try {
            var _ = (long) Bindings.FREE_CCTX.invokeExact(ptr);
        } finally {
            arena.close();
        }
    }
}
```

`ZSTD_createCCtx` returns NULL when allocation fails, so `createCctx` checks before the pointer reaches
`NativeObject`. The real code keeps that check in a shared `NativeCall.createOrThrow` helper. It is inlined above
to show what it does.

`super(createCctx())` hands the pointer to `NativeObject`. `arena` is a second, separate resource that the same
wrapper owns, and it backs the `in`/`out` buffers. `tryClose` is the one hook `NativeObject` calls. What happens
inside it, including the order of the frees, is up to this class.

Order matters: **free the native object first, then close the arena.** For a plain `ZSTD_CCtx`, neither resource
touches the other, so swapping the two lines wouldn't crash. But once the arena backs an upcall stub instead of a
plain buffer ([Item 10](#item-10)'s comparator), swapping them can crash. The native side can still call the stub while
it tears itself down. Closing the arena first pulls the stub away in the middle of that call. Using this order
everywhere costs nothing when there is no stub. It also saves you from working out the answer for each wrapper that
has one.

This is also where you choose the object's thread policy, instead of inheriting one. `ZSTD_CCtx` isn't thread-safe.
A confined arena enforces that for the buffers it owns: touching them from another thread throws
`WrongThreadException`. It doesn't guard the `ZSTD_CCtx` pointer itself. It also limits `close()`. Closing from
another thread frees the native object, then fails in `arena.close()`. `NativeObject.close()` swallows that
exception, and the arena leaks. Close from the thread that created the object.

Two things about the constructor and `tryClose` above:

- **The constructor leaks on failure.** Say `Arena.ofConfined()` or one of the `new ZstdStreamBuffer(arena)` calls
  throws *after* `super(createCctx())` has run. The object is never fully built. Nobody holds a reference to it, so
  nobody can call `close()`, and the `ZSTD_CCtx` it already owns leaks. `NativeObject`'s constructor can't help,
  because the failure happens later, in the subclass. The fix is a `try`/`catch` around everything after
  `super(...)` that closes `this` before rethrowing. Add it to any constructor that does real work after taking
  ownership of a pointer, this one included.
- **The discarded `long` from `FREE_CCTX.invokeExact` is deliberate.** `ZSTD_freeCCtx` reports an error only for a
  static context, and this binding never creates one. `invokeExact` needs the `(long)` cast to match the handle's
  type. Java won't accept a bare cast as a statement, so the value must go somewhere. `var _ =` says "read, and
  ignored on purpose."

**Sources and examples**

- [`ZstdCompressStream.tryClose`](https://github.com/dfa1/zstd-ffm/blob/main/zstd/src/main/java/io/github/dfa1/zstd/ZstdCompressStream.java) and [`NativeCall.createOrThrow`](https://github.com/dfa1/zstd-ffm/blob/main/zstd/src/main/java/io/github/dfa1/zstd/NativeCall.java), zstd-ffm. Simplified above: the real class keeps position cells instead of `ZstdStreamBuffer`, and its constructor already closes itself on a failed setup.

### Item 10: Scope an upcall stub to the life of the object that uses it {#item-10}

With upcalls, lifetime stops being about buffers. dev.java's [Calling Java from native
code](https://dev.java/learn/ffm/upcall/) covers how they work. This item is about how long the stub has to live. A
RocksDB custom comparator is registered once and called later, during compaction, on a thread you didn't create.
The stub must stay valid until the comparator is destroyed, not just until the call returns.

RocksDB takes the comparator as three function pointers plus a state pointer:

```c
rocksdb_comparator_t* rocksdb_comparator_create(
    void* state, void (*destructor)(void*),
    int (*compare)(void*, const char* a, size_t alen, const char* b, size_t blen),
    const char* (*name)(void*));
```

**Ownership:** RocksDB may *call* `compare` and `name` for as long as the comparator lives. It calls
`destructor(state)` exactly once when it is done. RocksDB never looks inside `state`. Whatever it points to is the
caller's memory, so the caller releases it, inside that `destructor` callback.

Each of those function pointers is an upcall stub on the Java side:

```java
MethodHandle target = MethodHandles.lookup()
        .findStatic(MyComparator.class, "compare", COMPARE_TYPE);
MemorySegment stub = linker.upcallStub(target, COMPARE_DESC, arena);
```

The `arena` argument is the whole story: the stub is valid exactly as long as the arena is open. So the arena must
live as long as the *native object*, as in [Item 9](#item-9). Close it only after the library is done with the
comparator. lmdb-ffm's `LmdbEnv` keeps an arena for exactly this, next to the environment pointer it already owns:

```java
public final class LmdbEnv extends NativeObject {

    // Stubs installed via mdb_set_compare stay callable for every later read on
    // this environment, so they live as long as the environment, not as long as
    // the call that installed them.
    private final Arena arena = Arena.ofConfined();

    MemorySegment upcallStub(LmdbComparator comparator) {
        return LmdbComparators.upcallStub(arena, comparator);
    }

    // tryClose: mdb_env_close(ptr), then arena.close(), in Item 9's order
}
```

Three rules for any binding's contributing guide:

- **An exception escaping an upcall takes down the VM.** Every stub body is a `try`/`catch (Throwable)`. [Item
  17](#item-17) covers what to do with the failure. Here is lmdb-ffm's full stub builder, with the catch in place:

  ```java
  final class LmdbComparators {

      // (const MDB_val* a, const MDB_val* b) -> int, with the comparator bound as first argument
      private static final MethodHandle TRAMPOLINE;
      static {
          try {
              TRAMPOLINE = MethodHandles.lookup().findStatic(LmdbComparators.class, "invoke",
                      MethodType.methodType(int.class, LmdbComparator.class, MemorySegment.class, MemorySegment.class));
          } catch (ReflectiveOperationException e) {
              throw new ExceptionInInitializerError(e);
          }
      }

      static MemorySegment upcallStub(Arena arena, LmdbComparator comparator) {
          MethodHandle bound = TRAMPOLINE.bindTo(comparator);
          return Linker.nativeLinker().upcallStub(bound, Bindings.CMP_FUNC_DESCRIPTOR, arena);
      }

      private static int invoke(LmdbComparator comparator, MemorySegment a, MemorySegment b) {
          try {
              return comparator.compare(asValue(a), asValue(b));
          } catch (Throwable t) {
              t.printStackTrace();   // never let it escape; Item 17 on what to return
              return 0;
          }
      }
  }
  ```
- **C holding the pointer counts for nothing.** The stub works while its arena is open, and only Java decides that.
  Close an explicit arena, or let an auto arena and every segment from it (the stub included) become
  unreachable, and the stub is freed, whatever C still holds. Forget this and you get a crash far from the cause.
- **One stub per instance is cheap to write and expensive in bulk.** `bindTo` above gives each comparator its own
  stub, with its own generated code. That is fine for the few comparators a database has. For something created
  often, use the C idiom instead: one static stub for everyone, plus the `void* state` pointer that the library
  passes back to tell instances apart. rocksdb-ffm's merge operator does this with a registry whose keys are fake
  addresses:

  ```java
  final class UpcallRegistry<T> {

      private final ConcurrentHashMap<Long, T> registry = new ConcurrentHashMap<>();
      private final AtomicLong nextId = new AtomicLong(1);

      MemorySegment register(T value) {              // the "pointer" RocksDB stores as state
          long id = nextId.getAndIncrement();
          registry.put(id, value);
          return MemorySegment.ofAddress(id);
      }

      T get(MemorySegment state) {                   // called from inside the shared stub
          return registry.get(state.address());
      }

      T unregister(MemorySegment state) {            // from the destructor callback
          return registry.remove(state.address());
      }
  }
  ```

  C never dereferences `state`, so it doesn't have to point anywhere. It only has to come back unchanged. The
  shared stubs are `static final`, built once when the class loads.

**Sources and examples**

- [`LmdbComparators`](https://github.com/dfa1/lmdb-ffm/blob/main/lmdb/src/main/java/io/github/dfa1/lmdb/LmdbComparators.java) and [`LmdbEnv`](https://github.com/dfa1/lmdb-ffm/blob/main/lmdb/src/main/java/io/github/dfa1/lmdb/LmdbEnv.java), lmdb-ffm.
- [`UpcallRegistry`](https://github.com/dfa1/rocksdb-ffm/blob/main/core/src/main/java/io/github/dfa1/rocksdbffm/UpcallRegistry.java) and [`MergeOperator`](https://github.com/dfa1/rocksdb-ffm/blob/main/core/src/main/java/io/github/dfa1/rocksdbffm/MergeOperator.java), rocksdb-ffm.
- dev.java, [Calling Java from native code](https://dev.java/learn/ffm/upcall/).

## API shape {#api-shape}

The public layer exists to hide FFM from callers, not to stack abstractions on top of it. To judge a helper, ask:
does it remove a repeated mistake, or just a repeated line? zstd-ffm's `checkReturnValue` is the first kind. Every
zstd call returns a `size_t` that may be an error code, and the lambda puts the check in one place.

```java
long written = NativeCall.checkReturnValue(() -> (long) Bindings.COMPRESS.invokeExact(
        out, bound, in, (long) src.length, level.value()));
```

The cost is one lambda and one extra frame per call. For a one-shot `compress`, that is nothing. In a streaming
loop that calls into C once per chunk, check the profile; [Item 14](#item-14) has the caveat on inlining through
the helper. The written-out form is the same check without the extra layer:

```java
long written = (long) Bindings.COMPRESS.invokeExact(out, bound, in, (long) src.length, level.value());
if (NativeCall.isError(written)) {
    throw new ZstdException(/* name and code, as checkReturnValue does */);
}
```

Abstract the check, not the call. A helper that also picked buffers, levels, or arenas for the caller would soon
need options of its own.

### Item 11: Keep the generated raw layer out of the public API {#item-11}

Every binding worth using has two layers:

- **Raw layer**, package-private. One method per C symbol, with a signature that matches the header exactly. No
  interpretation, no cleverness. Generated by jextract, or listed by hand in one `Bindings` class. Either way,
  mechanical.
- **Public layer.** `byte[]`, `Optional`, records, exceptions, `Path`. No `MethodHandle`, no restricted methods,
  no arenas the caller has to know about, and no `MemorySegment` outside the tiers that declare one ([Item 13](#item-13)).

A mechanical raw layer is a requirement, not a convenience. Let interpretation creep in, a null check here, a
length fix there, and soon nobody can tell which layer owns the meaning.

Here is a small example of the boundary doing real work. rocksdb-ffm takes `java.nio.file.Path` everywhere the C
API takes a `const char*` file path. `Path` works with the rest of `java.nio.file`, and "absolute or relative?"
becomes a problem someone else already solved.

More from rocksdb-ffm. Each one replaces a C type with a Java type that already carries the rule:

- `Duration` where `c.h` takes `int ttl_seconds` (`openTtl`): no unit to get wrong, and a negative or too-large value is rejected once, in the wrapper.
- `boolean` where `c.h` takes `unsigned char` for a flag (`setCreateIfMissing`).
- An enum where `c.h` takes an `int` from an anonymous enum (`CompressionType`, `CompactionStyle`); [Item 12](#item-12) is
  the bitmask version.
- `byte[]`, `null` for a missing key, where `c.h` returns `char*` plus a length out-param.

Each one turns a rule the caller had to remember into a type the compiler checks. It is the same argument as in
[Your Compiler Is Already Part of Your Security
Team](https://dfa1.github.io/articles/your-compiler-is-already-part-of-your-security-team.html).

**Sources and examples**

- [`RocksDB.openTtl`](https://github.com/dfa1/rocksdb-ffm/blob/main/core/src/main/java/io/github/dfa1/rocksdbffm/RocksDB.java) and [`Options`](https://github.com/dfa1/rocksdb-ffm/blob/main/core/src/main/java/io/github/dfa1/rocksdbffm/Options.java), rocksdb-ffm.
- [jextract](https://github.com/openjdk/jextract), OpenJDK.

### Item 12: Give a bitmask its own enum, and fold it back at one boundary {#item-12}

[Item 11](#item-11) is about *where* interpretation lives. This item covers one translation that comes up often
enough to earn its own item. The C API takes a plain integer, where the natural Java type is a set of named
constants. lmdb-ffm's environment flags are bits from `lmdb.h` that you OR together:

```java
public enum LmdbEnvFlag implements LmdbFlag {
    FIXEDMAP(0x01),
    NOSUBDIR(0x4000),
    NOSYNC(0x10000),
    RDONLY(0x20000),
    // ...
    NOMEMINIT(0x1000000);

    private final int bits;

    LmdbEnvFlag(int bits) {
        this.bits = bits;
    }

    @Override
    public int bits() {
        return bits;
    }
}
```

The public layer takes a `Set<LmdbEnvFlag>`. `EnumSet.of(LmdbEnvFlag.RDONLY, LmdbEnvFlag.NOSUBDIR)` reads the way
the LMDB manual describes the flags. The compiler also rejects an `LmdbDbiFlag` where an environment flag belongs,
which a `NOSUBDIR | RDONLY` `int` can't do. One shared interface folds the set back into the single `unsigned int`
the raw layer needs:

```java
interface LmdbFlag {
    int bits();

    static int toBits(Set<? extends LmdbFlag> flags) {
        int bits = 0;
        for (LmdbFlag flag : flags) {
            bits |= flag.bits();
        }
        return bits;
    }

    static <E extends Enum<E> & LmdbFlag> Set<E> fromBits(int bits, Class<E> type) { /* the reverse, into an EnumSet */ }
}
```

`toBits` and `fromBits` are the only two places in the codebase that treat a set of flags as an `int`.
`LmdbDbiFlag` and `LmdbWriteFlag` implement the same interface and get both directions for free. rocksdb-ffm has a
simpler version of the same idea. `CompressionType` maps one-to-one onto `rocksdb_*_compression`, so there is no
bitmask to fold. There is just `getValue()` going out and `fromValue(int)` coming back.

At the call site the caller passes the set, and the wrapper folds it once, right before the downcall:

```java
try (LmdbEnv env = LmdbEnv.create()
        .mapSize(LmdbByteSize.ofMB(10))
        .open(Path.of("/tmp/mydb"), EnumSet.of(LmdbEnvFlag.NOSUBDIR))) {
    // ...
}
```

```java
public LmdbEnv open(Path path, Set<LmdbEnvFlag> flags) {
    int bits = LmdbFlag.toBits(flags);                               // the only conversion
    try (Arena arena = Arena.ofConfined()) {
        MemorySegment pathPtr = arena.allocateFrom(path.toString());
        int code = (int) Bindings.ENV_OPEN.invokeExact(ptr(), pathPtr, bits, 0644);
        NativeCall.check(code);                                      // Item 16
    }
    return this;
}
```

**Sources and examples**

- [`LmdbFlag`](https://github.com/dfa1/lmdb-ffm/blob/main/lmdb/src/main/java/io/github/dfa1/lmdb/LmdbFlag.java), [`LmdbEnvFlag`](https://github.com/dfa1/lmdb-ffm/blob/main/lmdb/src/main/java/io/github/dfa1/lmdb/LmdbEnvFlag.java) and [`LmdbEnv.open`](https://github.com/dfa1/lmdb-ffm/blob/main/lmdb/src/main/java/io/github/dfa1/lmdb/LmdbEnv.java), lmdb-ffm. `open` is simplified above; the real method also records that the environment is open.

### Item 13: Expose zero-copy as a declared tier, never as a leak {#item-13}

"No `MemorySegment` in public signatures" is the right default, but a bad absolute rule. Some callers *want* the
segment, to stream it to a socket or pass it to another native library. A `byte[]` copy is exactly the cost they
came to avoid.

The three copying tiers below use `rocksdb_get`. The scoped one uses `rocksdb_get_pinned` from [Item 3](#item-3):

| Tier | Signature | Copy | Caller obligation |
|---|---|---|---|
| `byte[]` | `byte[] get(byte[] key)` | one copy out | none |
| `ByteBuffer` | `CopyResult get(ByteBuffer key, ByteBuffer value)` | into the caller's buffer | provide it, size it |
| `MemorySegment` | `CopyResult get(MemorySegment key, MemorySegment value)` | into the caller's segment | provide it, own its arena |
| scoped | `<R> R get(MemorySegment key, Mapper<R> fn)` | none | read inside the callback |

The last one is the interesting one. The zero-copy tier doesn't return a segment. It passes a read-only view *into*
a callback, and the arena behind it closes as soon as the callback returns. Using the view after that isn't
undefined behavior. It throws `IllegalStateException`, or `WrongThreadException` if the view was passed to another
thread. The library enforces the rule, so the caller doesn't have to remember it.

```java
try (var db = RocksDB.openReadOnly(dir); Arena arena = Arena.ofConfined()) {
    MemorySegment key = arena.allocateFrom("key").asSlice(0, 3);     // drop the NUL terminator
    byte[] value = db.get(key, view -> view.toArray(JAVA_BYTE));     // `view` is valid only inside the lambda
}
```

The lambda gets a read-only `MemorySegment` pointing straight into RocksDB's pinned slice. Copy out what you need
and return it. `get` returns that result, or `null` when the key is missing.

The workable rule is narrower:

> A `MemorySegment` may appear in a public signature only where the signature itself pins its lifetime: a
> buffer the caller already owns, or an argument to a callback that ends when the call does.

The same reasoning applies to zstd-ffm's zero-copy path and to zstd's streaming API. There, the natural unit is a
pair of segments, not an array.

**Sources and examples**

- [`Mapper`](https://github.com/dfa1/rocksdb-ffm/blob/main/core/src/main/java/io/github/dfa1/rocksdbffm/Mapper.java) and [`ReadOnlyDBTest`](https://github.com/dfa1/rocksdb-ffm/blob/main/core/src/test/java/io/github/dfa1/rocksdbffm/ReadOnlyDBTest.java), rocksdb-ffm.

### Item 14: Hold downcall handles in `static final` fields {#item-14}

```c
size_t ZSTD_compress(void* dst, size_t dstCapacity,
                     const void* src, size_t srcSize, int compressionLevel);
```

```java
static final MethodHandle COMPRESS =
        NativeLibrary.lookup("ZSTD_compress",
                FunctionDescriptor.of(SIZE_T, ADDRESS, SIZE_T, ADDRESS, SIZE_T, JAVA_INT));
```

This isn't style. C2 treats a `static final` `MethodHandle` as a constant, sees through it, and inlines the
downcall stub.

The same applies to `VarHandle`s made from layouts. It also applies to `FunctionDescriptor`s, if you build them at
call time (don't). One caveat: zstd-ffm wraps its calls in `NativeCall.checkReturnValue(() -> ... invokeExact ...)`
([Item 16](#item-16)). That sends many call sites through one shared helper. Don't assume C2 inlines through it. If
you are chasing the last bit of overhead, measure it on its own. Change the code only when a profile points at it.

zstd's own header makes the related point. Through a foreign function interface, "it's not rare that performance
ends being spent more into the interface, rather than compression itself". It recommends buffers "as large as
practical" to cut round trips. FFM makes each crossing cheaper, not free. Batching at the API level still gives the
biggest win.

**Sources and examples**

- [`zstd.h`](https://github.com/facebook/zstd/blob/dev/lib/zstd.h), in the comment above `ZSTD_CStreamInSize`.
- panama-dev thread [*static field record holding downcall MethodHandle*](https://mail.openjdk.org/pipermail/panama-dev/2025-March/020969.html) (March 2025): the JIT treats a field as a constant only when it is both `static` and `final`, and an inlined `invokeExact` leaves no method-handle machinery behind.
- JMH numbers for the FFM path against `rocksdbjni`: [RocksDB Performance and Zero-Copy](https://dfa1.github.io/articles/rocksdb-performance-and-zero-copy.html).

### Item 15: Link a downcall as `critical` only if it never blocks and never calls back {#item-15}

`Linker.Option.critical` skips the JVM's thread-state change around a downcall. It assumes the native call is short
and never calls back into Java. Both halves of that assumption can fail, and the two failures look nothing alike.

**It must never call back into Java.** lmdb-ffm broke this rule. A custom `LmdbComparator`, installed with
`mdb_set_compare`, runs as an upcall from inside LMDB's B+tree search. That search runs inside the same
`mdb_get`/`mdb_cursor_get` call that was linked as critical. The result isn't a segfault but a failed VM check,
because HotSpot assumed the thread never left native code:

```
# Internal Error (upcallLinker.cpp:77)
# guarantee(thread->thread_state() == _thread_in_native) failed:
#     wrong thread state for upcall
```

**It must never block.** Skipping the state change also means the JVM can't bring that thread to a safepoint while
the critical call runs. The upcall crash above is loud and immediate. This one is quiet, and more likely. Say a
critical `mdb_get` page-faults on a memory-mapped database bigger than RAM. It blocks in the kernel, waiting on
disk, and can't reach a safepoint. Every other thread waiting on a GC stalls until it returns. The trap is that
`critical` looks best on exactly the calls where it is least safe. A hot read path into a large mmap'd file is both
the biggest speed win and the biggest blocking risk.

**Sources and examples**

- [Don't call the critical mdb_get/mdb_cursor_get through a comparator](https://github.com/dfa1/lmdb-ffm/pull/14), lmdb-ffm PR #14: the fix links the symbol twice, once critical and once plain. Once a comparator is installed, the environment uses the plain handle from then on.
- [`Linker.Option.critical`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/foreign/Linker.Option.html) javadoc, JDK 25.

## Errors {#errors}

Failures cross the Java/C boundary in two directions. Either C reports a failure to Java ([Item 16](#item-16)), or
Java code called by C fails inside a native frame ([Item 17](#item-17)). Each item has one rule, and each rule decides
who sees the failure.

### Item 16: Translate every C error convention at a single boundary {#item-16}

The three libraries report failure in very different ways. The Java answer is the same for all of them.

**RocksDB** uses an out-param: the `char** errptr` in `rocksdb_get` ([Item 2](#item-2)). It is set to a malloc'd
message on failure and left untouched on success, so the caller must start it at NULL. An `arena.allocate` slot
is already zeroed. It is the last parameter of nearly every function in `c.h`.

```java
static void checkError(MemorySegment errHolder) {
    MemorySegment errPtr = errHolder.get(ValueLayout.ADDRESS, 0);
    if (!MemorySegment.NULL.equals(errPtr)) {
        throw new RocksDBException(toJavaString(errPtr));   // toJavaString frees it
    }
}
```

**Zstandard** puts errors in the return value. The `size_t` error codes sit at the top of the range. `ZSTD_isError`
tests for them, and `ZSTD_getErrorName` names them.

```c
unsigned    ZSTD_isError(size_t result);
const char* ZSTD_getErrorName(size_t result);
```

**Ownership:** no pointers change hands. `ZSTD_getErrorName` returns a static string that the library owns forever.
Neither side frees it.

```java
static boolean isError(long code) {
    try {
        return ((int) Bindings.IS_ERROR.invokeExact(code)) != 0;
    } catch (Throwable t) {
        throw rethrow(t);
    }
}
```

**LMDB** returns an `int` from most calls: zero on success, an error code otherwise. `mdb_strerror` turns the code
into text.

Different mechanics, same shape: **one helper at the boundary turns the C convention into a typed Java exception,
so no caller ever sees the convention.** The convention changes; the boundary doesn't.

**The message string is a separate decision.** `mdb_strerror` and RocksDB's `errptr` both give a `char*` to a
NUL-terminated C string. No out-param tells Java how long it is. Unlike [Item 2](#item-2)'s `vallen`, there is no
length to `reinterpret` with. The two bindings look almost the same, but their ownership is opposite:

```c
char* mdb_strerror(int err);
```

**Ownership:** none. For a positive `err` (an `errno` value), LMDB calls the platform's `strerror(3)`. Otherwise it
returns one of its own error strings. Either way the string is static. The library or the C runtime owns it for the
life of the process, and the caller must never free it.

```java
@SuppressWarnings("restricted") // reinterpret needed to read a C string of unknown length
private static String errorMessage(int code) {
    try {
        MemorySegment p = (MemorySegment) Bindings.STRERROR.invokeExact(code);
        return p.reinterpret(Long.MAX_VALUE).getString(0, StandardCharsets.US_ASCII);
    } catch (Throwable t) {
        throw rethrow(t);
    }
}
```

`reinterpret(Long.MAX_VALUE)` is [Item 3](#item-3) without the arena or the cleanup. `Long.MAX_VALUE` isn't a real
length. It just lets `getString` scan for the NUL instead of failing the bounds check on byte zero. It says "trust
me, there is a NUL in there", which is all a bare `const char*` promises. One trap: `strerror(3)`'s buffer is only
as thread-safe as the platform's version of the call. A concurrent `mdb_strerror` can overwrite it during the copy.
Copying in the same expression that reads the pointer makes that window smaller, but doesn't close it.

RocksDB's version looks the same. But its pointer came from an `errptr` slot ([Item 2](#item-2)), and that slot
only ever holds a message RocksDB `malloc`'d for this one call:

```java
static String toJavaString(MemorySegment ptr) {
    String s = ptr.reinterpret(Long.MAX_VALUE).getString(0);
    free(ptr);
    return s;
}
```

**Decide ownership from the C API, not from the shape of the string.** rocksdb-ffm also has a
`toBorrowedJavaString`. It is the same method without `free(ptr)`, for strings that are *not* `errptr` output, such
as a pointer into an `std::string` owned by a parent object.

Related translations belong in the same place:

- **Special return values.** `-1` or `NULL` become an exception when they mean failure. They become `null` or
  `Optional.empty()` when they mean "nothing there". You decide per function, not by a mechanical rule:
  `rocksdb_get` returning NULL is a missing key, not an error.
- **Multiple out-params collapse into one value.** `(value, length, found)` becomes one `byte[]`, or `null`.
- **errno** is captured with `Linker.Option.captureCallState("errno")` on the raw side, and translated on the
  public side. Reading it any other way after the downcall is unreliable. The JVM may make its own syscalls in between.

**Sources and examples**

- [`NativeCall.errorMessage`](https://github.com/dfa1/lmdb-ffm/blob/main/lmdb/src/main/java/io/github/dfa1/lmdb/NativeCall.java), lmdb-ffm.
- [`NativeCalls.toJavaString`/`toBorrowedJavaString`](https://github.com/dfa1/rocksdb-ffm/blob/main/core/src/main/java/io/github/dfa1/rocksdbffm/NativeCalls.java), rocksdb-ffm.

### Item 17: Never let an exception escape an upcall {#item-17}

[Item 10](#item-10) keeps an upcall stub alive. This item is about what runs inside it. The example is a custom
comparator. LMDB and RocksDB call back into Java to order keys, in the middle of `mdb_get` or a compaction.

An upcall is Java code called from a native frame. An exception has nowhere to go: it can't unwind through C
frames, so the VM exits instead. `Linker`'s javadoc documents this hazard, along with a function-pointer type
mismatch.

Without a guard, any exception from the delegate takes down the VM:

```java
// WRONG: an exception from delegate escapes into native frames
int compare(MemorySegment a, MemorySegment b) {
    return delegate.compare(a, b);
}
```

So every upcall body is a `try`/`catch (Throwable)` that turns the failure into something the C side understands:

```java
// RIGHT: catch everything, stash the failure, rethrow once the downcall returns
final class GuardedComparator {

    private final ThreadLocal<Throwable> failure = new ThreadLocal<>();
    private final Comparator<MemorySegment> delegate;

    // the upcall: LMDB calls it from inside mdb_get, on the caller's thread
    int compare(MemorySegment a, MemorySegment b) {
        try {
            return delegate.compare(a, b);
        } catch (Throwable t) {
            failure.set(t);
            return 0;                       // a value the C side tolerates
        }
    }

    // the downcall that can trigger it
    int get(MemorySegment txn, int dbi, MemorySegment key, MemorySegment data) throws Throwable {
        int rc = (int) Bindings.GET.invokeExact(txn, dbi, key, data);
        Throwable t = failure.get();
        if (t != null) {
            failure.remove();
            throw rethrow(t);               // rc is discarded: it was computed from a wrong comparison
        }
        return rc;
    }
}
```

The stash is per thread: many readers can call `mdb_get` through the same comparator, and a shared field would
let one thread rethrow another's failure.

lmdb-ffm's shipped comparator ([Item 10](#item-10)) does only the first half: it prints the stack trace and returns
0. The per-thread stash and rethrow above is the next step, not shipped code.

Two decisions hide in that catch block:

- **What to return.** The C side keeps running after the upcall, so return something it can handle. `0` tells the
  B-tree that the two keys are equal, which is wrong. That is why the stashed failure is checked as soon as the
  downcall returns, and the downcall's result is thrown away. In a write transaction, that is not enough. A put may
  already have placed a key based on that wrong answer, so the transaction must be aborted too.
- **Where the exception goes.** Sometimes the upcall runs on the thread that made the downcall, as LMDB's
  comparator does inside `mdb_get`. Then stash it per thread and rethrow once the downcall returns: [Item
  16](#item-16)'s boundary, in the other direction. Sometimes it runs on a thread owned by native code, as in
  RocksDB's compaction. Then no Java caller is waiting. The failure has to go to a logger, or be saved for the next
  call that can report it.

**Sources and examples**

- [`LmdbComparators.invoke`](https://github.com/dfa1/lmdb-ffm/blob/main/lmdb/src/main/java/io/github/dfa1/lmdb/LmdbComparators.java), lmdb-ffm: catches, logs, returns 0.
- [`Linker.upcallStub`](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/foreign/Linker.html) javadoc, JDK 25: an exception that escapes an upcall terminates the JVM.

## Build, loading, and testing {#build}

### Item 18: Let the caller grant native access {#item-18}

`SymbolLookup.libraryLookup`, `reinterpret`, `Linker.upcallStub` and `Linker.downcallHandle` are *restricted*
methods. Used wrongly, they can crash the JVM. So the JDK expects a module to be granted native access before it
calls them. Without the grant, JDK 25 prints a warning on first use. [JEP 472](https://openjdk.org/jeps/472) says the
plan is to make it an error.

The grant can't come from the library. Whoever starts the JVM makes that decision, so all three READMEs say the
same thing:

```
Run with --enable-native-access=ALL-UNNAMED
```

That flag covers everything. Every class on the classpath gets native access, including dependencies that never
asked for it. lmdb-ffm ships real named modules (`module-info.java`), so a modular application can grant access to
just that module:

```
java --module-path <mods> --enable-native-access=io.github.dfa1.lmdb -m com.example.app/com.example.app.Main
```

A jar's manifest can carry `Enable-Native-Access: ALL-UNNAMED`. But the JDK reads it only for the jar started with
`java -jar`, and a library on someone else's classpath can't edit that manifest. So a library can do two things:
document the flag, and ship named modules so the grant can be narrow.

**Sources and examples**

- [JEP 472: Prepare to Restrict the Use of JNI](https://openjdk.org/jeps/472).

### Item 19: Extract the bundled library once, into a directory only you can write {#item-19}

The dynamic loader opens files by path, and an entry inside a jar has no path. So a library bundled in a jar must
be copied to disk before `SymbolLookup.libraryLookup` can load it. None of the three projects lets a caller point
at any path they like. A `-Dlib.path` setting would load whatever file is named by the caller, or by anyone who can
set a system property. That means running their native code inside the JVM. Instead, all three extract their own
bundled library from a native-classifier jar on the classpath. They do it once, when the class loads:

```java
private static final SymbolLookup LIB = SymbolLookup.libraryLookup(resolveLibPath(), Arena.ofAuto());
```

Use `Arena.ofAuto()` here. The library must outlive every downcall handle bound to it, and there is no natural
point where "close" would mean anything. So the real choice is between an auto arena that nobody closes, and the
global arena, which can never be closed. The auto arena also lets the library unload with its class loader.

What happens to the extracted *file* depends on the OS:

- **Linux and macOS: a fresh owner-only temp directory per run.** Extract into an `rwx------` directory, and call
  `deleteOnExit()` on it. The owner-only permission is the point. On a shared machine, another local user could
  swap the file between extraction and `dlopen`. The permission stops that. POSIX lets a process delete a library
  it has loaded, so nothing is left behind.
- **Windows: a file named after its hash.** A loaded DLL stays locked while the process runs, so `deleteOnExit()`
  silently fails. A new temp-file name on every run leaks one copy per run. Instead, name the file after the
  SHA-256 of its bytes, and move it into place atomically. A second run of the same version reuses the file, even
  while the first run still holds it open, so nothing new leaks. An upgrade gets a new hash, so it can't clash with
  an older process that is still running. And if another process's move wins the race, use the file that is already
  there.

**What protects the file.** Between extraction and `dlopen`, anyone who can write to that file can run code inside
your JVM. So the defense is to control who can write there. From strongest to weakest:

1. **A private directory.** Create it yourself, owner-only (`rwx------`), one per user. Other users can't create,
   replace, or rename anything inside it. With a private directory, the file's name hardly matters. On Windows, use
   a per-user location such as the local app-data directory, not the shared temp directory.
2. **Exclusive creation.** Create the file with `CREATE_NEW` and owner-only permissions, so nobody can plant a
   file at that path first.
3. **A random name.** A bonus, not a defense. Without the two steps above, a random name in a directory others can
   write to protects nothing.

The hash-named file can't have a random name, because a stable name is the point. It relies on step 1, and it
re-hashes an existing file before loading it. The hash check alone is not enough. In a directory others can write
to, the file can be swapped between the check and `dlopen`. Treat the hash as a second layer on top of the private
directory, never as a replacement for it.

Linux and macOS: a private directory, exclusive creation, nothing left behind:

```java
static Path extractPosix(byte[] lib, String name) throws IOException {
    FileAttribute<?> ownerOnly = PosixFilePermissions.asFileAttribute(PosixFilePermissions.fromString("rwx------"));
    Path dir = Files.createTempDirectory("native-", ownerOnly);
    dir.toFile().deleteOnExit();                    // registered first, so it is deleted last
    Path file = Files.createFile(dir.resolve(name), ownerOnly);   // fails if the path already exists
    file.toFile().deleteOnExit();
    return Files.write(file, lib);
}
```

Windows: a hash-named file in a per-user directory, re-hashed before reuse:

```java
static Path extractWindows(byte[] lib, Path userDir) throws IOException {   // e.g. %LOCALAPPDATA%\mylib
    String sha = sha256(lib);
    Path target = userDir.resolve(sha + ".dll");
    if (Files.exists(target) && sha.equals(sha256(Files.readAllBytes(target)))) {
        return target;                              // an existing file is reused only if it verifies
    }
    Path tmp = Files.createTempFile(userDir, "native-", ".tmp");
    Files.write(tmp, lib);
    try {
        Files.move(tmp, target, StandardCopyOption.ATOMIC_MOVE);
    } catch (IOException raced) {                   // another process's move won, or the file is locked
        Files.deleteIfExists(tmp);
        if (!sha.equals(sha256(Files.readAllBytes(target)))) {
            throw raced;
        }
    }
    return target;
}
```

`sha256` is `HexFormat.of().formatHex(MessageDigest.getInstance("SHA-256").digest(bytes))`. The two snippets sketch
the approach. They are not copied from the projects.

**Sources and examples**

- [`NativeLibrary`](https://github.com/dfa1/rocksdb-ffm/blob/main/core/src/main/java/io/github/dfa1/rocksdbffm/NativeLibrary.java), rocksdb-ffm.

### Item 20: Test the ownership rules, not just the happy path {#item-20}

An FFM binding breaks on ownership and on the order of operations. A mistake there doesn't throw. Closing a parent
before its child, or using a handle after `close()`, is a use-after-free in native code. The JVM dies with a
`SIGSEGV` and an `hs_err_pid` file, not a stack trace. Getting the right bytes on the happy path is the easy part.
The tests fall into groups by what they need to run at all.

**Thread-safety and ownership rules need no native library.** [Item 4](#item-4) claims that `close()` releases its
native resource exactly once, however many times and from however many threads it is called. That is a claim about
`NativeObject`'s own Java code, not about LMDB or RocksDB. lmdb-ffm tests it that way. A fake `NativeObject`
subclass counts how many times its `tryClose` ran. 32 threads wait on a `CountDownLatch`, then all call `close()`
at once:

```java
@Test
void concurrentCloseReleasesExactlyOnce() throws Exception {
    TestObject sut = new TestObject(POINTER);
    int threads = 32;
    // ... 32 threads wait on a latch, then all call sut.close() at once ...
    assertThat(sut.closeCount.get()).isEqualTo(1);
}
```

No `Arena`, no downcall, no real pointer: `POINTER` is a `MemorySegment` that is never dereferenced. That makes
this a *unit* test of the ownership code, not an integration test of LMDB. It runs in milliseconds, on every
platform, with no native library to link. And it catches a bug in the atomic swap long before a random native crash
would.

**An ownership tree needs one test per edge, against the real library.** The registration rule from [Item
6](#item-6) lives at every call site that creates a child, not in `NativeObjectParent`. So a unit test of the
base class can't see a child that forgot to register. rocksdb-ffm's `TransactionIsChildOfDbTest` runs the same
cases on both transaction types:

- parent closed first;
- child closed first;
- parent closed twice;
- fifty children coming and going;
- a grandchild (an iterator or a snapshot) closed with its transaction;
- the parent closed with the whole chain still open.

Each case checks for `IllegalStateException` on the child afterward, not just "didn't crash". That check is what
makes the test possible at all. A use-after-free crashes at random. A registered child turns it into a predictable
exception that you can put an `assertThat` on.

**Inject faults at a boundary the C API exposes, not one you invent.** RocksDB's C API has no callback-based custom
`Env`. So there is no way to hand it a fake filesystem that fails on command. Mocking one would test the mock, not
the binding. rocksdb-ffm injects a real fault instead. It removes write permission on the database directory, and
the next flush gets a real `EACCES` from the OS. The binding either turns that into a `RocksDBException` or it
doesn't. There is no fake layer in between to get subtly wrong.

**Sources and examples**

- [`NativeObjectTest.concurrentCloseReleasesExactlyOnce`](https://github.com/dfa1/lmdb-ffm/blob/main/lmdb/src/test/java/io/github/dfa1/lmdb/NativeObjectTest.java), lmdb-ffm.
- [`TransactionIsChildOfDbTest`](https://github.com/dfa1/rocksdb-ffm/blob/main/core/src/test/java/io/github/dfa1/rocksdbffm/TransactionIsChildOfDbTest.java), rocksdb-ffm.
- [`FaultInjectionTest`](https://github.com/dfa1/rocksdb-ffm/blob/main/core/src/test/java/io/github/dfa1/rocksdbffm/FaultInjectionTest.java), rocksdb-ffm.

## Implementation notes {#implementation-notes}

Not patterns: how these projects build and ship the native side.

### Item 21: Ship one Java artifact and cross-compile the native library with Zig {#item-21}

Half of what makes JNI bindings hard to maintain isn't the C glue. It is shipping a compiled shim for each
platform. Every target you didn't build for is an `UnsatisfiedLinkError` for somebody, and the list only grows.

FFM removes the per-platform *Java* artifact. The glue is plain Java, compiled once. What remains is the C library.
Cross-compiling it usually means a pile of OS-specific CI runners, Docker images, and hand-built sysroots. With Zig
as the compiler, that shrinks to a `-target` flag. Zig is my personal choice, not something FFM needs. Any
toolchain that builds the per-platform libraries works. Zig is the one that made the pile go away for me.

`zig cc` is a drop-in replacement for `cc`. The Zig download includes clang, its own libc, and the headers for
every target Zig supports. `zstd-ffm` skips zstd's build system entirely. The sources are copied into the repo as
plain `.c` files, and the script finds and compiles them directly.

```bash
# scripts/build-zstd.sh
export CC="zig cc -target $ZIG_TARGET"
SRCS=$(find "$ZSTD_LIB/common" "$ZSTD_LIB/compress" "$ZSTD_LIB/decompress" \
            "$ZSTD_LIB/dictBuilder" -name '*.c' | sort)
...
zig cc -target "$ZIG_TARGET" $CFLAGS -c "$src" -o "$out"
```

Once cross-compiling is just a `-target` string, adding a platform is one line in a `case` statement, not a new CI
runner. `zstd-ffm` maps six classifiers to six Zig targets:

```bash
osx-aarch64)     ZIG_TARGET="aarch64-macos"
osx-x86_64)      ZIG_TARGET="x86_64-macos"
linux-x86_64)    ZIG_TARGET="x86_64-linux-gnu"
linux-aarch64)   ZIG_TARGET="aarch64-linux-gnu"
windows-x86_64)  ZIG_TARGET="x86_64-windows-gnu"
windows-aarch64) ZIG_TARGET="aarch64-windows-gnu"
```

The last pair surprised me most: a working Windows `.dll`, export table and all, built on a Linux or macOS runner.
No separate MinGW install, no Wine, no Windows machine anywhere in the pipeline.

Two things keep that build reproducible:

- **Pin the `zig cc` version.** A new Zig release can change the generated code or the bundled libc. That is
  exactly the drift a build is supposed to avoid. Pin the Zig version with the `version` input of
  `mlugg/setup-zig`. Pin the action itself to a commit SHA, not a moving tag. It is the same reason a `pom.xml`
  pins exact dependency versions, not ranges.
- **Self-contained inputs.** The compiler, linker, and libc headers all come from the one Zig download. The build
  never reads the host's `/usr/include`, system `gcc`, or sysroot. The inputs are the copied sources plus a pinned
  Zig version, on a laptop and on CI alike. That is what lets one job build all six targets. It is also why the
  glibc version of a Linux build comes from the toolchain, not from whatever runner image is current. Bit-for-bit
  identical output is a different property, and this item doesn't claim it.

Uber has compiled every line of C/C++ in its Go monorepo with `zig cc`, for both x86_64 and arm64, since
January 2023.

**Sources and examples**

- All three projects run their native builds under [`mlugg/setup-zig`](https://github.com/mlugg/setup-zig) in GitHub Actions. The classifier list is a loop over `-target` strings in one job, not one job per OS.
- Uber Engineering, [*Bootstrapping Uber's Infrastructure on arm64 with Zig*](https://www.uber.com/us/en/blog/bootstrapping-ubers-infrastructure-on-arm64-with-zig/) (2023).
- Loris Cro, [*Zig Makes Go Cross Compilation Just Work*](https://dev.to/kristoff/zig-makes-go-cross-compilation-just-work-29ho).

---

## Changelog

- **0.9.2**, 24 November 2026: Item 21 moved to a new "Implementation notes" section; fuller context in Items 3, 7 and 17; technical fixes (Items 3, 4, 6, 8, 9, 10, 12, 14, 16, 17, 18, 20, 21); Item 8 updated for the shipped refcount; shorter sentences and simpler words throughout.
- **0.9.1**, 17 November 2026: proposal-notes intro, wording and snippet fixes (Items 3, 4, 7, 10, 12, 14, 18, 19, 21).
- **0.9**, 22 August 2026: first edition.

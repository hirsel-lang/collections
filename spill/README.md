# Stable external sort, hash reduction and inner equijoin

`hirsel.ai/spill@1` orders a stream of byte records and feeds consecutive
equal keys to one reducer. The caller supplies a scratch `Dir`, workspace
size, file budget and merge fan-in. The package uses only toolchain `std@1`.
Grant this dependency `[Dir]` and select directory `spill` in the collections
repository. Run the commands below from this directory.

## Reduce a stream

```hirsel
fn add(mut total: u64, _key: u64, value: u64, first: bool) -> Result[(), String] {
    if first {
        total += value
    }
    Ok(())
}

fn sum_first_per_key(d: Dir) -> Result[u64, String] {
    let mut sorter = spill.open(d, spill.config()) ?=> |_| "cannot open"
    spill.push_pair(mut sorter, 3, 10) ?=> |_| "push failed"
    spill.push_pair(mut sorter, 2, 20) ?=> |_| "push failed"
    spill.push_pair(mut sorter, 3, 30) ?=> |_| "push failed"
    let mut total = 0u64
    let _ = spill.drain_pairs(take sorter, mut total, add) ?=> |_| "drain failed"
    Ok(total)
}
```

This returns 30. The reducer sees `(2, 20)`, `(3, 10)`, `(3, 30)` in
that order. The first two records have `first = true`. Equal keys retain
insertion order across every merge pass. The callback may wait and may
keep its own group state. It borrows the key and value during the call.
Clone only data you need to keep.

| Input | Output | Representation |
| --- | --- | --- |
| `push` | `drain` | Byte keys and payloads, unsigned lexicographic order |
| `push_u64` | `drain_u64` | Byte keys and little-endian u64 payloads |
| `push_pair` | `drain_pairs` | Big-endian u64 keys and little-endian u64 payloads |

Use `std.codec.encode_key` for composite keys with ordered fields. Numeric
drains reject incompatible byte widths with `Sort(WrongWidth)`. A failed
push poisons the sorter. Discard it. A drain consumes the sorter, returning
`Stats`, `Sort(Fault)` or `Visit(E)`. Errors stop delivery immediately.
Changes the reducer already made remain visible to the caller.

## Reduce by hash

Use a `Reducer` when equal keys fold into a fixed-width state and the order of
first delivery does not matter. `open_reducer(scratch, config)` takes the
sorter's configuration. `reduce(mut r, data, rows, width, combine)` adds a batch
of records from one caller-owned buffer. Each `Row` names a key's hash and
bounds, and its `width`-byte value follows the key. `combine(data, at, value)`
folds a value into the one at `data[at ..]`. It must be commutative and
associative. `drain_reduced(take r, take state, combine, visit)` visits each
distinct key once.

Equal keys combine where they first landed, so memory follows the number of
distinct keys instead of the number of records. If every key fits, nothing is
sorted and no scratch is used. Delivery then follows first appearance. When the
workspace fills, the groups are written as one sorted run and the table starts
empty. Delivery then merges the runs in ascending key order.

Equal keys must have equal hashes. Collisions cost comparisons and never change
the result. The record arena, 16 bytes of slots per group and the index all fit
in `memory_bytes`, including both copies of the index while it doubles.
`max_reduced_bytes(config)` returns the largest combined key and value. Unequal
value widths for one key return `WrongWidth`. Any failure poisons the reducer.

`Stats.rows` counts the records passed to `reduce`. `Stats.groups` counts
distinct keys. The remaining counters describe scratch as they do for a sort.

Use one reducer per worker and route each key to one worker by its hash. Keys
then never meet across workers and the results concatenate.

## Join two streams

Use `open_join(scratch, config, max_matches)`. Call `push_left(mut j, key, value)`
and `push_right(mut j, key, value)` in any order. Keys and values are
arbitrary bytes, including empty strings. Equality means byte equality.
A caller that wants missing keys excluded can skip them when feeding rows.

`drain_join(take j, mut state, visit)` gives the callback
`(mut state, key, left_value, right_value)` for each matching pair.
Rows arrive in unsigned key order, then by left insertion order, then
right insertion order. Multiplicity is exact. If three left rows and
four right rows share a key the visitor sees twelve pairs, even when
their payloads are identical. A key present on only one side yields none.
Each callback can wait or abort with `Error(e)`. See the
[executable consumer](bench/join_cases.hirsel).

The join tags each incoming row with its side and uses the same stable
sorter. At delivery it buffers only the current key and one window per
side. Each side that outgrows its window spills to an unlinked file.
The right group is rewound for every left row. Large duplicate groups can
therefore cost repeated reads proportional to output size. The complete
cross product is never allocated. A large unmatched group can spill
before the end of that key is known.

The join reserves an additional 1024 bytes of metadata and three windows
within `memory_bytes`. Each window gets the remaining workspace divided by
`fan_in + 5`, under the same limits as the sorter.
`max_join_record_bytes(config)` returns one window less the 8-byte header
and one-byte side tag. Both replay files and the live sort source share
`scratch_bytes`. At most five file handles are live during delivery.
Replay file reservations include pending framed payloads.

Before emitting each key, the join checks its exact product against
the remaining `max_matches`. A group that cannot fit returns
`Sort(MatchLimit(max_matches))` before emitting any pair for that key.
This also covers products larger than a u64. Previously visited groups
remain visible. An error from the visitor stops immediately, including
mid-group, and returns `Visit(e)`. I/O counter overflow returns
`Sort(CountOverflow)`.

`JoinStats.sort` reports the input sort. `left_rows`, `right_rows`,
`matched_groups`, `matches`, `spilled_groups`, `replay_bytes_read`,
`replay_bytes_written` and `peak_scratch_bytes` describe the join.
The peak includes both stages and counts each shared reservation once.

## Bounds and accounting

`config()` supplies 64 MiB of workspace, 64 GiB of scratch file length and
fan-in 16. A sorter first reserves the record arena and a 16-byte index
entry per slot. Each record adds an 8-byte length header to its key and
value. If the arena or the index fills, the sorter writes a sorted run.
Small inputs do no file I/O. Run counts can grow without adding handles
or an in-memory run directory.

`memory_bytes` bounds sorter workspace, including a fixed 4096-byte
allowance and 160 bytes per merge input for metadata. The caller owns its
input, reducer state, host resources and task budget separately. Choose
`fan_in` between 2 and 65536. The remaining bytes divided by `fan_in + 2`
give each merge window, at least 64 bytes and capped at 2³² − 1.
`max_record_bytes(config)` returns the largest combined key and value
that fits in one window after its header. A larger record fails with
`RecordLimit(limit)`. Increasing fan-in reduces the maximum record size.

Use a caller-controlled local scratch directory that supports unlinking
open files. Each tape is created exclusively, opened for reading and
unlinked before the first write. A pass has at most two tapes and three
simultaneously open file handles. Closing the handles releases the scratch.
As with `std.file.create_temp`, interruption during creation can leave an
empty file. A failed unlink returns `Cleanup(name, error)`.

`scratch_bytes` limits the sum of live tape lengths. A run costs an 8-byte
header plus its framed records. Intermediate passes can require nearly
twice the initial space. The last pass feeds the reducer directly.
`Stats` reports rows, distinct keys as groups, initial runs, merge passes
including final delivery, peak live file lengths and actual read and write
bytes. Reads can cross a run boundary or revisit a partial record. File
byte counts exclude filesystem metadata and device-level amplification.
In-memory runs return zero for all scratch counters.

Before the last pass, the sorter leaves as many leading runs in place
as it can and merges adjacent trailing runs. At fan-in 16 with 17 runs,
it appends the merge of the last two to the same tape. Final delivery
reads the original first 15 runs followed by that new run. Every byte
of the tape counts against scratch until delivery ends, including the
superseded runs. Larger inputs first use complete passes as needed.

For joins, each row can add its payload and an 8-byte header to a replay
file. If keeping the tape plus all possible replay bytes would exceed
the peak of a complete pass, the sorter uses that complete pass when
it fits. Otherwise the partial merge and replay files share the caller's
limit and each reservation is checked before writing.

## Sorting runs with shared prefixes

The run index uses two reserved u64 arrays, together 16 bytes per slot.
The first holds input offsets. The second is reusable scratch for groups
that need full comparisons. The sorter recognizes already ordered input
and skips rearrangement. Otherwise it takes the middle input key as a
pivot and compares each key to up to 127 bytes of that pivot. This avoids
storing the same constant prefix on every record.

The highest bits of each abbreviated key order the first difference.
Keys below the pivot sort by increasing position and keys above it by
decreasing position. Keys matching the examined prefix sit between those
ranges. The sorter uses one to eight bits for this position and fills the
next bits from the differing suffix, padded with zeros.

The low bits preserve insertion order. When all record starts are evenly
spaced, the sorter stores the row number and recovers the offset by
multiplying by the spacing. Otherwise it stores the byte offset directly.
Both encodings fit in the same u64 slot beside the abbreviated key.
Hirsel's integer `list.sort_ordered` orders the slots without allocating.

An abbreviation can lose information. For a tie of at least 64 records
the sorter reuses the second array to abbreviate around a local middle
key. Offsets in a tie are still in input order but may be uneven, so
local passes use byte offsets. A complete position bucket proves how
many bytes match the pivot. The next pass can skip those bytes. It
counts no suffix bits toward this prefix because padding and actual
zero bytes can look alike. A truncated bucket proves no new bytes.

Each local pass copies its tagged records back before reusing the same
scratch for a subgroup. Another pivot requires at least 32 remaining
records and either a smaller group or a longer proven prefix. After
five local passes, or when no progress is possible, the sorter compares
the original keys and breaks ties by input offset. It skips comparisons
if the keys have equal lengths and their remaining suffixes fit in full.
The depth bound keeps worst-case comparison work in O(n log n).

Across sorted runs each merge head caches the first sixteen bytes, checks
the length of shorter keys, then compares any remaining bytes directly.
Abbreviated keys exist only in the working index. The run format retains
the original records.

PostgreSQL's [sort support](https://github.com/postgres/postgres/blob/f8554dee417ffc4540c94cf357f7bf7d4b6e5d80/src/include/utils/sortsupport.h#L109-L148)
is a reference for resolving inconclusive abbreviations with a full
comparison. The pivot encoding here applies to unsigned byte keys.

## Laws and profiling

```sh
hirsel check . --locked
hirsel test . --grant Fs --frozen
hirsel build bench --release --frozen -o /tmp/spill-bench
/tmp/spill-bench pairs 1000000 1048576 8
/tmp/spill-bench bytes 1000000 1048576 8
/tmp/spill-bench composite 1000000 8388608 16
/tmp/spill-bench ids 6291456 503316480 16
/tmp/spill-bench paths 1000000 8388608 16
/tmp/spill-bench prefixes 262144 33554432 16
/tmp/spill-bench prefixes 262144 1048576 16
/tmp/spill-bench nested 1048576 201326592 16
/tmp/spill-bench nested 1048576 8388608 16
/tmp/spill-bench packed 1048576 4632715 16
/tmp/spill-bench packed 1048577 4632715 16
/tmp/spill-bench sqlite 1000000 1048576 8
hirsel prof run bench --release --frozen --out /tmp/bytes.hprof -- bytes 1000000 1048576 8
hirsel prof summary /tmp/bytes.hprof --work-units 1000000:row
hirsel prof top /tmp/bytes.hprof --limit 8
hirsel prof annotate /tmp/bytes.hprof hirsel.ai/spill@1/spill/winner --code
```

The sort benchmark takes a case, row count, workspace bytes and fan-in. It
prints one JSON object per run. Elapsed time includes generation, sort,
I/O and validation. Compare `1048576` and `268435456` workspace bytes at
one million rows to exercise spilling and in-memory delivery. Confirm
matching checksums and group counts before comparing elapsed times.
`pairs`, `bytes`, `composite`, `paths`, `prefixes` and `nested` use the same
permuted ordinals. A modular inverse predicts each input position in
sorted order independently of the sorter. `bytes` adds a variable-length suffix.
`composite` encodes two tagged big-endian integers and a 26-byte payload,
with half the ordinals in one group. `ids` uses a 14-byte key with two
tagged identifiers and an 18-byte payload. Its group count is the largest
power of two at most the row count. The check reverses the input
permutation using an XOR with the rank shifted right by 16 bits and
the inverse of 40503 modulo 2³⁰. `paths` places all identifiers after
the same long path prefix. `prefixes` puts a leading partition byte before
a shared 22-byte path, a big-endian identifier and up to 15 zero bytes.
`nested` interleaves three partition bytes with distinct shared paths
before the identifier and zero suffix. A pivot in one partition can
leave a whole subtree tied in another. The benchmark verifies every key,
duplicate position and group boundary.
`sqlite` checks five cycling groups and all
100 payload bytes against their original input positions.

`packed` uses a 14-byte key and an 18-byte payload. The two examples
above fit 65,536 framed records per run. Adding one row crosses from
16 to 17 runs. `packed-ordered` and `packed-equal` use the same widths
with increasing keys and a single repeated key respectively. All three
verify every payload, key and group boundary.

The [laws](laws/sort.hirsel) also compare every emitted row with
`list.sort_stable`, cover empty and binary keys, exact scratch limits,
odd fan-in, early exit and cleanup. Two cases adapt public-domain SQLite
tests at revision `8ed5e7365e6f12f427910188bbf6b254daad2ef6`.

- [sort2.test](https://github.com/sqlite/sqlite/blob/8ed5e7365e6f12f427910188bbf6b254daad2ef6/test/sort2.test#L38-L45)
  supplies the 100,000-row five-group workload. The benchmark scales this
  shape and checks stable order using deterministic payloads.
- [sort3.test](https://github.com/sqlite/sqlite/blob/8ed5e7365e6f12f427910188bbf6b254daad2ef6/test/sort3.test#L37-L63)
  stresses 256 records of 5,000 bytes. This version orders the random bytes
  themselves and checks each full record and input ordinal.

SQLite's [external sorter](https://github.com/sqlite/sqlite/blob/8ed5e7365e6f12f427910188bbf6b254daad2ef6/src/vdbesort.c)
is a design reference for bounded merging. These are native sorter
workloads. They do not measure SQL parsing or database throughput.

## Join workloads

```sh
/tmp/spill-bench join 100000 1048576 8
/tmp/spill-bench join 100000 134217728 8
/tmp/spill-bench join-hot 2000 16384 8
/tmp/spill-bench join-hot 2000 1048576 8
hirsel prof run bench --release --frozen --out /tmp/join.hprof -- join 250000 1048576 8
hirsel prof summary /tmp/join.hprof --work-units 3000000:row
hirsel prof annotate /tmp/join.hprof hirsel.ai/spill@1/spill/emit_group --code
```

`join N` adapts DuckDB's
[external join partition selection](https://github.com/duckdb/duckdb/blob/d1dc88f950d456d72493df452dabdcd13aa413dd/benchmark/micro/join/external_join_partition_selection.benchmark)
at version 1.4.3 ([MIT notice](bench/NOTICE.md)). The build side has the
first N nonnegative even keys and N additional copies of key 42. The
probe side has 10N consecutive keys from zero. The benchmark checks
all 2N outputs against independently predicted keys and input ordinals.
At the original N of 10,000,000 it reads 120 million generated rows and
checks 20 million pairs. Allow at least 7 GB of local scratch for
`/tmp/spill-bench join 10000000 268435456 16`. This is a single-threaded
Hirsel operator measurement. The DuckDB benchmark runs a four-thread SQL
aggregate with a different memory limit.

`join-hot N` puts N rows on each side under one key. It checks all N²
pairs in left-major order. Compare checksums between small and large
workspace settings. Normalize by matches when studying replay.

The [join laws](laws/equijoin.hirsel) use SQLite's public-domain
[join-1.4.1](https://github.com/sqlite/sqlite/blob/8ed5e7365e6f12f427910188bbf6b254daad2ef6/test/join.test#L108-L112)
composite-key input and answer, a nested-loop oracle, an 8 KiB allocation
bound, exact scratch limits and overflow cases. PostgreSQL's
[merge join cursor](https://github.com/postgres/postgres/blob/f8554dee417ffc4540c94cf357f7bf7d4b6e5d80/src/backend/executor/nodeMergejoin.c#L50-L84)
is the design reference for rewinding the right group.

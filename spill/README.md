# Stable external sort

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

fn sum_first_per_key(d: Dir) -> Result[u64, String] waits {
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

## Laws and profiling

```sh
hirsel check . --locked
hirsel test . --grant Fs --frozen
hirsel build bench --release --frozen -o /tmp/spill-bench
/tmp/spill-bench pairs 1000000 1048576 8
/tmp/spill-bench bytes 1000000 1048576 8
/tmp/spill-bench sqlite 1000000 1048576 8
hirsel prof run bench --release --frozen --out /tmp/bytes.hprof -- bytes 1000000 1048576 8
hirsel prof summary /tmp/bytes.hprof --work-units 1000000:row
hirsel prof top /tmp/bytes.hprof --limit 8
hirsel prof annotate /tmp/bytes.hprof hirsel.ai/spill@1/spill/winner --code
```

The benchmark takes a case, row count, workspace bytes and fan-in. It
prints one JSON object per run. Elapsed time includes generation, sort,
I/O and validation. Compare `1048576` and `268435456` workspace bytes at
one million rows to exercise spilling and in-memory delivery. Confirm
matching checksums and group counts before comparing elapsed times.
`pairs` and `bytes` use the same permuted keys, with a variable-length
suffix in `bytes`. A modular inverse predicts each input position in
sorted order independently of the sorter. `sqlite` checks five cycling
groups and all 100 payload bytes against their original input positions.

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

# Per-service latency report

Feed binary records to stdin. Each record is a service ID (one byte) followed
by latency in microseconds (four unsigned bytes, little endian). Each output
line gives an active service ID, count and total microseconds in ID order,
separated by tabs. A truncated record exits with status 2 before any output.

Build against the checkout from the repository root. The temporary client
binds the packed library with an empty authority list.

```sh
client=$(mktemp -d)
cp examples/telemetry/{main.hirsel,hirsel.hdata} "$client/"
hirsel pack . --frozen -o "$client/collections.hpkg"
(
    cd "$client"
    hirsel add ./collections.hpkg --offline
    hirsel build . --release --frozen --grant Stdin --grant Stdout \
        --grant Tasks --grant Cores=3 -o telemetry
    printf '\002\036\000\000\000\001\040\000\000\000\002\014\000\000\000' | ./telemetry
)
```

This prints `1  1  32` and `2  2  42`. Use `"$client/telemetry" < samples.bin`
for a stream of your own.

Each batch holds at most 65,536 records. The reducer shares immutable service
and latency columns. A fold receives a half-open range and returns a histogram.
The previous report is the initial accumulator for the next batch. Each helper
reserves 256 KiB and returns 4 KiB of bin payload. At most three helpers and
one local fold are active. The program uses checked u64 counts and totals.

## Choosing the tree

`collections.reduce.partition` takes the row count, a `Plan`, the initial
accumulator and four callbacks. The local fold and the worker started by
`start` must compute the same `Partial`. Supply `task.join` through the join
callback. The final callback merges one partial into the accumulator.
Task operations live in this client so other collections users need no
authority. The client's worker count includes the caller.

The plan forms blocks of 4,096 rows and keeps a final short block.
`task.part_range` balances whole blocks across at most four contiguous
ranges. These ranges depend only on row count, block size and the partial
limit. Within each wave the caller handles the first range and awaits the
remaining ranges in order. With fewer workers there are more waves. For
fixed inputs the expression is always a left fold of the range results
starting from the supplied accumulator. Changing the block size or partial
limit can change floating-point rounding.

A zero row count returns the initial value unchanged. A zero plan field is
invalid. A launch refusal, a rejected range or a failed or cancelled helper
returns a distinct error. Remaining handles undergo structured cancellation
and join on exit. Use `task.check_cancel()` in unbounded callbacks. Merge
into the supplied accumulator only, since external effects before an error
are not rolled back.

# Active users in the last five minutes

Run from the collections repository root with a local package archive. The
example follows the same dependency setup as the package consumer in CI.

```sh
work=$(mktemp -d)
cp examples/last_seen/{hirsel.hdata,main.hirsel} "$work/"
hirsel pack . --frozen -o "$work/collections.hpkg"
cd "$work"
hirsel add collections.hpkg
hirsel run . --frozen --grant Args --grant Stdout -- 0 '?' 0 Ada 0 Bo 7 Ada 299 '?' 300 '?' 307 '?'
```

Pass a stream of second and name pairs in time order. Use `?` for a query.
The four lines are `0 0`, `299 2`, `300 1` and `307 0`. A user last seen
299 seconds ago still counts. At 300 seconds the user expires. A later
visit replaces their timestamp.

`packed.Packed[T]` owns one name per live entry. `insert` and `remove`
return the previous value. `get` borrows it. For repeated access retain an
`id` and use `get_id` or `replace_id`. Removing a name invalidates its ID,
even after reinsertion. Vacant slots are reused and capacity can reflect
the largest live set. IDs from another table are rejected.

`values` lends the contiguous live column without allocating or reading
keys. A new value appends, a replacement stays in place and removal moves
the final value into the hole. For keys in insertion order use `for_each`.
A reinserted key comes last. For example, removing Ada from Ada, Bo, Cy
leaves Cy, Bo in the column and visits Bo, Cy in insertion order.

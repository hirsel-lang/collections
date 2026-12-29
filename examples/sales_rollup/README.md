# Sales rollup

From the collections package root, pack the library and bind a disposable
copy of this example to the exact archive under test.

```sh
out=$(mktemp -d)
cp examples/sales_rollup/{hirsel.hdata,main.hirsel} "$out/"
hirsel pack . --frozen -o "$out/collections.hpkg"
(cd "$out" && hirsel add collections.hpkg && hirsel run . --frozen --grant Stdout)
```

The consumer prints each sale in quarter, product, region order, then
reports **215 units from East West** for Q2 product 9 before the Q1 total.
Dropping the region gives a repeated key on rows 0 and 2.

* `projection.visit` lends each input row to a projector. Call its `emit`
  once per projected entry. It invokes the consumer immediately with a
  zero-based position, the borrowed key and the row. This supports a
  borrowed field such as a String without a clone, index or projected list.
* `projection.unique` indexes owned keys by position and stops at the
  first duplicate, returning the key and both positions.
* `projection.group_by` returns positions into the original input, in
  encounter order within first-seen keys. Keep the input order unchanged
  while reading these positions.
* `projection.fold_ordered` seeds each key once and steps on every sale in
  input order. The first step error stops the operation. Here it reports
  the offending row on unit overflow. No position lists are needed.

Both ordered operations use a temporary key-to-group index and accept a
distinct-key capacity hint. Zero is fine when cardinality is unknown.

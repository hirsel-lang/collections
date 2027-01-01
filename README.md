# Hirsel collections

`hirsel.ai/collections@1` provides pure, zero-authority indexed and bounded data
structures for Hirsel packages, depending only on toolchain `std@1`.

For data larger than memory, [hirsel.ai/spill@1](spill/README.md) provides
stable external sorting, streaming reduction and bounded inner equijoins.
It is a separate package with explicit directory authority.

## Compressed integer sets

Use `std.bitset` for a dense bounded domain. Choose `collections.roaring` for
sparse u32 ordinals, long runs, or a mixture of sparse and dense regions.
Each high 16-bit key selects a sorted array of up to 4096 low values or a
1024-word bitmap. Call `run_optimize(mut set)` after building to compress
contiguous values into runs when smaller. A result shares
each bitmap it takes over unchanged instead of copying it.

`from_sorted(values)` borrows an ascending list, coalesces duplicates and
returns the first descending index on error. `from_range(first, last)` includes
both endpoints and returns an empty set for reversed bounds. Use `new()`
for an empty set, `count` for its u64 cardinality, which adds up the chunks,
`is_empty` or `contains` to query it and `for_each` or `to_list` to enumerate in ascending order.
`intersect`, `union`, `xor` and `difference` (left minus right) return new sets.
`intersect_with(mut rows, mask)` narrows an owned candidate set.

## Modules

- **`intern`** — Dense string interner / symbol pool (`Interner`). Assigns
  deterministic sequential `u64` IDs (`0 .. len`) with O(1) `intern`,
  `intern_owned`, `lookup`, `resolve`, `contains`, `contains_id`, `len`,
  `is_empty`, `values`, and `clear`. Reservations occur prior to mutation so
  `Capacity` refusals leave state unchanged.
- **`ring`** — Fixed-capacity bounded ring buffer / circular deque (`Ring[T]`).
  Supports any exact capacity (including `0`, `1`, and non-powers-of-two) with
  O(1) non-allocating `push_back`, `push_front`, `push_overwrite`,
  `push_front_overwrite`, `pop_front`, `pop_back`, `peek_front`, `peek_back`,
  `get`, `len`, `capacity`, `is_full`, `is_empty`, `clear`, `to_list`, and
  `drain_to_list`.
- **`lru`** — O(1) average bounded Least-Recently-Used cache (`Lru[K, V]`).
  Implemented as an index-linked structure-of-arrays arena paired with
  `Map[K, u64]` — zero raw pointers, zero reference cycles, pure value
  ownership, and bounded slot storage. Provides `with_capacity`, `get`
  and `peek` (both lend the value), `touch`, `with_get_mut`, `put` (returning
  typed `PutResult[K, V]`:
  `Inserted | Replaced(V) | Evicted(key, value) | Rejected(key, value)`),
  `remove`, `pop_lru`, `contains`, `len`, `capacity`, `is_empty`, `is_full`,
  `clear`, `keys_mru`, and `keys_lru`.
- **`projection`** groups rows or folds values in first-seen key order.
  Use `group_by` or `fold_ordered` for general keys. When a stable hash
  is available, pass it after the projector to `group_hashed` or
  `fold_hashed`. Equal keys must hash alike. The index compares complete
  keys on collisions and falls back to a map for long probes or excess
  groups. A zero capacity hint uses the ordered map throughout.
- **`heap`** extends the toolchain's binary min-heap `heap.Heap[T]` for ordered
  values. Use core `heap.new`, `push`, `pop`, `peek` and `len` with the same queue.
  `replace` inserts and returns the previous minimum, or `None` if empty.
  `top_k(items, k)` returns up to k largest values in descending order, including
  duplicates, and stores at most k values. It accepts zero and oversized bounds.
- **`radix`** provides a path-compressed `RadixTree[V]` for arbitrary `Bytes`,
  including the empty key. `insert` and `remove` return the previous value.
  `get` borrows an exact match and `len` counts stored keys. A prefix can
  end inside a compressed edge. `prefix_count(t, prefix)` counts matches
  without reading values. It uses `len` for the empty prefix and otherwise
  walks the matching subtree. `prefix_values(t, prefix, limit, visit)` lends
  values in unsigned byte order of their keys. It stops at the limit or when
  `visit` returns `false` and returns the number visited, including the last
  value. A zero limit skips the lookup. Neither operation constructs keys.
  `longest_prefix(t, key)` returns `Some((byte_length, value))` for the longest
  stored prefix, including the empty key, or `None` if no prefix matches. The
  value borrows from the tree. Match the pair and use `clone(value)` to keep
  it after modifying the tree. For shareable values, `prefix_scan` returns
  owned key-value pairs in the same order.
- **`dlist`** provides an indexed doubly linked `DList[T]`. `push_front` and
  `push_back` return stable handles. Use `front`, `back`, `next`, `prev` and
  `get` to navigate. `move_to_front` and `move_to_back` preserve handles.
  `remove`, `pop_front` and `pop_back` invalidate the removed handle even when
  its slot is reused. `insert_before` and `insert_after` return the input in
  `Error` on an invalid handle. Handles are local to the issuing list. Other
  lists may issue identical handles. Handle operations take O(1) time, with
  amortized O(1) insertion as storage grows.

See the [consumer example](examples/consumer/main.hirsel) for examples.

## Authority

The package requires no authority (`[]`). `hirsel audit` reports every export's effects. Hirsel reports a conditional verdict because `lru.with_get_mut`
takes a caller-supplied function. The three modules added in 1.1.0 carry no
callbacks or authority.

## Verification

```sh
hirsel fmt --check .
hirsel check . --locked
hirsel test . --all --frozen -j 2
hirsel pack . --frozen --output collections.hpkg
```

The laws run seeded differential checks of every module against naive reference
models. Two suites also carry translated upstream cases, with the notice in the
file: `laws/intern_laws.hirsel` from `Kixiron/lasso` (MIT, revision
`85aacda9a227`) and `laws/golang_lru_laws.hirsel` from `hashicorp/golang-lru`
(MPL-2.0, revision `2bb29091a6c3`). That one file is under the MPL-2.0; the rest
of the package is MIT.

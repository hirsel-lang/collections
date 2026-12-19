# Hirsel collections

`hirsel.ai/collections@1` provides pure, zero-authority indexed and bounded data
structures for Hirsel packages, depending only on toolchain `std@1`.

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
  ownership, and bounded slot storage. Provides `with_capacity`, `get`,
  `touch`, `peek`, `with_get_mut`, `put` (returning typed `PutResult[K, V]`:
  `Inserted | Replaced(V) | Evicted(key, value) | Rejected(key, value)`),
  `remove`, `pop_lru`, `contains`, `len`, `capacity`, `is_empty`, `is_full`,
  `clear`, `keys_mru`, and `keys_lru`.
- **`bitset`** — Compact 64-bit word dense bitset (`BitSet`). Maintains the
  zero-tail-bit invariant across resizes and differing lengths. Provides `new`,
  `with_bits`, `len`, `resize`, `set`, `clear_bit`, `toggle`, `clear_all`,
  `test`, `count_ones`, `is_empty`, `first_set`, `next_set_from`, `union`,
  `intersect`, `difference`, `symmetric_difference`, `is_subset`,
  `is_disjoint`, `same_bits`, and `to_indices`.
- **`heap`** extends the toolchain's binary min-heap `heap.Heap[T]` for ordered
  values. Use core `heap.new`, `push`, `pop`, `peek` and `len` with the same queue.
  `collections.heap.from_list(take items)` uses Floyd heapification in O(n).
  `replace` inserts and returns the previous minimum, or `None` if empty.
  `top_k(items, k)` returns up to k largest values in descending order, including
  duplicates, and stores at most k values. It accepts zero and oversized bounds.
- **`radix`** provides a path-compressed `RadixTree[V]` for arbitrary `Bytes`,
  including the empty key. `insert` and `remove` return the previous value.
  `get` borrows an exact match and `len` counts stored keys. For shareable
  values, `longest_prefix` returns the matched byte length and value, and
  `prefix_scan` returns owned key-value pairs in unsigned byte order.
- **`dlist`** provides an indexed doubly linked `DList[T]`. `push_front` and
  `push_back` return stable handles. Use `front`, `back`, `next`, `prev` and
  `get` to navigate. `move_to_front` and `move_to_back` preserve handles.
  `remove`, `pop_front` and `pop_back` invalidate the removed handle even when
  its slot is reused. `insert_before` and `insert_after` return the input in
  `Error` on an invalid handle. Handles are local to the issuing list. Other
  lists may issue identical handles. Handle operations take O(1) time, with
  amortized O(1) insertion as storage grows.

See the [packed consumer](examples/consumer/main.hirsel) for examples.

## Authority

The package requires no authority (`[]`). The packed audit checks every export
for effects. Hirsel reports a conditional verdict because `lru.with_get_mut`
takes a caller-supplied function. The three modules added in 1.1.0 carry no
callbacks or authority.

## Verification

```sh
hirsel fmt --check .
hirsel check . --locked
hirsel test . --locked --rerun --backend cranelift,llvm
tools/check-packed
hirsel pack . --frozen --output collections.hpkg
```

The law suites port test cases from `Kixiron/lasso`, `NULLx76/ringbuffer`,
`hashicorp/golang-lru`, `jeromefroe/lru-rs`, and `petgraph/fixedbitset`, and
run seeded differential model checks comparing every module against naive
reference models.

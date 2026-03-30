# Sets

Read this page when uniqueness is the point and the payload itself is the element.

## Constructor and Variants

The constructor is:

```c
set *create_set(set_type type, comparator cmp, hash_func_t hash);
```

The 2 variants are:

| Variant | Meaning |
| --- | --- |
| `SET_HASH` | hash-based set |
| `SET_TREE` | tree-based ordered set |

For `SET_HASH`, both `cmp` and `hash` must be provided, unless both are `NULL`. If both are `NULL`, the implementation falls back to pointer-identity comparison and pointer-bit hashing.

For `SET_TREE`, `hash` is ignored. If `cmp` is `NULL`, the implementation falls back to pointer-identity comparison.

## Core API

| Function | Meaning |
| --- | --- |
| `set_add` | inserts one element and returns `true` only when insertion happened |
| `set_contains` | returns whether an element is present |
| `set_remove` | removes one element and returns whether removal happened |
| `set_size` | returns the current count |
| `set_to_list` | returns an allocated list container of stored element pointers |
| `set_add_bulk` | inserts all pointers from an array |
| `set_free` | frees set storage |

`set_add_bulk` skips duplicates according to the set comparator. If the set is `NULL`, the pointer array is `NULL`, or `count <= 0`, it does nothing.

## Choose the Variant

Use `SET_HASH` when membership speed is the point and order does not matter.

Use `SET_TREE` when you need a materialized ordered result later through `set_to_list`.

For `SET_TREE`, `set_to_list` returns elements in comparator order.

For `SET_HASH`, `set_to_list` returns all elements but promises no order.

## Null-Element Rule

`set_add`, `set_contains`, and `set_remove` reject `NULL` element pointers and return `false`.

That is stricter than the map API, which can store a `NULL` value and, with the right callbacks, even a `NULL` key.

## Set Algebra

The algebra helpers are:

| Function | Meaning |
| --- | --- |
| `set_union` | returns a new set with elements from both operands |
| `set_intersection` | returns a new set with shared elements |
| `set_difference` | returns a new set with elements in `a` but not in `b` |
| `set_is_subset` | returns whether `a` is a subset of `b` |

These helpers require strict compatibility:

The sets must use the same implementation family.

The comparator pointers must be the same pointer.

If hashing is involved, the hash-function pointers must also be the same pointer.

If those rules are not met, the algebra helpers return `NULL` or `false`.

## Ownership and Cleanup

Sets own internal storage only. They do not own stored payload pointers.

The list returned by `set_to_list` is caller-owned, but the payload pointers inside that list are the stored set elements, not copies.

Destroy the set with `set_free` and destroy result lists with `list->free`.

## Read Next

If you need key-value pairs, move to [[Maps|Maps]]. If you need ordered key-value lookup, range queries, predecessor, or successor, move to [[Trees|Trees]].

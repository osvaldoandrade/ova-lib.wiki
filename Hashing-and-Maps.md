# Hashing and Maps

The map API starts at `create_map`, not at a wiki-only wrapper name.

```c
map *create_map(map_type type, int capacity, int (*hash_func)(void *, int), comparator compare);
```

`HASH_MAP` builds the single-threaded table. `HASH_TABLE` adds one mutex around `put`, `get`, and `remove`. Both use separate chaining and resize when the load factor rises above `0.75`.

The built-in hash functions exported in `map.h` are:

- `bernstein_hash`
- `fnv1a_hash`
- `xor_hash`
- `rotational_hash`
- `additive_hash`

Read the canonical pages here:

- [docs/containers.md](https://github.com/osvaldoandrade/ova-lib/blob/main/docs/containers.md)
- [docs/best-practices.md](https://github.com/osvaldoandrade/ova-lib/blob/main/docs/best-practices.md)

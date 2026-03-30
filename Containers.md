# Containers

The container layer is split across 4 families.

`list`, `queue`, `stack`, and `deque` cover linear access patterns.

`heap` covers priority access patterns.

`map`, `set`, `tree`, and `trie` cover keyed lookup.

`bloom_filter` covers approximate membership checks.

The shortest reading order is:

- [docs/containers.md](https://github.com/osvaldoandrade/ova-lib/blob/main/docs/containers.md)
- [docs/trees.md](https://github.com/osvaldoandrade/ova-lib/blob/main/docs/trees.md)
- [docs/trie.md](https://github.com/osvaldoandrade/ova-lib/blob/main/docs/trie.md)
- [docs/set.md](https://github.com/osvaldoandrade/ova-lib/blob/main/docs/set.md)
- [docs/bloom_filter.md](https://github.com/osvaldoandrade/ova-lib/blob/main/docs/bloom_filter.md)

If you need one concrete usage pattern, the fastest check is usually the matching file in `test/`.

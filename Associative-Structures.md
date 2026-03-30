# Associative Structures

This page groups the keyed and membership-oriented modules: `map`, `set`, `tree`, `trie`, and `bloom_filter`.

`create_map` selects `HASH_MAP` or `HASH_TABLE`. Both use separate chaining. `HASH_TABLE` adds one mutex around `put`, `get`, and `remove`. The table grows when the load factor exceeds `0.75`. The exported hash functions are `bernstein_hash`, `fnv1a_hash`, `xor_hash`, `rotational_hash`, and `additive_hash`.

`create_set` selects `SET_HASH` or `SET_TREE`. Hash sets depend on compatible comparator and hash callbacks. Tree sets depend on the comparator and preserve order when materialized to a list.

`create_tree` selects `TREE_AVL` or `TREE_RED_BLACK`. Both store caller-owned key and value pointers and return values, not keys, from search and min/max helpers.

`create_trie` builds a byte-oriented prefix tree. Prefix enumeration returns heap-allocated strings plus an allocated list container.

`create_bloom_filter` builds a probabilistic membership structure from an expected count and a target false-positive rate.

# Associative Structures

Read this page when the problem is lookup, uniqueness, key order, prefix search, or membership testing. The first question is not which structure is fastest in theory. The first question is what kind of answer you need back: one value, one yes or no, values in key order, words under a prefix, or a probabilistic prefilter.

## Choose by Result Shape

| If you need... | Read... | Constructor family |
| --- | --- | --- |
| key to value lookup by hashing | [[Maps|Maps]] | `create_map(...)` |
| uniqueness only | [[Sets|Sets]] | `create_set(...)` |
| ordered keys, predecessor, successor, or range query | [[Trees|Trees]] | `create_tree(...)` |
| exact word lookup and prefix expansion | [[Trie|Trie]] | `create_trie()` |
| fast negative membership checks with false positives allowed | [[Bloom-Filter|Bloom Filter]] | `create_bloom_filter(...)` |

## Decision Rules

Use a map when the stored object is a key-value pair and the caller wants to retrieve the value later by key.

Use a set when the payload itself is the key and uniqueness is the point.

Use a tree when key order is part of the problem, not a by-product.

Use a trie when the query is over prefixes of byte strings.

Use a bloom filter when you want a cheap prefilter before a more expensive exact lookup.

## The Common Boundaries

Hash-based structures depend on the comparator and hash function agreeing on equality.

Tree-based structures depend on the comparator alone.

The bloom filter never stores payload pointers. The other structures do.

Move next to [[Maps|Maps]], [[Sets|Sets]], [[Trees|Trees]], [[Trie|Trie]], or [[Bloom-Filter|Bloom Filter]].

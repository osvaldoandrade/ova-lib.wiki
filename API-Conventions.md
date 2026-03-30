# API Conventions

This page covers the contract rules that repeat across modules. Read it once before you start mixing modules in one program.

## Naming and Construction

Public functions use `snake_case`. Enum values use `UPPER_SNAKE_CASE`. Shared callback types live in `types.h` as `comparator` and `hash_func_t`.

Most constructors start with `create_`. Method-table modules expose cleanup through a field such as `free` or `destroy`. Opaque-handle modules expose cleanup through a module function such as `tree_free`, `trie_free`, `graph_free`, `set_free`, or `bloom_filter_free`.

## Ownership

The library owns internal storage. The caller owns stored payloads.

That rule covers lists, queues, heaps, stacks, deque, maps, sets, trees, tries, graphs, matrices, vectors, and solver objects. Destroying the container or handle frees the container state, not the user data that the container points to.

## Callback Semantics

Comparators and hash functions are part of the data model, not optional decoration.

Comparators define order in `SORTED_LIST`, heaps, priority queues, trees, and tree-backed sets. In hash-based structures, comparators define equality and hash functions define bucket placement. Equal keys must hash to the same bucket family, or lookup and removal stop making sense.

The strict case is set algebra. `set_union`, `set_intersection`, `set_difference`, and `set_is_subset` require both sets to use the same implementation family and the same callback pointers.

## Empty and Boundary Behavior

The library follows a small number of patterns.

Factory functions return `NULL` on allocation failure or invalid construction arguments.

Read operations on empty structures usually return `NULL`. That includes `queue->dequeue`, `stack->pop`, `stack->top`, `heap->pop`, `heap->peek`, `deque_pop_front`, `deque_pop_back`, `deque_peek_front`, `deque_peek_back`, `map->get` for a missing key, `tree_search` for a missing key, and `trie_search` for a missing word.

Indexed reads return `NULL` when the index is out of range. That includes `list->get` and `deque_get`.

Invalid mutating operations usually leave state unchanged. Array-list and linked-list inserts with an invalid index are no-ops in the shipped tests. `tree_delete` on a missing key is a no-op. `graph_remove_edge` on a missing endpoint is a no-op.

## Results You Must Destroy

The following result objects belong to the caller and must be destroyed after use.

`graph_get_neighbors`, traversal result lists, component lists, SCC lists, MST edge lists, `tree_range_query`, `trie_get_words_with_prefix`, matrix results from arithmetic calls, vectors returned by shortest-path calls, matrices returned by Floyd-Warshall, and simplex tableaux returned through `solve`.

## Results You Must Not Free

The following return paths hand back stored pointers, not copies.

`list->get`, `deque_get`, `map->get`, `tree_search`, `tree_min`, `tree_max`, `tree_predecessor`, `tree_successor`, `set_to_list` payload entries, and `trie_search` return stored payload pointers.

Graph traversal lists contain graph-owned `int *` vertex-id pointers. You free the list container, not the integers inside it.

## Read Next

If the next question is module choice, move to [[Containers|Containers]] or [[Associative-Structures|Associative Structures]]. If the next question is graph or numeric work, move to [[Graphs|Graphs]] or [[Numerics-and-Optimization|Numerics and Optimization]].

# Architecture

Read this page when you need the library shape before you choose a module. The main points are the public API style, the ownership boundary, the result-lifetime rule, and the concurrency boundary.

## Two Public API Styles

The library exposes 2 interface styles.

The first style is the method-table struct. `list`, `queue`, `stack`, `heap`, `map`, `matrix`, `vector`, `solver`, and `lp_problem` use this shape. You construct an object, keep a public struct pointer, and call through fields such as `insert`, `pop`, `destroy`, or `solve`.

The second style is the opaque handle with free functions. `graph`, `tree`, `set`, `trie`, and `bloom_filter` use this shape. You construct an object with a free function and keep operating through free functions such as `graph_add_edge`, `tree_search`, or `set_add`.

That split matters because the struct fields in the first group are public API, not private implementation detail. If a page hides that fact, it hides part of the contract.

## Module Map

Sequence and order:
[Containers](Containers), [Lists](Lists), [Queues and Stacks](Queues-and-Stacks), [Heaps and Priority Queues](Heaps-and-Priority-Queues), [Deque](Deque), [Sorting](Sorting).
Headers: `list.h`, `queue.h`, `stack.h`, `heap.h`, `deque.h`, `sort.h`.

Keyed and membership lookup:
[Associative Structures](Associative-Structures), [Maps](Maps), [Sets](Sets), [Trees](Trees), [Trie](Trie), [Bloom Filter](Bloom-Filter).
Headers: `map.h`, `set.h`, `tree.h`, `trie.h`, `bloom_filter.h`.

Graph structure and graph algorithms:
[Graphs](Graphs).
Header: `graph.h`.

Dense numeric state and linear programming:
[Numerics and Optimization](Numerics-and-Optimization), [Matrix and Vector](Matrix-and-Vector), [Linear Programming Solver](Linear-Programming-Solver).
Headers: `matrix.h`, `solver.h`.

## Interface Map

```mermaid
flowchart LR
    subgraph MethodTable["Public struct + method table"]
        L[list]
        Q[queue]
        S[stack]
        H[heap]
        M[map]
        MX[matrix]
        V[vector]
        SV[solver]
        LP[lp_problem]
    end
    subgraph FreeFuncs["Opaque handle + free functions"]
        G[graph]
        T[tree]
        ST[set]
        TR[trie]
        BF[bloom_filter]
    end
```

## Ownership Stops at the Payload Boundary

The library allocates and frees its own buffers, nodes, buckets, adjacency storage, and numeric workspaces. It does not free the user payload pointers stored inside those structures.

If you store `int *`, `char *`, or application structs inside a list, queue, heap, map, tree, set, trie, or deque, the container will not free those payloads when the container is destroyed. The same rule applies to keys and values in `map` and `tree`.

## Returned Objects Follow Two Rules

When a call returns a pointer already stored inside the data structure, that pointer is still caller-owned or application-owned. `list->get`, `map->get`, `tree_search`, `tree_min`, `tree_max`, `set_to_list`, and `trie_search` work that way.

When a call allocates a fresh object for the result, that fresh object belongs to the caller. `graph_get_neighbors`, traversal result lists, MST edge lists, `graph_floyd_warshall`, `graph_dijkstra`, `graph_bellman_ford`, `tree_range_query`, `trie_get_words_with_prefix`, matrix operations, and simplex tableaux all follow that rule.

## Concurrency Exists in One Place

Internal locking exists in `HASH_TABLE` and nowhere else.

`HASH_TABLE` wraps `put`, `get`, and `remove` with one mutex. `HASH_MAP` does not. No other public module adds internal synchronization. If more than one thread shares a list, queue, heap, tree, set, trie, graph, matrix, solver, or deque, synchronization belongs to the caller.

## Read Next

Move next to [[API-Conventions|API Conventions]] if the main question is ownership, cleanup, callbacks, and failure behavior. Move to [[Containers|Containers]] or [[Associative-Structures|Associative Structures]] if the main question is module choice.

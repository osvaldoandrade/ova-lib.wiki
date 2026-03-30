# ova-lib

Use this wiki for four questions: which module fits the job, what the module stores, what the calls return, and what the caller still owns after the call returns.

Start with the page that matches the problem in front of you. Stay in the wiki until you know the constructor, the operation set, the ownership rule, and the empty-case behavior. Open the header only when you need the final signature.

## Read by Problem

| If the problem is... | Start here | Then go deeper to... |
| --- | --- | --- |
| build, install, test, or find usage examples | [[Getting-Started|Getting Started]] | the module page for the API you will call |
| ownership, cleanup, callbacks, or failure behavior | [[API-Conventions|API Conventions]] | the module page that returns or stores your data |
| sequence order, FIFO, LIFO, priority, or double-ended access | [[Containers|Containers]] | [[Lists|Lists]], [[Queues-and-Stacks|Queues and Stacks]], [[Heaps-and-Priority-Queues|Heaps and Priority Queues]], [[Deque|Deque]], [[Sorting|Sorting]] |
| keyed lookup, uniqueness, ordered keys, prefix search, or probabilistic membership | [[Associative-Structures|Associative Structures]] | [[Maps|Maps]], [[Sets|Sets]], [[Trees|Trees]], [[Trie|Trie]], [[Bloom-Filter|Bloom Filter]] |
| traversal, shortest paths, topological order, or spanning trees | [[Graphs|Graphs]] | the algorithm section on the same page |
| dense matrix work or linear programming | [[Numerics-and-Optimization|Numerics and Optimization]] | [[Matrix-and-Vector|Matrix and Vector]], [[Linear-Programming-Solver|Linear Programming Solver]] |
| the library shape, public API styles, or thread-safety boundary | [[Architecture|Architecture]] | the page for the concrete module |
| contribution rules | [[Contributing|Contributing]] | the page for the module you changed |

## Reference Tree

The wiki is split into 4 layers.

The first layer is orientation. Read [[Getting-Started|Getting Started]], [[Architecture|Architecture]], and [[API-Conventions|API Conventions]] once. Those 3 pages explain how the library is built, how the public API is shaped, and how ownership works across modules.

The second layer is linear data structures. Read [[Containers|Containers]] when the question is about order, position, or removal discipline. Then move to [[Lists|Lists]], [[Queues-and-Stacks|Queues and Stacks]], [[Heaps-and-Priority-Queues|Heaps and Priority Queues]], [[Deque|Deque]], or [[Sorting|Sorting]].

The third layer is associative and membership structures. Read [[Associative-Structures|Associative Structures]] when the question is about lookup, uniqueness, key order, or prefixes. Then move to [[Maps|Maps]], [[Sets|Sets]], [[Trees|Trees]], [[Trie|Trie]], or [[Bloom-Filter|Bloom Filter]].

The fourth layer is graph and numeric work. Read [[Graphs|Graphs]] for graph structure and graph algorithms. Read [[Numerics-and-Optimization|Numerics and Optimization]] when the problem is dense numeric state or linear programming, then continue to [[Matrix-and-Vector|Matrix and Vector]] or [[Linear-Programming-Solver|Linear Programming Solver]].

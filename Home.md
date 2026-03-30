# ova-lib

Use this wiki for four questions: which module fits the job, what the module stores, what the calls return, and what the caller still owns after the call returns.

Start with the page that matches the problem in front of you. Stay in the wiki until you know the constructor, the operation set, the ownership rule, and the empty-case behavior. Open the header only when you need the final signature.

## Read by Problem

If the problem is build, install, test, or usage setup, start with [Getting Started](Getting-Started). Then move to the module page for the API you will call.

If the problem is ownership, cleanup, callbacks, or failure behavior, start with [API Conventions](API-Conventions). Then move to the module page that returns or stores your data.

If the problem is sequence order, FIFO, LIFO, priority, or double-ended access, start with [Containers](Containers). Then move to [Lists](Lists), [Queues and Stacks](Queues-and-Stacks), [Heaps and Priority Queues](Heaps-and-Priority-Queues), [Deque](Deque), or [Sorting](Sorting).

If the problem is keyed lookup, uniqueness, ordered keys, prefix search, or probabilistic membership, start with [Associative Structures](Associative-Structures). Then move to [Maps](Maps), [Sets](Sets), [Trees](Trees), [Trie](Trie), or [Bloom Filter](Bloom-Filter).

If the problem is traversal, shortest paths, topological order, or spanning trees, start with [Graphs](Graphs). The algorithm detail stays on that same page.

If the problem is dense matrix work or linear programming, start with [Numerics and Optimization](Numerics-and-Optimization). Then move to [Matrix and Vector](Matrix-and-Vector) or [Linear Programming Solver](Linear-Programming-Solver).

If the problem is the library shape, public API styles, or the thread-safety boundary, start with [Architecture](Architecture).

If the problem is contribution rules, start with [Contributing](Contributing).

## Reading Map

```mermaid
flowchart TD
    H[Home] --> GS[Getting Started]
    H --> A[Architecture]
    H --> C[API Conventions]
    H --> LC[Containers]
    H --> AC[Associative Structures]
    H --> GR[Graphs]
    H --> NO[Numerics and Optimization]
    LC --> L[Lists]
    LC --> QS[Queues and Stacks]
    LC --> HPQ[Heaps and Priority Queues]
    LC --> DQ[Deque]
    LC --> SO[Sorting]
    AC --> M[Maps]
    AC --> S[Sets]
    AC --> T[Trees]
    AC --> TR[Trie]
    AC --> BF[Bloom Filter]
    NO --> MV[Matrix and Vector]
    NO --> LP[Linear Programming Solver]
```

## One-Minute Example

This is the smallest useful path through the library for indexed sequence access:

```c
#include "list.h"

int main(void) {
    list *values = create_list(ARRAY_LIST, 4, NULL);
    int a = 10;
    int b = 20;

    values->insert(values, &a, 0);
    values->insert(values, &b, 1);

    int *first = (int *)values->get(values, 0);
    int *second = (int *)values->get(values, 1);

    values->free(values);
    return first && second && *first == 10 && *second == 20 ? 0 : 1;
}
```

## Reference Tree

The wiki is split into 4 layers.

The first layer is orientation. Read [[Getting-Started|Getting Started]], [[Architecture|Architecture]], and [[API-Conventions|API Conventions]] once. Those 3 pages explain how the library is built, how the public API is shaped, and how ownership works across modules.

The second layer is linear data structures. Read [[Containers|Containers]] when the question is about order, position, or removal discipline. Then move to [[Lists|Lists]], [[Queues-and-Stacks|Queues and Stacks]], [[Heaps-and-Priority-Queues|Heaps and Priority Queues]], [[Deque|Deque]], or [[Sorting|Sorting]].

The third layer is associative and membership structures. Read [[Associative-Structures|Associative Structures]] when the question is about lookup, uniqueness, key order, or prefixes. Then move to [[Maps|Maps]], [[Sets|Sets]], [[Trees|Trees]], [[Trie|Trie]], or [[Bloom-Filter|Bloom Filter]].

The fourth layer is graph and numeric work. Read [[Graphs|Graphs]] for graph structure and graph algorithms. Read [[Numerics-and-Optimization|Numerics and Optimization]] when the problem is dense numeric state or linear programming, then continue to [[Matrix-and-Vector|Matrix and Vector]] or [[Linear-Programming-Solver|Linear Programming Solver]].

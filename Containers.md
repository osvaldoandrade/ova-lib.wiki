# Containers

Read this page when the main question is how values enter, leave, and stay ordered in memory. The right structure is decided by 3 facts: how you address elements, which end you remove from, and whether order is caller-driven or comparator-driven.

## Choose by Access Pattern

| If you need... | Read... | Constructor family |
| --- | --- | --- |
| indexed sequence access | [[Lists|Lists]] | `create_list(...)` |
| FIFO or LIFO flow | [[Queues-and-Stacks|Queues and Stacks]] | `create_queue(...)`, `create_stack(...)` |
| priority order or key updates inside the heap | [[Heaps-and-Priority-Queues|Heaps and Priority Queues]] | `create_heap(...)`, `create_queue(QUEUE_TYPE_PRIORITY, ...)` |
| push and pop at both ends with random access | [[Deque|Deque]] | `create_deque(...)` |
| in-place operations on a public `list` | [[Sorting|Sorting]] | `create_sorter(...)` |

## Decision Rules

Use a list when position matters and the caller chooses the insertion index.

Use a queue when removal must happen from one end and insertion from the other.

Use a stack when the next element out must be the last element in.

Use a heap when order comes from a comparator and you only care about the current top element, not indexed traversal.

Use a deque when you need both ends and still want indexed reads.

Use the sorting helper when you already have a `list` and want sorting, reversing, shuffling, binary search, or min/max without changing to another container family.

## What All Container Pages Cover

Each module page below answers five caller questions: the constructor contract, the operation set, the ownership rule, the empty-case behavior, and the places where one implementation behaves differently from another.

Move next to [[Lists|Lists]], [[Queues-and-Stacks|Queues and Stacks]], [[Heaps-and-Priority-Queues|Heaps and Priority Queues]], [[Deque|Deque]], or [[Sorting|Sorting]].

# Containers

This page covers the linear and priority-oriented modules: `list`, `queue`, `stack`, `heap`, `deque`, and `sort`.

`create_list` selects `ARRAY_LIST`, `LINKED_LIST`, or `SORTED_LIST`. Array lists are the indexed-read path. Linked lists trade index speed for node-based insertion. Sorted lists keep order on every insert and require a comparator.

`create_queue` selects a linked FIFO queue or a priority queue backed by a binary heap. `create_stack` selects an array-backed or linked stack. `create_deque` builds a circular buffer with geometric growth.

`create_heap` exposes the binary heap and the Fibonacci heap. The binary heap is the general path. The Fibonacci heap is the path that matters when `decrease_key` is part of the workload.

The sorting helper operates on the public `list` interface and provides quicksort, shuffle, reverse, binary search, copy, and min/max helpers. The current header exposes `create_sorter`, but not a matching public destroy function.

If you need keyed lookup, continue with [[Associative-Structures|Associative Structures]].

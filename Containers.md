This chapter details lists, queues, heaps, stacks. For maps and hashing details, see Chapters 4 and 5.

## Lists

### Array List
- **Layout:** `void** data` with capacity `cap` and size `len`.  
- **Growth:** geometric doubling via `realloc`.  
- **Ops:** `append` amortized O(1); `insert/remove` at index O(n) (two `memmove`s worst-case); `get` O(1).  
- **Space:** O(n) pointers; low per-element overhead; excellent cache locality.

**Invariants.** `0 ≤ len ≤ cap`; `data[i]` valid for `i < len`.

**Edge Cases.** Inserting into the head triggers largest shift; repeated head inserts should prefer linked lists or queues.

### Linked List
- **Layout:** doubly linked nodes `{void* data; node* prev; node* next;}` plus `head`, `tail`, `size`.  
- **Ops:** `push_front/push_back` O(1); `insert/remove at i` O(n) traversal + O(1) relink; `get` O(n).  
- **Space:** O(n) nodes + two pointers per node; poor locality; predictable edits.

**Heuristics.** Traverse from nearest end (head/tail) to halve expected steps.

### Sorted Array List
- **Contract:** comparator required at factory time.  
- **Insert:** binary search O(log n) + `memmove` O(n) ⇒ O(n).  
- **Get:** O(1); **Remove:** O(n) shift.  
- **Use Cases:** small dictionaries, ordered worklists, simple priority semantics without a heap.

## Queues

### FIFO (Linked)
- **Ops:** `enqueue` at `rear`, `dequeue` from `front`, both O(1).  
- **Reinit:** reset pointers and length; nodes freed at destroy.

### Priority Queue (Heap-Backed)
- **Ops:** `enqueue` → heap `put` (O(log n)); `dequeue` → heap `pop` (O(log n)); `size` O(1).  
- **Behavior:** comparator defines priority; see heap chapter.

## Heaps

### Binary Heap
- **Layout:** array representing a complete binary tree.  
- **Ops:** `put` append + `sift_up` O(log n); `pop` root swap + `sift_down` O(log n); `peek/size` O(1).  
- **Space:** O(n).  
- **Notes:** excellent constants, branch-predictable `sift` loops.

### Fibonacci Heap (partial)
- **Layout:** circular doubly linked root list; nodes carry `degree`, `parent`, `child`, `mark`.  
- **Ops:** `insert` amortized O(1); `pop_min` O(log n) via consolidation array `A[45]` (sufficient for realistic n).  
- **Not yet:** `decrease_key`, cascading cuts (API reserved).  
- **Use Case:** bulk insert → extract-min sequences.

## Stacks
- Array-backed: push/pop at tail (amortized O(1)).  
- Linked-backed: push/pop at head (O(1)).  
- Both: `top`, `is_empty`, `size`, `free`.

This chapter ties hashing into the concrete map structure: buckets, entries, resizing, deletion, and thread-safety.

## 5.1 Data Structures

```c
struct map_entry { void* key; void* value; struct map_entry* next; };
struct map_impl  { struct map_entry** buckets; size_t m, n; pthread_mutex_t* mu /* optional */; hash_fn h; };
```

- `m`: number of buckets; `n`: number of entries.  
- `mu`: allocated only if the thread-safe variant is requested.  
- `h`: selected hash function; defaults to Bernstein.

## 5.2 Operations

- **put(k,v):** compute bucket `i = h(k) mod m`; update existing key or push new node at head. Resize when `n/m > 0.75`. *Amortized* O(1).  
- **get(k):** traverse chain at `i`; return value pointer or `NULL`. O(1) expected.  
- **remove(k):** unlink from singly linked chain; free node; decrement `n`. O(1) expected.  
- **free():** iterate buckets, free nodes (and `mu` if any), then table.

**Rehashing.** Allocate `m' = 2m`, reinsert existing nodes by recomputing indices, reuse nodes without reallocation, then swap tables; O(n) time.

## 5.3 Thread-Safe Variant

When enabled, a single `pthread_mutex_t` guards `put/get/remove` and the resize path. This is coarse-grained but correct. Fine-grained (per-bucket) locks or RCU designs are out of scope for this library tier but can be added without breaking callers by extending `map_impl` and the factory.

**Linearization points.**  
- `put`: successful publish is after linking the new node into the bucket head.  
- `remove`: after relinking predecessor’s `next`.  
- `get`: at the point `value` is read from a found node.

## 5.4 Memory & GC Considerations

The map never frees user payloads. Clients may store owned pointers (heap allocations) or borrowed pointers; removal returns the pointer for optional caller-side disposal.

## 5.5 Failure Modes & Diagnostics

- `NULL` keys: bucket 0; usable as sentinel.  
- Resize exhaustion: if allocation fails during rehash, the map keeps the old table and returns `-ENOMEM`.  
- Debug builds may count nodes per bucket and export histograms to help tune hashing and capacities.

## 5.6 Complexity Summary

- Expected-time `put/get/remove`: O(1).  
- Worst-case under heavy collision: O(n) for a single bucket.  
- Space: O(n + m).  
- Rehash: O(n); amortized cost amortized over subsequent inserts.

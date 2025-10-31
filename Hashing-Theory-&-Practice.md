This section explains collision behavior, function choices, seeding, and load-factor effects. The map implementation uses separate chaining; see section 5 for structural details.

## 4.1 Collision Mathematics (Separate Chaining)

Let `m` be bucket count and `n` be keys; load factor `α = n/m`. Under the simple uniform hashing assumption (SUHA), chain length distribution is approximately Poisson with mean `α`.  
- **Expected successful lookup cost:** `1 + α/2` probes (pointer traversals).  
- **Expected unsuccessful lookup cost:** `1 + α` traversals.  
- **Max chain length:** with high probability `O((log n)/(log log n))` for random hashing.

**Resizing Rule.** Doubling `m` when `α > 0.75` cuts expected cost roughly in half; rehash cost is O(n) time and O(m) space, amortized over many inserts.

## 4.2 Hash Function Properties

We aim for *fast non-cryptographic* mixing with good avalanche and minimal instruction count. Implementations provided:

- **Bernstein (djb2):** `h = 33*h + b`. Few ops/byte; solid for short ASCII.  
- **FNV-1a:** `h = (h ^ b) * 16777619`. Stronger avalanche on structured data.  
- **XOR Folding:** combines shifts and XOR; pragmatic on repetitive inputs.  
- **Rotational:** rotates and XORs to mix bits cheaply.  
- **Additive:** sum of bytes; ultra-fast and ultra-weak, only for tiny sets.

**Null Keys.** `key == NULL` maps to bucket 0 by design; permits sentinel usage.

## 4.3 Practical Collision Avoidance

- **Load Factor:** target `α ≤ 0.75`; resize aggressively for latency-sensitive paths.  
- **Key Canonicalization:** hash the *bytes of the key*, not pointers; normalize case/format upstream if desired.  
- **Salting (Design Option):** per-instance 32-bit seed mixed into initial hash mitigates adversarial clustering; add `map_set_seed(map*, uint32_t)` to opt in.  
- **Length Prefixing:** include length in the mixing loop for strings to reduce collisions among anagrams with same length and partial overlaps.  
- **Cache Locality:** prefer power-of-two bucket counts only with masked hashes that are properly mixed; otherwise use odd-sized tables.

## 4.4 Time & Space

All provided hash functions run in O(|key|) time and O(1) space. For large keys, consider hashing a fingerprint (e.g., 64-bit cityhash) upstream, then store the fingerprint along with the key to speed comparisons during collision checks (two-phase: hash-compare then memcmp).

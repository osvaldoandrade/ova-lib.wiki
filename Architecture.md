This section describes the system architecture, module boundaries, and build topology. It explains how the opaque-handle/vtable pattern preserves ABI stability and how repository structure enables strategy swapping without touching call sites.

## 1.1 Repository Layout

```
include/            // Public headers for each module; umbrella header: ova.h
src/                // Opaque implementations (one TU per module)
docs/               // Human documentation (one chapter per file)
test/               // CTest-driven unit tests, per-module
CMakeLists.txt      // Shared + static builds, install rules
.github/workflows/  // Release pipeline: build, test, package, upload
```

**Rationale.** Public headers expose only *contracts*. Concrete structs live in `src/` and are opaque from the outside. This isolation allows changing storage layouts, pivot rules, or hash strategies without breaking binary compatibility.

## 1.2 Object Model: Opaque Handles + VTables

Every user-facing type (e.g., `list`, `heap`, `queue`, `map`, `matrix`, `solver`, `lp_problem`) is an *incomplete type* in headers. Factories allocate a private `impl`, then return a pointer to a small public record that holds a vtable (a set of function pointers).

**Benefits.**  
- ABI stability: implementations evolve while signatures stay fixed.  
- Strategy injection: enum selects a concrete strategy (e.g., `ARRAY_LIST` vs `LINKED_LIST`).  
- Testability: alternative, instrumented implementations can be injected in tests.

**Costs.** One extra indirection per call; negligible compared with container operations and solver pivots.

## 1.3 Build Topology (CMake ≥ 3.10, C11)

- Position-independent code for shared builds.
- Static and shared artifacts from same sources.
- `ctest` target runs unit tests; failures break CI.
- `cmake --install` stages headers to `${prefix}/include/ova_lib` and libs to `${prefix}/lib`.
- Sanitizer toggles are available for local runs (ASan/UBSan).

## 1.4 Error Model and Invariants

- Constructors are fail-fast and exception-safe (in C): if any allocation fails, partial state is torn down and `NULL` is returned.
- Bounds checking for array-backed structures precedes any `memmove`.
- Destructors are idempotent; destroying `NULL` is a no-op; destroying twice is benign.
- Solver returns tri-state `{OPTIMAL, UNBOUNDED, INFEASIBLE}`.

## 1.5 Extensibility Surface

- **Heaps:** binary heap now; Fibonacci heap partial; more heaps can be added without touching callers.
- **Sorting:** iterative quicksort now; a stable mergesort or introsort remains an additive strategy.
- **Solvers:** primal simplex implemented; dual simplex, Lagrangian relaxation, and Branch-and-Cut are reserved via enums and stubs.
- **Hashing:** pluggable via factory; defaults include Bernstein (djb2) and FNV-1a.

## 1.6 Memory Ownership & Growth

- Containers own internal buffers; callers own payloads (`void*` data they store).
- Dynamic arrays double capacity on growth (amortized O(1) append).
- Hash maps double bucket table when load factor α exceeds 0.75.
- Matrices own contiguous row slabs (row-major) for cache locality.

## 1.7 Threading Overview

- Single-threaded by default.  
- Optional coarse mutex in hash map when requested at factory time.  
- No built-in iterators for maps to avoid exposing racy traversal semantics.

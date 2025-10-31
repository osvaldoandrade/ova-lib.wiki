The API is written in C11 with strict, predictable rules. This chapter formalizes naming, ownership, error semantics, const-correctness, and header design.

## Naming and Types

- Functions: `lower_snake_case` (e.g., `create_hash_map`, `matrix_transpose`).
- Enums: `UPPER_SNAKE_CASE` (e.g., `ARRAY_LIST`, `SOLVER_SIMPLEX`).
- Opaque handles: singular nouns (`list`, `heap`, `map`, `matrix`, `solver`, `lp_problem`).

## VTables and Factories (Sketch)

```c
typedef int      (*cmp_fn)(const void*, const void*);
typedef uint32_t (*hash_fn)(const void* key, size_t len);

typedef struct list list;
typedef struct heap heap;
typedef struct queue queue;
typedef struct map map;
typedef struct matrix matrix;
typedef struct solver solver;
typedef struct lp_problem lp_problem;

list*      create_list(int list_type, size_t cap, cmp_fn cmp);
heap*      create_heap(int heap_type, size_t cap, cmp_fn cmp);
queue*     create_queue(int q_type, size_t cap, cmp_fn cmp);
map*       create_hash_map(size_t buckets, hash_fn h, int thread_safe);
matrix*    create_matrix(size_t rows, size_t cols);
solver*    create_solver(int solver_type);
lp_problem* create_problem(size_t nvars, size_t ncons);
```

Each handle carries method pointers (e.g., `insert/get/remove/size/free` for lists). Implementations are private and can change without breaking callers.

## Comparator & Hash Contracts

- **Comparator:** strict weak ordering. Return `<0/0/>0`. Violations break sorted containers and algorithms.
- **Hash:** deterministic over the byte sequence; do not depend on pointer identity unless intended.

## Ownership and Lifetime

- Containers never free payloads they store. Removal returns/forgets the pointer; caller decides what to do.
- All destructors are null-safe and idempotent by design.

## Error Codes and Preconditions

- Constructors: return `NULL` on failure.  
- Mutators: return `0` on success, negative on error (`-EINVAL`, `-ENOMEM` style constants).
- Solvers: `OPTIMAL`, `UNBOUNDED`, `INFEASIBLE` enumerations.
- Preconditions are validated defensively (e.g., matching shapes for matrix arithmetic, non-NULL handles).

## Headers and ABI

Public headers expose only function prototypes, opaque structs, and enums. Implementations are sealed in `src/` TUs. This maintains a stable ABI and enables LTO-friendly builds without leaking layout.

## Const-Correctness & Aliasing

- `const` is applied to inputs the library does not mutate.  
- Functions avoid type-punning; pointer aliasing follows C strict-aliasing rules.  
- `restrict` qualifiers are used internally on hot paths (matrix multiply) where non-aliasing is guaranteed by construction.

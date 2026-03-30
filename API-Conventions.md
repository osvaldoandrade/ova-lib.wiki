# API Conventions

The public API follows 4 rules.

Functions use `snake_case`. Enum values use `UPPER_SNAKE_CASE`. Shared callback typedefs live in `types.h`.

Containers free internal allocations and do not free caller payloads. That ownership rule applies across lists, queues, heaps, maps, trees, sets, and tries.

Comparators and hash functions are part of the contract, not a minor option. They define ordering, equality, and bucket placement. If two data structures do not agree on those callbacks, cross-structure operations stop being reliable.

Factory functions can fail and return `NULL`. Out-of-range access usually returns `NULL` or leaves state unchanged. Module pages below call out the cases that matter most.

Continue with [[Containers|Containers]] for linear structures and priority structures, or [[Associative-Structures|Associative Structures]] for keyed lookup and membership.

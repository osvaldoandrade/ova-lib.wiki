# API Conventions

Three rules cover most of the public API.

The first rule is naming. Public functions use snake case. Enum values use upper snake case. Shared callback types live in `types.h`.

The second rule is ownership. Containers and graph-like modules free internal allocations and leave stored payload pointers to the caller.

The third rule is callbacks. Comparators and hash functions are not minor details. They define ordering, equality, and bucket placement. If two data structures do not use compatible callbacks, higher-level helpers such as set algebra stop being meaningful.

Start with these files when you need the exact contract:

- [include/types.h](https://github.com/osvaldoandrade/ova-lib/blob/main/include/types.h)
- [docs/best-practices.md](https://github.com/osvaldoandrade/ova-lib/blob/main/docs/best-practices.md)
- [docs/containers.md](https://github.com/osvaldoandrade/ova-lib/blob/main/docs/containers.md)

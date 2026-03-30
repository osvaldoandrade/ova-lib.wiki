# Architecture

The current library uses 2 public interface shapes. Some modules are opaque handles with free functions. Others expose public structs with method pointers and, in some cases, public fields.

That split matters because older notes described the whole library as opaque-handle based. The shipped headers do not support that claim.

Read the full architecture page here:

- [docs/architecture.md](https://github.com/osvaldoandrade/ova-lib/blob/main/docs/architecture.md)

If you need the concrete source layout, move from that page into `include/`, `src/`, and `test/` in the main repo.

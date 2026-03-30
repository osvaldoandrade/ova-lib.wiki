# Architecture

The public API uses 2 interface styles. Some modules are opaque handles with free functions. Others expose public structs with fields and method pointers. The current tree does not follow one uniform pattern, and the wiki should not pretend that it does.

`graph`, `tree`, `set`, `trie`, and `bloom_filter` are opaque-handle modules. `list`, `queue`, `heap`, `stack`, `matrix`, `vector`, `map`, `solver`, and `lp_problem` expose public structure.

The repository is split into 4 functional areas. `include/` defines the public surface. `src/` contains the implementation. `test/` contains focused test programs. `docs/` in the main repository carries the longer narrative, while this wiki keeps the rendered, project-facing guide.

Threading is narrow by design. Only `HASH_TABLE` adds internal locking. Everything else is a caller-synchronized API.

For naming, ownership, and callback rules, continue with [[API-Conventions|API Conventions]].

# Numerics and Optimization

This page groups `matrix`, `vector`, and the linear-programming solver.

The matrix API is a public-struct API. Callers see `data`, `rows`, and `cols`, write cells directly, and then use method pointers such as `add`, `subtract`, `multiply`, `transpose`, `inverse`, `resize`, `copy`, and `destroy`.

`create_matrix` fails for non-positive dimensions. `create_vector` builds a zero-initialized `double` buffer with `resize`, `print`, and `destroy`.

The simplex layer starts with `create_problem` and `create_solver`. The current implementation supports `SOLVER_SIMPLEX` only. The other enum values exist in the public header, but are not complete solver implementations in the source tree.

When simplex succeeds, the solution is written into `problem->solution`, the objective value is written into `problem->z_value`, and the tableau returned through `out_tableau` belongs to the caller.

# Simplex Solver

O cabeçalho `solver.h` define 4 tipos de solver, mas a implementação corrente suporta apenas `SOLVER_SIMPLEX`. Os outros valores de enum existem como superfície pública, não como algoritmos completos na árvore atual.

`create_problem(numVariables, numConstraints)` aloca matriz de restrições, vetor de objetivo e vetor de limites. A contagem ativa de restrições fica separada da capacidade, então `addConstraint` pode crescer a estrutura ao longo do uso.

`setObjective` copia os coeficientes do objetivo e registra `PROBLEM_MAX` ou `PROBLEM_MIN`. `addConstraint` anexa uma linha `<=`. `setBounds` sobrescreve os limites ativos.

`create_solver(SOLVER_SIMPLEX)` retorna um wrapper com `solve` e `destroy`. O solver escreve um tableau em `out_tableau` e retorna um entre 3 estados: `OPTIMAL`, `UNBOUNDED` e `INFEASIBLE`.

Quando o estado é ótimo, a solução fica em `problem->solution` e o valor objetivo fica em `problem->z_value`. O tableau retornado pertence ao chamador. O problema deve ser destruído com `destroy_problem`.

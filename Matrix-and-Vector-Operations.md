# Matrix and Vector Operations

O módulo `matrix` é uma API de `struct` pública. O chamador enxerga `data`, `rows` e `cols`, preenche células diretamente e depois usa ponteiros de função para operações compostas.

`create_matrix(rows, cols)` falha para dimensões não positivas. `create_vector(size)` aloca vetor de `double` inicializado com zero.

As operações `add` e `subtract` exigem mesmo formato. `multiply` exige compatibilidade de dimensão interna. `transpose` e `copy` alocam uma nova matriz. `resize` preserva o retângulo comum e preenche com zero o espaço novo.

`determinant` e `inverse` exigem matriz quadrada. O cálculo é cúbico no tamanho da dimensão. `inverse` retorna `NULL` em matriz singular.

O objeto `matrix` destrói suas linhas e a grade de ponteiros com `destroy`. O objeto `vector` destrói seu buffer com `destroy`.

Se o objetivo for programação linear, siga para [[Simplex-Solver|Simplex Solver]].

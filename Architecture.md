# Architecture

ova-lib usa 2 formas públicas de interface. Uma parte da API usa tipos opacos e funções livres. Outra parte expõe `struct`s públicas com campos e ponteiros de função. O ponto importante é factual: a árvore atual não segue um único padrão.

Os módulos `graph`, `tree`, `set`, `trie` e `bloom_filter` usam tipos opacos. Os módulos `list`, `queue`, `heap`, `stack`, `matrix`, `vector`, `map`, `solver` e `lp_problem` expõem estrutura pública.

O repositório é dividido em 5 áreas. `include/` define a superfície pública. `src/` contém a implementação. `test/` contém programas pequenos por módulo. `docs/` contém a narrativa longa no repositório principal. Este wiki agora espelha a navegação para leitura contínua.

Para regras de uso e posse de memória, continue em [[API-Conventions|API Conventions]]. Para o recorte por módulo, siga para [[Containers|Containers]], [[Graphs|Graphs]] ou [[Matrix-and-Vector-Operations|Matrix and Vector Operations]].

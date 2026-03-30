# API Conventions

A API pública segue 3 regras.

A primeira regra é nome. Funções públicas usam `snake_case`. Valores de enum usam `UPPER_SNAKE_CASE`. Tipos compartilhados de callback vivem em `types.h`.

A segunda regra é posse. Os módulos liberam apenas suas alocações internas. Ponteiros de payload continuam sob controle do chamador. Isso vale para listas, filas, heaps, mapas, árvores, conjuntos e tries.

A terceira regra é contrato de callback. Comparadores e funções de hash não são detalhe de implementação. Eles definem ordem, igualdade e distribuição. Se dois objetos usam contratos incompatíveis, operações compostas deixam de ser seguras ou deixam de fazer sentido. No módulo de conjuntos, por exemplo, álgebra entre conjuntos exige compatibilidade de tipo e de callbacks.

Para uso prático, siga para [[Usage-Guide|Usage Guide]]. Para containers e mapa, siga para [[Containers|Containers]] e [[Hashing-and-Maps|Hashing and Maps]].

# Sorting Helpers

O módulo de ordenação encapsula operações sobre a interface pública de `list`. O ponto de entrada é `create_sorter(list *data, comparator cmp)`. Na implementação atual, o argumento `data` é ignorado e o comparador é o dado relevante.

O objeto expõe `sort`, `shuffle`, `reverse`, `binary_search`, `swap`, `copy`, `min`, `max` e `min_max`.

`sort` usa quicksort iterativo. `shuffle` usa Fisher-Yates. `binary_search` pressupõe ordem compatível com o mesmo comparador. O custo real depende do tipo de lista usado por baixo, porque as operações passam por `get`, `insert` e `remove`.

Existe uma lacuna pública aqui: o cabeçalho expõe a criação do sorter, mas não expõe um destrutor correspondente. O wiki registra isso porque é um detalhe do contrato atual, não porque o uso básico falhe.

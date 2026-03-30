# Balanced Trees

O módulo de árvore oferece 2 variantes balanceadas: `TREE_AVL` e `TREE_RED_BLACK`. Ambas armazenam pares chave-valor como ponteiros do chamador e ordenam as chaves com o comparador passado a `create_tree`.

`tree_insert` atualiza o valor quando a chave já existe. `tree_search` retorna valor. `tree_min`, `tree_max`, `tree_predecessor` e `tree_successor` também retornam valor, não chave.

`tree_range_query(low, high)` retorna uma lista alocada contendo os valores dentro do intervalo inclusivo, em ordem crescente de chave. `tree_in_order_traverse` é a forma direta de visitar chave e valor ao mesmo tempo.

AVL e Red-Black compartilham a mesma superfície pública. A escolha muda o perfil de rebalanceamento, não o contrato externo.

Se a necessidade for conjunto ordenado, siga para [[Set|Set]].

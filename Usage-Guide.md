# Usage Guide

A escolha certa quase sempre começa pelo padrão de acesso, não pela estrutura mais conhecida. Se o código lê por índice, prefira array. Se o código vive de prefixo, use trie. Se o código precisa de prioridade, escolha heap ou fila de prioridade. Se o código precisa de ordem por chave, escolha árvore.

O segundo passo é memória. O projeto guarda ponteiros crus. O container existe para organizar referências, não para decidir o ciclo de vida do payload. Destruir o container não destrói automaticamente o que foi armazenado nele.

O terceiro passo é erro. Toda fábrica pode falhar e retornar `NULL`. Operações fora de faixa tendem a retornar `NULL` ou não alterar estado. O módulo `matrix` rejeita dimensões não positivas. O módulo `graph` rejeita ids negativos.

O quarto passo é concorrência. Apenas `HASH_TABLE` adiciona mutex interno. O resto da biblioteca exige sincronização externa quando houver acesso concorrente.

Se o caso for linear, siga para [[Containers|Containers]]. Se o caso for grafo, siga para [[Graphs|Graphs]]. Se o caso for matemática, siga para [[Matrix-and-Vector-Operations|Matrix and Vector Operations]] e [[Simplex-Solver|Simplex Solver]].

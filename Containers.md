# Containers

O conjunto linear da biblioteca cobre `list`, `queue`, `stack`, `heap`, `map` e `deque`. Eles não são iguais em forma de API, mas compartilham o mesmo modelo de payload: o chamador mantém a posse do dado.

`create_list` seleciona 3 implementações. `ARRAY_LIST` serve leitura indexada. `LINKED_LIST` evita deslocamento de array, mas paga travessia por índice. `SORTED_LIST` mantém ordem em toda inserção e exige comparador.

`create_queue` seleciona fila FIFO ligada ou fila de prioridade baseada em heap binário. O caminho de prioridade usa o comparador para decidir quem sai primeiro.

`create_stack` seleciona pilha sobre lista array ou lista ligada. `create_deque` usa buffer circular com crescimento geométrico.

O módulo `heap` oferece heap binário e heap de Fibonacci. O binário serve o caso comum. O de Fibonacci faz sentido quando `decrease_key` entra no fluxo.

O módulo `map` usa encadeamento separado e escolhe entre `HASH_MAP` e `HASH_TABLE`. O primeiro é simples. O segundo adiciona um mutex.

Se o foco for hashing e tabela, continue em [[Hashing-and-Maps|Hashing and Maps]]. Se o foco for ordenação por chave, siga para [[Balanced-Trees|Balanced Trees]] ou [[Set|Set]].

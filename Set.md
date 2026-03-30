# Set

O módulo `set` expõe um container de unicidade sobre 2 implementações: `SET_HASH` e `SET_TREE`.

No modo hash, o construtor exige comparador e função de hash, exceto quando ambos são `NULL`. Nesse caso, o módulo cai para identidade de ponteiro. No modo árvore, o comparador basta; se ele for `NULL`, a identidade de ponteiro volta a ser o padrão.

`set_add` retorna `true` quando o elemento entra. `set_contains` e `set_remove` retornam `false` para entradas nulas. `set_to_list` devolve um container alocado com os elementos armazenados. Em `SET_TREE`, a ordem segue o comparador. Em `SET_HASH`, não há ordem garantida.

As operações `set_union`, `set_intersection`, `set_difference` e `set_is_subset` exigem compatibilidade mais estrita do que o nome sugere: os dois conjuntos precisam usar o mesmo tipo e os mesmos callbacks relevantes. Esse detalhe define o comportamento atual da implementação.

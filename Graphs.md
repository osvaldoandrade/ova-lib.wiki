# Graphs

O módulo de grafos suporta grafos dirigidos e não dirigidos, com 2 representações: lista de adjacência e matriz de adjacência.

Os vértices são identificados por `int` não negativo. `graph_add_edge` pode materializar vértices ausentes de forma implícita. Isso reduz cerimônia no uso, mas também significa que ids negativos seguem sendo a fronteira de validade.

A lista de adjacência escala melhor com grafos esparsos. A matriz de adjacência simplifica consulta direta de aresta e combina melhor com rotinas densas, ao custo quadrático de armazenamento.

O módulo expõe 3 camadas. A primeira altera estrutura: adicionar vértice, adicionar aresta, remover aresta, consultar vizinhos e peso. A segunda percorre: BFS, DFS iterativo, DFS recursivo, ordenação topológica, componentes conectados e componentes fortemente conectados. A terceira resolve problemas clássicos: Dijkstra, Bellman-Ford, Floyd-Warshall, Prim, Kruskal e detecção de ciclo.

Os retornos têm 3 formas. Algumas funções retornam listas de ponteiros para ids de vértices mantidos pelo próprio grafo. Outras retornam `vector *` ou `matrix *` alocados para o chamador destruir. As rotinas de MST retornam listas de `graph_weighted_edge *` alocados dinamicamente; o chamador deve liberar cada aresta.

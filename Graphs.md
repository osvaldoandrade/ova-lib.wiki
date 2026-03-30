# Graphs

The graph module supports directed and undirected graphs with 2 representations: adjacency lists and adjacency matrices.

Vertices are identified by non-negative `int` ids. `graph_add_edge` can materialize missing endpoint vertices implicitly. Negative ids remain invalid.

Adjacency lists scale with edge count and fit traversal-heavy sparse graphs. Adjacency matrices trade memory for direct edge lookup and dense-graph routines.

The module exposes 3 layers. The structural layer covers vertex and edge mutation plus neighbor and weight queries. The traversal layer covers BFS, DFS, topological sort, connected components, and strongly connected components. The algorithm layer covers Dijkstra, Bellman-Ford, Floyd-Warshall, Prim, Kruskal, and cycle detection.

Return ownership varies by routine. Traversals usually return lists of graph-owned vertex-id pointers. Shortest-path and all-pairs routines return allocated `vector *` or `matrix *` objects. The MST routines return lists of heap-allocated `graph_weighted_edge *` records that the caller must free.

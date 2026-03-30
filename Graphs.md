# Graphs

Read this page when the graph itself is a first-class object in your program and you want one API for structure, traversal, shortest paths, spanning trees, and topological work.

## Construct the Right Graph First

The constructor is:

```c
graph *create_graph(graph_type type, graph_representation rep);
```

`type` chooses directed or undirected semantics. `rep` chooses adjacency lists or an adjacency matrix.

Use `GRAPH_ADJACENCY_LIST` when the graph is sparse or traversal-heavy.

Use `GRAPH_ADJACENCY_MATRIX` when direct edge lookup matters more than edge-count scaling, or when dense-graph work is the point.

## Graph Model

Vertices are identified by non-negative `int` ids.

`graph_add_vertex` adds one vertex explicitly.

`graph_add_edge` also creates missing endpoint vertices implicitly. If the edge list is your source of truth, you can build the graph by adding edges only.

Edge weights are `double`. Missing edges are represented internally by `GRAPH_NO_EDGE`, which is `INFINITY` in the current source.

## Structural API

| Operation | Meaning |
| --- | --- |
| `graph_add_vertex` | adds one vertex if the id is non-negative and not already present |
| `graph_add_edge` | adds one weighted edge and, for undirected graphs, the symmetric edge |
| `graph_remove_edge` | removes the edge and, for undirected graphs, the symmetric edge |
| `graph_has_edge` | returns whether an edge exists |
| `graph_get_neighbors` | returns a new list container of neighbor vertex ids |
| `graph_vertex_count` | returns the number of present vertices |
| `graph_has_vertex` | returns whether a vertex id is present |
| `graph_get_edge_weight` | returns the stored weight or `GRAPH_NO_EDGE` |

`graph_get_neighbors` returns a list container even when the vertex is missing. In that case the list is empty.

## Traversal and Topology

| Function | Result shape | Notes |
| --- | --- | --- |
| `graph_bfs` | list of vertex ids | invalid start vertex returns an empty list |
| `graph_dfs_iterative` | list of vertex ids | invalid start vertex returns an empty list |
| `graph_dfs_recursive` | list of vertex ids | invalid start vertex returns an empty list |
| `graph_topological_sort` | list of vertex ids or `NULL` | returns `NULL` on cyclic directed graphs |
| `graph_connected_components` | outer list of inner vertex-id lists | use for undirected connectivity |
| `graph_strongly_connected_components` | outer list of inner vertex-id lists | for directed graphs |
| `graph_has_cycle` | `bool` | detects cycles under the graph type |

Traversal result lists contain graph-owned `int *` vertex-id pointers. Free the list container. Do not free the integers inside it.

## Shortest Paths

| Function | Return contract | Caller cleanup |
| --- | --- | --- |
| `graph_dijkstra` | returns `1` on success, `0` on failure | destroy the returned `vector` |
| `graph_bellman_ford` | returns `1` on success, `0` on failure or reachable negative cycle | destroy the returned `vector` if one is produced |
| `graph_floyd_warshall` | returns `matrix *` or `NULL` | destroy the returned `matrix` |

The shortest-path functions size the returned distance storage to the graph vertex capacity, not only to the count of present vertices. Missing or unreachable vertices therefore still occupy slots in the result.

## Minimum Spanning Trees

`graph_mst_prim` and `graph_mst_kruskal` are for undirected graphs. On directed graphs they return `NULL`.

`graph_mst_prim` accepts a start vertex, but if that vertex is invalid it falls back to the first present vertex.

Both functions return a list of heap-allocated `graph_weighted_edge *` records. You must free each edge and then free the list container.

## Representation Diagram

```mermaid
flowchart LR
    G[graph] --> T{graph_type}
    T --> D[GRAPH_DIRECTED]
    T --> U[GRAPH_UNDIRECTED]
    G --> R{graph_representation}
    R --> AL[GRAPH_ADJACENCY_LIST]
    R --> AM[GRAPH_ADJACENCY_MATRIX]
```

## Example

```c
#include "graph.h"

int main(void) {
    graph *g = create_graph(GRAPH_DIRECTED, GRAPH_ADJACENCY_LIST);
    vector *dist = NULL;

    graph_add_edge(g, 0, 1, 1.0);
    graph_add_edge(g, 1, 2, 2.0);
    graph_dijkstra(g, 0, &dist);

    double d = dist ? dist->data[2] : -1.0;
    if (dist) {
        dist->destroy(dist);
    }
    graph_free(g);
    return d == 3.0 ? 0 : 1;
}
```

## Ownership and Cleanup

Destroy the graph with `graph_free`.

Destroy neighbor lists, traversal lists, component lists, SCC lists, MST edge lists, Floyd-Warshall matrices, and distance vectors on the caller side.

The graph object frees its own adjacency storage and its own vertex-id pointers.

## Read Next

If the graph choice is clear and the next problem is a queue, heap, or matrix used around the graph code, move to [[Queues-and-Stacks|Queues and Stacks]], [[Heaps-and-Priority-Queues|Heaps and Priority Queues]], or [[Matrix-and-Vector|Matrix and Vector]].

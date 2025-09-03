# Graph Toolkit (C++17)

A compact, teachable graph toolkit implementing core graph algorithms with a clean CLI.

## Features
- Traversals: **BFS**, **DFS** (recursive & iterative)
- Shortest paths: **Unweighted (BFS)**, **Dijkstra** (non-negative weights)
- **Connected Components** (undirected)
- **Cycle Detection** (directed/undirected)
- **Topological Sort** (Kahn)
- **Bipartite Check** (undirected)
- Load graphs from **edge list** files: `u v [w]`
- Directed / undirected, weighted / unweighted
- Stable, readable traversal order (sorted adjacency)

## Build

```bash
mkdir -p build && cd build
cmake ..
cmake --build . --config Release
./graph_toolkit
```

## File Format

- Each non-comment line: `u v [w]`
- 0-indexed vertices recommended
- If `weighted=0`, weight is ignored (defaults to 1)

Examples in `data/`:
- `sample_unweighted.txt` → load with `directed=0, weighted=0`
- `sample_weighted.txt` → load with `directed=1, weighted=1`

## Complexity

- **BFS/DFS/CC/Topo**: Time `O(V + E)`, Space `O(V)`
- **Unweighted SSSP (BFS)**: Time `O(V + E)`, Space `O(V)`
- **Dijkstra**: Time `O((V + E) log V)`, Space `O(V)`

## Notes
- Dijkstra expects **non-negative weights**.
- Topological sort applies to **DAGs** (directed acyclic graphs).
- Bipartite check is defined for **undirected** graphs.

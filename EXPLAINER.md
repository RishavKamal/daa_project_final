# Smart Task & Study Planner: DSA Complexity & Analysis EXPLAINER

This document provides a comprehensive breakdown of the core Data Structures & Algorithms utilized in the project. It explicitly details the Time and Space Complexities for the Viva examination requirements, and maps each feature to its corresponding algorithmic implementation.

---

## 1. Graph Structure
The core underlying data structure is a **Directed Acyclic Graph (DAG)** implemented from scratch. No external graph libraries (like D3-graph, Vis.js, etc.) were used for logic.

- **Adjacency List (Map):** Used to efficiently map a `nodeId` (string) to an array of dependent `nodeId`s (strings).
- **In-degree Map:** Tracks the number of incoming edges for each node natively. This allows $O(1)$ lookup for dependency satisfaction when providing Smart Recommendations.
- **Node Map:** Stores metadata $O(1)$ such as title, priority, and status.

---

## 2. Mandatory DSA Implementations

### A. Topological Sort (Kahn’s Algorithm)
Used internally as the backbone for finding the longest path (DP) and creating proper layer-by-layer Graph Traversal visualizations.
- **Algorithm:** Kahn's Algorithm using a custom Queue class. We push all nodes with $Indegree = 0$ into a Queue, pop them out into a result array, and decrement the indegree of all neighbors. If a neighbor reaches $0$, it is enqueued.
- **Time Complexity:** $O(V + E)$ — Every vertex (node) is enqueued/dequeued exactly once, and every edge is evaluated once.
- **Space Complexity:** $O(V)$ — To store the `Queue`, the `res` array, and the localized copy of the `in-degree` map.

### B. Cycle Detection (DFS)
To prevent cyclic dependencies (e.g., A -> B -> C -> A), preventing users from locking tasks infinitely.
- **Algorithm:** Modified Depth First Search (DFS). Uses a persistent `visited` Set to track fully processed nodes and a localized `recursionStack` Set to track the current DFS execution path.
- **Time Complexity:** $O(V + E)$ — Standard DFS bound.
- **Space Complexity:** $O(V)$ — Max depth of the recursion stack in the worst-case scenario (a long linear chain), plus the Sets memory.

### C. BFS Traversal (What-if Simulation)
When the user clicks on a node in the UI, they can visualize a "What-if" simulation to see what downstream tasks are affected.
- **Algorithm:** Breadth First Search using a Custom Queue. It enqueues the selected task and cascades through its adjacency list to find all reachable downstream paths.
- **Time Complexity:** $O(V + E)$ — To exhaustively find all connected child vertices.
- **Space Complexity:** $O(V)$ — Memory for the Queue and `visited` Set.

---

## 3. Advanced DSA Features

### Critical Path (Longest Path in DAG using DP)
Finding the most important Task Chain. Highlights the longest unbroken chain of tasks required (in red on the UI).
- **Algorithm:** Dynamic Programming combined with Topological Ordering.
  1. Computes the valid Topological Order in $O(V + E)$.
  2. Initializes `dist` (longest distance) to 0 for all nodes.
  3. Iterates through the topological order. For each node `u`, iterates through its neighbors `v` and inherently updates the DP state: `if (dist[v] < dist[u] + 1) { dist[v] = dist[u] + 1; parent[v] = u; }`
  4. Backtracks using a `parent` Map from the node with the absolute maximum `dist`.
- **Time Complexity:** $O(V + E)$ — Relies entirely on iterating Topological order and evaluating all edges exactly once.
- **Space Complexity:** $O(V)$ — Requires space for `topo_order`, `dist` map, and `path` array.

### Smart Recommendation Engine
Always runs in order to suggest the BEST next actionable task.
- **Algorithm:** Extract all nodes securely maintaining an $indegree = 0$ with `status != completed`.
- **Ranking Scheme:** 
  It utilizes a standard array `.sort()` function mapping Priority Strings to weights (`High: 3, Medium: 2, Low: 1`).
  If weights are tied, it ranks by **Outdegree** (`adjacencyList.get(n).length`), prioritizing tasks that unlock the most downstream tasks.
- **Space & Time:** $O(V \log V)$ for sorting, requiring $O(V)$ space.

### Custom Undo/Redo Engine (Stack)
- **Algorithm:** Utilizes two isolated instances of our custom `Stack.js`.
- Maintains deep serialized copies (`clones()`) of `adjacencyList`, `indegree`, and `nodes` maps inside the `undo` Stack.
- Time to push/pop from Stack is $O(1)$, but $O(V + E)$ space penalty is incured to serialize each state.

---

## Output Requirements Checklist

1. **Graph Class (core)** -> Implemented natively in `/src/dsa/Graph.js`.
2. **Queue Class (custom)** -> Implemented natively in `/src/dsa/Queue.js` using pointers.
3. **Stack Class (custom)** -> Implemented natively in `/src/dsa/Stack.js`.
4. **Topological Sort** -> Present in `Graph.js` via `topologicalSort()`.
5. **DFS Cycle Detection** -> Present in `Graph.js` via `hasCycle()`.
6. **BFS Traversal** -> Present in `Graph.js` via `getAffectedTasks()`.
7. **Longest Path in DAG (DP)** -> Present in `Graph.js` via `getCriticalPath()`.
8. **React Integration** -> Beautifully implemented using functional hooks/effects (`useTaskGraph.js`) connected to custom Ant Design components with a dark glassmorphism gradient UI.

Good luck with your Viva/Examinations!

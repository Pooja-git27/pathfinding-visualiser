# Pathfinding Visualiser

An interactive browser-based tool that visualises how graph traversal algorithms explore a grid and find the shortest path between two points — built with zero dependencies using the HTML5 Canvas API.

**[Live Demo →](https://Pooja-git27.github.io/pathfinding-visualiser/pathfinding_visualiser.html)**

---

## Algorithms

| Algorithm | Guarantees Shortest Path | Notes |
|---|---|---|
| Dijkstra's | Yes | Explores uniformly in all directions |
| A* Search | Yes | Uses Manhattan distance heuristic to guide search |
| BFS | Yes | Optimal on unweighted graphs |
| DFS | No | Fast but non-optimal; good for maze exploration |

## Features

- Draw walls by clicking and dragging on the grid
- Drag start and end nodes to any position
- Watch each algorithm explore the grid in real time
- Animated path trace once the destination is reached
- Random maze generation
- Live stats: nodes visited, path length, execution time

## Tech Stack

- **HTML5 Canvas API** — all rendering is done via 2D canvas draw calls, no DOM manipulation per cell
- **Vanilla JavaScript (ES6+)** — async/await for animation, closures for state, no frameworks or libraries
- **CSS custom properties** — theming and layout via CSS variables
- **GitHub Pages** — deployed as a static single-file web app

## How It Works

The grid is a 38×22 matrix of integer cell states (`EMPTY`, `WALL`, `START`, `END`, `VISITED`, `PATH`). Each algorithm runs asynchronously, updating cell states and calling `draw()` after each step with a `sleep()` delay to animate the traversal.

- **Dijkstra's** uses a min-priority queue sorted by cumulative distance
- **A\*** adds a Manhattan distance heuristic (`|Δr| + |Δc|`) to the priority score, focusing the search toward the goal
- **BFS** uses a FIFO queue — guarantees shortest path on unweighted grids
- **DFS** uses a stack — explores deeply before backtracking, does not guarantee shortest path

Once the end node is reached, `tracePath()` reconstructs the optimal route by walking back through the `prev` map and animating the final path in amber.

## Running Locally

No build step required. Just open the file:

```bash
git clone https://github.com/Pooja-git27/pathfinding-visualiser.git
cd pathfinding-visualiser
open pathfinding_visualiser.html
```

## What I Learned

- How heuristic functions affect search efficiency — A* visited significantly fewer nodes than Dijkstra's on open grids
- The tradeoff between completeness and optimality in DFS
- Managing async animation loops without blocking the main thread
- Rendering performance considerations when redrawing a canvas 60+ times per second

---

Made by [pooja](https://github.com/Pooja-git27)

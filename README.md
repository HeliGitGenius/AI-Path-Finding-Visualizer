# AI Pathfinding Visualizer

See how BFS, Dijkstra's algorithm and A* search their way through a maze, one cell at a time.

**[Open the live demo](https://heligitgenius.github.io/AI-Path-Finding-Visualizer/)**

![A* finding a path from the green start cell to the red end cell](docs/screenshot.jpg)

Blue cells were explored and yellow is the final path. In this run, A* found a 47-cell path after exploring 164 cells of a 25x25 grid.

## Features

- Three algorithms: BFS, Dijkstra and A*, with Manhattan or Euclidean distance for A*
- Draw walls by dragging, or generate a random maze or random obstacles
- Three grid sizes (15x15, 25x25, 35x35) and four animation speeds
- Path length, cells explored and running time for every run
- A short explanation of each algorithm with its complexity, strengths and weaknesses

## How to use it

| Action | Result |
|---|---|
| Left click or drag | Draw or remove walls |
| Right click | Move the start cell |
| Ctrl + click | Move the end cell |
| Start Visualization | Run the selected algorithm |

To compare algorithms, run one, press **Clear Path**, choose another and run it on the same maze.

## The algorithms

| Algorithm | How it explores | Time | Shortest path? |
|---|---|---|---|
| BFS | Level by level, equally in all directions | O(V + E) | Yes, when every step costs the same |
| Dijkstra | Cheapest known cell first | O((V + E) log V) with a heap | Yes, for non-negative costs |
| A* | Cheapest known cost plus estimated distance to the goal | Depends on the heuristic | Yes, if the heuristic never overestimates |

Every step costs the same on this grid, so BFS and Dijkstra explore in a similar way. A* usually explores fewer cells because the heuristic points it towards the goal.

## Run it locally

There is nothing to install or build.

```bash
git clone https://github.com/HeliGitGenius/AI-Path-Finding-Visualizer.git
cd AI-Path-Finding-Visualizer
```

Then open `index.html` in a browser.

## Built with

HTML, CSS and plain JavaScript, with the grid drawn on a canvas.

## License

[MIT](LICENSE)

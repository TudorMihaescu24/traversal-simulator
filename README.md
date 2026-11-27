# Traversal Simulator

A Pygame visualizer for three grid pathfinding algorithms: breadth-first search, depth-first search and A*. You draw walls or generate a random maze, pick the start and finish, and watch each algorithm expand cells until it finds a path.

![A* and BFS on the same kind of generated maze](docs/screenshots/astar-bfs.png)

A* (left) and BFS (right) on a generated 25 × 25 maze. Dark green cells were visited, and blue cells are the final path.

## Features

- Separate scenes for BFS, DFS and A*, chosen from the main menu.
- Animated search: cells change color as they are queued, visited, and finally marked as part of the path.
- Random maze generator based on a randomized depth-first carve.
- Three grid sizes, switchable from the toolbar.
- A reset button that clears the grid without leaving the scene.

## Controls

| Input | Action |
|---|---|
| Left click / drag | Place walls |
| Right click / drag | Remove walls |
| Ctrl + left click | Move the start cell |
| Ctrl + right click | Move the finish cell |
| Toolbar | Start, Reset, Generate maze, Change size, Back to menu |

## Running it

Requires Python 3.10+ (the code uses `match` statements).

```bash
pip install pygame
python main.py
```

## Code layout

```
main.py     game loop and scene switching
menu.py     main menu
layout.py   shared scene layout: toolbar, grid input handling
grid.py     grid state and drawing
maze.py     random maze generation
bfs.py, dfs.py, astar.py   the three algorithms
config.py   colors, sizes, cell states
```

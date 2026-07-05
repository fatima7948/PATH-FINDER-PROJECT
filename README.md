# Pathfinding Visualizer

A grid-based Pathfinding Visualizer built with Python and Tkinter. It lets you compare
Uninformed and Informed search algorithms (BFS, UCS, GBFS, A*) on a customizable grid,
with obstacles, random maze generation, and real-time visualization of the search process.

## Features

- **Dynamic Grid Sizing** – enter any number of rows and columns and build a new grid.
- **Start & Goal Selection** – click on the grid to place the Start node and Goal node.
- **Manual Obstacle Placement** – click cells to add or remove walls.
- **Random Maze Generation** – generate a maze with a user-defined wall density (%).
- **Four Search Algorithms**:
  - Breadth-First Search (BFS)
  - Uniform-Cost Search (UCS)
  - Greedy Best-First Search (GBFS)
  - A* Search
- **Two Heuristics** (used by GBFS and A*):
  - Manhattan Distance
  - Euclidean Distance
- **Visualization**:
  - Yellow – nodes currently in the frontier
  - Blue – expanded/visited nodes
  - Green – final path from Start to Goal
  - Orange – Start node
  - Red – Goal node
- **Metrics Dashboard** – shows Nodes Expanded, Path Cost, and Execution Time (ms)
  after every run.

## Requirements

- Python 3.x
- Tkinter (comes pre-installed with most Python installations)

No external libraries are required.

## How to Run

1. Save the file as `pathfinding_visualizer.py`.
2. Open a terminal in the same folder as the file.
3. Run:
   ```
   python pathfinding_visualizer.py
   ```
4. A window will open with the grid and controls.

## How to Use

1. **Create Grid** – enter the number of rows and columns, then click **Create Grid**.
2. **Set Start** – click the button, then click a cell on the grid to place the Start node.
3. **Set Goal** – click the button, then click a cell on the grid to place the Goal node.
4. **Wall Mode** – click the button, then click cells to add/remove walls.
5. **Random Maze** – enter a density percentage (e.g. 30) and click **Random Maze**.
6. **Clear Grid** – resets the whole grid (removes walls, start, and goal).
7. Choose an **Algorithm** (BFS, UCS, GBFS, A*).
8. Choose a **Heuristic** (Manhattan or Euclidean) — only used by GBFS and A*.
9. Click **Run Search** to start the visualization.
10. After the search finishes, check the metrics at the bottom of the window:
    - Nodes Expanded
    - Path Cost
    - Time (ms)

## Project Structure

```
pathfinding_visualizer.py   # main and only file - contains search algorithms + GUI
README.md                   # this file
```

## Algorithms Explained (Short Summary)

- **BFS** – explores the grid level by level. Guarantees the shortest path in terms of
  number of steps, since all moves have equal cost.
- **UCS** – expands the node with the lowest path cost so far. With equal edge costs,
  it behaves similarly to BFS.
- **GBFS** – expands the node that looks closest to the goal using only the heuristic
  value `h(n)`. Fast, but does not guarantee the shortest path.
- **A\*** – expands the node with the lowest `f(n) = g(n) + h(n)`, combining the actual
  cost so far with the heuristic estimate. Guarantees the shortest path when the
  heuristic never overestimates the true distance.

## Notes

- All four algorithms move in 4 directions (up, down, left, right) — no diagonal moves.
- Each move has a cost of 1.
- If no path exists between Start and Goal, a message box will notify you.

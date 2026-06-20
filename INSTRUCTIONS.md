# Robot Path Planning Simulator

A C++ application that simulates a robot navigating a 2D grid environment and finding the shortest path from a starting position to a goal while avoiding obstacles.

---

# Problem Statement

Autonomous robots must navigate through environments containing obstacles while efficiently reaching a destination. The objective of this project is to develop a path-planning simulator that models this problem using a grid-based environment.

The program should load a map from a text file, identify the robot's starting position and destination, and compute a valid path using pathfinding algorithms. The resulting path should be visualized in the console and accompanied by performance statistics.

This project focuses on object-oriented design and algorithm implementation using modern C++.

---

# Objectives

The application must:

* Load a grid map from a text file.
* Detect the robot's starting position.
* Detect the destination position.
* Identify obstacles and traversable cells.
* Compute the shortest available path.
* Display the discovered path.
* Report performance metrics.

---

# Environment Representation

The environment is represented as a rectangular grid.

## Symbols

| Symbol | Meaning                |
| ------ | ---------------------- |
| S      | Start Position         |
| G      | Goal Position          |
| X      | Obstacle               |
| .      | Empty Traversable Cell |

Example:

```text
S....
.XX..
.....
X.X..
....G
```

---

# Functional Requirements

## FR-1: Load Map

The program shall load a map from a text file.

Example:

```text
S....
.XX..
.....
X.X..
....G
```

Validation requirements:

* Map must contain exactly one `S`.
* Map must contain exactly one `G`.
* All rows must have equal length.
* Invalid maps should generate descriptive error messages.

---

## FR-2: Display Environment

The program shall print the loaded environment to the console.

Example:

```text
S....
.XX..
.....
X.X..
....G
```

---

## FR-3: Path Planning

The program shall compute a path from `S` to `G`.

Movement is restricted to:

* Up
* Down
* Left
* Right

Diagonal movement is not allowed.

The generated path must avoid obstacles.

---

## FR-4: BFS Algorithm

Implement Breadth-First Search (BFS).

Requirements:

* Explore the environment level-by-level.
* Return the shortest path in terms of number of steps.
* Reconstruct the path from goal to start.

---

## FR-5: A* Algorithm

Implement A* Search.

Requirements:

* Use Manhattan Distance as the heuristic.

Formula:

```text
h = |x1 - x2| + |y1 - y2|
```

Evaluation function:

```text
f = g + h
```

Where:

* g = distance traveled from start
* h = estimated distance to goal

The implementation should return the optimal path.

---

## FR-6: Path Visualization

After computing a path, display the solution.

Example:

```text
S***.
.XX*.
...*.
X.X*.
...*G
```

Where:

```text
* = Path Cell
```

The original map symbols must remain visible.

---

## FR-7: No Solution Handling

If no valid path exists, the program shall display:

```text
No path found.
```

Example:

```text
SXXXX
XXXXX
XXXXG
```

---

## FR-8: Statistics

The application shall report:

* Algorithm Used
* Path Length
* Number of Visited Nodes
* Execution Time

Example:

```text
Algorithm: A*
Path Length: 12
Visited Nodes: 31
Execution Time: 0.34 ms
```

---

# Non-Functional Requirements

## NFR-1: Object-Oriented Design

The application must demonstrate:

* Encapsulation
* Inheritance
* Polymorphism
* Composition

---

## NFR-2: Modern C++

Use:

* C++17 or newer
* STL Containers
* Smart Pointers where appropriate
* Exception Handling

---

## NFR-3: Extensibility

The design should allow future addition of:

* Dijkstra's Algorithm
* Weighted Terrain
* Multiple Robots
* GUI Visualization

without major modifications.

---

# Suggested Class Structure

## Node

Represents a single grid cell.

Responsibilities:

* Store row and column.
* Store obstacle status.

---

## Grid

Represents the environment.

Responsibilities:

* Load map files.
* Store cells.
* Validate map data.
* Display maps.

---

## Robot

Represents the robot.

Responsibilities:

* Store current position.
* Store start position.

---

## PathPlanner (Abstract Base Class)

Responsibilities:

* Define common pathfinding interface.

Method:

```cpp
virtual std::vector<Node> findPath() = 0;
```

---

## BFSPlanner

Derived from PathPlanner.

Responsibilities:

* Implement Breadth-First Search.

---

## AStarPlanner

Derived from PathPlanner.

Responsibilities:

* Implement A* Search.

---

## Simulation

Responsibilities:

* Coordinate program execution.
* Load map.
* Select algorithm.
* Run planner.
* Display results.

---

# Example Execution

Input:

```text
S....
.XX..
.....
X.X..
....G
```

Output:

```text
Map Loaded

S....
.XX..
.....
X.X..
....G

Path Found

S***.
.XX*.
...*.
X.X*.
...*G

Algorithm: BFS
Path Length: 8
Visited Nodes: 17
Execution Time: 0.21 ms
```

---

# Future Enhancements

* Dijkstra's Algorithm
* Weighted Terrain Costs
* Multiple Robots
* Dynamic Obstacles
* GUI Visualization using SFML
* Path Animation
* Map Editor

---

# Success Criteria

The project is considered complete when:

1. Maps can be loaded from files.
2. BFS successfully finds shortest paths.
3. A* successfully finds shortest paths.
4. Paths are visualized in the console.
5. Statistics are generated.
6. The codebase follows object-oriented design principles.
7. The project builds and runs successfully using a standard C++ compiler.

# Sudoku Solver & Visualizer

An interactive desktop application for solving and visualizing 9x9 Sudoku puzzles using **Depth-First Search (DFS) Backtracking**. Built with **modern C++** and the **Qt Framework**, the project demonstrates clean object-oriented architecture, the Qt Signal-and-Slot paradigm, custom GUI item delegation, and real-time algorithmic state-space exploration.

Developed by **Christian Ferrario** as an algorithmic demonstration and GUI engineering project.

---

## Key Features

- **Interactive 9x9 Grid Interface:** Input custom puzzles directly into a formatted 9x9 board with automated validation of initial digit placements.
- **Algorithmic State Visualizer:** Scrub through every step of the decision tree using **Next** and **Previous** navigation controls, or toggle the automated playback mode to observe solving in real time.
- **Full History Trajectory:** Every recursive trial and backtrack event is captured in memory, allowing bidirectional stepping through the solver's search tree without recomputing states.
- **Custom Grid Delegation:** Implements a custom `QStyledItemDelegate` (`sudokudelegate.cpp`) to handle 3x3 block visual separation, dynamic highlighting of active candidate cells, and validated digit entry.
- **Instant Feasibility Check:** Immediately detects invalid puzzle configurations violating row, column, or 3x3 sub-grid uniqueness invariants before execution.

---

## Algorithmic Architecture

```mermaid
flowchart TD
    START(["Start with 9x9 Grid"]) --> FIND["Find Next Empty Cell (r, c)"]
    FIND -- "All Cells Filled" --> SOLVED(["Puzzle Solved!"])
    FIND -- "Cell Found" --> LOOP["Try Candidate Digit d ∈ [1..9]"]
    
    LOOP --> VALID{"Is d Valid in Row, Col & 3x3 Box?"}
    VALID -- Yes --> PLACE["Place d at (r, c)<br/>Record Step in History"]
    PLACE --> RECURSE["Recursive Call: Solve Next Cell"]
    
    RECURSE -- Success --> SOLVED
    RECURSE -- Dead End --> BACKTRACK["Clear Cell (r, c) = 0<br/>Record Backtrack Event"]
    
    VALID -- No --> NEXT_D{"More Digits?"}
    BACKTRACK --> NEXT_D
    
    NEXT_D -- Yes --> LOOP
    NEXT_D -- No --> FAIL(["Return Unsolvable / Backtrack"])
```

The core solver uses a deterministic **Depth-First Search (DFS) Backtracking** algorithm:
1. **Selection:** Identifies the first unassigned cell $(r, c)$.
2. **Constraint Verification:** Evaluates candidate digits $d \in \{1, \dots, 9\}$ against standard Sudoku constraints:
   - Row uniqueness: $\forall j \ne c, M_{r, j} \ne d$
   - Column uniqueness: $\forall i \ne r, M_{i, c} \ne d$
   - 3x3 Block uniqueness: $\forall (i, j) \in \text{Box}(r, c), M_{i, j} \ne d$
3. **Exploration & Snapshot:** If valid, assigns $M_{r, c} = d$, appends a snapshot of the grid state to the visual playback queue, and recurses.
4. **Backtracking:** If subsequent recursive calls fail to find a valid configuration, resets $M_{r, c} = 0$, logs the backtrack event, and tries the next candidate.

---

## Technical Stack & Architecture

- **Language:** C++17.
- **GUI Framework:** Qt (compatible with Qt 5.15+ and Qt 6.x).
- **Core Components:**
  - `MainWindow`: Orchestrates the main window layout, menu actions, playback controls, and solver thread coordination.
  - `SudokuDelegate`: Custom `QStyledItemDelegate` rendering distinct borders for 3x3 sub-grids and custom digit typography.
  - `SudokuSolver.pro`: Standard `qmake` project specification.

---

## Getting Started

### Prerequisites

- A modern C++ compiler (GCC `>= 9`, Clang `>= 10`, or MSVC 2019+).
- **Qt Framework** (Qt 5 or Qt 6 with `Qt5Widgets` / `Qt6Widgets`).
- `qmake` and `make` (or `ninja` / `cmake`).

On Ubuntu/Debian (or WSL), you can install the required Qt 5 development packages with:

```bash
sudo apt update && sudo apt install -y qtbase5-dev qt5-qmake build-essential
```

### Building from Source

1. **Clone the repository:**
   ```bash
   git clone https://github.com/FerrarioChristian/sudoku-solver.git
   cd sudoku-solver
   ```

2. **Navigate to the source directory:**
   ```bash
   cd SudokuSolver
   ```

3. **Generate the Makefile with qmake:**
   ```bash
   qmake SudokuSolver.pro
   ```

4. **Compile the binary:**
   ```bash
   make
   ```

5. **Run the application:**
   - **Linux / macOS:**
     ```bash
     ./SudokuSolver
     ```
   - **Windows:**
     ```cmd
     release\SudokuSolver.exe
     ```

---

## Status & Disclaimer

> [!NOTE]
> **Educational Project — Completed.**
> Developed to demonstrate algorithmic state-space search algorithms and clean Qt GUI patterns. Preserved for educational and technical portfolio reference.

---

## License

This project is licensed under the [MIT License](LICENSE).

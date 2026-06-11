# Sorting Algorithm Visualizer with Performance Comparison and DFS Topological Sort

An interactive, browser-based algorithm visualizer developed as a personal portfolio project by **Ayush Jaiswal**. It visualizes sorting and graph traversal algorithms, offering microsecond-precision speed benchmarking, theoretical complexity analysis, and recursive path state tracking.

The project features a sleek, dark-themed interface built using HTML5, CSS3, and ES6+ JavaScript, with no installation or configuration required.

## 🚀 Live Demo & How to Run
Since the application runs entirely on the client-side, you don't need any server setup:
1. Clone the repository:
   ```bash
   git clone https://github.com/Ayushjaiswal001/sorting-graph-visualizer.git
   ```
2. Navigate to the project directory.
3. Open `index.html` in any modern web browser (Chrome, Edge, Firefox, Safari).

---

## ✨ Features

### 📊 Array Sorting Visualizer
- Supports **Bubble Sort**, **Selection Sort**, **Merge Sort**, and **Quick Sort** (Lomuto Partition).
- Dynamic array sizing ($10$ to $100$ elements) and $5$ speed levels.
- Real-time color-coded state indicators:
  - 🟡 **Yellow**: Comparisons
  - 💗 **Pink**: Swaps/Writes
  - 🟠 **Orange**: Pivot element
  - 🟢 **Green**: Sorted elements
- Real-time statistics counters for Comparisons, Swaps, and Elapsed Time.
- Supports **Pause**, **Resume**, and **Stop** controls.

### 🕸️ DFS Topological Sort (Graph Visualizer)
- Random Directed Acyclic Graph (DAG) generator using mathematically guaranteed acyclic coordinates.
- SVG rendering engine utilizing shortened vector lines and arrowheads centered at node borders.
- State progress tracker using the three-color DFS coloring model:
  - ⚪ **WHITE**: Unvisited nodes (`○`)
  - 🟡 **GREY**: Nodes in active recursion stack (`▷`)
  - 🟢 **BLACK**: Fully visited and finished nodes (`✓`)
- Live **DFS State Tracker** grid and reversed finish stack tape displaying the linear topological ordering.
- **Cycle Detection**: Toggling the **Allow Cycles** option forces a back-edge loop. Running the DFS detects the cycle, halts execution, highlights the cycle path in pulsing red, and raises a cycle alert banner.

### ⚡ Performance Comparison Dashboard
- **Speed Benchmark**: Synchronously clones the active array and runs all 4 sorting algorithms, tracking run times in microseconds using `performance.now()`. Displays horizontal comparative bar graphs.
- **Complexity Reference**: Matrix of Best, Average, Worst, and Space complexities.
- **Technical Properties**: Paradigm, stability, in-place behavior, and recursion indicator for each algorithm.
- **Overall Ratings**: Quality graphs scoring practical speeds, memory usage, implementation simplicity, and utility.

---

## ⚙️ Tech Stack & Implementation

- **Language**: HTML5, CSS3 (Vanilla), ES6+ JavaScript
- **Graph Renderer**: Inline SVG with custom arrowhead markers and coordinate offsets
- **State Management**: Asynchronous async/await sleep cycle with execution pause/resume states
- **Developer**: Ayush Jaiswal ([@Ayushjaiswal001](https://github.com/Ayushjaiswal001))
- **License**: MIT License

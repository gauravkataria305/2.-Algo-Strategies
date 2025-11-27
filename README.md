# Algorithmic Strategies Mini-Project

## Overview
A comprehensive exploration of four fundamental algorithmic strategies through hands-on implementation, performance profiling, and empirical analysis.

## Problems Solved

### Problem 1: TV Commercial Scheduling (Greedy Algorithm)
- **Algorithm:** Greedy Job Sequencing with Deadlines
- **Time Complexity:** O(n log n)
- **Key Insight:** Optimal greedy-choice property for revenue maximization
- **Performance:** Sub-millisecond for 500 items
- **Domain:** Media & Advertisement Planning

### Problem 2: 0/1 Knapsack (Dynamic Programming)
- **Algorithm:** Bottom-up Dynamic Programming
- **Time Complexity:** O(n × W) where W = capacity
- **Key Insight:** Optimal substructure enables DP solution
- **Performance:** ~307ms for 200 items with capacity 1220
- **Domain:** Budget Optimization & Resource Allocation

### Problem 3: Sudoku Solver (Backtracking)
- **Algorithm:** Backtracking with Constraint Satisfaction
- **Time Complexity:** O(9^m) where m = empty cells
- **Key Insight:** Early pruning makes exponential search feasible
- **Performance:** Variable (5-7ms for 50-55 empty cells)
- **Domain:** Constraint Satisfaction Problems

### Problem 4: Password Cracking (Brute-Force)
- **Algorithm:** Exhaustive Search
- **Time Complexity:** O(c^l) where c = charset, l = length
- **Key Insight:** Exponential growth makes brute-force impractical
- **Performance:** Fast for small password lengths, exponential scaling
- **Domain:** Cryptanalysis & Security

## Project Structure

```
algo_strategies/
├── algo_strategies_notebook.ipynb    # Main Jupyter notebook
├── requirements.txt                   # Python dependencies
├── images/                            # Generated visualizations
│   ├── problem1_analysis.png
│   ├── problem2_analysis.png
│   ├── problem3_analysis.png
│   ├── problem4_analysis.png
│   └── comparison_all_problems.png
├── venv/                              # Virtual environment
└── README.md                          # This file
```

## Setup & Installation

### Prerequisites
- Python 3.10+
- pip package manager

### Installation Steps

1. **Clone/Extract Project**
```
cd algo_strategies
```

2. **Create Virtual Environment**
```
python -m venv venv
venv\Scripts\activate  # Windows
# or
source venv/bin/activate  # macOS/Linux
```

3. **Install Dependencies**
```
pip install -r requirements.txt
```

4. **Launch Jupyter Notebook**
```
jupyter notebook
```

5. **Open the notebook**
- Navigate to `algo_strategies_notebook.ipynb`
- Run cells sequentially or all at once

## Key Findings

| Algorithm | Use Case | Complexity | Speed | Optimality |
|-----------|----------|-----------|-------|-----------|
| Greedy | Real-time scheduling | O(n log n) | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| DP | Offline planning | O(n×W) | ⭐⭐⭐☆☆ | ⭐⭐⭐⭐⭐ |
| Backtracking | Constraint satisfaction | O(9^m) | ⭐⭐⭐⭐☆ | ⭐⭐⭐⭐⭐ |
| Brute-Force | Small exhaustive search | O(c^l) | ⭐☆☆☆☆ | ⭐⭐⭐⭐⭐ |

## Learning Outcomes

After completing this project, you will understand:

1. ✅ When to use Greedy algorithms (optimal local choices)
2. ✅ How DP solves overlapping subproblems efficiently
3. ✅ Why Backtracking works for constraint satisfaction
4. ✅ Limitations of Brute-Force search
5. ✅ How to profile and visualize algorithm performance
6. ✅ Real-world applications of each strategy

## Technologies Used

- **Python 3.10** - Core language
- **Jupyter Notebook** - Interactive development
- **NumPy** - Numerical computing
- **Matplotlib** - Data visualization
- **memory-profiler** - Performance analysis
- **Git** - Version control

## Files Generated

All visualizations are saved to `images/` folder:
- `problem1_analysis.png` - Greedy algorithm performance
- `problem2_analysis.png` - Dynamic programming analysis
- `problem3_analysis.png` - Backtracking performance
- `problem4_analysis.png` - Brute-force exponential growth
- `comparison_all_problems.png` - Comprehensive comparison

## Performance Notes

### Execution Times (Empirical)
- Problem 1 (Greedy, n=500): < 1ms
- Problem 2 (DP, n=200): ~307ms
- Problem 3 (Backtracking, 55 empty): ~7ms
- Problem 4 (Brute-force, length=5): < 1ms (with small charset)

### Key Observations
1. Greedy dominates for large datasets
2. DP polynomial scaling is practical
3. Backtracking highly dependent on problem instance
4. Brute-force hits exponential wall quickly

## Future Enhancements

Possible extensions to this project:
- [ ] Add algorithm optimizations (constraint propagation for Sudoku)
- [ ] Implement memory profiling with @profile decorator
- [ ] Create interactive visualization dashboard
- [ ] Add approximation algorithms for NP-hard problems
- [ ] Benchmark against existing libraries (scipy, networkx)

## References & Further Reading

- "Introduction to Algorithms" - CLRS
- "Algorithm Design Manual" - Skiena
- "Algorithms Illuminated" - Roughgarden

## Author Notes

This project demonstrates the importance of choosing the right algorithmic strategy. While each algorithm has merit, their applicability varies dramatically based on problem structure and scale.

---

**Last Updated:** November 2025  
**Python Version:** 3.10.10  
**Status:** Complete ✅

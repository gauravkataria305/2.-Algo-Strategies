# Algorithmic Strategies - Quick Reference Guide

## Problem Selection Flowchart

```
START
  ↓
Can you use a greedy approach?
  ├─ YES → Does it have optimal substructure?
  │         ├─ YES → Use GREEDY ✅
  │         └─ NO → Try another approach
  │
  └─ NO → Do subproblems overlap?
           ├─ YES → Use DYNAMIC PROGRAMMING ✅
           ├─ NO → Can you prune search space?
           │       ├─ YES → Use BACKTRACKING ✅
           │       └─ NO → Use BRUTE-FORCE ⚠️
           └─ RECONSIDER PROBLEM FORMULATION
```

## Algorithm At-a-Glance

### 1. GREEDY ALGORITHM
```
Template:
  1. Sort by criteria
  2. Iterate through items
  3. Add if it satisfies constraints
  4. Return accumulated result

Best For: Scheduling, MST, Huffman coding
Avoid When: Global optimization needed
Example: TV Commercial Scheduling
```

### 2. DYNAMIC PROGRAMMING
```
Template:
  1. Define subproblems
  2. Build DP table bottom-up
  3. Fill using recurrence relation
  4. Backtrack to find solution

Best For: Overlapping subproblems
Avoid When: Memory is severely limited
Example: 0/1 Knapsack, LCS, Coin Change
```

### 3. BACKTRACKING
```
Template:
  1. Choose (pick an option)
  2. Explore (recursively solve)
  3. Unchoose (if failed, backtrack)
  4. Return when complete or impossible

Best For: Constraint satisfaction
Avoid When: Search space huge & unpruned
Example: Sudoku, N-Queens, Graph Coloring
```

### 4. BRUTE-FORCE
```
Template:
  1. Generate all possibilities
  2. Check each one
  3. Track the best/found
  4. Return result

Best For: Small input spaces, guarantees
Avoid When: Input grows exponentially
Example: Password cracking, Exhaustive search
```

## Complexity Cheat Sheet

| Complexity | n=10 | n=100 | n=1,000 | n=10,000 |
|-----------|------|-------|---------|----------|
| O(1) | 1 | 1 | 1 | 1 |
| O(log n) | 3 | 7 | 10 | 13 |
| O(n) | 10 | 100 | 1K | 10K |
| O(n log n) | 33 | 664 | 10K | 132K |
| O(n²) | 100 | 10K | 1M | 100M |
| O(n³) | 1K | 1M | 1B | 1T |
| O(2^n) | 1K | 1E30 | ✗ | ✗ |
| O(n!) | 3.6M | ✗ | ✗ | ✗ |

## Decision Matrix

Choose algorithm based on:

| Factor | Greedy | DP | Backtrack | Brute |
|--------|--------|----|-----------|----|
| Speed | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐ |
| Optimality | ⭐⭐⭐⭐⭐* | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| Generality | ⭐ | ⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| Scalability | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐ | ⭐ |
| Implementation | ⭐⭐⭐⭐⭐ | ⭐⭐⭐ | ⭐⭐⭐⭐ | ⭐⭐ |

*Greedy optimality depends on problem structure

## Implementation Patterns

### Greedy Pattern
```
def greedy_solution(items):
    items.sort(key=lambda x: x.priority)
    result = []
    for item in items:
        if is_valid(item, result):
            result.append(item)
    return result
```

### DP Pattern (Top-Down)
```
memo = {}
def dp(state):
    if state in memo:
        return memo[state]
    if base_case(state):
        return base_value
    memo[state] = max/min(dp(next_state) + cost)
    return memo[state]
```

### DP Pattern (Bottom-Up)
```
dp =  * (n + 1)
for i in range(1, n + 1):
    for prev in range(i):
        dp[i] = max(dp[i], dp[prev] + benefit(i, prev))
return dp[n]
```

### Backtracking Pattern
```
def solve(state):
    if is_goal(state):
        return state
    if is_invalid(state):
        return None
    
    for choice in get_choices(state):
        new_state = make_choice(state, choice)
        result = solve(new_state)
        if result:
            return result
    
    return None
```

### Brute-Force Pattern
```
from itertools import product, permutations, combinations

for candidate in product(charset, repeat=length):
    if check(candidate):
        return candidate

# Or with permutations/combinations for specific problems
for candidate in permutations(items):
    if evaluate(candidate) > best:
        best = candidate
```

## Common Pitfalls

| Algorithm | Pitfall | Solution |
|-----------|---------|----------|
| Greedy | Assumes local opt = global opt | Prove exchange argument |
| DP | Overlapping subproblems? | Add memoization |
| Backtracking | Search space too large | Add constraint propagation |
| Brute-Force | Exponential explosion | Use only for tiny inputs |

## Real-World Applications

### Greedy
- Dijkstra's shortest path
- Kruskal's minimum spanning tree
- Activity selection
- Huffman coding
- Fractional knapsack

### Dynamic Programming
- Longest Common Subsequence
- Edit Distance
- Coin Change
- Matrix Chain Multiplication
- Longest Increasing Subsequence

### Backtracking
- Sudoku, N-Queens
- Graph coloring
- Word search in grid
- Combination/permutation generation
- Maze solving

### Brute-Force
- Password cracking
- Subset generation
- Permutation enumeration
- Feasibility checking
- Small combinatorial problems

---

**Pro Tip:** When in doubt, start with brute-force to verify correctness, then optimize! 🚀
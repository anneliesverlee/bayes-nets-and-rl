# Project 1: Bayesian structure learning

Which network of dependencies best explains a dataset? For three datasets (8, 13 and 50 variables), the goal was the graph with the highest Bayesian score. I finished **16th of about 600 students** (15 people tied for first).

## Approach

**Small and medium** (`small.ipynb`, `medium.ipynb`)
- K2 with a random child order, followed by local search that adds, removes and flips edges, with 20 random restarts.
- Then an exact method. I scored every possible parent set and removed the ones a subset beats (1,024 to 140 options for small, 53,248 to 3,465 for medium). An integer program in Gurobi picks one parent set per node and rules out cycles by giving every node a position that must increase along each edge. This gives the provably best graph.

**Large** (`large.ipynb`)
- Scoring every parent set is impossible here (7 parents out of 49 alone gives about 86 million sets per node), so I combined search methods. Each step started from the previous one's graphs.

| Step | Score | Time |
|---|---|---|
| K2 + local search (fast NumPy score with a cache) | -459,035.12 | 8 s |
| Simulated annealing on 10 restart graphs | -452,322.18 | 1,903 s |
| Gurobi over the parent sets found so far | -449,095.24 | 3,392 s |
| Tabu search (no undoing the last 100 moves) | **-445,976.19** | 15 s |

## Final scores

| Dataset | Score |
|---|---|
| Small | -3,794.86 |
| Medium | -96,266.19 |
| Large | -445,976.19 |

## Running it

Python with pandas, NumPy and `gurobipy`. Gurobi needs a license; academic licenses are free.

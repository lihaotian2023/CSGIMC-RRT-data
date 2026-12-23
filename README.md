# CSGIMC-RRT* simulation results

[Map 1](Map_1.csv) · [Map 2](Map_2.csv) · [Map 3](Map_3.csv) · [Map 4](Map_4.csv)

Each CSV summarizes one terrain map from the CSGIMC-RRT* study. Each row represents 100 independent runs of one planner or ablation variant with a 3 s planning budget.

| Column | Meaning |
| --- | --- |
| `group` | Full CSGIMC-RRT* planner, baseline planner or ablation of CSGIMC-RRT* |
| `success_pct` | Percentage of runs that found a feasible path within 3 s |
| `mean_initial_m` | Mean length of the first feasible path in metres |
| `mean_first_ms` | Mean time to the first feasible path in milliseconds, including preprocessing |
| `mean_final_m` | Mean length of the best path at 3 s in metres |

Timing starts once both the point cloud map and the goal are available. Path lengths follow the vehicle centre in 3D.

The values come from the experimental setup and the table of mean results in the manuscript. For the three ablation variants, the manuscript reports success rates and median convergence curves. The three mean fields are blank because those means were not reported. The files contain aggregate results only.

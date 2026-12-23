# CSGIMC-RRT* simulation results

The four terrain maps each have 100 runs per planner or variant. The data cover CSGIMC-RRT*, four baseline planners and three ablations, for a total of 3,200 runs.

| Map | Summary | Individual runs | Convergence at 10 ms intervals |
| --- | --- | --- | --- |
| 1 | [Means](Map_1.csv) | [800 runs](Map_1_runs.csv) | [Curves](Map_1_curves.csv) |
| 2 | [Means](Map_2.csv) | [800 runs](Map_2_runs.csv) | [Curves](Map_2_curves.csv) |
| 3 | [Means](Map_3.csv) | [800 runs](Map_3_runs.csv) | [Curves](Map_3_curves.csv) |
| 4 | [Means](Map_4.csv) | [800 runs](Map_4_runs.csv) | [Curves](Map_4_curves.csv) |

## Measurements

Each run is identified by map, algorithm and random seed. Path lengths follow the vehicle centre in 3D. Times are measured in milliseconds on the recorded run clock, with no reset at the first solution.

| Run column | Summary column | Definition |
| --- | --- | --- |
| `initial_path_length_m` | `mean_initial_m` | Length at the first feasible solution, before any subsequent simplification |
| `first_solution_time_ms` | `mean_first_ms` | Timestamp of the first feasible solution relative to the logged run start |
| `best_path_length_m` | `mean_final_m` | Shortest accepted path by 3,000 ms, before any separate output processing |

The summaries report arithmetic means rounded to two decimal places. The 60 entries for the full planner and four baselines match the manuscript table. The ablation means were calculated from the individual runs. Each ablation changes one feature of CSGIMC-RRT* as indicated by its row label.

## Convergence

At each time point, a run contributes its shortest accepted path so far. Until the first feasible solution, its length is treated as positive infinity. A blank `best_length_median_m` means the median across all 100 runs is still infinite. The `solved_pct` column gives the percentage of runs with a feasible path by that time. Its value at 3,000 ms equals `success_pct` in the summary.

# CSGIMC-RRT* simulation and real robot data

*CSGIMC-RRT\*: Convex-Set-Guided Informed Mixture Sampling for RRT\*-Connect in Unstructured Environments*.

## Real robot experiments (Fig. 12)

The [real robot data](real_robot_experiments/) include 30 global planning runs and the velocity commands from one traversal in each environment. CSGIMC-RRT* was limited to 3,000 iterations per planning run.

| Experiment | Planning time and path length | TEB velocity commands |
| --- | --- | --- |
| 1 · Narrow concrete road | [30 runs](real_robot_experiments/Experiment_1_planning.csv) | [Fig. 12(a)](real_robot_experiments/Experiment_1_commands.csv) |
| 2 · Gullies and an unpaved slope | [30 runs](real_robot_experiments/Experiment_2_planning.csv) | [Fig. 12(b)](real_robot_experiments/Experiment_2_commands.csv) |

## Simulations (Table 2 and Figs. 8–10)

| Terrain | Mean results | Individual runs | Convergence curves |
| --- | --- | --- | --- |
| Map 1 | [Table](Map_1.csv) | [Runs](Map_1_runs.csv) | [Curves](Map_1_curves.csv) |
| Map 2 | [Table](Map_2.csv) | [Runs](Map_2_runs.csv) | [Curves](Map_2_curves.csv) |
| Map 3 | [Table](Map_3.csv) | [Runs](Map_3_runs.csv) | [Curves](Map_3_curves.csv) |
| Map 4 | [Table](Map_4.csv) | [Runs](Map_4_runs.csv) | [Curves](Map_4_curves.csv) |

Each planner or ablation variant was run 100 times per map with a 3,000 ms planning budget. Times are in milliseconds and 3D path lengths are in metres.

### Mean results and Fig. 8

For each of the five planners, Table 2 reports the mean initial path length, mean time to first solution and mean final path length. The values are rounded to two decimal places.

Group the records by `algorithm` and `run` within each map. For the five planners in Fig. 8, the first row of each run gives the initial path length (`best_length_m`) and time to first solution (`time_ms`). For CSGIMC-RRT*, this time includes construction of the initial convex cover. The last row gives the best path length at the planning deadline.

### Figs. 9 and 10

Fig. 9 compares the five planners. Fig. 10 compares CSGIMC-RRT* with the three ablation variants. Each run records the first solution and subsequent improvements.

The curves report the median and the 25th and 75th percentiles of the best path length over 100 runs. At each time, use the most recent path length in each run. Until a run finds a feasible path, its length is positive infinity. The median is shown once finite. The band between `q1_m` and `q3_m` is shown once both quartiles are finite.

# CSGIMC-RRT* simulation and real robot data

*CSGIMC-RRT\*: Convex-Set-Guided Informed Mixture Sampling for RRT\*-Connect in Unstructured Environments*.

## Real robot experiments (Fig. 12)

The [real robot experiments](real_robot_experiments/) include 30 global planning runs and one recorded robot traversal per environment. CSGIMC-RRT* was limited to 3,000 iterations per planning run.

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

The tables report mean initial path length, mean time to first solution and mean final path length for the five planners. The means are rounded to two decimal places.

In each runs file, group rows by `algorithm` and `run`. Each group starts with the first feasible path and records subsequent improvements in time order. The first row gives the two observations used in Fig. 8, `best_length_m` and `time_ms`. For CSGIMC-RRT*, time to first solution includes construction of the initial convex cover. The last row gives the shortest path length within the planning budget.

### Figs. 9 and 10

Fig. 9 compares the five planners. Fig. 10 compares CSGIMC-RRT* with the three ablation variants. Run numbers identify trials within each map and algorithm.

The curves files give the median and the 25th and 75th percentiles of the best path length across 100 runs. At each time, use the most recent observation in each run and treat the length as positive infinity before the first solution. Plot the median as a step function and shade the interval from `q1_m` to `q3_m`. The median starts when finite. Blank quartile fields mark times before both edges of the band are finite.

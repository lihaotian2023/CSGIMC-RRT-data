# Real robot experiments

In Experiment 1, the wheeled robot followed a narrow concrete road bordered by steep slopes and trenches. In Experiment 2, the route passed gullies and continued up an unpaved slope.

| Experiment | Planning records | Mean path length | Mean planning time | TEB velocity commands |
| --- | --- | --- | --- | --- |
| 1 · Fig. 12(a) | [30 runs](Experiment_1_planning.csv) | 48.9 m | 243 ms | [1,199 samples](Experiment_1_commands.csv) |
| 2 · Fig. 12(b) | [30 runs](Experiment_2_planning.csv) | 87.7 m | 256 ms | [2,057 samples](Experiment_2_commands.csv) |

## Global planning

Each row gives the planned path length in metres and the planning time in milliseconds for one run of CSGIMC-RRT*. The planning limit was 3,000 iterations per run. To reproduce the means in Fig. 12, average each column over all 30 rows for the corresponding environment. The files preserve the order and precision of the supplied records, including repeated values.

## Velocity commands

Each command file corresponds to the single robot traversal plotted for that environment. The planning tables and command logs have no shared run identifier. It contains elapsed time in seconds, the linear velocity command in m/s and the signed angular velocity command in rad/s. These are outputs of the TEB local planner. To reproduce the reported averages, take the arithmetic mean of the linear commands and the mean of the absolute angular commands.

Time starts at zero in each plotted interval. Experiment 1 uses the first 120 s of the log. For Experiment 2, alignment with the time axis and command transitions in Fig. 12(b) places the start at 90.695 s in the original log. The interval ends at 296.283 s. Both files retain the original sampling intervals and zero commands within the selected windows.

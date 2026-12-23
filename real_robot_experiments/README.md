# Real robot experiments

The wheeled robot followed global paths planned by CSGIMC-RRT* on a narrow concrete road in Experiment 1 and on a route past gullies and up an unpaved slope in Experiment 2.

| Experiment | Figure | TEB velocity commands | Global planning records |
| --- | --- | --- | --- |
| 1 | 12(a) | [1,199 samples](Experiment_1_commands.csv) | Not included |
| 2 | 12(b) | [2,057 samples](Experiment_2_commands.csv) | [20 of 30 runs](Experiment_2_planning.csv) |

## Global planning

The experimental protocol specified 30 planning runs per environment, each limited to 3,000 iterations. Each row of the planning file gives the planned path length in metres and planning time in milliseconds for one run. The 20 available records for Experiment 2 average 87.7 m and 256 ms at the precision shown in Fig. 12(b). This release does not contain the full set of 30 runs for either environment.

## Velocity commands

Each command file corresponds to one robot traversal. It contains elapsed time in seconds, the linear velocity command in m/s and the signed angular velocity command in rad/s. These are outputs of the TEB local planner. To reproduce the reported averages, take the arithmetic mean of the linear commands and the mean of the absolute angular commands.

Time starts at zero in each plotted interval. Experiment 1 uses the first 120 s of the log. For Experiment 2, alignment with the time axis and command transitions in Fig. 12(b) places the start at 90.695 s in the original log. The interval ends at 296.283 s. Both files retain the original sampling intervals and zero commands within the selected windows.

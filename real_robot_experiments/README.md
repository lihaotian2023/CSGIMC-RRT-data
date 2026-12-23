# Real robot experiments (Fig. 12)

| Experiment | Planning records | Mean path length | Mean planning time | TEB velocity commands |
| --- | --- | --- | --- | --- |
| 1 · Narrow concrete road, Fig. 12(a) | [30 runs](Experiment_1_planning.csv) | 48.9 m | 243 ms | [Linear and angular commands](Experiment_1_commands.csv) |
| 2 · Gullies and an unpaved slope, Fig. 12(b) | [30 runs](Experiment_2_planning.csv) | 87.7 m | 256 ms | [Linear and angular commands](Experiment_2_commands.csv) |

## Planning results

Each row gives the planned path length in metres and the planning time in milliseconds for one run of CSGIMC-RRT*. The planner was limited to 3,000 iterations per run. The means in Fig. 12 are the column averages over all 30 runs in each environment.

## Velocity commands

Each command file covers the traversal plotted in Fig. 12 for that environment. The three columns give elapsed time in seconds, the linear velocity command in m/s and the signed angular velocity command in rad/s. Time starts at zero in each plotted interval.

The commands are outputs of the TEB local planner. The reported statistics use the linear commands and the absolute values of the angular commands, including zero commands. The planning tables and command logs have no shared run identifier.

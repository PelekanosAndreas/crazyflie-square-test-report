# Crazyflie Command Rate Study

Experimental flight study evaluating how command frequency affects **Crazyflie flight reliability, trajectory tracking, altitude error, and repeatability**.

The study analyzed **65 recorded physical flights** across command rates from **10 to 100 Hz** to determine the lowest update rate that could consistently execute a commanded trajectory.

## Key Result

**40 Hz was identified as the lowest reliable command rate for the tested square trajectory.**

Flight completion improved significantly as command frequency increased:

| Command Rate | Completed Flights |
| ------------ | ----------------: |
| 10 Hz        |               0/5 |
| 20 Hz        |              6/10 |
| 30 Hz        |              6/10 |
| **40 Hz**    |         **10/10** |
| 45 Hz        |             10/10 |
| 50 Hz        |             10/10 |
| 100 Hz       |             10/10 |

Below 40 Hz, the Crazyflie could not consistently complete the commanded square trajectory. At 40 Hz and above, all recorded flights successfully completed the test.

## Objective

The goal of this study was to determine how frequently external control commands need to be sent to the Crazyflie for reliable trajectory execution.

Understanding this lower bound is useful for autonomous control systems because higher command frequencies require more frequent computation and communication. Identifying a practical minimum update rate provides a target for control algorithms and onboard policy inference while maintaining reliable flight behavior.

## Experimental Setup

The Crazyflie was commanded to repeatedly fly a square trajectory while the command frequency was varied between tests.

Seven command rates were evaluated:

* 10 Hz
* 20 Hz
* 30 Hz
* 40 Hz
* 45 Hz
* 50 Hz
* 100 Hz

Each flight recorded telemetry describing the commanded and measured motion of the drone.

The resulting data was used to evaluate both **flight completion** and **trajectory-tracking performance**.

## Evaluation Metrics

Flight performance was evaluated using:

* Square trajectory completion
* Horizontal target position error
* Cross-track error
* Altitude error
* Flight-path repeatability
* Vehicle tilt
* Recorded trajectory data

These metrics allowed command rates to be compared using more than simply whether the drone remained airborne.

## 40 Hz vs. 50 Hz

Because 40 Hz was the first command rate to achieve 100% completion, its tracking performance was compared directly with 50 Hz.

| Metric                 |   40 Hz |   50 Hz |
| ---------------------- | ------: | ------: |
| Completed Flights      |   10/10 |   10/10 |
| Horizontal Target RMSE | 6.76 cm | 6.62 cm |
| Cross-Track RMSE       | 1.54 cm | 1.35 cm |
| Altitude RMSE          | 4.38 cm | 4.29 cm |

The measured errors at 40 Hz and 50 Hz were very similar. Increasing the command frequency to 50 Hz produced only small improvements in the measured tracking errors.

This supported selecting **40 Hz as the lower reliable command-rate boundary** for the tested configuration.

## Flight Path Analysis

Recorded trajectories were overlaid with the commanded square path to visualize tracking behavior at each command frequency.

The flight-path comparison shows a clear change in reliability:

* **10 Hz:** No successful square completions
* **20–30 Hz:** Intermittent successful flights
* **40–100 Hz:** Consistent square completion

Trajectory overlays also make it possible to compare repeatability and deviations from the commanded path between individual flights.

## Interactive Report

The repository includes an interactive HTML report containing:

* Command-rate reliability comparison
* 40 Hz vs. 50 Hz analysis
* Completion-rate visualization
* Detailed test results
* Flight-path overlays
* Flight replay
* Individual run details

The report provides the complete visualization and analysis of the experimental dataset.

## Related Project

The physical flights used in this study were performed using a Python-based Crazyflie flight-control and telemetry system developed for autonomous-flight testing.

The flight tools support configurable command rates, waypoint execution, telemetry logging, live trajectory visualization, and recorded-flight replay.

## Research Context

This study was conducted as part of autonomous-flight and sim-to-real research with the **LEADCAT Research Group at the University of Illinois Urbana-Champaign**.

The command-rate experiments were used to establish a practical control-frequency requirement for subsequent autonomous-control and neural-network deployment work.

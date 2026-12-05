A compiled plan gives you a single finish date, but that date rests on estimates, and estimates are rarely exact. The schedule simulation shows you how far the finish could move. It replays the project thousands of times, each time picking a duration for every activity from somewhere between its optimistic and pessimistic estimates, and records when the project finished. The spread of those finishes tells you how likely a given date really is.

This technique is often called a Monte Carlo simulation. It relies on the [[three-point estimates|Three-point-estimates]] of your activities: an activity whose three estimates are all the same never varies, so a plan with no estimates of its own will finish on the same day every time.

Each replay is a full reschedule, exactly as a compile would do it, so resources are allocated afresh every time. If a longer activity ties up a resource and pushes something else back, the simulation sees it.

[![Sample schedule simulation](assets/sample_simulation.png)](assets/sample_simulation.png)

The simulation is spread across three panels:

* `Simulation` - beside the `Scenarios` panel, where you choose the settings and start a run.
* `Simulation Chart` - among the chart tabs, showing the spread of finish times.
* `Simulation Metrics` - beside `Resource Metrics`, holding the figures behind the chart.

## Running a Simulation

The `Simulation` panel shows the name of the scenario that will be simulated, followed by the settings:

* **Iterations** - how many times the project is replayed, from 1 to 1,000,000. A new scenario starts at 5,000. More iterations give a smoother picture but take longer.
* **Distribution** - the shape used to pick each duration between the optimistic and pessimistic estimates (see below).
* **Shape** - only shown for the `Modified beta-PERT` distribution. It must be a number above 0.
* **Seed** - the number that starts the random sequence. The same plan, settings and seed always give exactly the same result, so you can reproduce a run later.
* **New seed each run** - when ticked, every run picks a fresh seed and shows the one it used in the **Seed** box, which becomes read-only. Untick it to type a seed of your own.
* **Target finish** - the finish you are hoping for. It is a day number, or a date when dates are shown (see [[Dates|Dates]]). A target date is read the same way as every other finish date, so it follows the `Use Classic Dates` setting: with it on, the date is the last day of work; with it off, it is the day after. The simulation reports your chance of meeting it.

[![Sample Simulation panel](assets/sample_simulation_panel.png)](assets/sample_simulation_panel.png)

Press `Run Simulation` to start. A progress bar appears at the bottom of the panel with the number of iterations completed and an estimate of the time left, and the settings are locked until the run ends. `Cancel Simulation` stops a run that is in progress. When a run finishes, the panel reports how long it took.

A small plan takes seconds. A large plan with many iterations can take minutes, because every iteration costs about as much as a compile.

A simulation only ever runs when you ask for one. If you edit the plan afterwards, the panel warns you that `The plan has changed since this simulation ran. Run it again.` so you are never left reading results that no longer match the plan. A simulation cannot be run while the plan has compilation errors.

## Distributions

The distribution decides how likely each duration is between the optimistic and pessimistic estimates:

* **Beta-PERT** - the default. Durations cluster around the most likely estimate, and its spread matches the `Expected` and `Std Dev` columns of the `Activities` tab.
* **Modified beta-PERT** - similar, but with a **Shape** setting that controls how tightly durations cluster around the most likely estimate.
* **Triangular** - likelihood rises in a straight line to the most likely estimate and falls away again. It gives a wider spread than Beta-PERT.
* **Normal** - the familiar bell curve, kept within the optimistic and pessimistic estimates.
* **Uniform** - every duration between the optimistic and pessimistic estimates is equally likely. This is the widest spread, useful as a pessimistic check.

Whichever you choose, durations are always whole days.

## Reading the Simulation Chart

The `Simulation Chart` tab draws the results as a histogram: each bar is a finish time, and its height is the number of iterations that finished then. A tall, narrow cluster means the finish is predictable; a low, wide one means it could land almost anywhere. When dates are shown, weekends and other non-working days leave gaps between the bars.

Each bar is split by colour according to which critical path decided the finish. The eight most frequent paths get a colour of their own, numbered `#1` to `#8` in the legend with their share of the iterations, and the remainder are grouped as `Other paths`. The numbers match the rows of the `Critical paths` table (see below).

Over the bars runs an S-shaped curve, read against the `Cumulative probability (%)` axis on the right. It shows the chance of finishing on or before each point, so you can read off the likelihood of any date.

The chart also marks a number of vertical lines:

* **Mean** - the average finish, as a dashed line.
* **P50**, **P80** and **P90** - the finishes reached by 50%, 80% and 90% of the iterations, as dotted lines.
* **Plan** - the finish of the compiled plan, in green.
* **Target** - your target finish, in blue.

In the example above the plan finishes on day 90, but the average finish across 10,000 iterations is day 94.3, and the plan's own date was met in fewer than a quarter of them. The target of day 96 was met 70% of the time, and a date you could commit to with 80% confidence would be day 98.

Right-click the chart for `Reset`, which returns it to its default view, along with `Copy Image` and `Save As`.

## Simulation Metrics

The `Simulation Metrics` panel holds three tabs of figures. Each has a `Copy Table` option on its right-click menu, ready to paste into a spreadsheet or report.

[![Sample Simulation Metrics panel](assets/sample_simulation_metrics.png)](assets/sample_simulation_metrics.png)

**Statistics** lists how the run was set up, followed by its results:

* **Seed**, **Distribution** and (for `Modified beta-PERT`) **Shape** - the settings that produced this result, which remain even if you change the settings afterwards.
* **Iterations (valid)** - the number of iterations that produced a finish.
* **Failed iterations** - shown only when some iterations could not produce a valid schedule, as a count and a share of all the iterations (for example `82 (41.0%)`). It is followed by a row for each reason that occurred (see [Failed Iterations](#failed-iterations) below).
* **Planned finish** - the finish of the compiled plan, for comparison.
* **Mean** and **Standard deviation** - the average finish, and how widely the finishes are spread around it.
* **Earliest** and **Latest** - the best and worst finishes seen.
* **P5** to **P99** - percentiles of the finish. `P80`, for example, is the finish that 80% of the iterations met or beat.
* **Chance of finishing by the target** - the share of iterations that finished on or before your target.

Finishes are shown as a day number, with the date alongside when dates are shown.

**Critical paths** lists the paths that most often decided the finish, with the share of iterations each accounted for. To save space a path is shown as its activity IDs in order; hover over it to see the activity names. If several paths tie in an iteration, that iteration is shared equally between them, so the shares always add up to 100%.

**Criticalities** lists every activity with its **Criticality index**: the percentage of iterations in which that activity was on a critical path. An activity that is critical in the plan may turn out to be critical only some of the time, while one with slack in the plan may turn out to be critical surprisingly often. These are the activities worth watching. The **Missed maximum LFT** column counts the iterations in which the activity could not finish by its [[Maximum LFT|Activities]].

## Failed Iterations

Occasionally the durations picked for an iteration make a valid schedule impossible. That iteration is counted as **failed** and is left out of every statistic, so the figures describe only the iterations that worked. The `Statistics` tab says how many failed, and why:

* **Failed: resource scheduling** - the resources could not be arranged to carry out every activity.
* **Failed: time limit** - the schedule ran past the longest time projectplan.net can plan for (day 100,000).
* **Missed maximum LFT: _activity_** - the activity could not finish by its `Maximum LFT` with the durations of that iteration. There is a row for each activity this happened to, most frequent first.

Missed `Maximum LFT`s deserve particular attention. Those iterations would have finished *late*, and leaving them out makes the remaining statistics look better than reality: a high share of failures means the plan's finish is less certain than the percentiles suggest, and the deadline behind that `Maximum LFT` is at real risk. To make sure this is not overlooked, a **Warning** row appears among the statistics whenever it happens: `The statistics are too early: they leave out the iterations that missed a maximum LFT`. Consider loosening the constraint, or adding slack before it, and simulating again.

[![Sample Simulation Metrics with failed iterations](assets/sample_simulation_failures.png)](assets/sample_simulation_failures.png)

In this example, the final `End` milestone has a `Maximum LFT` of day 12, and in more than a quarter of the iterations the work before it ran too long to meet it. Because those iterations are left out, the `Latest` finish and every percentile from `P80` upwards stop at exactly day 12 - the statistics cannot show the late finishes that the failures represent.

## Saving and Exporting

The simulation settings and the most recent result belong to the scenario and are saved with the project, so the chart and metrics are there when you next open the file. Each [[scenario|Project-scenarios]] keeps its own. Loading a different scenario, or closing the project, stops any run in progress.

Two further options on the chart's right-click menu export the figures:

* `Export CSV Files...` - saves the statistics, histogram, critical paths and criticalities as separate CSV files, named after the file name you choose.
* `Export Workbook...` - saves the same information as a single Excel workbook, with a worksheet for each.

Both include the counts of failed iterations and their reasons, and the missed `Maximum LFT`s of each activity. Both also include the finish of every individual iteration - or the reason it failed - when the simulation was run in the current session. Individual iterations are not stored in the project file, so run the simulation again if you need them for a result you have reopened.

The settings and results also travel with `File -> Export...` and `File -> Import...` (see [[Outputs|Outputs]] and [[Inputs|Inputs]]).

## From the Command Line

The [[command-line tool|Command-line]] can run a simulation without opening the application, using the settings saved in the project file:

```bash
zpp --input MyExample.zpp --run-simulation --simulation-directory ./out --simulation-size 1600:900
```

* `--run-simulation` - run the simulation after compiling, and print its statistics after the project metrics. It always uses the seed saved in the file, so the same command gives the same result.
* `--simulation-directory`, `--simulation-format`, `--simulation-size` - write the simulation chart and its CSV files to a directory.
* `--simulation-workbook-directory` - write the results as a single Excel workbook.

A project that already holds a saved result prints its statistics without `--run-simulation`.

For more details see:

* [[Three-point estimates|Three-point-estimates]]
* [[Activities|Activities]]
* [[Project scenarios|Project-scenarios]]
* [[Criticality risk|Criticality-risk]]
* [[Command line|Command-line]]

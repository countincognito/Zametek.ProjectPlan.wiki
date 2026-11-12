The **headcount** of a plan is the number of resources committed to the project on a given day. Followed across the whole schedule, it is the plan's staffing curve: it rises as the work ramps up, peaks when the most people are needed at once, and falls away again as the project winds down.

Three headcount metrics appear in the `Metrics` panel, in a group of their own:

* **Peak headcount** - the most resources on the project on any single day.
* **Average headcount** - the average number of resources on the project, taken over every day of the schedule.
* **Peak to average headcount** - the peak divided by the average.

In the sample plan, for example, the team peaks at 11 people against an average of 7.1, giving a peak to average headcount of 1.55.

[![Sample Metrics panel](assets/sample_metrics.png)](assets/sample_metrics.png)

## What Counts Towards the Headcount

A resource counts towards a day's headcount whenever it is committed to the project that day - whether it is working on an activity at the time, or being held between activities. Indirect resources count for as long as they are engaged, so a resource whose [[inter-activity phases|Work-streams]] limit it to part of the project only counts during those phases.

This is exactly what the [[resource chart|Resource-chart]] draws in its `Resource` allocation mode with the `Combined` schedule, so you can see the headcount day by day there: its highest point is the peak headcount.

[![Sample resource chart](assets/sample_resource_chart.png)](assets/sample_resource_chart.png)

## Reading the Peak to Average Ratio

The ratio says how evenly the plan uses its team:

* **Close to 1** - the team stays about the same size from start to finish, so the people you bring on stay usefully busy.
* **Well above 1** - the plan needs a short-lived surge. The team has to grow quickly to reach the peak, and then shrinks again soon afterwards. That is hard to achieve in practice: people take time to find, bring on board and get up to speed.

Following the approach in [Righting Software](https://rightingsoftware.org/), a high ratio is a warning sign that a plan expects its team to grow faster than a real team can. If yours is high, look at the resource chart around the peak. Activities with slack can often be pushed later - with a [[Minimum EST|Activities]] or a [[planning dependency|Activities]] - to flatten it, or fewer resources made available to the work, usually at the cost of a somewhat longer schedule.

To weigh that trade-off, compare [[scenarios|Project-scenarios]] on the [[Scenario chart|Scenario-chart]], where `Peak Headcount`, `Average Headcount` and `Peak to Average Headcount` are all available as axis measures - for example, plotting the peak headcount against the duration of each scenario.

## Elsewhere

* The `Metrics` panel's `Copy Table` includes the three headcount figures.
* When the project is exported to Excel, the `Resource Chart (Activity)` worksheet has a `Total` column giving each day's headcount (see [[Outputs|Outputs]]).
* The [[command-line tool|Command-line]] prints the headcount figures with the other metrics.

A plan that does not compile has no schedule, and so no headcount.

For more details see:

* [[Resource chart|Resource-chart]]
* [[Resources|Resources]]
* [[Scenario chart|Scenario-chart]]
* [[Effort and Efficiency|Effort-and-efficiency]]

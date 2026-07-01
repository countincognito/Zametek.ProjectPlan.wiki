When a project is successfully compiled, projectplan.net will display the calculated resource schedules in the `Output` tab. These are equivalent to the type of data displayed in a [[Gantt chart|Gantt-chart]]. Projectplan.net uses these resource schedules to perform a quick and simple [Earned-Value Analysis](https://en.wikipedia.org/wiki/Earned_value_management), which can be viewed in the `Earned-Value Chart` tab.

Earned-Value Analysis (or Earned-Value Management) is a project management technique for measuring project performance and progress. It combines measurements for scope, time, and costs in a single chart.

The earned-value chart displays the `Plan` line according to the calculated resource schedules for a compiled project. The other two lines on the chart are the `Progress` and `Effort` lines. These are calculated from the values in the `Tracking` tab:

* `Progress` is calculated from the percentage completion for each activity at a given time
* `Effort` is calculated from the percentage of time spent working on specific activities by each resource at a given time

## Chart Options

All of the chart's options are available from its **right-click menu**:

* **Show Projections** - extends the `Progress` and `Effort` lines forward at their current trend, giving you a projected finish based on how the project is actually going rather than the original plan. This makes it easy to see at a glance whether you are tracking ahead of or behind schedule.
* **Show Today** - draws a line at today's date, so you can read off where the project stands right now.
* **Show Milestones** - marks the project's milestones along the timeline.
* **Copy Image** - copies the chart to the clipboard, ready to paste straight into a document or email.
* **Save As** - exports the chart as an image file for reports.
* **Reset** - returns the chart to its default appearance.

Here is an example of a basic earned-value chart:

[![Sample EV chart](assets/sample_ev.png)](assets/sample_ev.png)

Here is an example of an earned-value chart with projections:

[![Sample EV chart with projections](assets/sample_ev_projections.png)](assets/sample_ev_projections.png)

For more details see:

* [[Outputs|Outputs]]
* [[Tracking|Tracking]]

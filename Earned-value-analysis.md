When a project is successfully compiled, projectplan.net will display the calculated resource schedules in the `Output` tab. These are equivalent to the type of data displayed in a [[Gantt chart|Gantt-chart]]. Projectplan.net uses these resource schedules to perform a quick and simple [Earned-Value Analysis](https://en.wikipedia.org/wiki/Earned_value_management), which can be viewed in the `Earned-Value Chart` tab.

Earned-Value Analysis (or Earned-Value Management) is a project management technique for measuring project performance and progress. It combines measurements for scope, time, and costs in a single chart.

The earned-value chart displays the `Plan` line according to the calculated resource schedules for a compiled project. The other two lines on the chart are the `Progress` and `Effort` lines. These are calculated from the values recorded in the [[tracking|Tracking]] tabs:

* `Progress` is calculated from the percentage completion for each activity at a given time, as recorded in `Progress Tracking`
* `Effort` is calculated from the percentage of time spent working on specific activities by each resource at a given time, as recorded in `Effort Tracking`

## Filtering by Resource

By default the chart shows the whole project in aggregate. The `Resource Filter` drop-down beneath the chart lets you narrow that down: pick one or more resources and the chart draws a separate set of `Plan`, `Progress` and `Effort` lines for each one, coloured to match the resource, so you can see how each resource is performing against its own plan rather than just the project as a whole.

Two right-click options refine the filtered view:

* **Combine Resources** - merges the selected resources into a single set of lines, so you can treat a hand-picked group (say, one team) as a unit.
* **Scale to Own Plan** - changes what 100% means. Switched on, each plotted selection is measured against its *own* planned work, so its lines run all the way to completion. Switched off, everything is measured against the whole project, so a resource that carries half the work tops out at half the chart.

Leave the filter empty to return to the whole-project view.

**Note**: projections and milestones can only be drawn when a single set of lines is on display - that is, when the filter is empty, only one resource is selected, or `Combine Resources` is switched on.

<!-- TODO: add screenshot of the earned-value chart filtered by resource, e.g. assets/sample_ev_resource_filter.png -->

## Chart Options

All of the chart's other options are available from its **right-click menu**:

* **Show Projections** - extends the `Progress` and `Effort` lines forward at their current trend, giving you a projected finish based on how the project is actually going rather than the original plan. This makes it easy to see at a glance whether you are tracking ahead of or behind schedule.
* **Show Today** - draws a line at today's date, so you can read off where the project stands right now.
* **Show Milestones** - marks the project's milestones along the timeline (drawn as arrow heads).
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

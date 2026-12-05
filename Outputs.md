By default, a project name will appear as `Untitled` in the title bar until it is saved to a named file. For example, if a project is saved to a file called `MyExample.zpp`, then the name will appear in the title bar as `MyExample`. As soon as you insert or edit any data in the project, then an asterisk is prepended to project name in order to signify its unsaved status (e.g. `*MyExample`).

## Projectplan.net Files (ZPP)

You can save a new project to file via the menu bar (`File -> Save As...`). This will open a dialog window allowing you to specify the name and location of the new file.

You can save an existing project to file via the menu bar (`File -> Save`) or via the keyboard shortcut (`Ctrl+S`).

An example file can be found [here](assets/sample.zpp).

## Microsoft Excel Files (XLSX)

Projectplan.net can also export raw and calculated data to an Excel file. The format is similar to an imported Excel file (see [[Inputs|Inputs]]), but also contains various columns or worksheets that include calculated data.

The exported workbook spreads the project across separate worksheets, including the activities, resources, work streams, [[activity severities|Arrow-graph]], and [[non-working days|Non-working-days]], along with the tracking entries and the values behind each chart. The activity and resource worksheets carry both [[cost and billing|Billing-and-margins]] figures, so the full financial picture travels with the export.

Each activity is exported with its [[three-point estimates|Three-point-estimates]] alongside its expected duration. If the scenario has [[simulation|Schedule-simulation]] settings or results, these are exported too, on worksheets of their own.

Additional calculated data exported in the file includes values for rendering the Gantt chart (see [[Gantt chart|Gantt-chart]]), the resource chart values, resource dependencies for activities, and earned-value analysis data (see [[Earned-value analysis|Earned-value-analysis]]). The three resource chart worksheets end with a `Total` column for each day: the number of resources on the project, the number spending effort, and the day's cost. The first of these is the day's [[headcount|Headcount]].

To get the schedule itself as plain CSV data, for a spreadsheet or another program, use the [[command-line tool|Command-line]]'s `--data-directory` option.

You can export an Excel file via the menu bar (`File -> Export...`).

An example file can be found [here](assets/sample_export.xlsx).

## Gantt Chart

When a project is successfully compiled, the Gantt chart for the plan will appear on the `Gantt Chart` tab. The bars can be grouped by resource or work stream, annotated, and overlaid with extra context (slack, non-working days, today, milestones, the project finish, and recorded tracking) - all from the chart's right-click menu. The Gantt chart is also interactive: holding `Shift` and dragging the right-hand edge of an activity's bar changes its duration. See [[Gantt chart|Gantt-chart]] for the full set of options.

A Gantt chart can be saved by right-clicking on the chart and selecting `Save As...`. The chart can be saved as a `JPEG`, `PNG`, `BMP`, `WebP`, `SVG`, or `PDF`.

**Note**: when exporting the chart the width is determined by the size of the image displayed on screen. However, the height will be altered to accommodate any text or annotations.

Here is an example of a basic Gantt chart:

[![Sample Gantt chart](assets/sample_gantt.png)](assets/sample_gantt.png)

Here is an example of a grouped and annotated Gantt chart:

[![Sample grouped and annotated Gantt chart](assets/sample_gantt_grouped.png)](assets/sample_gantt_grouped.png)

For more details see:

* [[Gantt chart|Gantt-chart]]

## Arrow Graph

When a project is successfully compiled, the arrow graph for the plan will appear on the `Arrow Graph` tab. The graph is interactive: you can zoom, pan, and drag individual nodes to rearrange the diagram, and your arrangement is saved with the project. Its right-click menu also offers `Fit to View`, `Reset Layout`, `Show Names`, and a choice of `Edge Routing` styles. The graph is constructed according to the project activity network and the `Graph Settings`.

An arrow graph can be copied to the clipboard by right-clicking on the image and selecting `Copy Image`, or exported to a file by selecting `Save As...`. Both offer a choice of a `Vector` rendering (crisp shapes that stay sharp at any size) or a `High Fidelity` rendering (exactly as the graph appears on screen). The image can be saved as a `JPEG`, `PNG`, `PDF`, `SVG`, `GraphML`, or `GraphViz`.

An arrow graph exported as [GraphML](https://en.wikipedia.org/wiki/GraphML) format can be easily rendered on screen using tools such as [yEd](https://www.yworks.com/products/yed), which allows for custom presentation of the activity network.

Here is an example of an arrow graph:

[![Sample arrow diagram](assets/sample_arrow_diagram.png)](assets/sample_arrow_diagram.png)

For more details see:

* [[Arrow graph|Arrow-graph]]

## Vertex Graph

When a project is successfully compiled, the vertex graph for the plan will appear on the `Vertex Graph` tab. Like the arrow graph it is interactive - you can zoom, pan, drag nodes to rearrange it, and use `Fit to View`, `Reset Layout`, and `Edge Routing` from the right-click menu - but it presents the network in the activity-on-node style, with each activity drawn as a box and coloured according to its [[activity severity|Arrow-graph]].

A vertex graph can be copied to the clipboard with `Copy Image` or exported with `Save As...` from the right-click menu, with the same `Vector`/`High Fidelity` choice and the same range of formats as the arrow graph.

For more details see:

* [[Vertex graph|Vertex-graph]]

## Resource Chart

When a project is successfully compiled, a resource chart will be automatically generated in the `Resource Chart` tab. This chart is constructed according to how the various activities are allocated to the project resources, and the `Resource Settings`.

A resource chart can be copied to the clipboard by right-clicking on the chart and selecting `Copy Image`, or exported by selecting `Save As...`. The chart can be saved as a `JPEG`, `PNG`, `BMP`, `WebP`, `SVG`, or `PDF`.

**Note**: when exporting the chart the width and height are determined by the size of the image displayed on screen.

Here is an example of a resource chart:

[![Sample resource chart](assets/sample_resource.png)](assets/sample_resource.png)

For more details see:

* [[Dates|Dates]]
* [[Resources|Resources]]
* [[Resource chart|Resource-chart]]

## Earned-Value Chart

When a project is successfully compiled, an earned-value chart will be automatically generated in the `Earned-Value Chart` tab. This chart is constructed according to the project activity network. Projections for progress and effort can be added from the chart's right-click menu using `Show Projections`, and the chart can be filtered to individual resources using the `Resource Filter` beneath it (see [[Earned-value analysis|Earned-value-analysis]]).

An earned-value chart can be copied to the clipboard by right-clicking on the chart and selecting `Copy Image`, or exported by selecting `Save As...`. The chart can be saved as a `JPEG`, `PNG`, `BMP`, `WebP`, `SVG`, or `PDF`.

**Note**: when exporting the chart the width and height are determined by the size of the image displayed on screen.

Here is an example of a basic earned-value chart:

[![Sample EV chart](assets/sample_ev.png)](assets/sample_ev.png)

Here is an example of an earned-value chart with projections:

[![Sample EV chart with projections](assets/sample_ev_projections.png)](assets/sample_ev_projections.png)

For more details see:

* [[Dates|Dates]]
* [[Earned-value analysis|Earned-value-analysis]]

## Simulation Chart

The `Simulation Chart` tab shows the outcome of a [[schedule simulation|Schedule-simulation]]: the spread of finish times the project could have, given the optimistic and pessimistic estimates of its activities. Unlike the charts above it is not drawn by compiling; it appears once you press `Run Simulation` in the `Simulation` panel.

A simulation chart can be copied to the clipboard by right-clicking on the chart and selecting `Copy Image`, or exported by selecting `Save As...`. The same menu offers `Export CSV Files...` and `Export Workbook...`, which save the figures behind the chart.

Here is an example of a simulation chart:

[![Sample simulation chart](assets/sample_simulation_chart.png)](assets/sample_simulation_chart.png)

For more details see:

* [[Three-point estimates|Three-point-estimates]]
* [[Schedule simulation|Schedule-simulation]]

## Scenario Chart

The `Scenario Chart` tab plots your saved [[project scenarios|Project-scenarios]] against one another, so you can compare different versions of a plan on a single chart - for example weighing finish time against cost. Unlike the other charts it is not generated from a single compile; it is built up from the scenarios you have tracked.

A scenario chart can be copied to the clipboard by right-clicking on the chart and selecting `Copy Image`, or exported by selecting `Save As...`. `Export CSV Files...` saves the data behind it - the points, and the formula of each trend line - as two CSV files.

For more details see:

* [[Project scenarios|Project-scenarios]]
* [[Scenario chart|Scenario-chart]]

By default, a project name will appear as `Untitled` in the title bar until it is saved to a named file. For example, if a project is saved to a file called `MyExample.zpp`, then the name will appear in the title bar as `MyExample`. As soon as you insert or edit any data in the project, then an asterisk is prepended to project name in order to signify its unsaved status (e.g. `*MyExample`).

## Project Plan Files (ZPP)

You can save a new project to file via the menu bar (`File -> Save As...`). This will open a dialog window allowing you to specify the name and location of the new file.

You can save an existing project to file via the menu bar (`File -> Save`) or via the keyboard shortcut (`Ctrl+S`).

An example file can be found [here](assets/sample.zpp).

## Export Microsoft Excel Files (XLSX)

Project Plan can also export raw and calculated data to an Excel file. The format is similar to the an imported Excel file (see [[Inputs|Inputs]]), but also contains various columns or worksheets that include calculated data.

Additional calculated data exported in the file includes values for rendering the gantt chart (see [[Gantt chart|Gantt-chart]]), the resource allocation chart values, resource dependencies for activities, and earned-value analysis data (see [[Earned-value analysis|Earned-value-analysis]]).

You can export an Excel file via the menu bar (`File -> Export...`).

An example file can be found [here](assets/sample_export.xlsx).




## Export Gantt Chart







## Export Arrow Graph

When a project is successfully compiled, it is possible to generate an arrow graph network diagram on the `Arrow Graph` tab via the `Generate Arrow Graph` button. This graph is constructed according to the project activity network, and the `Arrow Graph Settings`.

Once an arrow graph has been generated, a copy can be exported via the `Export to GraphML` button. This will open a dialog window allowing you to specify the name and location of the new file.

The arrow graph export file uses the [GraphML](https://en.wikipedia.org/wiki/GraphML) format, which can be easily rendered on screen using tools such as [yEd](https://www.yworks.com/products/yed).

For more details see:

* [[Arrow graph|Arrow-graph]]

## Export Resource Chart

When a project is successfully compiled, a resource chart will be automatically generated in the `Resource Chart` tab. This chart is constructed according to how the various activities are allocated to the project resources, and the `Resource Settings`.

The resource chart image can be copied to the clipboard using the `Chart to Clipboard` button. The height and width of the image can be set using the `Height` and `Width` number spinners (respectively) - these values are measured in pixels.

The data behind a resource chart can be exported to a **.csv** file using the `Export to CSV` button. This file will contain:

* A column for the time schedule (either in number of days or specific dates)
* Columns for each of the resources

The values for the resource columns will appear as either 0 or 1 for each day, or (if the `Export as costs` box is checked) as 0 or the unit value specified in `Resource Settings` for the given resource.

For more details see:

* [[Dates|Dates]]
* [[Resources|Resources]]

## Export Earned-Value Chart

When a project is successfully compiled, an earned-value chart will be automatically generated in the `Earned-Value Chart` tab. This chart is constructed according to the project activity network.

The earned-value chart image can be copied to the clipboard using the `Chart to Clipboard` button. The height and width of the image can be set using the `Height` and `Width` number spinners (respectively) - these values are measured in pixels.

The data behind a earned-value chart can be exported to a **.csv** file using the `Export to CSV` button. This file will contain:

* A column for the time schedule (either in number of days or specific dates)
* A column for the activity ID
* A column for the activity name
* A column for the earned-value (measured as days)
* A column for the earned-value (measured as %)

For more details see:

* [[Dates|Dates]]
* [[Earned-value analysis|Earned-value-analysis]]
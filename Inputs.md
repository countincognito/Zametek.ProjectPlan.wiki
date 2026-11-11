A fresh project is created in projectplan.net whenever the application is opened, or an existing project is closed. This is the projectplan.net equivalent of a 'clean slate'.

There are two ways to main ways to input data into projectplan.net:

1. Enter the data manually via the GUI
1. Open or import data from an existing data file

## Manual Input

When a fresh project is created, the `Activities` tab will appear as empty and the project settings will reset to their default values.

For more details see:

* [[Activities|Activities]]
* [[Resources|Resources]]

## Projectplan.net Files (ZPP)

Projectplan.net uses simple JSON format files to store its data. These use the extension **.zpp**.

You can open an existing project plan file via the menu bar (`File -> Open...`) or via the keyboard shortcut (`Ctrl+O`).

Recently opened files are listed under `File -> Open Recent`, so you can pick up where you left off without browsing for the file again. `Clear Recently Opened...` at the bottom of that list empties it.

`File -> Close` closes the current project and returns you to a clean slate, and `File -> Exit` closes the application. In both cases you will be warned first if the project has unsaved changes.

An example file can be found here:

* [sample.zpp](assets/sample.zpp)
* [tracker_sample.zpp](assets/tracker_sample.zpp)
* [multi_scenario_sample.zpp](assets/multi_scenario_sample.zpp)
* [simulation_sample.zpp](assets/simulation_sample.zpp)

## Microsoft Excel Files (XLSX)

Projectplan.net can also import raw data from an Excel file. The format is similar to an exported Excel file (see [[Outputs|Outputs]]), but does not require the columns or worksheets that include calculated data. Alongside the activities and resources, the import will pick up work streams, [[activity severities|Arrow-graph]], [[non-working days|Non-working-days]], and the [[cost and billing|Billing-and-margins]] figures if they are present in the file.

The import also picks up each activity's [[three-point estimates|Three-point-estimates]], and the [[simulation|Schedule-simulation]] settings and results, where the file has them.

The easiest way to import an Excel file is to first export one from projectplan.net, edit it, and then import the updated file. Any columns or worksheets that are not required for import will just be ignored, so you are free to add columns and worksheets of your own.

You can import an Excel file via the menu bar (`File -> Import...`).

### Problems in the File

An import is all or nothing. The whole workbook is checked before anything is changed, and if any cell holds something that cannot be used - text where a number belongs, an Excel error such as `#N/A`, a missing or repeated ID - the import is cancelled and the project you had open is left exactly as it was.

An `Import problems` message then lists what was found, giving the worksheet and cell of each problem and what is wrong with it. When there are more than ten, you are offered a report of all of them to save as a CSV file, so you can work through the workbook and fix everything in one pass.

A blank cell is not a problem: it simply takes the default for its column.

An example file can be found [here](assets/sample_import.xlsx).

## Microsoft Project Files (MPP and XML)

Projectplan.net can also import activity and resource data from a Microsoft Project file. These use the extension **.mpp** and **.xml**.

You can import a Microsoft Project file via the menu bar (`File -> Import...`).

**Note**: any configuration settings that cannot be garnered from a Microsoft Project file (e.g. graph settings) will reset to default values.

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

A file that projectplan.net cannot work with is refused when you open it, with a message saying what is wrong. This mostly concerns files written by other programs - for example one with a holiday whose repeat rule cannot be read, or with more than 1,000 holidays in a scenario.

If the application ends unexpectedly while you have unsaved changes, it offers you a [[recovery copy|Recovery-copies]] the next time it starts.

An example file can be found here:

* [sample.zpp](assets/sample.zpp)
* [tracker_sample.zpp](assets/tracker_sample.zpp)
* [multi_scenario_sample.zpp](assets/multi_scenario_sample.zpp)
* [simulation_sample.zpp](assets/simulation_sample.zpp)

### Writing Plans with Other Programs

If you want to create or update plans with your own tools or scripts, the format of a **.zpp** file is documented with the source code:

* [The project file](https://github.com/countincognito/Zametek.ProjectPlan/blob/master/docs/PROJECT-FILE.md) explains the rules a plan must follow: how scenarios and folders are arranged, which values you need to supply, and which ones projectplan.net works out again for itself when it compiles the plan.
* [zpp.schema.json](https://github.com/countincognito/Zametek.ProjectPlan/blob/master/docs/zpp.schema.json) is a JSON Schema of the format, which a program can use to check a file before opening it in projectplan.net. It is strict about names, so a misspelt field is caught rather than silently ignored.

One rule worth knowing up front: an activity's scheduled duration is always worked out from its [[estimates|Three-point-estimates]], so give each activity its most likely duration (`MostLikelyDuration`) rather than setting `Duration` directly. A plan written this way can be compiled with the [[command-line tool|Command-line]] as well as opened in the application.

## Microsoft Excel Files (XLSX)

Projectplan.net can also import raw data from an Excel file. The format is similar to an exported Excel file (see [[Outputs|Outputs]]), but does not require the columns or worksheets that include calculated data. Alongside the activities and resources, the import will pick up work streams, [[activity severities|Arrow-graph]], [[non-working days|Non-working-days]], and the [[cost and billing|Billing-and-margins]] figures if they are present in the file.

The import also picks up each activity's [[three-point estimates|Three-point-estimates]], and the [[simulation|Schedule-simulation]] settings and results, where the file has them.

The easiest way to import an Excel file is to first export one from projectplan.net, edit it, and then import the updated file. Any columns or worksheets that are not required for import will just be ignored, so you are free to add columns and worksheets of your own.

You can import an Excel file via the menu bar (`File -> Import...`).

### Problems in the File

An import is all or nothing. The whole workbook is checked before anything is changed, and if any cell holds something that cannot be used - text where a number belongs, an Excel error such as `#N/A`, a missing or repeated ID - the import is cancelled and the project you had open is left exactly as it was.

An `Import problems` message then lists what was found, giving the worksheet and cell of each problem and what is wrong with it. When there are more than ten, you are offered a report of all of them to save as a CSV file, so you can work through the workbook and fix everything in one pass.

A blank cell is not a problem: it simply takes the default for its column.

Formulas are read as the results saved with them in the file, so if a formula in one of the columns the import uses has no saved result (some programs other than Excel write files like this), the import is cancelled too - open the workbook in Excel and save it, or replace the formulas with their values, and then import it again.

An example file can be found [here](assets/sample_import.xlsx).

## Microsoft Project Files (MPP and XML)

Projectplan.net can also import activity and resource data from a Microsoft Project file. These use the extension **.mpp** and **.xml**.

You can import a Microsoft Project file via the menu bar (`File -> Import...`).

Durations are brought in as whole working days, whatever unit Microsoft Project holds them in: 40 hours becomes 5 days, for example, and a part of a day is rounded up to a whole day, so that a short task never turns into a milestone.

**Note**: any configuration settings that cannot be garnered from a Microsoft Project file (e.g. graph settings) will reset to default values.

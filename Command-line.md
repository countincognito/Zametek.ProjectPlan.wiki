As well as the desktop application, projectplan.net ships as a command-line tool called **zpp**. It compiles a project file and writes out the results without opening a window, which makes it useful for producing reports on a schedule, regenerating charts as part of a build, or checking a plan on a machine with no desktop.

See [[Quick start|Quick-start]] for how to install it. `zpp --help` lists every option, and `zpp --version` prints the version you have.

## Compiling a Project

At its simplest, you give `zpp` a project file to read. It compiles the plan and prints its metrics:

```bash
zpp --input MyExample.zpp
```

To keep the results, tell it where to put them:

```bash
zpp --input MyExample.zpp --output MyExample-compiled.zpp
```

* `--input` (`-i`) - the project file to load.
* `--import` (`-m`) - load from a Microsoft Project or Excel file instead (must end in `.mpp`, `.xml` or `.xlsx`). Use this *or* `--input`, not both.
* `--output` (`-o`) - where to write the compiled project file. This can be the same file as `--input`, to update a plan in place.
* `--export` (`-x`) - write the results to an Excel workbook instead (must end in `.xlsx`), matching the desktop `File -> Export...` output (see [[Outputs|Outputs]]).

The metrics include a `Project Start` row: the day the work actually begins, which is the first working day on or after the start date of the plan (see [[Dates|Dates]]).

Before it loads a plan, `zpp` checks it. A file with a problem it cannot get past - a missing start date, two activities with the same ID, a date far outside any sensible range - is refused, with one line for each problem saying where in the file it is. Lesser slips do not stop the run but are reported as warnings: a **Minimum EST** or **Maximum LFT** date before the project start, for example, or a target resource that does not exist.

Importing an Excel workbook is all or nothing, just as it is in the desktop application (see [[Inputs|Inputs]]). If any cell holds something that cannot be read, nothing is imported and each problem is listed with its worksheet and cell, so you can fix them all in one pass.

## Choosing a Scenario

A project file can hold several [[scenarios|Project-scenarios]]. By default `zpp` compiles whichever scenario was open when the project was last saved, but you can pick one:

```bash
zpp --input MyExample.zpp --list-scenarios
zpp --input MyExample.zpp --scenario "Worst Case" --export report.xlsx
```

* `--list-scenarios` (`-l`) - list the scenarios in the project and exit, so you can see what is there. Each is shown with its id, whether it is tracked on the [[Scenario chart|Scenario-chart]], and a `*` against the current one. A scenario inside a folder is shown with its folder, as `Folder/Scenario`.
* `--scenario` (`-s`) - the scenario to load, by name or by id. A unique prefix of the id (at least four characters) is enough.

### Compiling the Tracked Scenarios

A project file stores the metrics of each scenario as they were when that scenario was last compiled. If a scenario has changed since - because another program edited the file, say - its stored metrics are out of date. `--compile-tracked` compiles every [[tracked scenario|Project-scenarios]], not just the one being loaded, and refreshes its metrics:

```bash
zpp --input MyExample.zpp --compile-tracked --output MyExample.zpp
```

The metrics of each tracked scenario are printed in a `Tracked Scenarios` table, with a column for each scenario; a scenario that does not compile has no values, and `zpp` says why it did not compile. That does not change the exit code, which only reflects the scenario being loaded. Add `--output` to save the refreshed metrics. Writing the scenario chart (see below) always compiles the tracked scenarios first, so the chart never shows stale points.

## Writing Out Charts and Graphs

Each chart and graph can be written to a directory, in a format of your choosing. The chart options take a size in pixels as `<width>:<height>`, which is required whenever you ask for that chart:

```bash
zpp --input MyExample.zpp --gantt-directory ./out --gantt-size 1600:900
```

Each output has its own set of options, named after it:

* [[Gantt chart|Gantt-chart]] - `--gantt-directory`, `--gantt-format`, `--gantt-size`
* [[Arrow graph|Arrow-graph]] - `--arrow-directory`, `--arrow-format`
* [[Vertex graph|Vertex-graph]] - `--vertex-directory`, `--vertex-format`
* [[Resource chart|Resource-chart]] - `--resource-directory`, `--resource-format`, `--resource-size`
* [[Earned-value chart|Earned-value-analysis]] - `--ev-directory`, `--ev-format`, `--ev-size`
* [[Scenario chart|Scenario-chart]] - `--scenario-chart-directory`, `--scenario-chart-format`, `--scenario-chart-size`
* [[Simulation chart|Schedule-simulation]] - `--simulation-directory`, `--simulation-format`, `--simulation-size`

The two graphs take no size option, as they are drawn at their natural size. The charts can be written as `Jpeg`, `Png`, `Bmp`, `Webp` or `Svg`; the graphs offer `Jpeg`, `Png`, `Pdf`, `Svg`, `GraphML` or `Dot`. Every format option defaults to `Jpeg`.

A very large graph may be too big to fit in a single `Jpeg` or `Png` image. When that happens it is drawn at a smaller scale so that it fits, which can leave its text hard to read; `Svg` and `Pdf` have no such limit and are the better choice for large plans.

The charts and graphs are drawn using the display settings saved in the project, so they look the way they did in the desktop application.

Alongside the scenario chart, `--scenario-chart-directory` writes the same two CSV files as the chart's `Export CSV Files...` option: `<name>-scenario-points.csv` and `<name>-scenario-fits.csv` (see [[Scenario chart|Scenario-chart]]). When the chart has axes set, `zpp` also prints a `Scenario Chart` table with the measure on each axis and the formula of each trend line.

## Writing Out the Schedule as Data

`--data-directory` writes the compiled schedule as three CSV files, ready for a spreadsheet or another program:

```bash
zpp --input MyExample.zpp --data-directory ./out
```

* `<name>-schedule.csv` - a row for each activity, with its duration, earliest and latest start and finish, total and free slack, dependencies (including those the resources add), the resources that do it, and its Minimum EST and Maximum LFT.
* `<name>-resources.csv` - a row for each resource on each day, showing whether the resource is on the project, working on an activity, and spending effort that day, and what it costs.
* `<name>-earned-value.csv` - the points of the planned earned value, followed by the effort and progress recorded in [[tracking|Tracking]].

Times are counted in days from the project start. The files use a fixed number format, whatever the regional settings of the computer, so another program can always read them the same way.

## Simulating the Schedule

`zpp` can run a [[schedule simulation|Schedule-simulation]] once the plan has compiled:

```bash
zpp --input MyExample.zpp --run-simulation --output MyExample-simulated.zpp --simulation-directory ./out --simulation-size 1600:900
```

* `--run-simulation` - run the simulation and print its statistics after the project metrics, in a table of their own.
* `--simulation-directory` - write the simulation chart to a directory, along with the statistics, histogram, critical paths and criticalities as CSV files. `--simulation-format` and `--simulation-size` work as they do for the other charts.
* `--simulation-workbook-directory` - write the results as a single Excel workbook instead, with a worksheet for each.

There are no options for the number of iterations, the distribution or the target: `zpp` uses the settings saved in the project, which you choose in the `Simulation` panel of the desktop application. It always uses the seed saved in the project too, even if the project is set to pick a new seed each run, so the same command always gives the same result.

With `--output`, the result is saved into the project file. A project that already holds a saved result prints its statistics, and can write its chart and files, without `--run-simulation`.

The statistics include any [[failed iterations|Schedule-simulation]] and the reasons for them, just as the desktop `Simulation Metrics` panel shows them. If iterations missed a `Maximum LFT`, `zpp` also prints a warning that the statistics are too early.

Large plans with many iterations can take minutes. Add `--verbose` to see progress as the run proceeds.

## Other Options

* `--base-theme` (`-t`) - the theme used for the generated images, either `Light` (the default) or `Dark`, matching the desktop [[themes|Layout]].
* `--metrics-format` - how the project metrics are printed: `Markdown` (the default), `Table` or `Json`. `Json` is the one to use if another tool is going to read the output.
* `--compile-timeout` - how many milliseconds a compilation may run before it is abandoned (the default is `5000`). Use `0` for no limit.
* `--now` - a date and time to use in place of the clock when saved files and exports are stamped, including its offset from UTC, e.g. `--now 2026-09-27T12:00:00+01:00`. This lets the same command produce identical files however often it is run.
* `--verbose` (`-v`) - show progress information as the run proceeds. Warnings and errors are always shown.

## Writing Options

A value can follow its option after a space or an `=`, so `--output plan.zpp`, `--output=plan.zpp`, `-o plan.zpp` and `-o=plan.zpp` all mean the same thing. A value that begins with a dash needs the `=` form, e.g. `--scenario=-draft`.

`zpp` is strict about what it is given. Rather than quietly ignoring a mistake, it stops and tells you if an option is missing its value, is given twice, or is not one it recognises. This means a typing error in a script is caught straight away instead of producing the wrong output.

## Text and Accented Characters

Saved plans and exported files are always written as UTF-8. What `zpp` prints on screen, though, uses whatever encoding the console is set to, so on Windows names with accented or non-Latin characters can come out garbled. To fix that, switch the console to UTF-8 before running `zpp`: enter `chcp 65001` in the command prompt, or `[Console]::OutputEncoding = [System.Text.UTF8Encoding]::new()` in PowerShell.

## Plans Written by Other Programs

Because a projectplan.net file is plain JSON, another program can write a plan and hand it to `zpp --input` to be compiled. The rules of the format, and a JSON Schema that a program can check its files against, are published with the source code (see [[Inputs|Inputs]]).

## Exit Codes

`zpp` reports how a run ended through its exit code, so a script or build can react to it:

* `0` - success.
* `1` - something went wrong while running: a file could not be found or read, the plan was refused by the check before it is loaded, or an output could not be written.
* `2` - the options were not valid.
* `3` - the plan compiled with errors, or is beyond the limits of a plan (see [[Project compilation|Project-compilation]] for the error codes and the limits).
* `4` - the compilation ran out of time (see `--compile-timeout`), which lets a script tell a genuinely stuck project apart from a broken one.
* `5` - the run was sent to a server, and the server did not run it (see [[Running zpp as a server|Command-line-server]]).
* `130` - the run was stopped with `Ctrl+C`.

If one chart or graph cannot be written - because another program has the file open, say - `zpp` reports it, carries on with the others, and exits with code `1` at the end.

## Stopping a Run

Press `Ctrl+C` to stop a run. `zpp` finishes the step it is on, so any file it has already written is complete, and then stops. The file it was working on when you pressed `Ctrl+C` is not written, so an older file of that name stays as it was. Press `Ctrl+C` a second time to stop it immediately.

## Running as a Server

If you run `zpp` often, most of each run is spent starting up. `zpp serve` starts it once and keeps it ready, so that later runs come back many times faster. See [[Running zpp as a server|Command-line-server]].

For more details see:

* [[Quick start|Quick-start]]
* [[Inputs|Inputs]]
* [[Outputs|Outputs]]
* [[Project scenarios|Project-scenarios]]
* [[Schedule simulation|Schedule-simulation]]
* [[Running zpp as a server|Command-line-server]]

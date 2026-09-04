As well as the desktop application, projectplan.net ships as a command-line tool called **zpp**. It compiles a project file and writes out the results without opening a window, which makes it useful for producing reports on a schedule, regenerating charts as part of a build, or checking a plan on a machine with no desktop.

See [[Quick start|Quick-start]] for how to install it.

## Compiling a Project

At its simplest, you give `zpp` a project file to read and somewhere to put the results:

```bash
zpp --input MyExample.zpp --output MyExample-compiled.zpp
```

* `--input` (`-i`) - the project file to load.
* `--import` (`-m`) - load from a Microsoft Project or Excel file instead (must end in `.mpp` or `.xlsx`). Use this *or* `--input`, not both.
* `--output` (`-o`) - where to write the compiled project file.
* `--export` (`-x`) - write the results to an Excel workbook instead (must end in `.xlsx`), matching the desktop `File -> Export...` output (see [[Outputs|Outputs]]).

## Choosing a Scenario

A project file can hold several [[scenarios|Project-scenarios]]. By default `zpp` compiles whichever scenario the project has current, but you can pick one:

```bash
zpp --input MyExample.zpp --list-scenarios
zpp --input MyExample.zpp --scenario "Worst Case" --export report.xlsx
```

* `--list-scenarios` (`-l`) - list the scenarios in the project and exit, so you can see what is there.
* `--scenario` (`-s`) - the scenario to load, by name or by id. A unique prefix of the id (at least four characters) is enough.

## Writing Out Charts and Graphs

Each chart and graph can be written to a directory, in a format of your choosing. The chart options take a size in pixels as `<width>:<height>`, which is required whenever you ask for that chart:

```bash
zpp --input MyExample.zpp --gantt-directory ./out --gantt-size 1600:900
```

| Output | Directory option | Format option | Size option |
|---|---|---|---|
| [[Gantt chart|Gantt-chart]] | `--gantt-directory` | `--gantt-format` | `--gantt-size` |
| [[Arrow graph|Arrow-graph]] | `--arrow-directory` | `--arrow-format` | - |
| [[Vertex graph|Vertex-graph]] | `--vertex-directory` | `--vertex-format` | - |
| [[Resource chart|Resource-chart]] | `--resource-directory` | `--resource-format` | `--resource-size` |
| [[Earned-value chart|Earned-value-analysis]] | `--ev-directory` | `--ev-format` | `--ev-size` |
| [[Scenario chart|Scenario-chart]] | `--scenario-chart-directory` | `--scenario-chart-format` | `--scenario-chart-size` |

The charts can be written as `Jpeg`, `Png`, `Bmp`, `Webp` or `Svg`. The two graphs offer `Jpeg`, `Png`, `Pdf`, `Svg`, `GraphML` or `Dot`. Every format option defaults to `Jpeg`.

## Other Options

* `--base-theme` (`-t`) - the theme used for the generated images, either `Light` (the default) or `Dark`, matching the desktop [[themes|Layout]].
* `--metrics-format` - how the project metrics are printed: `Markdown` (the default), `Table` or `Json`. `Json` is the one to use if another tool is going to read the output.
* `--compile-timeout` - how many milliseconds a compilation may run before it is abandoned. Use `0` for no limit. A run stopped this way exits with code `4`, which lets a script tell a genuinely stuck project apart from a broken one.
* `--verbose` (`-v`) - show progress information as the run proceeds. Warnings and errors are always shown.

For more details see:

* [[Quick start|Quick-start]]
* [[Inputs|Inputs]]
* [[Outputs|Outputs]]
* [[Project scenarios|Project-scenarios]]

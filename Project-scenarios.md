A single projectplan.net file is no longer limited to a single plan. Instead, each file can hold a whole collection of related plans, called **scenarios**, which are organised in the `Scenarios` panel.

This makes it easy to explore different versions of the same project side by side. For example, you might keep a baseline plan alongside an optimistic variant, a worst-case variant, and a "what if we added another engineer" variant - all within the same file - and then compare them.

## The Scenarios Panel

The `Scenarios` panel shows all the scenarios in the current file as a tree. You can keep scenarios in a flat list, or group them inside folders to keep things tidy as the file grows.

* **Scenarios** are individual plans. Each one has its own activities, resources, settings, dates and results, exactly like a stand-alone project.
* **Folders** are containers used purely for organisation. They are shown in square brackets (e.g. `[Drafts]`) and hold no project data of their own.

When you create a fresh file, it starts with a single scenario called `Base`. This is just an ordinary scenario that happens to be there from the beginning; you are free to rename it, build on it, or branch from it.

When you open a file that was created with an older version of projectplan.net, its plan is brought in as the `Base` scenario, so nothing is lost.

[![Sample Scenarios panel](assets/sample_scenarios.png)](assets/sample_scenarios.png)

## The Loaded Scenario

Only one scenario is ever "loaded" at a time. The loaded scenario is the one whose activities, resources, charts and settings are shown in all the other tabs of the application. It is shown in **bold** in the `Scenarios` panel so you can always tell which one you are working on.

To load a scenario, either **double-click** it, or right-click it and choose `Select`. Any edits you make in the other tabs are applied to whichever scenario is currently loaded.

Each scenario also keeps its own [[simulation|Schedule-simulation]] settings and its most recent simulation result. Loading a different scenario stops any simulation that is running and shows that scenario's own.

If a scenario cannot be loaded for some reason, you are returned to the one you were on, with nothing lost.

## Creating Scenarios

There are two ways to add a scenario, both available by right-clicking in the `Scenarios` panel:

* **New Scenario** - adds a fresh, empty scenario (a clean slate, just like starting a new project).
* **Duplicate** - makes an independent copy of the selected scenario, including all of its activities, resources and settings.

`Duplicate` is the key to comparing alternatives: copy a scenario you are happy with, load the copy, and make your changes there. The original is left untouched, so you can adjust one variable at a time and see the effect without losing your starting point.

Use **New Folder** to create a folder for grouping scenarios together.

## Organising Scenarios

The right-click menu on any scenario or folder provides the usual organisation tools:

* **Cut** / **Copy** / **Paste** - move or copy a scenario (or a whole folder of scenarios) to a different place in the tree. Pasting onto a folder places the item inside it.
* **Rename** - give a scenario or folder a more meaningful name.
* **Delete** - remove a scenario or folder. Deleting a folder also removes everything inside it.
* **Sort** - choose how the tree is ordered: by `Name`, `Created On`, or `Modified On`, in either ascending or descending order.

`Cut`, `Copy`, `Paste` and `Delete` all work on **several selected items at once**, so you can reorganise or clear out a batch of scenarios in one go rather than one at a time.

## Tags

Any scenario can be given one or more **tags** - short free-text labels that appear next to its name. Tags are a quick way to mark and group scenarios according to your own conventions, for example `Approved`, `Baseline`, `Q3`, or `For Review`.

Add a tag with `Add Tag`, and remove one with `Delete Tag`, both from the right-click menu.

## Tracked Scenarios

Each scenario has a small eye-shaped toggle next to its name. Switching it on marks the scenario as **tracked**.

Tracked scenarios are the ones included in the [[Scenario chart|Scenario-chart]], where their metrics are plotted together for comparison. This lets you select exactly which subset of your scenarios you want to compare, while leaving the rest out of the picture. Folders cannot be tracked, only individual scenarios.

## Unsaved Changes

Just as the application title bar marks an unsaved project with an asterisk, the `Scenarios` panel marks any scenario with unsaved edits with an asterisk in front of its name (e.g. `*Base`). This makes it easy to see at a glance which scenarios you have changed since the file was last saved.

Saving the file (`File -> Save`) stores **all** of the scenarios in the file together, along with their organisation, tags and tracking choices.

For more details see:

* [[Scenario chart|Scenario-chart]]
* [[Inputs|Inputs]]
* [[Outputs|Outputs]]

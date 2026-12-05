projectplan.net is built from a set of dockable panels and tabs - the `Activities` grid, the charts, the `Scenarios` panel, the metrics, and so on. You are not stuck with the default arrangement: panels can be moved, docked to a different edge, stacked as tabs, resized, or floated into their own window, so you can set the application up the way that suits how you work.

[![Sample layout with the Gantt chart docked beside the Activities grid](assets/sample_layout.png)](assets/sample_layout.png)

## Saving Your Layout

Once you have arranged things the way you like, choose `Settings -> Save Layout` (or press `Ctrl+L`) to remember it. The saved layout is reused the next time you open the application, so your preferred working setup is always there waiting for you.

## Resetting the Layout

If your panels end up somewhere awkward - or you simply want to start again from the standard arrangement - choose `Settings -> Reset Layout`. This returns everything to its default position, undoing any rearranging you have done.

**Note**: when a new version of projectplan.net adds panels - as v0.11.0 does with `Simulation`, `Simulation Chart` and `Simulation Metrics` - a layout saved by an earlier version has no place for them. The application starts with the default arrangement the first time, so that the new panels appear; rearrange and save again to get your own layout back.

## The Main Window

The main window remembers where you left it: it opens at the place and size it had when you closed it, and maximized if it was maximized. If that place is no longer on a screen - for example after you unplug a second monitor - it opens at the usual place instead, so that you can always reach it.

If the application cannot read its saved settings when it starts - after a disk problem, say - it starts with the default settings instead and tells you so, keeping the unreadable file under a new name instead of deleting it.

## Grid Arrangements

The data grids throughout the application - for activities, resources, holidays and so on - also remember how you have arranged them. Reordering columns, resizing them, or sorting by a column is kept so that each grid keeps the shape you gave it rather than reverting every time. Each grid also remembers where you had scrolled to, so switching between tabs doesn't lose your place in a long list.

## Themes

The overall look of the application can be changed via `Settings -> Themes`. Alongside the standard `Default`, `Light` and `Dark` themes there are several colour schemes to choose from - `Aquatic`, `Desert`, `Dusk` and `NightSky` - so you can pick whichever is easiest on your eyes. The charts and graphs follow the selected theme too.

[![Sample application in the Dark theme](assets/sample_theme.png)](assets/sample_theme.png)

For more details see:

* [[Inputs|Inputs]]
* [[Outputs|Outputs]]

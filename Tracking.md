Projectplan.net is not intended as a project tracker. However, it does offer some basic tracking capability.

As with all other aspects of running a project, projectplan.net does not place activities at the centre of tracking. Instead it tries to keep things simple and more reflective of real life by measuring the level of progress achieved over time separately from the amount of effort expended over time. These two measurements have a tab each:

* **Effort Tracking** - how much time each resource spent on each activity.
* **Progress Tracking** - how complete each activity was.

The two are completely independent: progress can be recorded for an activity without any resource having booked time against it, and vice versa.

## Moving Between Days

Both tabs show a run of consecutive days as columns, spreadsheet style, and both work the same way at the bottom of the tab:

* The **pagination controls** step the window along one day at a time, so you can scroll back and forth through the life of the project.
* The `Sync to current date` button (the `↺` symbol) jumps straight to today, so you can record the latest figures without hunting through the calendar.

## Effort Tracking

The `Effort Tracking` tab measures the amount of effort expended over time, laid out as a **timesheet**.

Each resource gets its own collapsible section, headed by its name and ID. Sections start collapsed, so you can open just the resource you are filling in and leave the rest out of the way. Inside a section is that resource's timesheet: one row per activity, and a column per day. You enter the **percentage of the day** the resource spent on that activity in the relevant cell.

Use the `Add Activity` drop-down at the foot of a resource's timesheet to add another activity row to it.

**Note**: the total percentage booked across all activities for a given day is not restricted to 100% - a resource can be recorded as having worked more or less than a full day if that is what actually happened.

### Day Totals

Beneath each timesheet is a `Day Total` row, showing what the resource has booked for each day. Each total is colour-coded so an incomplete or over-booked day stands out at a glance:

* **Amber** - less than a full day booked.
* **Green** - exactly a full day booked.
* **Red** - more than a full day booked.

A day with nothing booked at all is left uncoloured.

<!-- TODO: replace with an up-to-date screenshot of the Effort Tracking timesheet showing expanded resource sections and colour-coded day totals, e.g. assets/sample_tracking_effort.png -->

## Progress Tracking

The `Progress Tracking` tab measures the level of progress achieved over time. Each activity is a row and each day is a column; you enter the percentage that the activity was complete on that day.

**Note**: the maximum level of progress for a given activity is 100%. It is also possible for the level of progress to go down as well as up over time.

To save you hunting for the latest figure, the **most recent recorded progress** for each activity is shown as a small boxed percentage next to its name, coloured amber while the activity is still short of 100% and green once it is complete. The same boxed figure appears in the **Completed** column of the [[Activities|Activities]] tab.

<!-- TODO: replace with an up-to-date screenshot of the Progress Tracking grid showing the colour-coded completion badges, e.g. assets/sample_tracking_progress.png -->

## Finding the Latest Entry

Both tabs have a fast navigation button in the `Find` column, which helps you jump to the most recent day for that row that has a value in it:

* `>>` means that the most recent day is later and to the right
* `<<` means that the most recent day is earlier and to the left
* `==` means that you are currently on the most recent day
* `-` means that no valid entries appear in the row

In the `Effort Tracking` tab the same button also appears on each resource's section header, so you can find a resource's most recent entry without expanding it first.

## Removing Resources and Activities

Please be aware that, if a resource is removed from a project, then all the corresponding tracking entries for that resource will be removed as well.

Likewise, if an activity is removed, then all the corresponding progress entries for that activity are removed, along with every effort entry booked against it across all resources.

As such, if historical tracking accuracy is important, then it is recommended to leave any old resources and activities in the project in order to reflect the historical reality.

For more details see:

* [[Activities|Activities]]
* [[Gantt chart|Gantt-chart]]
* [[Earned-value analysis|Earned-value-analysis]]

## Project Start Date

Each project has a single start date, which appears in the `Project Start` date picker at the foot of the projectplan.net application. This needs to be a sensible value in order for the project to make sense, so ensure this value is accurate.

If the start date falls on a [[non-working day|Non-working-days]] - a Saturday, say, when weekends are not worked - the work begins on the first working day after it, and every date in the plan is counted from that day. The start date you chose is kept as it is, and a note beside the picker tells you when the work actually begins:

[![Sample Project Start picker with a Work starts on note](assets/sample_work_starts_on.png)](assets/sample_work_starts_on.png)

If you later change the calendar so that your start date becomes a working day again, the note disappears and the work begins on the start date itself.

## Today's Date

Each project also has a date to mark the current day, which appears in the `Today` date picker at the foot of the projectplan.net application. This value is used purely to illustrate the current date in the various charts, where it can be shown as a `Show Today` marker. Both [[tracking|Tracking]] tabs also have a `Sync to current date` button (the `↺` symbol) that jumps straight to today.

## Displaying Dates

Projectplan.net can display time periods as either days (i.e. the raw number of days required) or as corresponding calendar dates. You can toggle this setting via the menu bar (`Settings -> Show Dates`) or via the keyboard shortcut (`Ctrl+D`).

### Classic Dates

There are two common ways of writing down when an activity finishes, and the `Settings -> Use Classic Dates` option (keyboard shortcut `Ctrl+F`) switches between them:

* **Off (the default)** - a finish is the moment the work is complete, which is the start of the next working day. A five-day activity that starts on a Monday shows a finish of the following Monday. The advantage is that an activity's finish is exactly the start of whatever follows it, so the dates along a chain of activities line up.
* **On** - a finish is the last day that is worked. The same activity shows a finish of the Friday, which is how Microsoft Project and most calendars would put it. A milestone is shown on the day it is reached.

The schedule is identical either way; only the way finish dates are shown, and typed in, changes. That includes the **Maximum LFT** of an activity (see [[Activities|Activities]]): for work that must be done by the end of a Friday, enter that Friday with `Use Classic Dates` on, or the following Monday with it off.

## Non-Working Days

Projectplan.net can take non-working days into account when scheduling a project, so that work is only ever planned on days that are actually available. You can choose how non-working days are treated via the menu bar (`Settings -> Non-Working Days`):

* **None** - every day is treated as a working day.
* **Weekends** - Saturdays and Sundays are treated as non-working days.
* **Custom Calendar** - you define your own non-working days, including recurring holidays.

For full details of the custom calendar see [[Non-Working Days|Non-working-days]].

## Default Settings

The choices for `Show Dates`, `Use Classic Dates` and `Non-Working Days` can also be set as defaults for new projects via `Settings -> Default Settings`, so each fresh project starts the way you prefer.

Altering how dates should be displayed will be reflected in the following tabs:

* [[Activities|Activities]]
* [[Resources|Resources]]
* [[Gantt chart|Gantt-chart]]
* [[Earned-value analysis|Earned-value-analysis]]
* [[Duration|Duration]]

For more details see:

* [[Non-Working Days|Non-working-days]]
* [[Tracking|Tracking]]

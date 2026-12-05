By default, projectplan.net treats every calendar day as a working day: activities are scheduled back to back with no gaps for weekends or public holidays. **Non-working days** let you tell the planner which days no work happens on, so that the schedule lines up with a realistic working calendar.

When non-working days are in effect, activity durations skip over them. An activity that takes three days of work but starts the day before a two-day weekend will simply continue on the other side of it, rather than finishing during days when nobody is working.

## Choosing How Non-Working Days Work

The mode is chosen from `Settings -> Non-Working Days`, where you pick one of three options:

* **None** - every day is a working day. This is the classic behaviour and the simplest to reason about.
* **Weekends** - Saturdays and Sundays are treated as non-working, everything else is a working day. A good fit for most ordinary projects.
* **Custom Calendar** - you decide exactly which days are non-working by building your own calendar of holidays (see below). Use this when you need to account for public holidays, company shutdowns, or any other recurring days off.

In `Weekends` mode the holidays list is not used at all. In `Custom Calendar` mode *only* the holidays in the list are days off, so Saturdays and Sundays are worked unless a holiday says otherwise. A new project's list therefore starts with a holiday for the weekends, alongside Christmas Day and New Year's Day; delete or change it if your working week is different.

You can set a default for new projects under `Settings -> Default Settings -> Non-Working Days`, so that every file you create starts with the working pattern you usually want.

## Building a Custom Calendar

When you choose `Custom Calendar`, the days off are taken from the holidays listed in the **Non-Working Day Settings** panel. Each entry is one holiday - a single day off, or a repeating pattern of days off - and together they make up your working calendar.

Each holiday has:

* a **Name**, so you can recognise it (e.g. `Christmas Day`, `Summer Shutdown`),
* a **Start Date**, the first day the holiday falls on,
* **Non-Working Days**, a plain-English description of when the holiday falls and how (or whether) it repeats (for example, `every week on Friday, Saturday and Sunday`),
* and optional **Notes**.

Right-click anywhere in the panel to manage the list:

* **Add** - create a new holiday.
* **Duplicate** - make a copy of the selected holiday, handy when two holidays share a similar pattern.
* **Edit** - open the holiday in the calendar editor (see below).
* **Delete** - remove the selected holidays.
* **Copy Table** - copy the whole list to the clipboard, ready to paste into a spreadsheet or report.

## The Calendar Editor

Choosing `Edit` opens the `Edit Custom Calendar` editor, where you describe when a holiday happens and how often it repeats.

* **Starts** - the date the holiday first occurs.
* **Ends** - how long the repetition continues. A holiday can run forever (`Never`), stop on a particular date (`On date`), or stop after a set number of occurrences (`After ... occurrences`).
* **Recurrence Pattern** - how the holiday repeats:
  * **None** - a one-off day off that does not repeat.
  * **Daily**, **Weekly**, **Monthly** or **Yearly** - repeat at the chosen frequency. An **Interval** lets you space the repeats out (for example, every 2 weeks).
  * For **Weekly** patterns you also pick which days of the week it falls on.
  * For **Monthly** and **Yearly** patterns you can pin the holiday to a specific date (for example, the 25th) or to a relative position (for example, the last Monday of the month, or the first Monday of May).

As you build the pattern, the editor shows a plain-English description of the rule you have created, so you can confirm it reads the way you intended - for example, *"every year on the 25th day in December"* - before saving.

## Limits of the Calendar

A few rules keep the calendar workable:

* A plan is scheduled in whole days, so a holiday can repeat daily, weekly, monthly or yearly, but not more often than that.
* A scenario can have up to 1,000 holidays.
* There must be something left to work on. If the calendar has no working day in the year after the project start - for example because of a daily holiday that never ends - or if the schedule runs into more than a year of days off in a row, the plan fails to compile with error `P0080`.

If the [[project start|Dates]] falls on a non-working day, the work begins on the next working day.

## Seeing Non-Working Days

Non-working days are shaded on the [[Gantt chart|Gantt-chart]], so you can see at a glance where the gaps in the schedule fall and why activities are spread out the way they are. The shading can be toggled with `Show Non-Working Days`.

Your working calendar is stored alongside everything else when you save the file, so the holidays you define travel with the project.

[![Sample Non-Working Day Settings tab](assets/sample_non_working_days.png)](assets/sample_non_working_days.png)

For more details see:

* [[Dates|Dates]]
* [[Gantt chart|Gantt-chart]]
* [[Inputs|Inputs]]
* [[Outputs|Outputs]]

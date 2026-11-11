Nobody knows exactly how long an activity will take. Rather than committing to a single figure, projectplan.net lets you give each activity three:

* **Optimistic** - how long it takes if everything goes well.
* **Most Likely** - how long you actually expect it to take.
* **Pessimistic** - how long it takes if things go badly.

These are entered in the `Activities` tab (see [[Activities|Activities]]). The `Most Likely` column is the one that used to be called `Duration`.

[![Sample three-point estimates](assets/sample_estimates.png)](assets/sample_estimates.png)

You do not have to fill in all three. The optimistic and pessimistic estimates simply follow the most likely estimate until you edit them, so an activity where you only enter `Most Likely` behaves exactly as it always has. Plans saved by earlier versions open the same way, with all three estimates equal to the old duration, so nothing about their schedule changes.

## Expected Duration

From the three estimates projectplan.net works out two further figures, shown in read-only columns:

* **Expected** - the duration that is actually scheduled. It is a weighted average that leans towards the most likely estimate: (Optimistic + 4 x Most Likely + Pessimistic) / 6, rounded to the nearest whole day.
* **Std Dev** - the standard deviation, a measure of how uncertain the estimate is: (Pessimistic - Optimistic) / 6. The wider the gap between your optimistic and pessimistic estimates, the larger it is.

It is the `Expected` duration, not the most likely one, that drives everything else: the schedule, the [[Gantt chart|Gantt-chart]], the graphs, and the cost and effort figures. So an activity estimated at 4, 5 and 12 days is scheduled for 6 days, reflecting the risk on its pessimistic side. When all three estimates are the same, the expected duration is that same figure.

## Rules

The three estimates must stay in order: the optimistic estimate cannot be more than the most likely, and the pessimistic estimate cannot be less.

* If you enter an optimistic or pessimistic estimate that breaks this, it is corrected to the nearest allowed value and the cell is flagged.
* If you change the most likely estimate so that it passes one of the others, that estimate moves with it.
* A [[milestone|Activities]] has no duration, so all three of its estimates are 0.

## Resetting Estimates

To discard the optimistic and pessimistic estimates of one or more activities, highlight them, right-click, and choose `Reset Estimates`. Both go back to following the most likely estimate, and the activity is once again scheduled for exactly that duration.

## Resizing in the Gantt Chart

Dragging the end of a bar in the [[Gantt chart|Gantt-chart]] changes the duration of the activity. For an activity with estimates of its own, all three move together by the same number of days, so the bar ends where you let go and the spread between the estimates is preserved.

A bar cannot be dragged shorter than its estimates allow: it stops once the optimistic estimate reaches 0. To shorten the activity further, edit its estimates in the `Activities` tab.

## Importing and Exporting

The estimates are included when a project is exported to Excel (see [[Outputs|Outputs]]), alongside the expected duration, and are read back when a workbook is imported (see [[Inputs|Inputs]]). A row with a most likely estimate uses its estimates; a row without one uses its duration, as before.

A Microsoft Project file carries a single duration for each activity, which becomes the most likely estimate.

## Why Bother?

On their own the estimates give you a more realistic schedule, since an activity with a long pessimistic tail is given a little more room. Their real value, though, is that they let projectplan.net work out how confident you can be in the finish date. See [[Schedule simulation|Schedule-simulation]].

For more details see:

* [[Activities|Activities]]
* [[Schedule simulation|Schedule-simulation]]
* [[Gantt chart|Gantt-chart]]
* [[Duration|Duration]]

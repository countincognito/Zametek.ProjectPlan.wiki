The `Scenario Chart` lets you compare several plans at a glance. Instead of looking at one project in isolation, it plots each of your scenarios as a point on a graph, so you can see how they stack up against one another across whatever measures matter to you.

This is the natural companion to the [[Project Scenarios|Project-scenarios]] feature: once a file holds a family of related plans - a baseline, an optimistic variant, a worst-case variant, and so on - the `Scenario Chart` is where you bring them together and weigh them up.

## What the Chart Shows

Each point on the chart represents one scenario. Its position is decided by the measures you pick: one for the horizontal axis and one (or two) for the vertical axes. For example, you might put total cost along the bottom and overall risk up the side, then see at a glance which plans give you the best balance of the two.

Only the scenarios you have marked as **tracked** appear on the chart. The eye-shaped toggle in the `Scenarios` panel decides which plans are included, so you can focus the comparison on just the handful you care about and leave the rest out. See [[Project Scenarios|Project-scenarios]] for how tracking works.

## Choosing the Axes

Right-click the chart to choose what each axis measures. The `X Axis Metric` menu sets the horizontal measure, and the `Y1 Axis Metric` menu sets the vertical one. You can choose from a wide range of measures, including:

* the various **risk** scores for the plan,
* its overall **duration**,
* **cost**, **billing** and **margin** totals,
* **effort** and **efficiency** figures,
* the **headcount** needed - `Peak Headcount`, `Average Headcount` and `Peak to Average Headcount` (see [[Headcount|Headcount]]),
* and measures of the network's **complexity**.

Pick whichever pair best captures the trade-off you are exploring. Setting an axis to `None` leaves it empty.

A tracked scenario that has compilation errors has no metrics, so it is plotted with all of its values at 0. If a point sits unexpectedly at zero, load that scenario and fix its errors.

A **second vertical axis** is also available: the `Y2 Axis Metric` menu plots an additional measure on the right-hand side of the chart, with its own scale. This lets you compare two measures against the same horizontal axis at once - for example, plotting both cost and risk against duration - without one drowning out the other when their scales differ.

## Trend Lines

To help reveal a relationship between your chosen measures, you can overlay a **trend line** through the points. Each vertical axis has its own menu - `Y1 Curve Fitting` and `Y2 Curve Fitting` - offering a range of shapes: a straight line, or various curves, and you can also turn either off entirely. When a trend line is shown, the formula that describes it is displayed beneath the chart, so you can read off the relationship as well as see it.

`Y1 Absolute Curve Fitting` and `Y2 Absolute Curve Fitting` draw the fitted curve as absolute values, so it never dips below zero. This is useful when the measure itself only makes sense as a magnitude and you care how big the effect is rather than which side of zero it falls on.

A trend line needs enough *different* values along the horizontal axis, not just enough scenarios: a straight line needs at least two, and each extra term of a curve needs one more (a cubic needs four, for example). Scenarios that share the same horizontal value count only once. If there are too few, or the chosen shape cannot pass through the points at all (an exponential curve through a value of zero, say), the chart shows the points on their own, with no trend line and no formula, rather than a curve that means nothing.

## Rates of Change

Once a curve fitting is in place, `Show Y1 Derivative` and `Show Y2 Derivative` swap the fitted curve for its **first derivative** - in other words, its rate of change. Instead of "how much does cost rise as duration rises?", the derivative answers "how *quickly* is it rising at each point?", which is the natural way to spot where a trade-off starts to bite: the point where a little more duration begins buying you a lot more cost.

The axis is relabelled to show what is being plotted, in the form `d(cost) / d(duration)`. Because the scenario points belong to the fitted curve rather than to its derivative, they are not drawn alongside it. These options only become available once the corresponding axis has a curve fitting selected, and if no curve can be fitted (see above) the chart falls back to the ordinary view.

## Labelling and Saving

A few more options are available from the right-click menu:

* **Show Y1 Names** and **Show Y2 Names** label each point on that axis with the name of the scenario it represents, so you can tell the plans apart without guessing.
* **Copy Image** copies the chart to the clipboard, ready to paste straight into a document or email.
* **Save As** saves the chart as an image file, ready to drop into a report or presentation.
* **Export CSV Files...** saves the data behind the chart as two CSV files, named after the file name you choose: `-points`, with the values of every point on each vertical axis, and `-fits`, with each trend line's shape, its r² (how closely it follows the points) and its coefficients. The coefficients are saved with all their digits, so you can work with the exact curve in a spreadsheet - to find where a trade-off turns, for example.
* **Reset** returns the chart to its default view.

[![Sample scenario chart](assets/sample_scenario_chart.png)](assets/sample_scenario_chart.png)

For more details see:

* [[Project Scenarios|Project-scenarios]]
* [[Outputs|Outputs]]

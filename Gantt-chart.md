Projectplan.net produces a [Gantt chart](https://en.wikipedia.org/wiki/Gantt_chart), automatically rendered in the `Gantt Chart` tab whenever a project is compiled. Each activity is drawn as a horizontal bar laid out along a timeline, built from the same resource schedules shown in the `Output` tab. Even when compilation fails with an error, the chart is still drawn from the last known schedule, so you can see the state of the plan while you fix the problem.

All of the chart's options live in its **right-click menu**, so right-click anywhere on the chart to change what it shows.

## Bar Colours

Each bar is coloured according to its activity's severity - the same slack-based colour bands used by the [[arrow and vertex graphs|Arrow-graph]] - so the critical work stands out at a glance.

If you want a specific activity to keep a colour of your choosing instead, switch on its **Override Color** field in the [[Activities|Activities]] grid and pick a colour in its **Color** field. That activity's bar then always uses your chosen colour, which is handy for making a particular piece of work easy to spot regardless of its slack.

[![Sample Gantt chart with two activities using a colour override](assets/sample_gantt_color_override.png)](assets/sample_gantt_color_override.png)

## Adjusting Durations Directly

The Gantt chart is interactive. **Hold `Shift` and drag the right-hand edge of an activity's bar** to lengthen or shorten its duration, and a small tooltip follows your cursor showing the new duration as you drag. Because every edit triggers a recompile, the rest of the plan re-arranges itself around the change straight away - a quick, visual way to experiment with "what if this took a bit longer?" without going back to the [[Activities|Activities]] grid.

If the activity has [[three-point estimates|Three-point-estimates]] of its own, the optimistic, most likely and pessimistic estimates all move together by the same number of days, so the bar ends exactly where you let go and the spread between the estimates is kept. The bar stops shrinking once the optimistic estimate reaches zero; to go shorter than that, edit the estimates in the `Activities` grid.

## Grouping and Annotating

By default the bars are laid out by their start and end times. You can organise them instead with `Group by`, choosing to group by `Resource` or by `WorkStream` (or `None` for no grouping).

Groups can be wrapped in highlighted boxes using `Annotation Style`:

* **None** - no boxes.
* **Plain** - the boxes are highlighted in a neutral colour.
* **Color** - each box takes the colour of its resource or work stream.

Annotations work without grouping too: with `Group by` set to `None`, each activity is wrapped in its own box instead.

When groups are annotated, `Show Group Labels` adds the name of each resource or work stream to the corner of its box so you can tell them apart.

## Markers and Overlays

Several overlays can be switched on to add context to the timeline:

* **Show Slack** - reveals how much slack each activity has, so you can see which bars have room to move and which are critical.
* **Show Non-Working Days** - shades the [[non-working days|Non-working-days]] across the chart, so you can see the gaps the schedule leaves for weekends and holidays. (Available when dates are shown.)
* **Show Today** - draws a line at today's date to show where the project stands right now.
* **Show Milestones** - marks the project's milestones along the timeline (drawn as arrow heads).
* **Show Project Finish** - adds the project's finish point to the top right of the chart, shown as a number or a date depending on the `Show Dates` setting.
* **Show Tracking** - overlays any progress recorded in the [[Progress Tracking|Tracking]] tab on each bar. The overlay ends where the completed working days end, so on a bar that spans a weekend or holiday it never stops in the middle of the days off.

Here is an example with `Show Tracking` and `Show Non-Working Days` switched on. The pale part of each bar is the progress recorded so far:

[![Sample Gantt chart with tracked progress and non-working days](assets/sample_gantt_tracking.png)](assets/sample_gantt_tracking.png)

## Showing Connections

The `Show Connections` selector beneath the chart lets you trace dependencies. Pick one or more activities from the list and the chart draws the links between them and the activities they depend on, so you can follow a chain of work through the plan without the chart becoming a tangle of lines. Leave the selection empty to keep the view clean.

## Hiding Parts of the Plan

You can keep an activity, a resource or a work stream off this chart and the [[resource chart|Resource-chart]] without changing the plan. Switch on its **Hidden** field in the [[Activities|Activities]], [[Resources|Resources]] or [[Work Streams|Work-streams]] grid, or use the **Edit** dialog to change several at once. Hiding changes nothing but these two charts - the schedule, the metrics, the other charts and the exports all stay as they are - so the plan does not recompile when you switch it on or off. The setting is saved with the project.

An activity is hidden when:

* its own **Hidden** field is on;
* every work stream it belongs to is hidden - an activity that is also in a work stream that is shown stays, in that work stream's group;
* every resource the schedule put it on is hidden - an activity that is also on a resource that is shown stays, in that resource's group.

An activity with no work stream is never hidden by a work stream, and an activity done by an unnamed resource (the `Resource 1` of a plan with no resources) is never hidden by a resource.

A hidden activity has no bar, milestone, tracking mark or connection on the chart, and the group of a hidden resource or work stream is left out. A group with nothing left to show is left out too. The timeline still covers the whole project, and the project finish stays where it is.

To see everything again without changing any **Hidden** field, tick **Show Hidden** in the chart's right-click menu. Each chart has its own **Show Hidden**, and it is saved with the scenario. While **Show Hidden** is off and the chart leaves something out, a line above the chart reads "Filtered: hidden parts are not shown", so you, and anyone you send a copied or saved image to, can tell that the chart is not the whole plan.

In this example three management resources have been hidden, leaving the delivery team:

[![Sample Gantt chart with hidden resources and the Show Hidden option](assets/sample_gantt_hidden_menu.png)](assets/sample_gantt_hidden_menu.png)

## Saving and Copying the Chart

`Copy Image` copies the chart straight to the clipboard so you can paste it into a document or email, `Save As` exports it as an image file for reports, and `Reset` returns it to its default appearance.

Here is an example of a basic Gantt chart:

[![Sample Gantt chart](assets/sample_gantt.png)](assets/sample_gantt.png)

Here is an example of a grouped and annotated Gantt chart:

[![Sample grouped and annotated Gantt chart](assets/sample_gantt_grouped.png)](assets/sample_gantt_grouped.png)

For more details see:

* [[Outputs|Outputs]]
* [[Tracking|Tracking]]
* [[Non-Working Days|Non-working-days]]
* [[Activities|Activities]]

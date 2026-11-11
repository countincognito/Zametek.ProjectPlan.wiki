The `Resource Chart` shows how your resources are used across the life of the project. Time runs along the horizontal axis, and at each point the chart stacks up how much of each resource is in use, so you can see your overall resource load rise and fall as the project progresses.

Each resource is drawn as its own coloured band (using the colour set for it in the [[Resource Settings|Resources]]), and a legend identifies them. Stacked together, the bands make it easy to spot the **peaks**, where many resources are needed at once and you may be over-committing, and the **troughs**, where resources are sitting idle and there may be spare capacity to bring work forward.

## What the Chart Measures

The right-click `Allocation Mode` menu changes what the height of the chart represents, letting you look at resource usage through different lenses:

* **Resource** - how much resource is engaged over time, regardless of money. (This is what earlier versions of projectplan.net called the `Activity` mode.)
* **Cost** - the [[cost|Costs]] those resources represent over time.
* **Billing** - the [[billing|Billing-and-margins]] those resources generate over time.
* **Effort** - the [[effort|Effort-and-efficiency]] being expended over time.
* **Activity** - the resource time spent _actually working on activities_, as opposed to time when a resource is committed but idle. This mirrors the **Activity Allocation** set for each resource (see [[Resources|Resources]]), so it lines up with how on-activity cost, billing and effort are categorised.

<!-- TODO: add screenshot of the right-click Allocation Mode menu (Resource, Cost, Billing, Effort, Activity), e.g. assets/sample_allocation_mode.png -->

## Scheduled vs Unscheduled Work

The `Schedule Mode` menu controls which resource time is shown:

* **Scheduled** - only the time resources spend actually working on activities.
* **Unscheduled** - only the time resources are committed to the project but not working on anything (reserved but idle).
* **Combined** - both together, giving the full picture of committed resource time.

Comparing `Scheduled` against `Unscheduled` is a quick way to see how much of your resource commitment is productive and how much is being held in reserve.

## Appearance

The `Display Style` menu offers two ways of drawing the bands - **Slanted**, where usage changes are drawn as sloping transitions, and **Block**, where they are drawn as clean steps. Choose whichever you find easier to read.

Two markers can be overlaid from the right-click menu:

* **Show Today** draws a line at today's date, so you can see where the project stands right now.
* **Show Milestones** marks the project's [[milestones|Activities]] along the timeline.

## Saving and Copying the Chart

`Copy Image` copies the chart to the clipboard so you can paste it straight into a document or email, `Save As` exports it as an image file for use in reports, and `Reset` returns the view to its default.

[![Sample resource chart](assets/sample_resource_chart.png)](assets/sample_resource_chart.png)

For more details see:

* [[Resources|Resources]]
* [[Costs|Costs]]
* [[Billing and Margins|Billing-and-margins]]
* [[Effort and Efficiency|Effort-and-efficiency]]
* [[Outputs|Outputs]]

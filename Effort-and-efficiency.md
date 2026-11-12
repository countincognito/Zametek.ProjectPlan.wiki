Where [[duration|Duration]] measures how *long* a project takes from start to finish, **effort** measures how much *work* it contains - the total amount of resource time the plan consumes. **Efficiency** then tells you how well that resource time is actually being used.

These metrics are useful for spotting plans that look fine on the calendar but quietly tie up far more resource time than necessary, or that leave resources sitting idle while still committed to the project.

## Effort

Effort counts the resource time the schedule uses up. As with [[costs|Costs]], it is grouped into `Direct`, `Indirect` and `Other` figures using the same rules: time a resource spends working on activities is grouped by its **Activity Allocation**, and time committed between activities is grouped by its **Inter-activity Allocation** (see [[Resources|Resources]]).

* **Direct Effort** - all effort grouped as direct.
* **Indirect Effort** - all effort grouped as indirect.
* **Other Effort** - all effort grouped as other.
* **Total Effort** - the sum of all of the above; the total resource time committed to the project.

There is also an **Activity Effort** figure. This is the resource time spent actually carrying out activities, as opposed to time when a resource is committed to the project but not working on anything. The gap between `Total Effort` and `Activity Effort` is, in effect, the resource time that is being held but not used.

## Ignoring Effort for an Activity

Each activity has an **Ignore Effort** option. Switching it on leaves the activity in the schedule but excludes its work from the activity-effort figure - handy for activities that consume calendar time but shouldn't count as productive work (for example a waiting period or an externally-handled task).

## Efficiency

Efficiency expresses, as a single figure, how much of the committed resource time goes into actual activity work:

> **Efficiency = Activity Effort / Total Effort**

A high efficiency means resources spend most of their committed time doing real work, with little idle time. A low efficiency means a lot of resource time is being reserved but wasted - often a sign that resources are committed earlier or longer than they need to be, or that work could be rescheduled to pack their time more tightly.

Comparing efficiency across different [[scenarios|Project-scenarios]] is a good way to judge whether a change to the plan makes better use of your people, not just whether it finishes sooner. Its natural companion is the [[headcount|Headcount]], which shows how many people the plan needs at its peak compared with on average.

[![Sample Metrics panel](assets/sample_metrics.png)](assets/sample_metrics.png)

A detailed breakdown of effort and efficiency is included in the exported Excel file for the project. For a resource-by-resource view of the same figures - including each resource's own efficiency - see the [[Resource metrics|Resource-metrics]] tab.

For more details see:

* [[Duration|Duration]]
* [[Costs|Costs]]
* [[Resources|Resources]]
* [[Resource metrics|Resource-metrics]]
* [[Scenario chart|Scenario-chart]]

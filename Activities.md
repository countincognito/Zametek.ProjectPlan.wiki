Activities are one of the basic components of a project, and constitute the tasks that need to be completed for the project to end.

You can manage activities from the `Activities` tab. Right-click the list to bring up the full set of actions:

* **Add** - append a new activity to the end of the list.
* **Insert** - add a new activity directly above the selected one.
* **Add Milestone** - converge the selected activities onto a new milestone (see below).
* **Edit** - open the selected activities for editing in a dialog, which is handy for changing several at once.
* **Duplicate** - make a copy of the selected activity.
* **Renumber** - tidy up the activity IDs so they run in a clean sequence.
* **Reset Estimates** - make the optimistic and pessimistic estimates of the selected activities follow the most likely estimate again (see [[Three-point estimates|Three-point-estimates]]).
* **Delete** - remove the selected activities (highlight them first).

You can also **drag and drop** activities to change the order in which they are displayed, letting you arrange the list to match the way you think about the project. This display order is independent of the activities' IDs and dependencies; it only affects how the list is presented.

The right-click menu also offers **Copy Table**, which copies the whole grid to the clipboard ready to paste into a spreadsheet or report.

[![Sample Activities grid](assets/sample_activities.png)](assets/sample_activities.png)

## Fields

Each activity has a number of fields that are either editable or readonly. Editable fields appear as yellow cells and readonly fields appear as white cells.

These include:

* **ID** - the unique integer identifier for the activity
* **Activity Name** - (editable) the user-defined name for the activity
* **Most Likely** - (editable) a user-defined value representing the number of days you expect the activity to take (this field was previously called **Duration**)
* **Optimistic** - (editable) the number of days the activity would take if everything goes well; it follows **Most Likely** until you edit it
* **Pessimistic** - (editable) the number of days the activity would take if things go badly; it follows **Most Likely** until you edit it
* **Expected** - the duration that is actually scheduled, worked out from the three estimates above (see [[Three-point estimates|Three-point-estimates]])
* **Std Dev** - the standard deviation of the duration, a measure of how uncertain the estimate is
* **Dependencies** - (editable) a user-defined (comma-separated) list of activity IDs for upstream activities that must be completed before the activity can begin
* **Planning Dependencies** - (editable) a user-defined (comma-separated) list of activity IDs treated as soft, scheduling-only ordering constraints (see below)
* **Resource Dependencies** - a comma-separated list of activity IDs for upstream activities that must be completed before the activity can begin, created by virtue of the fact that the activity is allocated to one (or more) resources that are shared with the upstream activities, therefore the upstream activities must be completed before the necessary resources are available
* **Successors** - a comma-separated list of the activity IDs that depend on this activity (the downstream side of its dependencies), shown for reference
* **Dummy** - a toggle indicating whether or not the activity is a dummy (i.e. zero duration) created solely for the purpose of showing a specific relationship between other activities
* **Isolated** - a mark indicating that the activity has no dependencies and no successors, so it stands alone in the network rather than being connected to any other activity
* **Critical** - a toggle indicating whether or not the activity is on the critical path (i.e. zero total slack/TS)
* **EST (Earliest Start Time)** - the earliest an activity can start according to the critical path analysis and the availability of resources (displayed as either a day or a date)
* **LST (Latest Start Time)** - the latest an activity can start according to the critical path analysis and the availability of resources (displayed as either a day or a date)
* **EFT (Earliest Finish Time)** - the earliest an activity can finish according to the critical path analysis and the availability of resources (displayed as either a day or a date)
* **LFT (Latest Finish Time)** - the latest an activity can finish according to the critical path analysis and the availability of resources (displayed as either a day or a date)
* **TS (Total Slack)** - the amount of time that a specific activity can be delayed without affecting the project's final delivery deadline (TS = FS + IS)
* **FS (Free Slack)** - the amount of time that a specific activity can be delayed without affecting the scheduled deadlines of other downstream activities
* **IS (Interfering Slack)** - the amount of time that a specific activity can be delayed without affecting the project's final delivery deadline, but while still delaying the start of one (or more) downstream non-critical activities
* **Minimum FS (Minimum Free Slack)** - (editable) a user-defined value for the minimum FS that a given activity must have after a project is compiled
* **Minimum EST (Minimum Earliest Start Time)** - (editable) a user-defined value for the minimum EST that a given activity must have after a project is compiled (displayed as either a day or a date)
* **Maximum LFT (Maximum Latest Finish Time)** - (editable) a user-defined value for the maximum LFT that a given activity must have after a project is compiled (displayed as either a day or a date)
* **Target Work Streams** - (editable) defines the list of work streams into which a given activity is grouped
* **Target Resources** - (editable) defines the list of resources to which a given activity can be allocated
* **Ignore Cost** - (editable) a mark signifying that the cost of a specific activity should not be included in the non-indirect cost of a project
* **Ignore Billing** - (editable) a mark signifying that the billing of a specific activity should not be included in the project's billing (and therefore margin)
* **Ignore Effort** - (editable) a mark signifying that the effort of a specific activity should not be included in the non-indirect effort of a project
* **Ignore Risk** - (editable) a mark signifying that the activity should be left out of the project's risk metrics
* **Hidden** - (editable) a mark signifying that the activity should be left out of the [[Gantt chart|Gantt-chart]] and the [[resource chart|Resource-chart]]. It changes nothing else, so the plan does not recompile when you change it (see [[Hiding Parts of the Plan|Gantt-chart#hiding-parts-of-the-plan]])
* **Override Color** - (editable) when switched on, the activity's bar in the [[Gantt chart|Gantt-chart]] uses the activity's own **Color** instead of the standard severity-based colouring
* **Color** - (editable) the custom colour used for the activity when **Override Color** is switched on
* **Resource Operator** - (editable) defines how target resources are allocated a given activity during project compilation: when `AND` then all target resources are allocated the activity; when `AND (Enabled)` then all target resources that are currently _enabled_ are allocated the activity (any disabled ones are skipped); when `OR` then only one of the target resources is allocated the activity
* **Allocated to Resources** - displays resources to which the activity was allocated after project compilation
* **Completed** - the most recent percentage that a given activity is marked as completed in the [[Progress Tracking|Tracking]] tab, shown as a boxed figure coloured amber while the activity is incomplete and green once it reaches 100%
* **Notes** - (editable) the user-defined field for any additional information

## Dependencies and Planning Dependencies

There are two ways to say that one activity should come before another.

* **Dependencies** are genuine, logical "must finish before" links - the upstream activity has to be complete before this one can really begin, because of how the work actually fits together.
* **Planning Dependencies** are softer. They are extra ordering constraints you impose purely for planning reasons - sequencing work to manage risk, or simply because you prefer to tackle things in a certain order - even though there is no real-world requirement for it.

Both kinds influence the schedule in the same way, so the activity is ordered after whatever it depends on. The difference is that planning dependencies are kept separate from your genuine logical network, so you can experiment with how you'd *like* the work sequenced without muddying the record of what truly must happen before what. This makes it easy to add or remove planning preferences later without losing track of the real dependencies underneath.

For more details see:

* [[Project compilation|Project-compilation]]

## Minimum FS, Minimum EST and Maximum LFT

By default, projectplan.net will try to minimise the scheduled time required to complete a project using some simple network heuristics. However, there are occasions when it is necessary to inject additional slack into a project (e.g. in order to reduce risk of schedule slippage).

Projectplan.net allows the user to increase a project's available slack in two ways (depending on preference):

* **Minimum FS (Minimum Free Slack)** - by editing this field, the user forces projectplan.net to ensure that an activity has a minimum amount of free slack once the project is compiled
* **Minimum EST (Minimum Earliest Start Time)** - by editing this field, the user prevents projectplan.net from scheduling an activity _before_ a given point in time (this has the effect of increasing slack for any upstream dependencies)

Similarly, the value in the **Maximum LFT (Maximum Latest Finish Time)** field prevents projectplan.net from scheduling an activity _after_ a given point in time. It is a firm limit that pins the activity, not a target that can be overshot: unlike [Microsoft Project](https://products.office.com/en-GB/project/compare-microsoft-project-management-software), projectplan.net never schedules past it and reports negative slack. Instead, if the activities that come before it cannot finish in time for it to meet its Maximum LFT, the plan fails to compile with error `C0010` (`Invalid activity constraints`), and the `Output` tab lists the ID of the activity concerned with each constraint it cannot meet. Loosen the constraint, or change the work that leads up to it, to fix the plan.

In a [[schedule simulation|Schedule-simulation]], an iteration whose durations would make an activity miss its Maximum LFT counts as a failed iteration, and the simulation reports how often each activity missed it.

In order to fix an activity to a given period, simply set the **Minimum EST** and the **Maximum LFT** to the start and end times of that period. The period must be at least as long as the activity itself; if it is shorter, the plan fails to compile with error `P0030`.

**Note**: the fields **Minimum FS** and **Maximum LFT** cannot be set at the same time.

When dates are shown, **Minimum EST** and **Maximum LFT** are entered as dates, and a few rules apply:

* A date that falls on a [[non-working day|Non-working-days]] counts as the next working day, so an activity can never start before its **Minimum EST** date.
* A date before the project start cannot be met, so the schedule uses the project start in its place and the cell is flagged with a warning. This is usually a slip, such as the wrong year.
* How a **Maximum LFT** date is read depends on the `Use Classic Dates` setting (see [[Dates|Dates]]).

For more details see:

* [[Project compilation|Project-compilation]]

## Target Work Streams

Each activity has a **Target Work Streams** field: this is displayed as a drop-down list where the user can specify that the corresponding activity should be grouped into the subset of selected work streams.

Activities with allocated work streams can be grouped and annotated accordingly when presented in the Gantt chart (see [[Gantt chart|Gantt-chart]])

A more significant use of work streams is when a work stream is also marked as a `Phase`. A work stream, that is also a phase, can be used to determine the period for which the cost of an indirect resource is calculated.

For more details see:

* [[Work Streams|Work-streams]]
* [[Resources|Resources]]

## Target Resources

Each activity has a **Target Resources** field: this is displayed as a drop-down list where the user can specify that the corresponding activity can only be assigned to the subset of selected resources. This means that when an activity is due to start, even if the selected target resources are unavailable and another resource is available, projectplan.net will delay the start time for that activity until one (or more) of the target resources is available.

Inline with the **Target Resources** field, each activity also has a **Resource Operator** field: this is displayed as a drop-down list with three choices for how the selected target resources are used:

* **AND** - the activity must be allocated to _all_ of the selected target resources. If any one of them has been disabled (or is otherwise unavailable), the activity cannot proceed.
* **AND (Enabled)** - the activity is allocated to all of the selected target resources that are currently _enabled_, quietly skipping any that have been disabled. This is the more forgiving version of `AND`: disabling one of the listed resources no longer blocks the activity, it simply goes ahead with whichever of them are still enabled. This makes it easy to disable a resource for a quick comparison without having to edit every activity that targets it (see [[Resources|Resources]] for disabling resources).
* **OR** - the activity is allocated to only _one_ of the selected target resources.

Many project planning tools will only offer the equivalent of the `AND` operator when handling allocation to resources; the `AND (Enabled)` and `OR` operators allow projectplan.net greater degrees of freedom during compilation.

[![Sample Resource Operator drop-down](assets/sample_resource_operator.png)](assets/sample_resource_operator.png)

For more details see:

* [[Resources|Resources]]

## Explicit Targets

If the **Target Resources** field is left empty, then projectplan.net will allocate the corresponding activity to the first available resource it can find. However, this depends on whether or not an available resource is marked as an **Explicit Target**. If a resource is marked as an explicit target then projectplan.net will only allocate it an activity if (**and only if**) that same resource is listed in the activity's **Target Resources** field. If a resource is _not_ marked as an explicit target, then any activity can be allocated to it if:

* The activity has an empty **Target Resources** field; or
* The activity has included the resource in its **Target Resources** field

For more details see:

* [[Resources|Resources]]
* [[Explicit Targets and Target Resources|Explicit-targets-and-target-resources]]

## No Cost Activities

If an activity is marked with the **Ignore Cost** field, then any cost incurred by a resource with `Direct` or `None` inter-activity allocation will be ignored in the final calculation. However, the cost of resources with an `Indirect` inter-activity allocation remains unchanged if they are assigned such an activity.

When combined with the **Minimum EST** and the **Maximum LFT** fields, the **Ignore Cost** field can be used to include vacation times or periods when specific resources as unavailable.

For more details see:

* [[Resources|Resources]]

## No Effort Activities

If an activity is marked with the **Ignore Effort** field, then any effort incurred by a resource with `Direct` or `None` inter-activity allocation will be ignored in the final calculation. However, the effort of resources with an `Indirect` inter-activity allocation remains unchanged if they are assigned such an activity.

When combined with the **Minimum EST** and the **Maximum LFT** fields, the **Ignore Effort** field can be used to include vacation times or periods when specific resources as unavailable.

For more details see:

* [[Resources|Resources]]

## No Billing and No Risk Activities

Alongside **Ignore Cost** and **Ignore Effort**, two further marks let you fine-tune what an activity contributes to:

* **Ignore Billing** leaves the activity in the schedule but excludes it from the project's [[billing and margin|Billing-and-margins]]. This is useful for work you are not charging for, such as internal or goodwill tasks.
* **Ignore Risk** leaves the activity out of the project's [[risk metrics|Activity-risk]]. This is handy for activities that shouldn't skew the risk picture - for example padding, vacation periods, or externally-handled work.

For more details see:

* [[Billing and Margins|Billing-and-margins]]
* [[Activity risk|Activity-risk]]

## Milestones

Milestones are just dummy activities that can be used to converge dependencies for specific upstream activities. Simply highlight the activities you wish to converge to a common milestone and use the `Add Milestone` button. A new milestone activity will be added to the project and the necessary activity dependencies updated.

Since projectplan.net automatically performs transitive reduction during project compilation, there is no need to clean up the existing dependencies. This also means that, in order to remove a milestone, all you need to do is delete the milestone activity and the original activity dependency network will be restored.

For more details see:

* [[Project compilation|Project-compilation]]

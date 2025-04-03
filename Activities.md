Activities are one of the basic components of a project, and constitute the tasks that need to be completed for the project to end.

You can add or remove activities from a project using the `Add` and `Delete` buttons (respectively) in the `Activities` tab. You will need to highlight the activities you wish to remove before the `Delete` button will work.

## Fields

Each activity has a number of fields that are either editable or readonly. Editable fields appear as yellow cells and readonly fields appear as white cells.

These include:

* **ID** - the unique integer identifier for the activity
* **Duration** - (editable) a user-defined value representing the number of days required to complete the activity
* **Activity Name** - (editable) the user-defined name for the activity
* **Dependencies** - (editable) a user-defined (comma-separated) list of activity IDs for upstream activities that must be completed before the activity can begin
* **Resource Dependencies** - a comma-separated list of activity IDs for upstream activities that must be completed before the activity can begin, created by virtue of the fact that the activity is allocated to one (or more) resources that are shared with the upstream activities, therefore the upstream activities must be completed before the necessary resources are available
* **Dummy** - a toggle indicating whether or not the activity is a dummy (i.e. zero duration) created solely for the purpose of showing a specific relationship between other activities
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
* **Ignore Effort** - (editable) a mark signifying that the effort of a specific activity should not be included in the non-indirect effort of a project
* **Resource Operator** - (editable) defines how target resources are allocated a given activity during project compilation: when `AND` then all target resources are allocated the activity; when `OR` then only one of the target resources is allocated the activity
* **Allocated to Resources** - displays resources to which the activity was allocated after project compilation
* **Completed** - the percentage that a given activity is marked as completed in the `Tracking` tab
* **Notes** - (editable) the user-defined field for any additional information

## Minimum FS, Minimum EST and Maximum LFT

By default, projectplan.net will try to minimise the scheduled time required to complete a project using some simple network heuristics. However, there are occasions when it is necessary to inject additional slack into a project (e.g. in order to reduce risk of schedule slippage).

Projectplan.net allows the user to increase a project's available slack in two ways (depending on preference):

* **Minimum FS (Minimum Free Slack)** - by editing this field, the user forces projectplan.net to ensure that an activity has a minimum amount of free slack once the project is compiled
* **Minimum EST (Minimum Earliest Start Time)** - by editing this field, the user prevents projectplan.net from scheduling an activity _before_ a given point in time (this has the effect of increasing slack for any upstream dependencies)

Similarly, the value in the **Maximum LFT (Maximum Latest Finish Time)** field prevents projectplan.net from scheduling an activity _after_ a given point in time. Much like [Microsoft Project](https://products.office.com/en-GB/project/compare-microsoft-project-management-software), this can sometimes result in the project compilation producing negative values. These should be fixed as soon as possible when they appear.

In order to fix an activity to a given period, simply set the **Minimum EST** and the **Maximum LFT** to the start the end times of that period.

**Note**: the fields **Minimum FS** and **Maximum LFT** cannot be set at the same time.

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

Inline with the **Target Resources** field, each activity also has a **Resource Operator** field: this is displayed as a drop-down list where the user can specify whether the activity must be allocated to all the selected target resources (`AND`), or allocated to only one of the selected target resources (`OR`). Many project planning tools will only offer the equivalent of the `AND` operator when handling allocation to resources; the `OR` operator allows projectplan.net greater degrees of freedom during compilation.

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

## Milestones

Milestones are just dummy activities that can be used to converge dependencies for specific upstream activities. Simply highlight the activities you wish to converge to a common milestone and use the `Add Milestone` button. A new milestone activity will be added to the project and the necessary activity dependencies updated.

Since projectplan.net automatically performs transitive reduction during project compilation, there is no need to clean up the existing dependencies. This also means that, in order to remove a milestone, all you need to do is delete the milestone activity and the original activity dependency network will be restored.

For more details see:

* [[Project compilation|Project-compilation]]

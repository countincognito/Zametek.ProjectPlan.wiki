Resources are the other basic components of a project (along with activities), and constitute the assets or individuals to whom activities are allocated. 

Most project planning tools place activities/tasks at the centre of how projects are managed; this usually means that resources are (conceptually) allocated to activities. However, this is not always how real-life works: often you have no choice but to run a project with the resources that are available.

Projectplan.net works the other way round: resources are real-world items (i.e. assets or individuals) and it is the activities that get allocated to _them_. This makes it more reflective of how projects are planned and managed in real life - it is the resources that are at the centre of how projects are planned, not the activities.

## Resource Settings

You can manage resources from the `Resource Settings` tab by right-clicking the list, which offers:

* **Add** - add a new resource.
* **Duplicate** - make a copy of the selected resource.
* **Edit** - open the selected resources for editing in a dialog, useful for changing several at once.
* **Renumber** - tidy up the resource IDs so they run in a clean sequence.
* **Delete** - remove the selected resources (highlight them first).
* **Disable Resources** - ignore all listed resources during compilation (see below).

You can also **drag and drop** resources to change their display order.

The right-click menu also offers **Copy Table**, which copies the whole grid to the clipboard ready to paste into a spreadsheet or report.

When no resources are specified, then projectplan.net will automatically assume that infinite resources are available and dynamically add the necessary "phantom" resources during compilation behind the scenes. This can be a starting point for estimating roughly how many resources will be required in a well designed project. Any phantom resources will be costed according to the `Default Unit Cost` setting at the bottom of the `Resource Settings` tab. A `Default Unit Billing` is provided alongside it, so new resources start with a sensible billing rate too.

[![Sample Resource Settings grid](assets/sample_resource_settings.png)](assets/sample_resource_settings.png)

## Disabling Resources

Projectplan.net can be forced to ignore any listed resources using the `Disable Resources` switch in `Resource Settings` tab. When this option is checked it is equivalent to having no resources listed at all, and so projectplan.net will compile the project as if there were infinite resources available (see above). This simply saves the user time instead of having to add and remove resources from the project manually in order to run a quick comparison.

## Fields

Each resource has a number of fields that are either editable or readonly. Editable fields appear as yellow cells and readonly fields appear as white cells.

These include:

* **ID** - the unique integer identifier for the resource
* **Explicit Target** - (editable) defines whether or not a resource will be allocated an activity if (and only if) the activity explicitly includes the resource in its list of target resources
* **Disabled** - (editable) defines whether or not a specific resource should be ignored during project compilation
* **Hidden** - (editable) leaves the resource out of the [[Gantt chart|Gantt-chart]] and the [[resource chart|Resource-chart]], together with any activity that the schedule put only on hidden resources. Unlike **Disabled**, it changes nothing else, so the plan does not recompile when you change it
* **Activity Allocation** - (editable) defines how the cost, billing and effort of the time a resource spends _actually working on activities_ is attributed when calculating a budget (acceptable values are: `Direct`, `Indirect` and `Other`)
* **Inter-activity Allocation** - (editable) defines how the cost of a resource's time (spent _between_ allocated activities) is attributed when calculating a budget (acceptable values are: `None`, `Direct` and `Indirect`)
* **Inter-activity Phases** (editable) defines the list of work stream phases across which the cost of an indirect resource should be calculated (see [[Work Streams|Work-streams]])
* **Unit Cost** - (editable) the basic cost of a given resource per unit of time during which the cost is accrued (i.e. per day)
* **Fixed Cost** - (editable) a one-off cost incurred whenever the resource is used, regardless of how long for
* **Unit Billing** - (editable) the amount billed for the resource per unit of time it is engaged (the billing counterpart of unit cost - see [[Billing and Margins|Billing-and-margins]])
* **Fixed Billing** - (editable) a one-off amount billed whenever the resource is used
* **Allocation Order** - (editable) sets the priority order in which resources are considered during compilation, so you can steer which resource is picked first when more than one is available
* **Display Order** - (editable) the order in which resources are displayed in charts and other visual representations
* **Color** - (editable) the color used to represent the resource in charts and other visual representations
* **Resource Name** - (editable) the user-defined name for the resource
* **Notes** - (editable) a user-defined field for any additional information

## Explicit Targets

If a resource is marked as an explicit target then projectplan.net will only allocate it an activity if (**and only if**) that same resource is listed in the activity's **Target Resources** field.

In effect, this means that any resources marked as explicit targets will be ignored when projectplan.net tries to find an available resource for an activity with an _empty_ **Target Resources** field.

For more details see:

* [[Activities|Activities]]
* [[Explicit Targets and Target Resources|Explicit-targets-and-target-resources]]

## How a Resource's Time is Categorised

A project's `Direct`, `Indirect` and `Other` totals - for [[cost|Costs]], [[billing|Billing-and-margins]] and [[effort|Effort-and-efficiency]] - are built up from your resources. Each resource splits its time on the project into two parts, and you decide how each part is categorised:

* **Activity Allocation** governs the time a resource spends _actually working on activities_. You can mark this time as `Direct`, `Indirect` or `Other`.
* **Inter-activity Allocation** governs the time a resource is committed to the project but sits _between_ activities (reserved but idle). You can mark this as `None` (not paid for between activities at all), `Direct` or `Indirect`.

Keeping the two separate means, for example, that an engineer's hands-on work can count as `Direct` while any idle time they are still paid for is treated differently - giving you a more faithful picture of where the money and effort really go. The way inter-activity time is charged, and for how long, is explained in detail below.

## Resource Cost, Inter-activity Allocation and Inter-activity Phases

Since a resource can be an individual or an asset, it may be necessary to cost them differently when calculating a cost estimate for a project.

Calculating the cost of a resource depends on several factors:

* When the resource is performing (or being used to perform) an activity
* The unit cost of the resource
* The inter-activity allocation category for the resource
* The inter-activity phases associated with the resource (only for resources with an indirect inter-activity allocation)

When a resource is performing a task, there will be a day-rate cost to engage that resource, which is calculated from the unit cost.

Some resources only need to be paid for when they are allocated an activity (e.g. an external contractor, a key piece of equipment, etc.), either as wages or as a daily hire charge. The inter-activity allocation for these resources should be marked as `None`, because it is not necessary to pay for these resources when they are not being used.

Other resources need to be paid for from the time their first activity starts until the time their last activity ends (e.g. a salaried software engineer). The inter-activity allocation for these resources should be marked as `Direct`, because the project still needs to pay for them even if they are left idle in-between activities (an employee still needs to be paid a salary even when there is no work to do). Once their final activity is completed, they can be moved off the project (perhaps to a different project) and their cost can be accounted for elsewhere.

The final category of resource is one that needs to be paid for throughout the lifecycle of the project, even if they are not assigned any specific activities (e.g. a project manager, a software architect, a rented office, a security guard, etc.). The inter-activity allocation for these resources should be marked as `Indirect`, because the project will always need to pay for them regardless of whether they are engaged in specific project activities. These are the costs that are likely to swamp the budget when a project is delayed, since they increase linearly with the length of the project rather than with the amount of work to be done.

By default, when a resource is marked with an inter-activity allocation of `Indirect`, the cost will be calculated for the entire length of the project. However, this cost calculation can be constrained by using the resource's list of inter-activity phases. The extent of the phases is subsequently determined by the schedule of activities within the project.

To explain: each activity in a project has a **Target Work Streams** field, where the user can specify that the activity should be grouped into the subset of selected work streams. If a work stream is marked as a `Phase`, then it can also be used to determine the period for which the cost of an indirect resource is calculated. Usually, a phase begins from the start time of the first scheduled activity to the end time of the last scheduled activity, where both activities are marked with the corresponding work stream phase. When an indirect resource is marked with this same work stream phase, its final cost will be calculated for this time period instead of the entire length of the project.

There two exceptions to this:

1. If an indirect resource is allocated a specific activity to perform, which occurs outside of a given work stream phase, then the cost calculation is extended to include that same activity (essentially filling in the gap between the activity and the end points of the phase)
1. Since phases can overlap each other, if an indirect resource is marked with more than one phase, then the total cost is calculated over the union of all the phases (from the earliest start time to the latest end time)

For more details see:

* [[Outputs|Outputs]]
* [[Costs|Costs]]
* [[Billing and Margins|Billing-and-margins]]
* [[Activities|Activities]]
* [[Work Streams|Work-streams]]

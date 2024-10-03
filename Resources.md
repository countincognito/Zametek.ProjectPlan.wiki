Resources are the other basic components of a project (along with activities), and constitute the assets or individuals to whom activities are allocated. 

Most project planning tools place activities/tasks at the centre of how projects are managed; this usually means that resources are (conceptually) allocated to activities. However, this is not always how real-life works: often you have no choice but to run a project with the resources that are available.

Project Plan works the other way round: resources are real-world items (i.e. assets or individuals) and it is the activities that get allocated to _them_. This makes it more reflective of how projects are planned and managed in real life - it is the resources that are at the centre of how projects are planned, not the activities.

## Resource Settings

Resources can be added to a project via the `Resource Settings` window. This can be opened either via the menu bar (`Settings -> Resources...`) or via the keyboard shortcut (`Ctrl+R`).

You can add or remove resources from a project using the `Add` and `Delete` buttons (respectively) in the `Resource Settings` window. You will need to highlight the resources you wish to remove before the `Delete` button will work.

When no resources are specified in the `Resource Settings` window, then Project Plan will automatically assume that infinite resources are available dynamically add the necessary "ghost" resources during compilation behind the scenes. This can be a starting point for estimating roughly how many resources will be required in a well designed project. Any ghost resources will be costed according to the `Default Unit Cost` setting at the bottom of the `Resource Settings` window.

## Disabling Resources

Project Plan can be forced to ignore any listed resources using the `Disable Resources` checkbox at the bottom of the `Resource Settings` window. When this option is checked it is equivalent to having no resources listed at all, and so Project Plan will compile the project as if there were infinite resources available (see above). This simply saves the user having to add and remove resources from the project manually in order to run a quick comparison.

## Fields

Each resource has a number of fields that are either editable or readonly. Editable fields appear as yellow cells and readonly fields appear as white cells.

These include:

* **ID** - the unique integer identifier for the resource
* **Explicit Target** - (editable) defines whether or not a resource will be allocated an activity if (and only if) the activity explicitly includes the resource in its list of target resources
* **Inter-activity Allocation** - (editable) defines how the cost of a resource's time (spent between allocated activities) is attributed when calculating a budget (acceptable values are: **None**, **Direct** and **Indirect**)
* **Unit Cost** - (editable) the basic cost of a given resource per unit of time during which the cost is accrued (i.e. per day)
* **Display Order** - (editable) the order in which resources are displayed in charts and other visual representations
* **Color** - (editable) the color used to represent the resource in charts and other visual representations
* **Resource Name** - (editable) the user-defined name for the resource

## Explicit Targets

If a resource is marked as an explicit target then Project Plan will only allocate it an activity if (**and only if**) that same resource is listed in the activity's **Target Resources** field.

In effect, this means that any resources marked as explicit targets will be ignored when Project Plan tries to find an available resource for an activity with an _empty_ **Target Resources** field.

For more details see:

* [[Activities|Activities]]
* [[Explicit Targets & Target Resources|Explicit-targets-and-target-resources]]

## Resource Costing and Inter-activity Allocation

Since a resource can be an individual or an asset, it may be necessary to cost them differently when calculating a cost estimate for a project.

Calculating the cost of a resource depends on several factors:

* When the resource is performing (or being used to perform) an activity
* The unit cost of the resource
* The inter-activity allocation category for the resource

When a resource is performing a task, there will be a day-rate cost to engage that resource, which is calculated from the unit cost.

Some resources only need to be paid for when they are allocated an activity (e.g. an external contractor, a key piece of equipment), either as wages or as a daily hire charge. The inter-activity allocation for these resources should be marked as **None**, because it is not necessary to pay for these resources when they are not being used.

Other resources need to be paid for from the time their first activity starts until the time their last activity ends (e.g. a salaried software engineer). The inter-activity allocation for these resources should be marked as **Direct**, because the project still needs to pay for them even if they are left idle in-between activities (an employee still needs to be paid a salary even when there is no work to do). Once their final activity is completed, they can be moved off the project (perhaps to a different project) and their cost can be accounted for elsewhere.

The final category of resource is one that needs to be paid for throughout the lifecycle of the project, even if they are not assigned any specific activities (e.g. a project manager, a software architect, a rented office, a security guard). The inter-activity allocation for these resources should be marked as **Indirect**, because the project will always need to pay for them regardless of whether they are engaged in specific project activities. These are the costs that are likely to swamp the budget when a project is delayed, since they increase linearly with the length of the project rather than with the amount of work to be done.

For more details see:

* [[Outputs|Outputs]]
* [[Costs|Costs]]

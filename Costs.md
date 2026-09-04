The cost metrics show the various costs that will be accrued for the duration of the project. They are calculated from the total resources that need to be used throughout the project.

The unit cost of each resource can be set in the `Resource Settings` window under the respective **Unit Cost** field. Each resource also has a **Fixed Cost** field for a one-off charge that is incurred whenever the resource is used, regardless of how long for. Both feed into the cost metrics below.

Each cost is grouped into a `Direct`, `Indirect` or `Other` figure. Which group a cost falls into depends on what the resource was doing when the cost was accrued (see [[Resources|Resources]] for how a resource's time is split):

* the cost of time a resource spends **working on activities** is grouped according to its **Activity Allocation** (`Direct`, `Indirect` or `Other`)
* the cost of time a resource is committed to the project **between activities** is grouped according to its **Inter-activity Allocation** (`Direct`, `Indirect`, or `Other` where the value is `None`)
* any **Fixed Cost** is grouped according to the resource's **Inter-activity Allocation**

These combine to give:

* `Direct Cost` - the total of everything grouped as direct
* `Indirect Cost` - the total of everything grouped as indirect
* `Other Cost` - the total of everything grouped as other
* `Total Cost` - the sum of all of the above

<!-- TODO: add screenshot of the metrics panel showing the Direct/Indirect/Other/Total cost figures, e.g. assets/sample_cost_metrics.png -->

A detailed breakdown of the costs can be seen in the exported Excel file for the project, and the [[Resource metrics|Resource-metrics]] tab shows the same figures broken down resource by resource.

Cost is one half of the financial picture. The amount you charge for a project is tracked separately as billing, and the difference between the two is the project's margin. For more on this see [[Billing and Margins|Billing-and-margins]].

For more details see:

* [[Outputs|Outputs]]
* [[Resources|Resources]]
* [[Work Streams|Work-streams]]
* [[Billing and Margins|Billing-and-margins]]
* [[Resource metrics|Resource-metrics]]

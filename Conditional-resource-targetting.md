Project Plan automatically assigns activities to resources based on the minimum float criticality algorithm used during project compilation. Using this method, the activity with the lowest total float is allocated to the first available resource, then the activity with the next lowest total float is allocated to the next available resource, and so on.

One of the main challenges of project design is working out how many resources will be required for the available activities. Ordinarily, this sort of question would require multiple manual iterations to find an optimal result, but Project Plan has a trick that can help explore this search space quickly.

## Finding the optimal number of Developer resources

Using the **Target Resources** field on the activities, and the **Explicit Target** field on the resources, it is possible to experiment with different numbers of resources in a (mathematically) maximally efficient way, without having to calculate 10 or 12 project plans individually. Once Project Plan settles on a reasonable number of resources, the user can then refine the project manually if necessary.

The following example describes the steps to find the optimal number of Developer resources required for a given software project:

* Set each resource in `Resource Settings` window to be an explicit target by checking the **Explicit Target** checkbox, so that Project Plan will only allocate activities to them if the activities explicitly request those resources. However, leave all the Developer resources as _non-explicit targets_. This means that Project Plan can now freely allocate any available activities to any Developer resource.

![Initial resource setting](assets/conditional-resource-targetting/initial_resource_settings.png)

* For each activity that requires a Developer resource, leave the **Target Resources** field blank. All other resources (e.g. UX, ARC, DBA, etc.) should be added to the list of **Target Resources** where necessary. This will ensure that those activities will only be available to those listed resources.

![Initial activity setup](assets/conditional-resource-targetting/initial_activity_setup.png)

* Whenever Project Plan tries to allocate an activity with a blank list of **Target Resources**, it will look for any _non-explicit resources_ (in this case Developer resources) and choose the next available one from that list. This example produces the following staffing chart and arrow graph. **Notice how the project plan makes use of only 5 Developers, even though 7 were available (the other two were just not necessary)**.

![Initial staffing chart](assets/conditional-resource-targetting/initial_staffing_chart.png)

![Initial arrow graph](assets/conditional-resource-targetting/initial_arrow_graph.png)

* Now open the `Resource Settings` window again and mark several of the Developer resources as **Explicit Target** by checking their checkboxes. **What this does is tell Project Plan to only allocate work to those Developer resources (DEV3-7 in this example) when an activity explicitly requests them. But, since they are never explicitly requested by any activities, they will never be used! So Project Plan is forced to ignore Developer resources DEV3-7 and only use DEV1 and DEV2**.

![Restricted resource settings](assets/conditional-resource-targetting/restricted_resource_settings.png)

* With this new constraint in place, Project Plan will rearrange the project to accomodate for the lack of available Developer resources by adding new **Reseource Dependencies** to the activities. **Notice how the resource dependencies have changed, and the risks/cost/duration have gone up**.

![Restricted resource activity setup](assets/conditional-resource-targetting/restricted_resource_activity_setup.png)

* This will produce a new staffing chart and arrow graph to reflect the increased costs and narrower critical path.

![Restricted resource staffing chart](assets/conditional-resource-targetting/restricted_resource_staffing_chart.png)

![Restricted resource arrow graph](assets/conditional-resource-targetting/restricted_resource_arrow_graph.png)

* Finally, experiment with the number of Developer resources to find an optimal number that suits your situation. For example: if the maximum number of Developers available is 5, then try 4, 3, 2 or even 1 to see what happens!

## Please note

Naturally, the algorithm Project Plan uses to allocate activities to resources is not perfect. Tricks like this do _not_ replace the skills required to produce a high-quality project design. However, it may help save time by producing quick and reasonable representations of what restricted-resource project plans can look like.

For more details see:

* [[Activities|Activities]]
* [[Resources|Resources]]
* [[Explicit Targets & Target Resources|Explicit-targets-target-resources]]

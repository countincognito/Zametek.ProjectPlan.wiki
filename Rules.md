Projectplan.net follows strict rules whenever it compiles a project:

* A resource will _only_ be allocated an activity if it is absolutely necessary
  * i.e. projectplan.net will always try to compile a project with the fewest possible resources, within the given constraints
* A resource may only work on _one_ activity (at most) at any given point in time
  * This is only true in the planning stage - the tracking of resource effort is unrestricted
* An activity can be allocated to _one or more_ resources at any given point in time
* An activity _cannot_ be scheduled within a project plan unless:
  * All its dependencies are satisfied; and
  * Sufficient resources are available at the necessary point in time
* An activity _must_ be allocated to _one or more_ available resources (depending on the constraints) in order for it to be scheduled
  * It is possible to allocate an activity to multiple resources using **Target Resources** and the `AND` **Resource Operator**
  * The `AND (Enabled)` **Resource Operator** works like `AND` but only requires the target resources that are currently enabled, skipping any that have been disabled
  * If an activity needs to be allocated to only a single resource (from a list of possible resources) then this can be specified using **Target Resources** and the `OR` **Resource Operator**
  * If _no_ **Target Resources** are specified, then the activity will be allocated to the first, single available resource by default
* If _no_ resources are included as inputs to a project, then projectplan.net will do two things:
  * It will ignore any **Target Resources** that an activity may have listed
  * It will assume an infinite availability of resources and automatically generate a new (phantom) resource on-the-fly whenever all existing resources are unavailable and an activity is waiting to be scheduled
  * It will work out the times, the slack and the critical activities from the dependencies alone, so no **Resource Dependencies** are added between the activities

For more details see:

* [[Activities|Activities]]
* [[Resources|Resources]]
* [[Explicit Targets and Target Resources|Explicit-targets-and-target-resources]]

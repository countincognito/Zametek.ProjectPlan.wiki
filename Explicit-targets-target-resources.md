The way in which Project Plan allocates activities to resources can be a bit confusing. This section will cover all the possible combinations of ways this might happen.

As a reminder, here are some of the core principles of how Project Plan operates:

* **Activities**:
  * Activities are any tasks that have to be completed as part of a project
  * Each activity includes (among other things) a unique ID, a name, an estimated duration, a list of **Target Resources**, and a list of other activities on which it depends
  * If an activity has listed **Target Resources**, then it can _only_ be allocated to resources on that list
  * If an activity has _no_ listed **Target Resources**, then it may be allocated to any resource that is able to receive it
* **Resources**:
  * Resources are people, tools, etc., that are given work to do (i.e. allocated activities)
  * Each resource includes (among other things) a unique ID, a name, a unit cost, and whether or not it is an **Explicit Target**
  * If a resource is marked as an **Explicit Target**, then it may _only_ work on activities that include it in their list of **Target Resources**
  * If a resource is _not_ marked as an **Explicit Target**, then it may work on any activities that it is free to receive

The above details are important and warrant some elucidation. Here are a few examples of the various combinations that can occur:

* Scenario 1:
  * **Activity-A** lists _no_ target resources
  * **Resource-1** is _not_ marked as an explicit target
  * Therefore, **Activity-A** _can_ be allocated to **Resource-1**
    * Because neither **Activity-A** nor **Resource-1** have any constraints on activity allocation
* Scenario 2:
  * **Activity-A** lists _no_ target resources
  * **Resource-1** _is_ marked as an explicit target
  * Therefore, **Activity-A** _cannot_ be allocated to **Resource-1**
    * Because **Activity-A** can be allocated to any available resource, but **Resource-1** must be explicitly listed in an activity's target resources in order to receive that activity
* Scenario 3:
  * **Activity-A** _does_ list **Resource-1** in its target resources
  * **Resource-1** is _not_ marked as an explicit target
  * Therefore, **Activity-A** _can_ be allocated to **Resource-1**
    * Because **Activity-A** can only be allocated to one of its target resources, and **Resource-1** is free to receive any activity
* Scenario 4:
  * **Activity-A** _does_ list **Resource-1** in its target resources
  * **Resource-1** _is_ marked as an explicit target
  * Therefore, **Activity-A** _can_ be allocated to **Resource-1**
    * Because **Activity-A** can only be allocated to one of its target resources, and **Resource-1** must be explicitly listed in an activity's target resources in order to receive that activity
* Scenario 5:
  * **Activity-A** does _not_ list **Resource-1** in its target resources (but lists other resources)
  * **Resource-1** is _not_ marked as an explicit target
  * Therefore, **Activity-A** _cannot_ be allocated to **Resource-1**
    * Because **Activity-A** can only be allocated to one of its target resources, even though **Resource-1** is free to receive any activity
* Scenario 6:
  * **Activity-A** does _not_ list **Resource-1** in its target resources (but lists other resources)
  * **Resource-1** _is_ marked as an explicit target
  * Therefore, **Activity-A** _cannot_ be allocated to **Resource-1**
    * Because **Activity-A** can only be allocated to one of its target resources, and **Resource-1** must be explicitly listed in an activity's target resources in order to receive that activity

For more details see:

* [[Activities|Activities]]
* [[Resources|Resources]]
* [[Conditional resource targetting|Conditional-resource-targetting]]

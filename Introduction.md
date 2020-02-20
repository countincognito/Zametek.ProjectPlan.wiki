## What Project Plan does

As the name suggests, Project Plan is a tool to help with the creation, analysis and management of project plans.

It was originally designed to be used to help manage _software_ projects in particular. However, the principles by which it operates are generic enough to be usable with most simple business projects.

You can think of Project Plan rather like a (very) trimmed down version of [Microsoft Project](https://products.office.com/en-GB/project/compare-microsoft-project-management-software). It recreates some of its core functionalities, such as resource allocation and critical path analysis. As such, a familiarity with the way Microsoft Project works is recommended. However, it also adds a few useful features that Microsoft Project does not provide out-of-the-box, such as arrow graph generation and resource dependency resolution - all of which are covered later on in this wiki.

## How Project Plan works

At its core, Project Plan is essentially an **activity** and **resource** scheduler. It combines a list of activities, resources, and settings in order to calculate a project plan.

Project Plan is designed to work like a software compiler: every time a change is made to an activity, a resource, or a configuration setting, a "recompilation" of the project is triggered and a new plan is created.

Here are some of the core principles of how Project Plan operates:

* Activities:
  * Activities are any tasks that have to be completed as part of a project
  * Each activity includes (among other things) a unique ID, a name, an estimated duration, a list of **target resources**, and a list of other activities on which it depends
  * If an activity has listed **target resources**, then it can _only_ be allocated to resources on that list
  * If an activity has _no_ listed **target resources**, then it may be allocated to any resource that is able to receive it
* Resources:
  * Resources are people, tools, etc., that are given work to do (i.e. allocated activities)
  * Each resource includes (among other things) a unique ID, a name, a unit cost, and whether or not it is an **explicit target**
  * If a resource is marked as an **explicit target**, then it may _only_ work on activities that include it in their list of **target resources**
  * If a resource is _not_ marked as an **explicit target**, then it may work on any activities that it is free to receive

The above details are important and warrant some elucidation. Here are a few examples of the various combinations that can occur:

* Scenario 1:
  * **Activity-A** lists _no_ target resources
  * **Resource-1** is _not_ marked as an explicit target
  * Therefore, **Activity-A** _can_ be allocated to **Resource-1**
* Scenario 2:
  * **Activity-A** lists _no_ target resources
  * **Resource-1** _is_ marked as an explicit target
  * Therefore, **Activity-A** _cannot_ be allocated to **Resource-1**
* Scenario 3:
  * **Activity-A** lists **Resource-1** in its target resources
  * **Resource-1** is _not_ marked as an explicit target
  * Therefore, **Activity-A** _can_ be allocated to **Resource-1**
* Scenario 4:
  * **Activity-A** lists **Resource-1** in its target resources
  * **Resource-1** _is_ marked as an explicit target
  * Therefore, **Activity-A** _can_ be allocated to **Resource-1**
* Scenario 5:
  * **Activity-A** lists **Resource-2** in its target resources
  * **Resource-1** is _not_ marked as an explicit target
  * Therefore, **Activity-A** _cannot_ be allocated to **Resource-1**
* Scenario 6:
  * **Activity-A** lists **Resource-2** in its target resources
  * **Resource-1** _is_ marked as an explicit target
  * Therefore, **Activity-A** _cannot_ be allocated to **Resource-1**

Project Plan follows strict rules whenever it compiles a project:

* A resource will _only_ be allocated an activity if it is necessary (i.e. Project Plan will always try to compile a project with the fewest possible resources, within the given constraints)
* A resource may only work on _one_ activity (at most) at any given point in time
* An activity can be allocated to _one or more_ resources at any given point in time
* An activity _cannot_ be scheduled within a project plan unless:
  * All its dependencies are satisfied; and
  * Sufficient resources are available at the necessary point in time
* An activity _must_ be allocated to _one or more_ available resources (depending on the constraints) in order for it to be scheduled
  * It is possible to allocate an activity to multiple resources using **target resources** and the **AND** **resource operator**
  * If an activity needs to be allocated to only a single resource (from a list of possible resources) then this can be specified using **target resources** and the **OR** **resource operator**
* If _no_ resources are included as inputs to a project, then Project Plan will do two things:
  * It will ignore any **target resources** that an activity may have listed
  * It will assume an infinite availability of resources and automatically generate a new (ghost) resource on-the-fly whenever all existing resources are unavailable and an activity is waiting to be scheduled

## Critical Path Analysis

In order to use Project Plan properly, it is important to understand [critical path analysis](https://en.wikipedia.org/wiki/Critical_path_method) (CPA) and how to use it.

Even though CPA is actually quite simple in principle, it can take a while to learn all the terminology and get your head round the key concepts. However, there is an excellent (and quick) run-through in videos 4-15 on this [Youtube playlist](https://www.youtube.com/watch?v=qPl9W5XIEgM&list=PLOAuB8dR35oeyKU0ojIxD8Muf6Mwc8ugW).

An in-depth description of the core principles can be found in:

* [Righting Software](https://rightingsoftware.org/) by Juval Löwy (ISBN: 0136524036)
* [Critical Path Methods in Construction Practice](https://www.amazon.co.uk/Critical-Path-Methods-Construction-Practice/dp/0471620572) by Antill and Woodhead (ISBN: 0471620572)

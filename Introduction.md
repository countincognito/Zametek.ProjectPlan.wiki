## What Project Plan does

As the name suggests, Project Plan is a tool to help with the creation, analysis and management of project plans.

It was originally designed to be used to help manage **software** projects in particular. However, the principles by which it operates are generic enough to be usable with most simple business projects.

You can think of Project Plan rather like a (very) trimmed down version of [Microsoft Project](https://products.office.com/en-GB/project/compare-microsoft-project-management-software). It recreates some of the core functionalities of Microsoft Project (such as resource allocation and critical path analysis). As such, a familiarity with the way Microsoft Project works is recommended. However, it also adds a few useful features that Microsoft Project does not provide out-of-the-box (such as arrow graph generation and resource dependency resolution) - all of which are covered later on in this wiki.

## How Project Plan works

At its core, Project Plan is essentially an **activity** and **resource** scheduler. It calculates what it considers to be the optimal solution for a project plan based on the listed activities and resources, as well as various configuration settings, that are used as inputs to a project.

The calculations are performed in a manner similar to a software compiler: every time a change is made to an activity, a resource, or a configuration setting, a "recompilation" of the project is triggered and a new plan is created.

Here are some of the core principles of how Project Plan works:

* Activities are any tasks that have to be completed as part of a project
* Each activity includes (among other things) a unique ID, a name, an estimated duration, a list of **target resources**, and a list of other activities on which it depends
* Resources are people, tools, etc., that need to be allocated activities that they are required to complete
* Each resource includes (among other things) a unique ID, a name, a unit cost, and whether or not it is an **explicit target**
* If a resource is marked as an **explicit target**, then it may only work on activities that include it in their list of **target resources**
* If a resource is _not_ marked as an **explicit target**, then any activity may be allocated to it
* An activity with no listed **target resources** can make use of any resource that is available at a given point in time
* Once an activity is allocated to a resource, it **cannot** be used again until the activity is completed
* An activity **cannot** be scheduled in a project plan unless all its dependencies are completed and the necessary resources are available at a given point in time
* An activity **must** be allocated to one or more available resources (depending on the constraints) in order for it to be scheduled
  * It is possible to allocate an activity to multiple resources using the **AND** **resource operator**
  * If an activity needs to be allocated to only a single resource from a list of possible resources, then this can be specified using the **OR** **resource operator**
* If **no** resources are included as inputs to a project, then Project Plan assumes two things:
  * It will ignore any **target resources** that an activity may have listed
  * It will assume an infinite availability of resources and automatically generate a new resource on-the-fly whenever all existing resources are unavailable and an activity is waiting to be scheduled

## Critical Path Analysis

In order to use Project Plan properly, it is important to understand [critical path analysis](https://en.wikipedia.org/wiki/Critical_path_method) (CPA) and how to use it.

Even though CPA is actually quite simple in principle, it can take a while to learn all the terminology and get your head round the key concepts. However, there is an excellent (and quick) run-through in videos 4-15 on this [Youtube playlist](https://www.youtube.com/watch?v=qPl9W5XIEgM&list=PLOAuB8dR35oeyKU0ojIxD8Muf6Mwc8ugW).

An in-depth description of the core principles can be found in:

* [Righting Software](https://rightingsoftware.org/) by Juval Löwy (ISBN: 0136524036)
* [Critical Path Methods in Construction Practice](https://www.amazon.co.uk/Critical-Path-Methods-Construction-Practice/dp/0471620572) by Antill and Woodhead (ISBN: 0471620572)

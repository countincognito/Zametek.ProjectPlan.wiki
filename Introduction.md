## What projectplan.net does

As the name suggests, projectplan.net is a tool to help with the creation, analysis and management of project plans.

It was originally designed to be used to help manage _software_ projects in particular. However, the principles by which it operates are generic enough to be usable with most simple business projects.

You can think of projectplan.net as a trimmed down version of [Microsoft Project](https://products.office.com/en-GB/project/compare-microsoft-project-management-software). It recreates some of its core functionalities, such as resource allocation and critical path analysis. As such, a familiarity with the way Microsoft Project works can be useful. However, it also adds a few extra features that Microsoft Project does not provide out-of-the-box; such as arrow graph generation and resource dependency resolution - all of which are covered later on in this wiki.

## How projectplan.net works

At its core, projectplan.net is essentially an **activity** and **resource** scheduler. It combines a list of activities, resources, and settings in order to calculate a project plan.

Projectplan.net is designed to work like a software compiler: every time a change is made to an activity, a resource, or a configuration setting, a "recompilation" of the project is triggered and a new plan is created.

Most planning tools work by creating a list of activities and then assigning resources to those activities. However, this is not how things work in the real world. Projectplan.net does the opposite by assigning activities to available (or designated) resources. This difference is subtle but crucial, and can be leveraged to make planning easier and more reflective of real life.

[![Sample full screen activities tab](assets/sample_full_activities.png)](assets/sample_full_activities.png)

## Critical Path Analysis

In order to use projectplan.net properly, it is important to understand [critical path analysis](https://en.wikipedia.org/wiki/Critical_path_method) (CPA) and how to use it.

Even though CPA is actually quite simple in principle, it can take a while to learn all the terminology and get your head round the key concepts. However, there is an excellent (and quick) run-through in videos 4-15 on this [Youtube playlist](https://www.youtube.com/watch?v=qPl9W5XIEgM&list=PLOAuB8dR35oeyKU0ojIxD8Muf6Mwc8ugW).

An in-depth description of the core principles can be found in:

* [Righting Software](https://rightingsoftware.org/) by Juval Löwy (ISBN: 0136524036)
* [Critical Path Methods in Construction Practice](https://www.amazon.co.uk/Critical-Path-Methods-Construction-Practice/dp/0471620572) by Antill and Woodhead (ISBN: 0471620572)

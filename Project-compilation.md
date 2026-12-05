Projectplan.net runs on the model of a compiler: every change that is made to a project triggers a "recompilation", which automatically performs a critical path analysis, activity prioritisation, and activity-resource allocation. The outputs of the recompilation are displayed in the `Output` tab. This either displays resource schedules (on a successful compilation) or any relevant error messages.

## Automatic Recompilation

Project recompilation is automatic by default. However, for larger projects automatic recompilation may be inconvenient due to the time taken to process everything. You can toggle this setting via the menu bar (`Compile -> Auto Compile`).

When automatic recompilation is disabled, the project will wait for the user to actively request a compilation via the menu bar (`Compile -> Compile`). During this time, any displayed outputs that are considered "stale" will be highlighted with a red menu bar until a compilation is performed and the calculations are up-to-date.

## Compilation Errors

If a project has been configured incorrectly, or the input data is logically inconsistent, then this will produce an invalid compilation and errors will be flagged up. These errors are displayed in the `Output` tab.

Compilation errors will typically occur for the following reasons:

* Circular dependencies between activities
* Missing dependencies (i.e. an activity lists a non-existant activity as a dependency)
* Invalid constraints (e.g. an activity has constraints that are mutually exclusive, such as having **Minimum FS** and **Maximum LFT** set at the same time)
* Having all resources marked as explicit targets, while also having activities with no target resources listed
* Having activites with target resources, but those resources are marked as disabled

Each error in the `Output` tab starts with a code, followed by the activities it concerns:

* `P0010` - an activity lists a dependency that does not exist. Add the missing activity, or remove it from the dependencies.
* `P0020` - the dependencies form a circle. Remove one of the dependencies in the loop.
* `P0030` - an activity's constraints contradict each other: it has both **Minimum FS** and **Maximum LFT**, or its **Minimum EST** plus its duration runs past its **Maximum LFT**.
* `P0040` - every resource is an explicit target, but an activity has no target resources. Give the activity a target, or add a resource that is not an explicit target.
* `P0060` - an activity can only use its explicit target resources, and some of them are not available (for example because they are disabled).
* `P0080` - something is outside the limits of a plan (see below), or the calendar leaves no days to work on (see [[Non-Working Days|Non-working-days]]).
* `C0010` - the calculated schedule breaks a constraint, typically a **Maximum LFT** that cannot be met. The activities listed may be the ones leading up to the constrained activity, rather than that activity itself. Move the constraint, or shorten the work before it.
* `C0020` - the activities could not all be placed on the resources. Check the target resources of the activities, and the resources themselves.

The codes `P0050` and `P0070` point to a fault in projectplan.net itself rather than in your plan; please report them if you see them.

### Limits of a Plan

A single scenario can hold up to 2,000 activities, 1,000 enabled resources, 100 work streams and 1,000 holidays, and no duration or time may exceed 100,000 days. A plan beyond these limits is reported as `P0080`.

[![Sample Output tab](assets/sample_output.png)](assets/sample_output.png)

For more details see:

* [[Activities|Activities]]
* [[Resources|Resources]]
* [[Explicit Targets and Target Resources|Explicit-targets-and-target-resources]]

## Activity Prioritisation

When projectplan.net has the choice of multiple activities that it could allocate to a given resource, it uses a simple **Critical Path Priority List** algorithm to decide which option to select.

There is an excellent tutorial explaining how this works in this [Youtube playlist](https://www.youtube.com/watch?v=qdqqgj0T850&list=PLROOIV7hGpZgt17x1SnRYnxcdz-ztvJ2h).

When an activity could go to any one of several resources (see the `OR` **Resource Operator** in [[Activities|Activities]]), it gives way to an activity that is ready at the same moment and can only use one of them: the flexible activity moves to another free resource, so that neither has to wait. From v0.11.0 this means some plans finish a little earlier than they did in previous versions.

## Transitive Reduction

In a typical project it is quite normal for downstream activities to have upstream dependencies. That is to say: activities that cannot be started until prior activities have been completed. However, quite often when using project planning tools users will include redundant dependencies.

For example: if activity A is a dependency for activity B, and activities A and B are both dependencies for activity C, then the dependency between activities A and C is redundant (since there is already an implicit dependency via activity B). Such redundant dependencies artificially increase the cyclomatic complexity of the project and make any generated network diagrams excessively noisy.

Curating and cleaning up such details by hand can be laborious, error-prone, and difficult to track. If activity C from the above example were suddenly discovered to be no longer dependent on activity B, then immediately activity C's original dependency on activity A becomes relevant again. However, this potentially valuable information would be lost if a user were to go through the project and manually prune away any seemingly redundant dependencies.

Projectplan.net automatically prunes redundant dependencies behind the scenes during project compilation using [Transitive Reduction](https://en.wikipedia.org/wiki/Transitive_reduction). However, it does _not_ remove them from the activities' **Dependencies** field. This ensures accurate metrics and ensures that no potentially relevant dependencies are ever lost, even if they appear redundant at the time.

It is possible to prune redundant dependencies from the activities listed in a project (i.e. actively removing them from each activity's **Dependencies** field) via the menu bar (`Compile -> Transitive Reduction`). This action should be performed with caution as it may remove dependencies that could become relevant later on during planning. It only works on a plan that compiles cleanly: if the plan has compilation errors you are told so and nothing is changed.

For more details see:

* [[Cyclomatic complexity|Cyclomatic-complexity]]

## Resource Dependencies

The dependencies for an activity can be explicitly described in its **Dependencies** field (see [[Activities|Activities]]). However, it is also possible for an _implicit_ dependency to exist between two (or more) activities (i.e. even when no such dependencies are listed in the upstream activity's **Dependencies** field).

Specifically, this occurs when two (or more) non-dependent activities are all allocated to the same resource (or resources), and they could theoretically be scheduled at the same time. Regardless of how the dependencies for those activities have been configured, in the real-world a dependency relationship would still exist because a resource should only be scheduled to work on one activity at a time.

In this situation, projectplan.net picks an order for the activities so that they do not overlap when allocated to specific resources. So, even though the activities could _theoretically_ be performed in parallel, since they are allocated to the same resource they are constrained to be performed in serial instead. This is the definition of a resource dependency. The similar behaviour in Microsoft Project would be **Resource Leveling**, but projectplan.net does this automatically by default.

When an activity is allocated to a given resource, projectplan.net adds it to the **Resource Dependencies** field for any downstream activities that are also allocated to that same resource in order to enforce this chosen order. These values will dynamically change during project compilation and cannot be edited manually.

## Cyclomatic Complexity

Projectplan.net automatically calculates a cyclomatic complexity value for the project network that is produced during compilation. The calculation includes the resource dependencies as well as the dependencies you enter, because sharing a resource ties activities together just as firmly as a logical dependency does. As a result, the same set of activities can give a different complexity depending on how many resources you have and how they are allocated.

For more details see:

* [[Cyclomatic complexity|Cyclomatic-complexity]]

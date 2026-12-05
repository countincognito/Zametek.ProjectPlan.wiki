Some of the key terms you will need to understand in order to use projectplan.net include:

* **Activity** - a scheduled task within a project that requires time and allocation to a resource in order to be completed (see [[Activities|Activities]])
* **Activity Allocation** - defines how the cost, billing and effort of the time a resource spends actually working on activities is categorised as `Direct`, `Indirect` or `Other`, as distinct from its inter-activity allocation (see [[Resources|Resources]])
* **Activity Risk** - see [[Activity risk|Activity-risk]]
* **Activity Severity** - a band that classifies how critical an activity is, based on its slack, used to colour the arrow and vertex graphs (see [[Arrow graph|Arrow-graph]])
* **Allocation Order** - the priority order in which resources are considered during compilation, so you can steer which resource is picked first when more than one is available (see [[Resources|Resources]])
* **Arrow Graph** - a network diagram in which activities and dependencies are represented by arrows, and events/milestones are represented by nodes (see [[Arrow graph|Arrow-graph]])
* **Billing** - the amount charged for a resource or activity, the counterpart of cost; the difference between the two is the margin (see [[Billing and Margins|Billing-and-margins]])
* **Critical Activity** - an activity on the critical path (or an activity with zero TS)
* **Critical Path** - the sequence of activities in a project that add up to the longest overall duration for that project (or the quickest time in which a project can be completed)
* **Critical Path Analysis** - an algorithm for scheduling a set of project activities (see [[Introduction|Introduction]])
* **Criticality Index** - the percentage of simulation iterations in which an activity was on a critical path (see [[Schedule simulation|Schedule-simulation]])
* **Criticality Risk** - see [[Criticality risk|Criticality-risk]]
* **Cyclomatic Complexity** - a quantitative measure of the number of linearly independent paths through a network (see [[Cyclomatic complexity|Cyclomatic-complexity]])
* **Dependency** - a specific relationship between two activities in which an upstream activity must be completed before the downstream activity can begin
* **Direct Cost** - a price or cost that _can_ be completely attributed to the work or activities performed as part of a project (see [[Costs|Costs]])
* **Display Order** - the order in which resources and work streams are displayed in charts and other visual representations
* **Dummy (Dummy Activity)** - an activity of zero duration that is created solely for the purpose of showing a specific relationship between other activities
* **Duration** - the (estimated) time that will be required in order to complete an activity
* **Expected Duration** - the duration that is scheduled for an activity, worked out as a weighted average of its optimistic, most likely and pessimistic estimates (see [[Three-point estimates|Three-point-estimates]])
* **Earned-Value Analysis** - a project management technique for monitoring, evaluating and predicting project performance, based on measuring how much time and cost should have been spent when compared to how much work has actually been done (see [[Earned-value analysis|Earned-value-analysis]])
* **Efficiency** - the proportion of expended effort that was spent on actual activities, as opposed to idle or inter-activity time (see [[Effort and Efficiency|Effort-and-efficiency]])
* **Effort** - the amount of resource time expended on a project, categorised in the same way as cost (see [[Effort and Efficiency|Effort-and-efficiency]])
* **EFT (Earliest Finish Time)** - the earliest an activity can finish according to the critical path analysis and the availability of resources
* **EST (Earliest Start Time)** - the earliest an activity can start according to the critical path analysis and the availability of resources
* **Explicit Target** - defines whether or not a resource will be allocated an activity if (and only if) the activity explicitly includes the resource in its list of target resources (see [[Resources|Resources]])
* **Fibonacci Risk** - see [[Fibonacci risk|Fibonacci-risk]]
* **Fixed Billing** - a one-off amount billed whenever a resource is used, regardless of how long for (see [[Billing and Margins|Billing-and-margins]])
* **Fixed Cost** - a one-off cost incurred whenever a resource is used, regardless of how long for (see [[Costs|Costs]])
* **Float** - another term for **Slack**
* **FS (Free Slack)** - the amount of time that a specific activity can be delayed without affecting the scheduled deadlines of other downstream activities
* **Gantt Chart** - a type of bar chart that illustrates a project schedule as well as dependency relationships between activities (see [[Gantt Chart|Gantt-chart]])
* **Geometric Risk** - see [[Geometric risk|Geometric-risk]]
* **Hidden** - a mark on an activity, resource or work stream that leaves it out of the Gantt chart and the resource chart without changing the plan (see [[Gantt chart|Gantt-chart]])
* **Headcount** - the number of resources committed to the project on a given day; the metrics give its peak, its average, and the ratio of the peak to the average (see [[Headcount|Headcount]])
* **Ignore Cost** - a mark signifying that the cost of a specific activity should not be included in the direct cost of a project
* **Indirect Cost** - a price or cost that _cannot_ be completely attributed to the work or activities performed as part of a project (see [[Costs|Costs]])
* **Inter-activity Allocation** - defines how the cost of a resource's time (spent between allocated activities) is attributed when calculating a budget (acceptable values are: `None`, `Direct` and `Indirect` - see [[Costs|Costs]])
* **IS (Interfering Slack)** - the amount of time that a specific activity can be delayed without affecting the project's final delivery deadline, but while still delaying the start of one (or more) downstream, non-critical activities
* **Isolated** - a mark indicating that an activity has no dependencies and no successors, so it stands alone in the network rather than being connected to any other activity (see [[Activities|Activities]])
* **Margin** - the difference between a project's billing and its cost, i.e. the profit (see [[Billing and Margins|Billing-and-margins]])
* **LFT (Latest Finish Time)** - the latest an activity can finish according to the critical path analysis and the availability of resources
* **LST (Latest Start Time)** - the latest an activity can start according to the critical path analysis and the availability of resources
* **Maximum LFT (Maximum Latest Finish Time)** - a user-defined value for the maximum LFT that a given activity must have after a project is compiled (see [[Project compilation|Project-compilation]])
* **Minimum EST (Minimum Earliest Start Time)** - a user-defined value for the minimum EST that a given activity must have after a project is compiled (see [[Project compilation|Project-compilation]])
* **Minimum FS (Minimum Free Slack)** - a user-defined value for the minimum FS that a given activity must have after a project is compiled (see [[Project compilation|Project-compilation]])
* **Monte Carlo Simulation** - a technique that replays a project many times with randomly varied activity durations, to show how likely each finish date is (see [[Schedule simulation|Schedule-simulation]])
* **Most Likely Duration** - the time you actually expect an activity to take; the middle of its three estimates (see [[Three-point estimates|Three-point-estimates]])
* **Node Graph** - a network diagram in which activities are represented by nodes, and dependencies are represented by arrows; also called a vertex graph (see [[Vertex graph|Vertex-graph]])
* **Non-Working Day** - a day that is excluded from scheduling, such as a weekend or holiday, so that work is only planned on days that are actually available (see [[Non-Working Days|Non-working-days]])
* **Optimistic Duration** - the time an activity would take if everything goes well (see [[Three-point estimates|Three-point-estimates]])
* **Percentile** - in a simulation, the finish that a given share of the iterations met or beat; `P80` is the finish reached 80% of the time (see [[Schedule simulation|Schedule-simulation]])
* **PERT** - Program Evaluation and Review Technique, the origin of the three-point estimate and the expected duration (see [[Three-point estimates|Three-point-estimates]])
* **Pessimistic Duration** - the time an activity would take if things go badly (see [[Three-point estimates|Three-point-estimates]])
* **Phase** - a special type of work stream that can be used to define the start and end of an indirect cost (see [[Costs|Costs]])
* **Planning Dependency** - a soft, scheduling-only ordering constraint imposed for planning reasons, kept separate from the genuine logical dependencies (see [[Activities|Activities]])
* **Project Scenario** - a saved version of a plan that can be compared against other scenarios (see [[Project scenarios|Project-scenarios]])
* **Seed** - the number that starts the random sequence of a simulation; the same plan, settings and seed always give the same result (see [[Schedule simulation|Schedule-simulation]])
* **Slack** - the amount of time that an activity can be delayed without affecting the scheduled deadlines of other downstream activities, or the project's final delivery deadline
* **Recovery Copy** - a copy of a plan with unsaved changes that projectplan.net keeps while you work, and offers back to you after an unexpected end (see [[Recovery copies|Recovery-copies]])
* **Resource** - an asset or individual to whom activities and cost can be allocated (see [[Resources|Resources]])
* **Resource Dependency** - a dependency between two activities created by virtue of the fact that both activities are allocated to one (or more) shared resources, therefore the upstream activity must be completed before the necessary resources are available to begin work on the downstream activity (see [[Project compilation|Project-compilation]])
* **Resource Operator** - defines how activities are allocated to target resources during project compilation: when `AND` then the activity is allocated to all the target resources; when `AND (Enabled)` then the activity is allocated to all the target resources that are currently enabled (skipping any that are disabled); when `OR` then the activity is allocated to only one of the target resources (see [[Activities|Activities]])
* **Standard Deviation** - a measure of spread: for an activity, how uncertain its estimate is; for a simulation, how widely the finish times vary (see [[Three-point estimates|Three-point-estimates]])
* **Successor** - an activity that depends on a given activity, i.e. the downstream side of a dependency (see [[Activities|Activities]])
* **Target Resources** - defines the list of resources to which a given activity can be allocated (see [[Activities|Activities]])
* **Target Finish** - the finish you are hoping for; a simulation reports the chance of meeting it (see [[Schedule simulation|Schedule-simulation]])
* **Three-Point Estimate** - the optimistic, most likely and pessimistic durations given to an activity (see [[Three-point estimates|Three-point-estimates]])
* **TS (Total Slack)** - the amount of time that a specific activity can be delayed without affecting the project's final delivery deadline (TS = FS + IS)
* **Transitive Reduction** - the action of removing redundant dependencies from a network diagram (see [[Project compilation|Project-compilation]])
* **Unit Billing** - the amount billed for a given resource per unit of time it is engaged, the billing counterpart of unit cost (see [[Billing and Margins|Billing-and-margins]])
* **Unit Cost** - the basic cost of a given resource per unit of time during which the cost is accrued (i.e. per day)
* **Vertex Graph** - a network diagram in which activities are represented by nodes (vertices), and dependencies are represented by arrows (see [[Vertex graph|Vertex-graph]])
* **Work Stream** - a category for grouping related activities (see [[Work Streams|Work-streams]])

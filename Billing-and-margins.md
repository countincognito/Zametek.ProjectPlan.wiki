Where [[costs|Costs]] tell you what a project will *cost you*, **billing** tells you what it will *earn*, and **margin** shows the difference between the two. Together they let you see not just whether a plan is feasible, but whether it is profitable.

The relationship is simply:

> **Margin = Billing - Cost**

So a positive margin means the work brings in more than it costs to deliver, and a negative margin means it is running at a loss.

## Setting Billing Rates

Billing is built up from your resources, in the same way costs are. In the `Resource Settings` window each resource has, alongside its cost fields, two billing fields:

* **Unit Billing** - the amount billed for each unit of time the resource is engaged on the project (the billing counterpart of `Unit Cost`).
* **Fixed Billing** - a one-off amount billed whenever the resource is used, regardless of how long for (the counterpart of `Fixed Cost`).

If most of your resources bill at the same rate, you can set a `Default Unit Billing` so new resources start with a sensible value.

## Categories

Just like costs, billing and margin are broken down into `Direct`, `Indirect` and `Other` figures along with a `Total`. The grouping follows exactly the same rules as costs: billing for the time a resource spends working on activities is grouped by its **Activity Allocation**, while billing for time between activities (and any fixed billing) is grouped by its **Inter-activity Allocation** (see [[Costs|Costs]] and [[Resources|Resources]]).

* **Billing** - `Direct Billing`, `Indirect Billing`, `Other Billing` and `Total Billing`.
* **Margin** - `Direct Margin`, `Indirect Margin`, `Other Margin` and `Total Margin`, each being the corresponding billing minus the corresponding cost.

This lets you see, for example, whether your directly-allocated work is profitable on its own, separately from the overheads.

<!-- TODO: add screenshot of the metrics panel showing billing and margin alongside cost, e.g. assets/sample_billing_margin.png -->

## Excluding Activities from Billing

Sometimes a particular activity should not contribute to the billed total - for instance internal work, rework, or a goodwill task you are not charging for. Each activity has an **Ignore Billing** option; switching it on leaves the activity in the plan and still counts its cost, but excludes it from the billing (and therefore lowers the margin accordingly). This is useful for seeing the true profitability of a plan when some of the work is non-billable.

## Hiding Billing

If you are using projectplan.net purely for scheduling and do not want to see billing or margin at all, `Settings -> Hide Billing` removes them from view, leaving just the cost side of things. This keeps the interface uncluttered when the financial side is not relevant.

A full breakdown of billing and margin, alongside the costs, is available in the exported Excel file for the project. The [[Resource metrics|Resource-metrics]] tab shows the billing figures broken down resource by resource.

For more details see:

* [[Costs|Costs]]
* [[Resources|Resources]]
* [[Activities|Activities]]
* [[Outputs|Outputs]]

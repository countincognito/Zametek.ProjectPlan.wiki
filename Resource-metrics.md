The `Metrics` tab gives you the totals for the project as a whole. The `Resource Metrics` tab breaks those same figures down **resource by resource**, so you can see who or what is actually driving the numbers.

This is the quickest way to answer questions like "which resource is costing us the most?", "is this contractor earning their keep?", or "who is sitting idle?" - questions the project-level totals cannot answer on their own.

## What the Table Shows

Each row is one resource, identified by its ID and name. The columns give that resource's own contribution to the project:

* **Cost** - `Direct`, `Indirect`, `Other` and `Total` cost for the resource (see [[Costs|Costs]]).
* **Billing** - `Direct`, `Indirect`, `Other` and `Total` billing for the resource (see [[Billing and Margins|Billing-and-margins]]).
* **Effort** - `Direct`, `Indirect`, `Other` and `Total` effort, plus `Activity Effort` and `Efficiency` (see [[Effort and Efficiency|Effort-and-efficiency]]).

The figures are grouped into `Direct`, `Indirect` and `Other` using exactly the same rules as the project totals: the resource's **Activity Allocation** governs the time it spends working on activities, and its **Inter-activity Allocation** governs the time it is committed but between activities (see [[Resources|Resources]]).

The `Efficiency` column is particularly useful here, since it shows the proportion of each resource's committed time that goes into actual activity work. A resource with a low efficiency is being held on the project for longer than the work justifies.

The table is read-only - it reflects the results of the last compilation. To change any of these figures, adjust the resource itself in the [[Resource Settings|Resources]] tab.

## Hiding Cost and Billing

The cost and billing columns follow the same display settings as the rest of the application: `Settings -> Hide Cost` and `Settings -> Hide Billing` remove them from this table too, leaving just the effort figures. This keeps the tab usable in situations where the financial side is sensitive.

## Copying the Table

Right-click the table and choose `Copy Table` to copy the whole breakdown to the clipboard, ready to paste into a spreadsheet or report.

[![Sample Resource Metrics tab](assets/sample_resource_metrics.png)](assets/sample_resource_metrics.png)

For more details see:

* [[Resources|Resources]]
* [[Costs|Costs]]
* [[Billing and Margins|Billing-and-margins]]
* [[Effort and Efficiency|Effort-and-efficiency]]
* [[Outputs|Outputs]]

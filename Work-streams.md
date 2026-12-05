Work streams are a way of grouping related activities into categories. Each activity in the `Activities` tab has a **Target Work Streams** field. This is used to select the subset of work streams into which the activity is grouped via a drop-down list. If no work streams exist in the project, then the drop-down list will appear empty.

You can manage work streams from the `Work Stream Settings` tab by right-clicking the list, which offers:

* **Add** - add a new work stream.
* **Duplicate** - make a copy of the selected work stream.
* **Edit** - open the selected work streams for editing in a dialog, useful for changing several at once.
* **Renumber** - tidy up the work stream IDs so they run in a clean sequence.
* **Delete** - remove the selected work streams (highlight them first).

You can also **drag and drop** work streams to change their display order, and **Copy Table** copies the whole grid to the clipboard ready to paste into a spreadsheet or report.

## Fields

Each work stream has a number of fields:

* **ID** - the unique integer identifier for the work stream
* **Phase** - (editable) defines whether or not the work stream is a phase, which controls how indirect resource costs are calculated (see below)
* **Hidden** - (editable) leaves the work stream out of the [[Gantt chart|Gantt-chart]] and the [[resource chart|Resource-chart]], together with any activity that is only in hidden work streams. It changes nothing else, so the plan does not recompile when you change it
* **Color** - (editable) the color used to represent the work stream when grouping and annotating the Gantt chart
* **Work Stream Name** - (editable) the user-defined name for the work stream

Once a work stream has been created, activities with allocated work streams can be grouped and annotated accordingly when presented in the Gantt chart (see [[Gantt chart|Gantt-chart]])

## Inter-activity Phases for Indirect Resources

 A work stream can be marked as a `Phase` by checking its **Phase** field during editing. Phases are used to give more control over how the cost is calculated for a resources marked as `Indirect` for their inter-activity allocation.
 
 By default, the cost of an indirect resource will be calculated for the entire length of the project. However, occasionally it is only necessary to include an indirect cost for part of the length of the project. For example: a configuration manager (CM) may be classed as an indirect cost, but is only required on a project once all preliminary research and designs have been completed.

When a work stream is marked as a `Phase`, then that phase can also be used to determine the period over which the cost of an indirect resource is calculated. Usually, a phase begins from the start time of the first scheduled activity to the end time of the last scheduled activity, where both activities are marked with the corresponding work stream phase. When an indirect resource is marked with this same work stream phase, its final cost will be calculated for this time period instead of the entire length of the project.

There two exceptions to this:

1. If an indirect resource is allocated a specific activity to perform, which occurs outside of a given work stream phase, then the cost calculation is extended to include that same activity (essentially filling in the gap between the activity and the end points of the phase)
1. Since phases can overlap each other, if an indirect resource is marked with more than one phase, then the total cost is calculated over the union of all the phases (from the earliest start time to the latest end time)

## Phases, Costs and the Resource Chart

The easiest place to see the effect of work stream phases is in the resource chart (see [[Resource chart|Resource-chart]]).

Here is an example of a resource chart that uses work stream phases for the indirect resources QA1 and CM:

[![Sample resource chart](assets/sample_resource.png)](assets/sample_resource.png)

Notice how the indirect resources QA1 and CM are scheduled for a specific fraction of the project roughly corresponding to the construction period. The total indirect cost for this example was calculated at 621,250 units.

Here is an example of the same resource chart that does **not** use work stream phases for the indirect resources QA1 and CM:

[![Sample resource chart without phases](assets/sample_resource_no_phases.png)](assets/sample_resource_no_phases.png)

Notice how the indirect resources QA1 and CM are now scheduled for the entire length of the project. This time the total indirect cost for this example was calculated at 689,750 units. The [[average headcount|Headcount]] rises too, from 7.1 to 7.6, because the two resources are on the project for longer.

For more details see:

* [[Activities|Activities]]
* [[Resources|Resources]]
* [[Costs|Costs]]
* [[Resource chart|Resource-chart]]

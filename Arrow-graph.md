Projectplan.net uses a [directed graph](https://en.wikipedia.org/wiki/Directed_graph) network structure under the covers to perform project compilation. There are various ways to render such networks visually. Projectplan.net deliberately takes an opinionated approach and leverages the techniques advocated in [Righting Software](https://rightingsoftware.org/).

## Node and Arrow Graphs

The most common way to render a project network is known as Activity-on-node (AON) or [Precedence Diagram Method](https://en.wikipedia.org/wiki/Precedence_diagram_method) (PDM). This method displays activities as nodes in the resultant graph, and the dependencies as arrows between the nodes.

The other way to render a project network is known as Activity-on-arrow (AOA) or [Arrow Diagramming Method](https://en.wikipedia.org/wiki/Arrow_diagramming_method) (ADM). This method displays events/milestones as nodes in the resultant graph, and the activites and dependencies as the arrows between the nodes.

While node graphs are much faster to process, arrow graphs are arguably better at conveying information to the user. Projectplan.net takes the best of both by using node graphs for fast project compilation, but using arrow graphs for display purposes. When a project is successfully compiled, the arrow graph for the plan will appear on the `Arrow Graph` tab.

Both styles are available to you. As well as the arrow graph, the same network can be shown as an activity-on-node diagram on the `Vertex Graph` tab, so you can choose whichever view reads more clearly for the plan in front of you.

For more details see:

* [[Vertex Graph|Vertex-graph]]
* [[Outputs|Outputs]]
* [[Project compilation|Project-compilation]]

## Moving Around and Rearranging

The arrow graph is interactive, so you are not stuck with the automatic layout:

* **Zoom** in and out with the slider at the top of the tab, or by scrolling the mouse wheel over the graph.
* **Pan** by clicking and dragging an empty part of the background to move the whole graph around.
* **Rearrange** the diagram by dragging individual nodes; click a node to select it and drag it wherever reads best. This is handy for untangling busy areas or lining things up for a report.

Your manual arrangement is remembered - it is saved as part of the project, so the graph looks the same the next time you open the file.

The right-click menu gives you a few more ways to tidy the view:

* **Fit to View** - zooms and centres the graph so the whole network fits on screen.
* **Reset Layout** - discards any manual rearranging and returns the graph to its automatically calculated layout.
* **Show Names** - labels each activity arrow with its name as well as its ID (this option is unique to the arrow graph).
* **Edge Routing** - chooses how the connecting lines are drawn between nodes. The options are `Spline`, `Spline Bundling`, `Straight Line`, `Sugiyama Splines`, `Rectilinear`, `Rectilinear to Center`, and `None`. Different routing styles suit different networks, so it is worth trying a few to see which keeps your diagram clearest.

## Saving and Copying

The right-click menu also lets you take the graph out of projectplan.net:

* **Copy Image** - copies the current graph to the clipboard, ready to paste straight into a document or email.
* **Save As** - exports the graph to a file. The image can be saved as a `JPEG`, `PNG`, `PDF`, `SVG`, `GraphML`, or `GraphViz`. A graph exported as [GraphML](https://en.wikipedia.org/wiki/GraphML) can be rendered using tools such as [yEd](https://www.yworks.com/products/yed) for custom presentation of the activity network.

Both `Copy Image` and `Save As` offer a choice of two renderings:

* **Vector** - redraws the graph with clean, crisp shapes that stay sharp at any size. This is the best choice for reports and print.
* **High Fidelity** - captures the graph exactly as it appears on screen, matching what you are looking at.

`Copy Image` and `Save As` are greyed out while the graph is empty, since there is nothing to copy or save.

A very large graph may be too big to fit in a single `JPEG` or `PNG` image. When that happens it is drawn at a smaller scale so that it fits, which can leave its text hard to read. `SVG` and `PDF` have no such limit, so they are the better choice for large plans.

The same plan always produces the same automatic layout, and the labels are drawn in a font that is built into projectplan.net, so a graph looks the same on every computer.

[![Sample interactive arrow graph](assets/sample_arrow_graph_interactive.png)](assets/sample_arrow_graph_interactive.png)

## Graph Settings

When rendering a graph, the different levels of slack associated with each activity are coloured according to the **Graph Settings**. Each activity is sorted into an **activity severity** band based on its total slack, and each band has a colour as well as weightings that are used when calculating the different risk factors for the project. These same colours and bands are used for both the arrow graph and the [[Vertex Graph|Vertex-graph]].

There are four activity severities by default:

* **Critical**
  * $0\leq{TS}\leq{1}$
  * Default colour black
  * Default **Criticality Weight** $=4.00$
  * Default **Fibonacci Weight** $=4.24$
* **High Risk**
  * $2\leq{TS}\leq{9}$
  * Default colour red
  * Default **Criticality Weight** $=3.00$
  * Default **Fibonacci Weight** $=2.62$
* **Medium Risk**
  * $10\leq{TS}\leq{25}$
  * Default colour yellow
  * Default **Criticality Weight** $=2.00$
  * Default **Fibonacci Weight** $=1.62$
* **Low Risk**
  * $25\lt{TS}$
  * Default colour green
  * Default **Criticality Weight** $=1.00$
  * Default **Fibonacci Weight** $=1.00$

Graph settings are project specific (i.e. saved as part of a project configuration) and can be edited via the `Graph Settings` tab. Each activity severity has a `Slack Limit` (the most slack an activity can have and still fall into that band), a `Criticality Weight`, a `Fibonacci Weight`, and a colour. You can add, duplicate and remove severities as desired by right-clicking the list, and `Copy Table` copies the settings to the clipboard. However, the default values should be sufficient for most analyses.

For more details see:

* [[Activities|Activities]]
* [[Activity risk|Activity-risk]]
* [[Criticality risk|Criticality-risk]]
* [[Fibonacci risk|Fibonacci-risk]]

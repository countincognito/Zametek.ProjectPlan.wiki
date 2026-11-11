The `Vertex Graph` is the second way projectplan.net draws your project network. Where the [[Arrow Graph|Arrow-graph]] shows activities as the arrows between events, the vertex graph shows each **activity as a box (a node)**, with arrows between the boxes representing the dependencies that link them. This is the "activity-on-node" style of diagram that many people are used to from other planning tools.

Having both views available means you can pick whichever reads more naturally for the plan in front of you - some networks are clearer as an arrow graph, others as a vertex graph - and switch between them freely. When a project compiles successfully, the vertex graph for the plan appears on the `Vertex Graph` tab.

## Reading the Graph

Each box is one activity, and the arrows show which activities must come before which. Following the arrows from left to right traces the flow of the project from its earliest work through to its final activities.

The boxes are **colour-coded by how much slack each activity has**, using the same colours as the arrow graph. Critical activities - the ones with no room to slip without delaying the whole project - stand out immediately, while activities with plenty of slack are coloured differently, so you can see where the pressure points in your plan are at a glance. The colours, and the slack bands they correspond to, are controlled from the `Graph Settings` tab (see [[Arrow Graph|Arrow-graph]] for details).

## Moving Around and Rearranging

Large plans can produce large graphs, so the view gives you plenty of ways to get around and to tidy the layout:

* **Zoom** in and out with the slider at the top of the tab, or by scrolling the mouse wheel over the graph.
* **Pan** by clicking and dragging an empty part of the background to move the whole graph around.
* **Rearrange** the diagram by dragging individual boxes; click a box to select it and drag it wherever reads best, which is useful for untangling busy areas or lining activities up for a report.

Your manual arrangement is remembered - it is saved as part of the project, so the graph looks the same the next time you open the file.

The right-click menu offers a few more ways to control the view:

* **Fit to View** - zooms and centres the graph so the whole network fits on screen.
* **Reset Layout** - discards any manual rearranging and returns the graph to its automatically calculated layout.
* **Edge Routing** - chooses how the connecting lines are drawn between the boxes. The options are `Spline`, `Spline Bundling`, `Straight Line`, `Sugiyama Splines`, `Rectilinear`, `Rectilinear to Center`, and `None`; it is worth trying a few to see which keeps your diagram clearest.

## Saving and Copying

The right-click menu also lets you take the graph out of projectplan.net:

* **Copy Image** - copies the current graph to the clipboard, ready to paste straight into a document or email.
* **Save As** - exports the graph as an image, ready to include in a report or share with others.

As with the [[Arrow Graph|Arrow-graph]], both options offer a choice of two renderings: **Vector**, which redraws the graph with clean, crisp shapes that stay sharp at any size, and **High Fidelity**, which captures the graph exactly as it appears on screen. Both are greyed out while the graph is empty, and a very large graph saved as a `JPEG` or `PNG` is scaled down to fit (use `SVG` or `PDF` to avoid this).

[![Sample vertex graph](assets/sample_vertex_graph.png)](assets/sample_vertex_graph.png)

For more details see:

* [[Arrow Graph|Arrow-graph]]
* [[Project compilation|Project-compilation]]
* [[Outputs|Outputs]]

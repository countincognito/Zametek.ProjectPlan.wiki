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

Graph settings are project specific (i.e. saved as part of a project configuration) and can be edited via the `Graph Settings` tab. Each activity severity has a `Slack Limit` (the most slack an activity can have and still fall into that band), a `Criticality Weight`, a `Fibonacci Weight`, and a colour. You can add, duplicate and remove severities as desired by right-clicking the list. However, the default values should be sufficient for most analyses.

For more details see:

* [[Activities|Activities]]
* [[Activity risk|Activity-risk]]
* [[Criticality risk|Criticality-risk]]
* [[Fibonacci risk|Fibonacci-risk]]

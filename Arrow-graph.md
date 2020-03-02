Project Plan uses a [directed graph](https://en.wikipedia.org/wiki/Directed_graph) network structure under the covers to perform project compilation. There are various ways to render such networks visually. Project Plan deliberately takes an opinionated approach and leverages the techniques advocated in [Righting Software](https://rightingsoftware.org/).

## Node and Arrow Graphs

The most common way to render a project network is known as Activity-on-node (AON) or [Precedence Diagram Method](https://en.wikipedia.org/wiki/Precedence_diagram_method) (PDM). This method displays activities as nodes in the resultant graph, and the dependencies as arrows between the nodes.

The other way to render a project network is known as Activity-on-arrow (AOA) or [Arrow Diagramming Method](https://en.wikipedia.org/wiki/Arrow_diagramming_method) (ADM). This method displays events/milestones as nodes in the resultant graph, and the activites and dependencies as the arrows between the nodes.

While node graphs are much faster to process, arrow graphs are arguably better at conveying information to the user. Project Plan takes the best of both by using node graphs for fast project compilation, but using arrow graphs for display purposes. Since arrow graphs are much slower to generate, Project Plan will only do it as an explicit request from the `Arrow Graph` tab via the `Generate Arrow Graph` button.

For more details see:

* [[Outputs|Outputs]]
* [[Project compilation|Project-compilation]]

## Arrow Graph Settings

When rendering an arrow graph, the different levels of slack associated with each activity are coloured according to the arrow graph settings. They are also given weightings that are used when calculating the different risk factors for the project.

There are four criticality categories:

* **Critical**
  * ![critical_TS]
  * Default colour black
  * Default **Criticality Weight** ![critical_crit_weight]
  * Default **Fibonacci Weight** ![critical_fib_weight]
* **High Risk**
  * ![highrisk_TS]
  * Default colour red
  * Default **Criticality Weight** ![highrisk_crit_weight]
  * Default **Fibonacci Weight** ![highrisk_fib_weight]
* **Medium Risk**
  * ![mediumrisk_TS]
  * Default colour yellow
  * Default **Criticality Weight** ![mediumrisk_crit_weight]
  * Default **Fibonacci Weight** ![mediumrisk_fib_weight]
* **Low Risk**
  * ![lowrisk_TS]
  * Default colour green
  * Default **Criticality Weight** ![lowrisk_crit_weight]
  * Default **Fibonacci Weight** ![lowrisk_fib_weight]

Arrow graph settings are project specific (i.e. saved as part of a project configuration) and can be edited via the `Arrow Graph Settings` window. This can be opened either via the menu bar (`Settings -> Arrow Graph...`) or via the keyboard shortcut (`Ctrl+G`).

For more details see:

* [[Activities|Activities]]
* [[Activity risk|Activity-risk]]
* [[Criticality risk|Criticality-risk]]
* [[Fibonacci risk|Fibonacci-risk]]

[critical_TS]: https://chart.apis.google.com/chart?cht=tx&chl=0\leq{TS}\leq{1}
[highrisk_TS]: https://chart.apis.google.com/chart?cht=tx&chl=2\leq{TS}\leq{9}
[mediumrisk_TS]: https://chart.apis.google.com/chart?cht=tx&chl=10\leq{TS}\leq{25}
[lowrisk_TS]: https://chart.apis.google.com/chart?cht=tx&chl=25<TS

[critical_crit_weight]: https://chart.apis.google.com/chart?cht=tx&chl==4.00
[highrisk_crit_weight]: https://chart.apis.google.com/chart?cht=tx&chl==3.00
[mediumrisk_crit_weight]: https://chart.apis.google.com/chart?cht=tx&chl==2.00
[lowrisk_crit_weight]: https://chart.apis.google.com/chart?cht=tx&chl==1.00

[critical_fib_weight]: https://chart.apis.google.com/chart?cht=tx&chl==4.24
[highrisk_fib_weight]: https://chart.apis.google.com/chart?cht=tx&chl==2.62
[mediumrisk_fib_weight]: https://chart.apis.google.com/chart?cht=tx&chl==1.62
[lowrisk_fib_weight]: https://chart.apis.google.com/chart?cht=tx&chl==1.00

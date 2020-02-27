`Cyclomatic complexity` is a metric used to indicate the [complexity of a network](https://en.wikipedia.org/wiki/Cyclomatic_complexity). It gives a measure of the number of linearly independent paths through a [directed graph](https://en.wikipedia.org/wiki/Directed_graph). It was originally developed as a way of quantitatively measuring the complexity of software source code, but can just as easily be applied to project plans.

Generally, the greater the number of dependencies within a project the higher the cyclomatic complexity of the resultant network. However, Project Plan always performs a [Transitive Reduction](https://en.wikipedia.org/wiki/Transitive_reduction) during project compilation to automatically prune redundant dependencies behind the scenes when performing the calculation.

As a rule-of-thumb, when writing code most software developers would aim for a cyclomatic complexity of between 10-15. Cyclomatic complexity values around this region could be considered good for a project plan.

The `Cyclomatic complexity` metric is defined as:

![cyclomatic_complexity]

where:

* ![E] is the number of edges of the graph
* ![N] is the number of nodes of the graph
* ![P] is the number of [connected components](https://en.wikipedia.org/wiki/Component_(graph_theory))

## Resourced Cyclomatic Complexity

Resource dependencies are not automatically taken into account when calculating cyclomatic complexity for a project. Project Plan can perform a `Resourced Cyclomatic Complexity` on request via the menu bar (`Compile -> Resourced Cyclomatic Complexity...`).

For more details see:

* [[Project compilation|Project-compilation]]

[cyclomatic_complexity]: https://chart.apis.google.com/chart?cht=tx&chl=M=E-N%2B2P
[E]: https://chart.apis.google.com/chart?cht=tx&chl=E
[N]: https://chart.apis.google.com/chart?cht=tx&chl=N
[P]: https://chart.apis.google.com/chart?cht=tx&chl=P

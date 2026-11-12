`Cyclomatic Complexity` is a metric used to indicate the [complexity of a network](https://en.wikipedia.org/wiki/Cyclomatic_complexity). It gives a measure of the number of linearly independent paths through a [directed graph](https://en.wikipedia.org/wiki/Directed_graph). It was originally developed as a way of quantitatively measuring the complexity of software source code, but can just as easily be applied to project plans.

Generally, the greater the number of dependencies within a project the higher the cyclomatic complexity of the resultant network. However, projectplan.net always performs a [Transitive Reduction](https://en.wikipedia.org/wiki/Transitive_reduction) during project compilation to automatically prune redundant dependencies behind the scenes when performing the calculation.

The network that is measured includes the **resource dependencies** - the links created when activities have to wait for a shared resource - as well as the dependencies you enter yourself. This follows the approach in [Righting Software](https://rightingsoftware.org/), and it means that the complexity responds to staffing: the same activities can measure differently with two developers than with three, because the resources thread the work together in different ways.

As a rule-of-thumb, when writing code most software developers would aim for a cyclomatic complexity of between 10-15. Cyclomatic complexity values around this region could be considered good for a project plan. However, remember to take into account any outlier activities that have such large amounts of slack to render them effectively unimportant.

The `Cyclomatic Complexity` metric is defined as:

$$E-N+2P$$

where:

* $E$ is the number of edges of the graph
* $N$ is the number of nodes of the graph
* $P$ is the number of [connected components](https://en.wikipedia.org/wiki/Component_(graph_theory))

For more details see:

* [[Project compilation|Project-compilation]]

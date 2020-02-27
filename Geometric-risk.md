Each of the core risk metrics has an corresponding geometric version (i.e. using mulitplication rather than addition). In some cases, these geometric versions can help highlight skew that may be present in the equivalent arithmetic metric.

## Geometric Activity Risk

The `Geometric Activity Risk` metric is defined as:

![activity_risk]

Where:

* ![Fi] is the total float (i.e. total slack) of activity ![i]
* ![N] is the number of activities in the project
* ![M] is the maximum float of any activity in the project, i.e. ![max]

## Geometric Criticality Risk

The `Geometric Criticality Risk` metric is defined as:

![criticality_risk]

where:

* ![Wi] is the criticality weight of activity ![i]
* ![WC] is the criticality weight of (black) critical activities
* ![N] is the total number activities in the project

## Geometric Fibonacci Risk

The `Geometric Fibonacci Risk` metric is defined as:

![fib_risk]

where:

* ![varphi_i] is the Fibonacci weight of activity ![i]
* ![varphi_C] is the Fibonacci weight of (black) critical activities (equivalent to ![varphi_3])
* ![N] is the total number activities in the project

For more details see:

* [[Activity risk|Activity-risk]]
* [[Criticality risk|Criticality-risk]]
* [[Fibonacci risk|Fibonacci-risk]]

[activity_risk]: https://chart.apis.google.com/chart?cht=tx&chl=Risk=1-\frac{\sqrt[N]{(F_{1}%2B{1})\times{...}\times(F_{i}%2B{1})\times{...}\times(F_{N}%2B{1})}}{M}=1-\frac{\sqrt[N]{\displaystyle\prod_{i=1}^{N}F_{i}%2B{1}}}{M
[i]: https://chart.apis.google.com/chart?cht=tx&chl=i
[Fi]: https://chart.apis.google.com/chart?cht=tx&chl=F_{i}
[N]: https://chart.apis.google.com/chart?cht=tx&chl=N
[M]: https://chart.apis.google.com/chart?cht=tx&chl=M
[max]: https://chart.apis.google.com/chart?cht=tx&chl=\max{(F_{1},F_{2},{...},F_{N})}

[criticality_risk]: https://chart.apis.google.com/chart?cht=tx&chl=Risk=\frac{\sqrt[N]{\displaystyle\prod_{i=1}^{N}W_{i}}}{W_{C}}
[Wi]: https://chart.apis.google.com/chart?cht=tx&chl=W_{i}
[WC]: https://chart.apis.google.com/chart?cht=tx&chl=W_{C}

[fib_risk]: https://chart.apis.google.com/chart?cht=tx&chl=Risk=\frac{\sqrt[N]{\displaystyle\prod_{i=1}^{N}\varphi_{i}}}{\varphi_{C}}
[varphi_i]: https://chart.apis.google.com/chart?cht=tx&chl=\varphi_{i}
[varphi_3]: https://chart.apis.google.com/chart?cht=tx&chl=\varphi^{3}
[varphi_C]: https://chart.apis.google.com/chart?cht=tx&chl=\varphi_{C}
[fib_weight]: https://chart.apis.google.com/chart?cht=tx&chl=\varphi_{i}
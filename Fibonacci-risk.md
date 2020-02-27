The Fibonacci series is a sequence of numbers in which every item in the series is the sum of the previous two:

![fib]

where:

![fib0]

![fib1]

As the series progresses, the ratio between two consecutive Fibonacci numbers tends towards the irrational number ![varphi], also known as the [Golden Ratio](https://en.wikipedia.org/wiki/Golden_ratio) (approximately 1.618).

The `Fibonacci Risk` metric is defined as:

![fib_risk]

where:

* ![varphi_C] is the Fibonacci weight of (black) critical activities (equivalent to ![varphi_3])
* ![varphi_R] is the Fibonacci weight of (red) high-risk activities (equivalent to ![varphi_2])
* ![varphi_Y] is the Fibonacci weight of (yellow) medium-risk activities (equivalent to ![varphi_1])
* ![varphi_G] is the Fibonacci weight of (green) low-risk activities (equivalent to ![varphi_0])
* ![NC] is the number of (black) critical activities
* ![NR] is the number of (red) high-risk activities
* ![NY] is the number of (yellow) medium-risk activities
* ![NG] is the number of (green) low-risk activities
* ![N] is the total number activities in the project, i.e. ![NTotal]

Using the default settings from the `Arrow Graph Settings` window, the formula would be:

![default_fib_risk]

For more details see:

* [[Arrow graph|Arrow-graph]]

[fib]: https://chart.apis.google.com/chart?cht=tx&chl=P_{n}=P_{n-1}%2BP_{n-2}
[fib0]: https://chart.apis.google.com/chart?cht=tx&chl=P_{0}=0
[fib1]: https://chart.apis.google.com/chart?cht=tx&chl=P_{1}=1
[varphi]: https://chart.apis.google.com/chart?cht=tx&chl=\varphi
[fib_risk]: https://chart.apis.google.com/chart?cht=tx&chl=Risk=\frac{\varphi_{C}{N}_{C}%2B\varphi_{R}{N}_{R}%2B\varphi_{Y}{N}_{Y}%2B\varphi_{G}{N}_{G}}{\varphi_{C}{N}}
[varphi_3]: https://chart.apis.google.com/chart?cht=tx&chl=\varphi^{3}
[varphi_2]: https://chart.apis.google.com/chart?cht=tx&chl=\varphi^{2}
[varphi_1]: https://chart.apis.google.com/chart?cht=tx&chl=\varphi^{1}
[varphi_0]: https://chart.apis.google.com/chart?cht=tx&chl=\varphi^{0}
[varphi_C]: https://chart.apis.google.com/chart?cht=tx&chl=\varphi_{C}
[varphi_R]: https://chart.apis.google.com/chart?cht=tx&chl=\varphi_{R}
[varphi_Y]: https://chart.apis.google.com/chart?cht=tx&chl=\varphi_{Y}
[varphi_G]: https://chart.apis.google.com/chart?cht=tx&chl=\varphi_{G}
[NC]: https://chart.apis.google.com/chart?cht=tx&chl=N_{C}
[NR]: https://chart.apis.google.com/chart?cht=tx&chl=N_{R}
[NY]: https://chart.apis.google.com/chart?cht=tx&chl=N_{Y}
[NG]: https://chart.apis.google.com/chart?cht=tx&chl=N_{G}
[N]: https://chart.apis.google.com/chart?cht=tx&chl=N
[NTotal]: https://chart.apis.google.com/chart?cht=tx&chl={N}_{C}%2B{N}_{R}%2B{N}_{Y}%2B{N}_{G}
[default_fib_risk]: https://chart.apis.google.com/chart?cht=tx&chl=Risk=\frac{{4.24}\times{N_{C}}%2B{2.62}\times{N_{R}}%2B{1.62}\times{N_{Y}}%2BN_{G}}{{4.24}\times{N}}

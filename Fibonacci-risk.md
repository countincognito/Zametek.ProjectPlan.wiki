The Fibonacci series is a sequence of numbers in which every item in the series is the sum of the previous two:

$$P_{n}=P_{n-1}+P_{n-2}$$

where:

$$P_{0}=0$$

$$P_{1}=1$$

As the series progresses, the ratio between two consecutive Fibonacci numbers tends towards the irrational number $\varphi$, also known as the [Golden Ratio](https://en.wikipedia.org/wiki/Golden_ratio) (approximately 1.618).

The `Fibonacci Risk` metric is defined as:

$$Risk=\frac{\varphi_{C}N_{C}+\varphi_{R}N_{R}+\varphi_{Y}N_{Y}+\varphi_{G}N_{G}}{\varphi_{C}N}$$

where:

* $\varphi_{C}$ is the Fibonacci weight of (black) critical activities (equivalent to $\varphi^{3}$)
* $\varphi_{R}$ is the Fibonacci weight of (red) high-risk activities (equivalent to $\varphi^{2}$)
* $\varphi_{Y}$ is the Fibonacci weight of (yellow) medium-risk activities (equivalent to $\varphi^{1}$)
* $\varphi_{G}$ is the Fibonacci weight of (green) low-risk activities (equivalent to $\varphi^{0}$)
* $N_{C}$ is the number of (black) critical activities
* $N_{R}$ is the number of (red) high-risk activities
* $N_{Y}$ is the number of (yellow) medium-risk activities
* $N_{G}$ is the number of (green) low-risk activities
* $N$ is the total number activities in the project, i.e. $N_{C}+N_{R}+N_{Y}+N_{G}$

Using the default settings from the `Graph Settings` tab, the formula would be:

$$Risk=\frac{{4.24}\times{N_{C}}+{2.62}\times{N_{R}}+{1.62}\times{N_{Y}}+N_{G}}{{4.24}\times{N}}$$

For more details see:

* [[Arrow graph|Arrow-graph]]

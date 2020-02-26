The Fibonacci series is a sequence of numbers in which every item in the series is the sum of the previous two:

$$P_n = P_{n-1} + P_{n-2}$$

where:

$$P_0 = 0$$
$$P_1 = 1$$

As the series progresses, the ratio between two consecutive Fibonacci numbers tends towards the irrational number $\varphi$, also known as the [Golden Ratio](https://en.wikipedia.org/wiki/Golden_ratio) (approximately 1.618).

The Fibonacci Risk metric is defined as:

$$Risk = \frac{\varphi^3 N_C + \varphi^2 N_R + \varphi N_Y + N_G}{\varphi^3 N}$$

Using the default settings from the `Arrow Graph Settings` window, the formula would be:

$$Risk = \frac{4.24\times N_C + 2.62\times N_R + 1.62\times N_Y + N_G}{4.24\times N}$$

For more details see:

* [[Arrow graph|Arrow-graph]]

<script type="text/javascript" src="http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS-MML_HTMLorMML"></script>

The Activity Risk metric is defined as:

$$Risk = 1 - \frac{F_1 + ... + F_i + ... + F_N}{M \times N} = 1 - \frac{\displaystyle\sum_{i=1}^{N}F_i}{M \times N}$$

Where:

* $F_i$ is the float (i.e. slack) of activity $i$
* $N$ is the number of activities in the project
* $M$ is the maximum float of any activity in the project, i.e. $\max{(F_1, F_2, ..., F_N)}$

The maximum (realistic) Activity Risk tends towards 1 as the number of activities with 0 slack increases:

$$Risk = 1 - \frac{\displaystyle\sum_{i=1}^{N}F_i}{M \times N} \approx 1 - \frac{M}{M\times N} = 1 - \frac{1}{N} \approx 1 - 0 = 1.0 $$

However, when the project has no slack at all, then the value is undefined:

$$Risk = 1 - \frac{\displaystyle\sum_{i=1}^{N}F_i}{M \times N} = 1 - \frac{0}{0\times N} = 1 - \frac{0}{0} = undefined $$

The minimum possible Activity Risk is 0 when all activities in a project have the same level of float ($M$):

$$Risk = 1 - \frac{\displaystyle\sum_{i=1}^{N}M}{M \times N} = 1 - \frac{M\times N}{M\times N} = 1 - 1 = 0$$

For more details see:

* [[Arrow graph|Arrow-graph]]

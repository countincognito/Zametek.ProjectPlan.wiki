The Activity Risk metric is defined as:

![activity_risk]

<!-- $$Risk=1-\frac{F_{1}+{...}+F_{i}+{...}+F_{N}}{M\times{N}}=1-\frac{\displaystyle\sum_{i=1}^{N}F_{i}}{M\times{N}}$$ -->

Where:

* ![Fi] is the float (i.e. slack) of activity $i$
* ![N] is the number of activities in the project
* ![M] is the maximum float of any activity in the project, i.e. ![max]

The maximum (realistic) Activity Risk tends towards 1 as the number of activities with 0 slack increases:

$$Risk = 1 - \frac{\displaystyle\sum_{i=1}^{N}F_i}{M \times N} \approx 1 - \frac{M}{M\times N} = 1 - \frac{1}{N} \approx 1 - 0 = 1.0 $$

However, when the project has no slack at all, then the value is undefined:

$$Risk = 1 - \frac{\displaystyle\sum_{i=1}^{N}F_i}{M \times N} = 1 - \frac{0}{0\times N} = 1 - \frac{0}{0} = undefined $$

The minimum possible Activity Risk is 0 when all activities in a project have the same level of float ($M$):

$$Risk = 1 - \frac{\displaystyle\sum_{i=1}^{N}M}{M \times N} = 1 - \frac{M\times N}{M\times N} = 1 - 1 = 0$$

For more details see:

* [[Arrow graph|Arrow-graph]]

[activity_risk]: http://chart.apis.google.com/chart?cht=tx&chl=Risk=1-\frac{F_{1}+{...}+F_{i}+{...}+F_{N}}{M\times{N}}=1-\frac{\displaystyle\sum_{i=1}^{N}F_{i}}{M\times{N}}
[Fi]: http://chart.apis.google.com/chart?cht=tx&chl=F_{i}
[N]: http://chart.apis.google.com/chart?cht=tx&chl=N
[M]: http://chart.apis.google.com/chart?cht=tx&chl=M
[max]: http://chart.apis.google.com/chart?cht=tx&chl=\max{(F_{1},F_{2},{...},F_{N})}


<!-- []: http://chart.apis.google.com/chart?cht=tx&chl= -->
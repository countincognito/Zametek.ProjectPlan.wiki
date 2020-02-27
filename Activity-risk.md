The `Activity Risk` metric is defined as:

![activity_risk]

Where:

* ![Fi] is the total float (i.e. total slack) of activity ![i]
* ![N] is the number of activities in the project
* ![M] is the maximum float of any activity in the project, i.e. ![max]

The maximum (realistic) Activity Risk tends towards 1 as the number of activities with 0 total slack increases:

![max_risk]

However, when the project has no slack at all, then the value is undefined:

![undef]

The minimum possible Activity Risk is 0 when all activities in a project have the same level of float (![M]):

![min_risk]

## Standard Deviation (Std Dev) Adjustment

Since individual activities with large total slack values can easily skew the Activity Risk metric, Project Plan includes an another metric called `Activity (Std Dev) Risk` to help correct for this problem. It does this by adjusting for **outliers** before running the risk calculation. An outlier is classified as any activity with a total slack value more than the **correction threshold**. The correction threshold is defined as the mean average of all the total slack values (across all activities) plus one standard deviation:

![correction_threshold]

where:

![mean]

When an outlier activity is found, its total slack value is substituted with the correction threshold when running the Activity Risk calculation.

For more details see:

* [[Arrow graph|Arrow-graph]]

[activity_risk]: https://chart.apis.google.com/chart?cht=tx&chl=Risk=1-\frac{F_{1}%2B{...}%2B{F}_{i}%2B{...}%2B{F}_{N}}{M\times{N}}=1-\frac{\displaystyle\sum_{i=1}^{N}F_{i}}{M\times{N}}
[i]: https://chart.apis.google.com/chart?cht=tx&chl=i
[Fi]: https://chart.apis.google.com/chart?cht=tx&chl=F_{i}
[N]: https://chart.apis.google.com/chart?cht=tx&chl=N
[M]: https://chart.apis.google.com/chart?cht=tx&chl=M
[max]: https://chart.apis.google.com/chart?cht=tx&chl=\max{(F_{1},F_{2},{...},F_{N})}
[max_risk]: https://chart.apis.google.com/chart?cht=tx&chl=Risk=1-\frac{\displaystyle\sum_{i=1}^{N}F_{i}}{M\times{N}}\approx{1}-\frac{M}{M\times{N}}=1-\frac{1}{N}\approx{1}-0=1.0
[undef]: https://chart.apis.google.com/chart?cht=tx&chl=Risk=1-\frac{\displaystyle\sum_{i=1}^{N}F_{i}}{M\times{N}}=1-\frac{0}{0\times{N}}=1-\frac{0}{0}=undefined
[min_risk]: https://chart.apis.google.com/chart?cht=tx&chl=Risk=1-\frac{\displaystyle\sum_{i=1}^{N}M}{M\times{N}}=1-\frac{M\times{N}}{M\times{N}}=1-1=0
[correction_threshold]: https://chart.apis.google.com/chart?cht=tx&chl=Threshold=\overline{F}%2B\sqrt{\frac{\displaystyle\sum_{i=1}^{N}{\mid{F}_{i}-\overline{F}\mid}^2}{N}}
[mean]: https://chart.apis.google.com/chart?cht=tx&chl=\overline{F}=\frac{\displaystyle\sum_{i=1}^{N}F_{i}}{N}

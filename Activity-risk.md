The Activity Risk metric is defined as:

![activity_risk]

Where:

* ![Fi] is the float (i.e. slack) of activity ![i]
* ![N] is the number of activities in the project
* ![M] is the maximum float of any activity in the project, i.e. ![max]

The maximum (realistic) Activity Risk tends towards 1 as the number of activities with 0 slack increases:

![max_risk]

However, when the project has no slack at all, then the value is undefined:

![undef]

The minimum possible Activity Risk is 0 when all activities in a project have the same level of float (![M]):

![min_risk]

For more details see:

* [[Arrow graph|Arrow-graph]]

[activity_risk]: https://chart.apis.google.com/chart?cht=tx&chl=Risk=1-\frac{F_{1}%2B{...}%2BF_{i}%2B{...}%2BF_{N}}{M\times{N}}=1-\frac{\displaystyle\sum_{i=1}^{N}F_{i}}{M\times{N}}
[i]: https://chart.apis.google.com/chart?cht=tx&chl=i
[Fi]: https://chart.apis.google.com/chart?cht=tx&chl=F_{i}
[N]: https://chart.apis.google.com/chart?cht=tx&chl=N
[M]: https://chart.apis.google.com/chart?cht=tx&chl=M
[max]: https://chart.apis.google.com/chart?cht=tx&chl=\max{(F_{1},F_{2},{...},F_{N})}
[max_risk]: https://chart.apis.google.com/chart?cht=tx&chl=Risk=1-\frac{\displaystyle\sum_{i=1}^{N}F_{i}}{M\times{N}}\approx{1}-\frac{M}{M\times{N}}=1-\frac{1}{N}\approx{1}-0=1.0
[undef]: https://chart.apis.google.com/chart?cht=tx&chl=Risk=1-\frac{\displaystyle\sum_{i=1}^{N}F_{i}}{M\times{N}}=1-\frac{0}{0\times{N}}=1-\frac{0}{0}=undefined
[min_risk]: https://chart.apis.google.com/chart?cht=tx&chl=Risk=1-\frac{\displaystyle\sum_{i=1}^{N}M}{M\times{N}}=1-\frac{M\times{N}}{M\times{N}}=1-1=0

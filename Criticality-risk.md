The `Criticality Risk` metric is defined as:

![criticality_risk]

where:

* ![WC] is the criticality weight of (black) critical activities
* ![WR] is the criticality weight of (red) high-risk activities
* ![WY] is the criticality weight of (yellow) medium-risk activities
* ![WG] is the criticality weight of (green) low-risk activities
* ![NC] is the number of (black) critical activities
* ![NR] is the number of (red) high-risk activities
* ![NY] is the number of (yellow) medium-risk activities
* ![NG] is the number of (green) low-risk activities
* ![N] is the total number activities in the project, i.e. ![NTotal]

Using the default settings from the `Arrow Graph Settings` window, the formula would be:

![default_criticality_risk]

The maximum possible Criticality Risk (i.e. when all activities are critical) would be:

![max_criticality_risk]

The minimum possible Criticality Risk (i.e. when all activities are low-risk) would be:

![min_criticality_risk]

Using the default settings from the `Arrow Graph Settings` window, the result of the above formula would be:

![quarter]

For more details see:

* [[Arrow graph|Arrow-graph]]

[criticality_risk]: https://chart.apis.google.com/chart?cht=tx&chl=Risk=\frac{W_{C}{N}_{C}%2B{W}_{R}{N}_{R}%2B{W}_{Y}{N}_{Y}%2B{W}_{G}{N}_{G}}{W_{C}N}
[WC]: https://chart.apis.google.com/chart?cht=tx&chl=W_{C}
[WR]: https://chart.apis.google.com/chart?cht=tx&chl=W_{R}
[WY]: https://chart.apis.google.com/chart?cht=tx&chl=W_{Y}
[WG]: https://chart.apis.google.com/chart?cht=tx&chl=W_{G}
[NC]: https://chart.apis.google.com/chart?cht=tx&chl=N_{C}
[NR]: https://chart.apis.google.com/chart?cht=tx&chl=N_{R}
[NY]: https://chart.apis.google.com/chart?cht=tx&chl=N_{Y}
[NG]: https://chart.apis.google.com/chart?cht=tx&chl=N_{G}
[N]: https://chart.apis.google.com/chart?cht=tx&chl=N
[NTotal]: https://chart.apis.google.com/chart?cht=tx&chl={N}_{C}%2B{N}_{R}%2B{N}_{Y}%2B{N}_{G}
[default_criticality_risk]: https://chart.apis.google.com/chart?cht=tx&chl=Risk=\frac{4{N}_{C}%2B{3}{N}_{R}%2B{2}{N}_{Y}%2B{1}{N}_{G}}{4N}
[max_criticality_risk]: https://chart.apis.google.com/chart?cht=tx&chl=Risk=\frac{W_{C}{N}%2B{W}_{R}\times{0}%2B{W}_{Y}\times{0}%2B{W}_{G}\times{0}}{W_{C}N}=\frac{W_{C}}{W_{C}}=1.0
[min_criticality_risk]: https://chart.apis.google.com/chart?cht=tx&chl=Risk=\frac{W_{C}\times{0}%2B{W}_{R}\times{0}%2B{W}_{Y}\times{0}%2B{W}_{G}\times{N}}{W_{C}N}=\frac{W_{G}}{W_{C}}
[quarter]: https://chart.apis.google.com/chart?cht=tx&chl=Risk=\frac{1}{4}=0.25

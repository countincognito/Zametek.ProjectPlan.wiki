The Criticality Risk metric is defined as:

$$Risk = \frac{W_{C}N_C + W_{R}N_R + W_{Y}N_Y + W_{G}N_G}{W_{C}N}$$

where:

* $W_C$ is the weight of (black) critical activities
* $W_R$ is the weight of (red) high-risk activities
* $W_Y$ is the weight of (yellow) medium-risk activities
* $W_G$ is the weight of (green) low-risk activities
* $N_C$ is the number of (black) critical activities
* $N_R$ is the number of (red) high-risk activities
* $N_Y$ is the number of (yellow) medium-risk activities
* $N_G$ is the number of (green) low-risk activities
* $N$ is the total number activities in the project, i.e. $N_C + N_R + N_Y + N_G$

Using the default settings from the `Arrow Graph Settings` window, the formula would be:

$$Risk = \frac{4N_C + 3N_R + 2N_Y + 1N_G}{4N}$$

The maximum possible Criticality Risk (i.e. when all activities are critical) would be:

$$Risk = \frac{W_{C}N + W_{R}\times 0 + W_{Y}\times 0 + W_{G}\times 0}{W_{C}N} = \frac{W_C}{W_C} = 1.0$$

The minimum possible Criticality Risk (i.e. when all activities are low-risk) would be:

$$Risk = \frac{W_{C}\times 0 + W_{R}\times 0 + W_{Y}\times 0 + W_{G}\times N}{W_{C}N} = \frac{W_G}{W_C}$$

Using the default settings from the `Arrow Graph Settings` window, the result of the above formula would be:

$$\frac{1}{4} = 0.25$$

For more details see:

* [[Arrow graph|Arrow-graph]]

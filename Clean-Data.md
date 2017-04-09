````R
Outliers = unlist(Outliers)
print(length(Outliers))
12
print(summary(Outliers))
 Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
  66.63   70.11   79.20  123.70  128.60  408.20

ExperimentClean = unlist(ExperimentClean)
print(length(ExperimentClean))
198
print(summary(ExperimentClean))
Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
  1.501   3.028   8.866  14.210  21.320  58.170 
````

#### Before using ANOVA we have to check for Normality, Sphericity
#### 1. Normality
````R
hist(ExperimentClean, breaks="FD")
qqnorm(ExperimentClean)
qqline(ExperimentClean)

````
![Alt Text](https://github.com/Saftophobia/graph-viz-eye-tracker/blob/master/Statistics/images/HistogramOfExperimentClean.png?raw=true "Histogram Of ExperimentClean")
![Alt Text](https://github.com/Saftophobia/graph-viz-eye-tracker/blob/master/Statistics/images/NormalQQPlot.png?raw=true "Normal Q-Q Plot")
![Alt Text](https://github.com/Saftophobia/graph-viz-eye-tracker/blob/master/Statistics/images/NormalQQPlot1.png?raw=true "Normal Q-Q Plot Line")

````R
shapiro.test(ExperimentClean)
print(ks.test(ExperimentClean, "pnorm", mean=mean(ExperimentClean), sd=sd(ExperimentClean)))
Shapiro-Wilk normality test

data:  ExperimentClean
W = 0.84025, p-value = 1.767e-13

> print(ks.test(ExperimentClean, "pnorm", mean=mean(ExperimentClean), sd=sd(ExperimentClean)))

	One-sample Kolmogorov-Smirnov test

data:  ExperimentClean
D = 0.17418, p-value = 1.211e-05
alternative hypothesis: two-sided
````

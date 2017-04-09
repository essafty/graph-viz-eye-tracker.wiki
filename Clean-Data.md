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
````
![Alt Text](https://github.com/Saftophobia/graph-viz-eye-tracker/blob/master/Statistics/images/HistogramOfExperimentClean.png?raw=true "ANOVA for Selection Time")
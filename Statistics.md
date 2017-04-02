#t -test

The t-test is a standard statistical test to compare the means of two groups.
There are three types of t-test:

1. One Sample t-test:-Comparing one group to a hypothetical value.
2. Unpaired t-test:-Comparing two unpaired groups.
3. Paired t-test:-Comparing two paired groups.

In this, project we are using an unpaired t-test for comparing activities between keyboard-mouse and the haptic-pupil eye.

##Unpaired t-test

Unpaired t-test is used to compare two unpaired groups with normal distribution-
In Unpaired t-test, we simply compare the two groups and build a model for each group and see if there is a difference. One assumption is made while using unpaired t-test about the homogeneity of variances, i.e., the variances of the population of two groups are equal.

```
data = dataFrame[,c( 
  "Subject"
  ,"Condition"
  ,"Trial"
  ,"DV1"
  ,"DV2"
  ,"DV3"
  ,"EXP1"
  ,"IV1"
  ,"IV2"
)]
```

Above is a dataframe which contains experimental readings stored in a .csv file each column in the data is as follows:
* Subject - Participants
* Condition- 1. Keyboard-mouse
             2. Hapring-pupil eye
* DV1-Dependent Variable1-Selection Time
* DV2-Dependent Variable2-Error Rate
* DV3-Dependent Variable3-Orientation Time
* EXP1-Calibration Data
* IV1- Independent Variable1-Bubble Size
* IV2- Independent Variable2-Graph Size

Implementation of the logging in the project is as follows:
 * A line in our csv contains: participantId,condition,timeSinceStartup,correctNodeHit,keypressed,calibrationData,bubbleSize,numberNodes,targetNode,currentSelectedNode
* so for example:
* 1,EYE,11.02794,,,noCalibrationDataSet,10,150,77,77
* 1,EYE,11.04842,TRUE,Enter,noCalibrationDataSet,10,150,77,77
* 1,EYE,11.07228,,,noCalibrationDataSet,10,150,43,77

In the statistic script we need to calculate DV1, DV2 and DV3 from raw data.
* DV1 = difference in timeSinceStartup between first line of trial and line containing TRUE for correctNodeHit
* DV2 = count of FALSE in correctNodeHit
* DV3 = Sum of all lines containing a navigation key (one Line is equivalent to 1/60s). See [[Function Keys]]
```
t.test(data[data["Condition"]==1,4], data[data["Condition"]==2,4], var.equal = F )
```
This is a Welch two sample t-test, this t-test can accommodate the unequal variances.
This t-test calculates the means of the selection time of Keyboard-mouse and Hapring-pupil eye.

````
Welch Two Sample t-test

data:  data[data["Condition"] == 1, 4] and data[data["Condition"] == 2, 4]
t = -1.0149, df = 65.479, p-value = 0.3139
alternative hypothesis: true difference in means is not equal to 0
95 percent confidence interval:
 -0.9949940  0.3244058
sample estimates:
mean of x mean of y 
 2.782353  3.117647 
````
If the means are significantly different, we can say that the variable being manipulated, and the Independent Variable (IV), has an effect on the Dependent Variable (DV).


*Independent Variables-An independent variable is also called an experimental variable, that is being manipulated in an experiment in order to observe the effect on a dependent variable, sometimes called an outcome variable.
The independent variables considered in our experiment are Bubble Size and Graph Size.

* Dependent Variables-The dependent variable is simply that, a variable that is dependent on independent variables. 
The dependent variables considered in our experiment are Selection Time, Error Rate and Orientation Time.

#######################################################################################################################
##Analysis of Variance (ANOVA)

Analysis of Variance (ANOVA) is one statistical test commonly used in HCI research .ANOVA is a method to compare multiple linear models. Test the difference in means among more than two groups. when we want to compare user performance of three interaction techniques. 

````
data = dataFrame[,c( 
  "Subject"
  ,"Condition"
  ,"Trial"
  ,"DV1"
  ,"DV2"
  ,"DV3"
  ,"EXP1"
  ,"IV1"
  ,"IV2"
)]
````
````
aov1 <- aov(DV1 ~ Condition, data)
summary(aov1)
plot1<-boxplot(DV1 ~ Condition, data, main="Selection Time", 
               xlab="Condition", ylab="DV1")
````

````
 Df Sum Sq Mean Sq F value Pr(>F)
Condition     1   0.53  0.5294   0.293   0.59
Residuals   100 180.84  1.8084 
````

 A 1-Way ANOVA can help us find out if the means for each group / condition are significantly different from one another or if they are relatively the same. If the means are significantly different, we can say that the Independent Variable (IV), has an effect on the Dependent Variable (DV). 

![Alt Text](https://github.com/Saftophobia/graph-viz-eye-tracker/blob/master/Statistics/images/Rplot.png?raw=true "ANOVA for Selection Time")

In the above image, we see  that the means are almost same, and this does not give a significant information about the data for the selection time.

````
aov3 <- aov(DV3 ~ Condition, data)
summary(aov3)
plot3<-boxplot(DV3 ~ Condition, data, main="Orientation Time", 
               xlab="Condition", ylab="DV3")
````
````
 Df Sum Sq Mean Sq F value Pr(>F)
Condition     1   3.96   3.955   2.099  0.151
Residuals   100 188.45   1.885 
````
![Alt Text](https://github.com/Saftophobia/graph-viz-eye-tracker/blob/master/Statistics/images/Rplot01.png?raw=true "ANOVA for Orientation Time")

##########################################################################################################################
##Visualisation

From a plot, we must be able to explain three attributes : Raw data, Descriptive statistics, and Inferential data.
This is provided by pirate plots.The pirate plot goes beyond existing plots by combining Raw data, Descriptive statistics and Inferential statistics into a single elegant plot.

![Alt Text](https://github.com/Saftophobia/graph-viz-eye-tracker/blob/master/Statistics/images/Rplot02.png?raw=true "ANOVA for Selection Time")

From the above, pirate plot, we can see the mean and the standard deviation for each condition.
##########################################################################################################################
##Shapiro-Wilk test

Tests the hypothesis that the underlying population of a sample is normally distributed.

````
shapiro.test(as.numeric(STData$DV1))
````
````
Shapiro-Wilk normality test

data:  as.numeric(STData$DV1)
W = 0.95164, p-value = 0.0009306
````
````
shapiro.test(as.numeric(STData$DV2))
````

````
Shapiro-Wilk normality test

data:  as.numeric(STData$DV2)
W = 0.58385, p-value = 1.495e-15
````

````
shapiro.test(as.numeric(STData$DV3))
````

````
Shapiro-Wilk normality test

data:  as.numeric(STData$DV3)
W = 0.94507, p-value = 0.0003442
![alt text](https://github.com/Saftophobia/graph-viz-eye-tracker/blob/master/Statistics/images/HistogramOfExperimentClean.png "Logo Title Text 1")
````



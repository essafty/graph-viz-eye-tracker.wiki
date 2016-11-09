##Two sample Paired t -test

Paired t-test is used to compare two paired groups which have normal distribution.
In paired t-test we will look at the differences between the two groups and then use one-sample t-test.
Paired t-test is used when each participant contributed to a data point for each of the two groups.

value<-c(1,1,2,3,1,3,2,4,1,2,6,5,1,3,5,1,2,3,4,4)
group<-c(0,0,0,0,0,0,0,0,0,0,1,1,1,1,1,1,1,1,1,1)
data<-data.frame(group, value)
t.test(data[data["group"]==0,2], data[data["group"]==1,2], paired=T)

Solution: 	Paired t-test

data:  data[data["group"] == 0, 2] and data[data["group"] == 1, 2]
t = -1.7685, df = 9, p-value = 0.1108
alternative hypothesis: true difference in means is not equal to 0
95 percent confidence interval:
 -3.1907752  0.3907752
sample estimates:
mean of the differences 
                   -1.4 
--------------------------------------------------------------------------------------------------------------------------
##Unpaired t-test

Unpaired t-test is used to compare two unpaired groups with normal distribution-
In Unpaired t-test we simply compare the two groups and build a model for each group and see if there is a difference. One assumption is made while using unpaired t-test about the homogeneity of variences, i.e., the variances of the population of two groups are equal.

value<-c(1,1,2,3,1,3,2,4,1,2,6,5,1,3,5,1,2,3,4,4)
group<-c(0,0,0,0,0,0,0,0,0,0,1,1,1,1,1,1,1,1,1,1)
data<-data.frame(group, value)
t.test(data[data["group"]==0,2], data[data["group"]==1,2], var.equal=F)

Solution:	Welch Two Sample t-test

data:  data[data["group"] == 0, 2] and data[data["group"] == 1, 2]
t = -2.2014, df = 14.963, p-value = 0.04382
alternative hypothesis: true difference in means is not equal to 0
95 percent confidence interval:
 -2.75581022 -0.04418978
sample estimates:
mean of x mean of y 
      2.0       3.4 

--------------------------------------------------------------------------------------------------------------------------
## Analysis of Variance (ANOVA)

Analysis of Variance (ANOVA) is one statistical test commonly used in HCI research.ANOVA is a method to compare multiple linear models. Test the difference in means among more than two groups. when you want to compare user performance of three interaction techniques, ANOVA is one of the methods used.

Assumptions made for ANOVA test are:
1. Normality
2. Homogenity of Variances
3. Data type

Group <- c("A","A","A","A","A","A","A","A","B","B","B","B","B","B","B","B","C","C","C","C","C","C","C","C")
Value <- c(1,2,4,1,1,2,2,3,3,4,4,2,3,4,4,3,4,5,3,5,5,3,4,6)
Participant <- c("1","2","3","4","5","6","7","8","1","2","3","4","5","6","7","8","1","2","3","4","5","6","7","8")
data <- data.frame(Participant, Group, Value)
matrix <- with(data, cbind(Value[Group=="A"], Value[Group=="B"], Value[Group=="C"]))
model <- lm(matrix ~ 1)
design <- factor(c("A", "B", "C"))
library(car)
options(contrasts=c("contr.sum", "contr.poly"))
aov <- Anova(model, idata=data.frame(design), idesign=~design, type="III")
summary(aov, multivariate=F)summary(aov, multivariate=F)

Solution:Univariate Type III Repeated-Measures ANOVA Assuming Sphericity

		SS num Df Error SS den Df      F    Pr(>F)    
(Intercept) 253.50      1   5.1667      7 343.45 3.304e-07 ***
design       22.75      2  14.5833     14  10.92  0.001388 ** 
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1 


Mauchly Tests for Sphericity

	   Test statistic p-value
design        0.63791 0.25958


Greenhouse-Geisser and Huynh-Feldt Corrections
 for Departure from Sphericity

	GG eps Pr(>F[GG])   
design 0.73417    0.00452 **
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1 

	HF eps Pr(>F[HF])   
design 0.88099   0.002349 **
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1 






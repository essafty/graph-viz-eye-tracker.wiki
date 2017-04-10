#### Finding mean and SD for condition = EYE, MOUSE and CUSTOMCALIB

````R
dataST <- data[data$Condition=="EYE","SelectionTime"]
summary(dataST)
 Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
  2.632  14.940  21.950  24.130  33.910  52.840 
sd(dataST)
13.94724

dataST <- data[data$Condition=="MOUSE","SelectionTime"]
summary(dataST)
 Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
  1.501   2.200   2.901   3.968   5.199  22.860 
sd(dataST)
 3.041083

dataST <- data[data$Condition=="WITHCUSTOMCALIB","SelectionTime"]
summary(dataST)
Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
  1.936   8.934  15.030  18.270  26.180  58.170 
sd(dataST)
12.40039
````

####  Repeated-measure ANOVA with Sphericity
#### The basic idea of this requirement is that the variance in each group should be similar enough. This is referred as homogeneity of variances for between-subject ANOVA, and sphericity for within-subject ANOVA.

````R
data1 <- data.frame(Subject, Condition, SelectionTime)
matrix1 <- with(data1, 
                cbind(
                    CorrectedSelectionTime[Condition=="EYE"], 
                    CorrectedSelectionTime[Condition=="WITHCUSTOMCALIB"], 
                    CorrectedSelectionTime[Condition=="MOUSE"])) % matrix such that the rows are the within-subject factor (Subject) and the columns are the groups to compare (Condition).%

model1 <- lm(matrix1 ~ 1)%build a multivariate linear model with the matrix you've just created.%

design1 <- factor(c("EYE", "WITHCUSTOMCALIB", "MOUSE")) % define the design of the study, which basically means that you need to make a list of the independent variable%

install.packages("car")
library(car) %The car package has Anova() function, which includes Mauchly's test.%
options(contrasts=c("contr.sum", "contr.poly"))
aov1 <- Anova(model1, idata=data.frame(design1), idesign=~design1, type="III")
summary(aov1, multivariate=F)

Univariate Type III Repeated-Measures ANOVA Assuming Sphericity

                SS num Df Error SS den Df        F    Pr(>F)    
(Intercept) 333.60      1   3.3404     14 1398.136 1.981e-15 ***
design1      27.99      2   6.1216     28   64.009 3.596e-11 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1


Mauchly Tests for Sphericity

        Test statistic p-value
design1         0.9958 0.97304


Greenhouse-Geisser and Huynh-Feldt Corrections
 for Departure from Sphericity

         GG eps Pr(>F[GG])    
design1 0.99582  3.925e-11 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1

          HF eps   Pr(>F[HF])
design1 1.160635 3.595556e-11

````
#### The result of “Mauchly Tests for Sphericity” shows p > 0.05 and assume the sphericity and don't need for making any correction on the data. And from the ANOVA test we find our results to be significant.

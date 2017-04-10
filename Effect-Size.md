#### For repeated-measure ANOVA, you need to specify which the repeated measure factor is (in this example, Subject). In R, you can do so in Error().

````R
aovES <- aov(CorrectedSelectionTime ~ factor(Condition) + Error(factor(Subject)/factor(Condition)), data1)
summary(aovES)

Error: factor(Subject)
                  Df Sum Sq Mean Sq F value Pr(>F)
factor(Condition)  1  0.298  0.2984   1.251  0.282
Residuals         14  3.340  0.2386               

Error: factor(Subject):factor(Condition)
                  Df Sum Sq Mean Sq F value   Pr(>F)    
factor(Condition)  2 29.520  14.760   69.91 8.08e-12 ***
Residuals         29  6.123   0.211                     
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1
EffecSize<-17.875/(17.875+5.558)
EffecSize
0.7628131
install.packages("MBESS")
library(MBESS)
nSamples<-length(unique(data[,"CorrectedSelectionTime"]))
ci.pvaf(F.value=48.24, df.1=2, df.2=30, N=nSamples)

$Lower.Limit.Proportion.of.Variance.Accounted.for
[1] 0.1787014

$Probability.Less.Lower.Limit
[1] 0.025

$Upper.Limit.Proportion.of.Variance.Accounted.for
[1] 0.456841

$Probability.Greater.Upper.Limit
[1] 0.025

$Actual.Coverage
[1] 0.95
````


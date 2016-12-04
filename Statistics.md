#t -test

t-test is a standard statistical test to compare the means of two groups.
There are  types of t-test:

1. One Sample t-test:-Comparing one group to a hypothetical value.\p
2. Unpaired t-test:-Comparing two unpaired groups.
3. Paired t-test:-Comparing two paired groups.

In this project we are using Unpaired t-test for comparing activities between keyboard-mouse and haptic-pupil eye.

##Unpaired t-test

Unpaired t-test is used to compare two unpaired groups with normal distribution-
In Unpaired t-test we simply compare the two groups and build a model for each group and see if there is a difference. One assumption is made while using unpaired t-test about the homogeneity of variences, i.e., the variances of the population of two groups are equal.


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

Above is a dataframe which contains experimental readings stored in a .csv file each column in the data is as follows:
* Subject - Participants
* Condition- 1. Keyboard-mouse
             2. Hapring-pupil eye
             3. Leap-pupil eye
DV1-Dependent Variable1-Selection Time



t.test(data[data["Condition"]==1,4], data[data["Condition"]==2,4], var.equal = F )


########################################################################################################################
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


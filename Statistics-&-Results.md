# Statistics and Results

The csv files contains data by 16 participants.
### 1. First we will load the csv file 
```R
path = "C:/Savitha/HCI/Eye Tracker Data/"
fileNames = list.files(path=paste(path,"data/", sep=""), pattern="*.csv", full.names=TRUE)
fileNames

 [1] "C:/Savitha/HCI/Eye Tracker Data/data/1.csv"  "C:/Savitha/HCI/Eye Tracker Data/data/10.csv"
 [3] "C:/Savitha/HCI/Eye Tracker Data/data/11.csv" "C:/Savitha/HCI/Eye Tracker Data/data/12.csv"
 [5] "C:/Savitha/HCI/Eye Tracker Data/data/13.csv" "C:/Savitha/HCI/Eye Tracker Data/data/14.csv"
 [7] "C:/Savitha/HCI/Eye Tracker Data/data/15.csv" "C:/Savitha/HCI/Eye Tracker Data/data/16.csv"
 [9] "C:/Savitha/HCI/Eye Tracker Data/data/17.csv" "C:/Savitha/HCI/Eye Tracker Data/data/18.csv"
[11] "C:/Savitha/HCI/Eye Tracker Data/data/3.csv"  "C:/Savitha/HCI/Eye Tracker Data/data/4.csv" 
[13] "C:/Savitha/HCI/Eye Tracker Data/data/6.csv"  "C:/Savitha/HCI/Eye Tracker Data/data/7.csv" 
[15] "C:/Savitha/HCI/Eye Tracker Data/data/8.csv"  "C:/Savitha/HCI/Eye Tracker Data/data/9.csv" 
```
```R
dataFrame = do.call("rbind", lapply(fileNames, function(x){read.csv(file=x, na.strings=c("", "NA"), header=TRUE, sep=",", dec=".", stringsAsFactors=FALSE)}))
is.data.frame(dataFrame)
[1] TRUE
```
### 2.Total number of coloums from all the csv files
```R
ncol(dataFrame)
[1] 15
```
### 3.Total number of  rows combining all the participants
```R
nrow(dataFrame)
[1] 789677
```
### 4. Displaying all the data
```R
rows = nrow(dataFrame)
head(dataFrame,15)

```
### 5. The data required is put in a dataframe, here we consider
#### participantId, condition, timeSinceStartup, correctNodeHit, Keypressed, bubbleSize, currentState out of 15.

```R
data = dataFrame[,c( 
    "participantId"
    ,"condition"
    ,"timeSinceStartup"
    ,"correctNodeHit"
    ,"keypressed"
    ,"bubbleSize"
    ,"currentState"
   )]

 

```
### 6. Omitting all the data that contains <NA>
```R
data <- na.omit(data)                     
```
### 7. Considering the "Trial" states and keypressed "Enter" or "HAPRING_TIP"
```R
data = data[
    data$currentState=="Trial"
    &(data$keypressed=="Enter"|data$keypressed=="HAPRING_TIP")
    ,]
```
### 8. Removing wrong data
```R
data<-data[!(data$condition=="MOUSE" & data$keypressed=="HAPRING_TIP"),]
data<-data[!(data$condition=="noCalibrationDataSet"),]
```
```R
data <- data[c(-5)] # remove "keypressed" column
head(data,18)

```
### 9. Number of participants
```R
participants = unique(data["participantId"])
participants

       participantId
19141              1
51110             10
87274             11
128738            12
161289            13
238714            14
280784            15
316566            16
358351            17
382792            18
499899             3
546366             4
583703             6
627703             7
661334             8
759349             9
```
### 10. Conditions considered
```R
conditions = unique(data["condition"])
conditions
            condition
19141 WITHCUSTOMCALIB
25923           MOUSE
30974             EYE
```
### 11. States considered
```R
states = unique(data["currentState"])
states
      currentState
19141        Trial
```
### 11. Calculating the selectiontime, selectionerror for each participant for every condition and bubblesize
```R
Subject=list()
Condition=list()
SelectionTime=list()
SelectionError=list()
BubbleSize=list()

lastTime=0;

for(p in unlist(participants))
{
    for(c in unlist(conditions))
    {
        pcData = data[data$participantId==p&data$condition==c,]
        
        firstRow = TRUE
        
        for(i in 1:nrow(pcData))
        {
            row <- pcData[i,]
            
            if(firstRow==FALSE)
            {
                Subject=c(Subject, p)
                Condition=c(Condition, c)
                SelectionTime=c(SelectionTime, as.numeric(row["timeSinceStartup"])-lastTime)
                if(row["correctNodeHit"] == TRUE)
                    SelectionError=c(SelectionError, 0)
                else
                    SelectionError=c(SelectionError, 1)
                BubbleSize=c(BubbleSize, row["bubbleSize"])
            }
            
            lastTime = as.numeric(row["timeSinceStartup"])
            firstRow = FALSE
        }
    }
}

Subject = unlist(Subject)
Condition = unlist(Condition)
SelectionTime = unlist(SelectionTime)
SelectionError = unlist(SelectionError)
BubbleSize = unlist(BubbleSize)

data = data.frame(Subject, Condition, SelectionTime, SelectionError, BubbleSize)

head(data, nrow(data))
```
```R
threshold.upper = 0;
threshold.lower = 0;

threshold.factor = 1.5

# Remove negative times...
SelectionTime = subset(data, (SelectionTime > 0), SelectionTime)
SelectionTime = unlist(SelectionTime)
```
```R
print(length(SelectionTime))
3135
print(summary(SelectionTime))
   Min. First Qu.  Median    Mean Third Qu.    Max. 
  0.698   2.836   8.206  17.970  21.500 253.300 
```
```R
lowerq = quantile(SelectionTime)[2]
   25% 
2.8362
```
```R
upperq = quantile(SelectionTime)[4]
 75% 
21.496 
```
```R
iqr = upperq - lowerq # InterQuartile Range(ExperimentDiscrepancy) can be used as an alternative
   75% 
18.6598 
```
```R
threshold.upper = (iqr * threshold.factor) + upperq
print(threshold.upper)
   75% 
18.6598 
```
```R
threshold.lower = lowerq - (iqr * threshold.factor)
print(threshold.lower)
25% 
-25.1535 
```
```R
Outliers=list()
ExperimentClean=list()
for(t in unlist(SelectionTime))
{
    if(t > threshold.upper || t < threshold.lower)
    {
        Outliers=c(Outliers, as.numeric(t))
    }
    else
    {
        ExperimentClean=c(ExperimentClean, as.numeric(t))
    }
}
Outliers = unlist(Outliers)
```
```R
print(length(Outliers))
[1] 21
print(summary(Outliers))
   Min. First Qu.  Median    Mean Third Qu.    Max. 
  50.66   63.60   74.96   96.25  109.10  253.30 
```
```R
ExperimentClean = unlist(ExperimentClean)
print(length(ExperimentClean))
[1] 263
print(summary(ExperimentClean))
 Min. First Qu.  Median    Mean Third Qu.    Max. 
  0.698   2.666   7.367  11.790  18.270  48.630 
```
```R
hist(ExperimentClean, breaks="FD")
```
![Alt Text](https://github.com/Saftophobia/graph-viz-eye-tracker/blob/master/Statistics/images/HistogramOfExperimentClean.png?raw=true "Histogram Of ExperimentClean")
 
```R
qqnorm(ExperimentClean)
```
![Alt Text](https://github.com/Saftophobia/graph-viz-eye-tracker/blob/master/Statistics/images/NormalQQPlot.png?raw=true "Normal Q-Q Plot")

```R
qqline(ExperimentClean)
```
![Alt Text](https://github.com/Saftophobia/graph-viz-eye-tracker/blob/master/Statistics/images/NormalQQPlot1.png?raw=true "Normal Q-Q Plot")

```R
shapiro.test(ExperimentClean)

Shapiro-Wilk normality test
data:  ExperimentClean
W = 0.82893, p-value = 2.42e-16
```
```R

print(ks.test(ExperimentClean, "pnorm", mean=mean(ExperimentClean), sd=sd(ExperimentClean)))
One-sample Kolmogorov-Smirnov test

data:  ExperimentClean
D = 0.16923, p-value = 5.741e-07
alternative hypothesis: two-sided
```
```R
ExperimentCorrected <- ExperimentClean
ExperimentCorrected = log(ExperimentCorrected)
ExperimentCorrected = ExperimentCorrected + abs(summary(ExperimentCorrected)[1])
print(summary(ExperimentCorrected))

     Min.   1st Qu.    Median      Mean   3rd Qu.      Max. 
-0.000036  1.340000  2.356000  2.306000  3.264000  4.244000 
```
```R
hist(ExperimentCorrected, breaks="FD")
```
![Alt Text](https://github.com/Saftophobia/graph-viz-eye-tracker/blob/master/Statistics/images/HistogramOfExperimentedCorrected.png?raw=true "Histogram Of ExperimentedCorrected")
```R
qqnorm(ExperimentCorrected)
```
![Alt Text](https://github.com/Saftophobia/graph-viz-eye-tracker/blob/master/Statistics/images/NormalQQPlot2.png?raw=true "Normal Q-Q Plot for log Data")

````R
qqline(ExperimentCorrected)
````
![Alt Text](https://github.com/Saftophobia/graph-viz-eye-tracker/blob/master/Statistics/images/NormalQQPlot21.png?raw=true "Normal Q-Q Plot for log Data")
````R
shapiro.test(ExperimentCorrected)

Shapiro-Wilk normality test
data:  ExperimentCorrected
W = 0.96087, p-value = 1.473e-06
````
````R
print(ks.test(ExperimentCorrected, "pnorm", mean=mean(ExperimentCorrected), sd=sd(ExperimentCorrected)))

One-sample Kolmogorov-Smirnov test
data:  ExperimentCorrected
D = 0.095723, p-value = 0.01614
alternative hypothesis: two-sided
````
````R
#Remove wrong selection times from data frame
data<-data[!(data$SelectionTime < 0),]
#Remove outliers from data frame
data<-data[!(data$SelectionTime > threshold.upper | data$SelectionTime < threshold.lower),]

data$CorrectedSelectionTime <- ExperimentCorrected
head(data, nrow(data))
````
```R
Subject =list()
Condition =list()
SelectionTime =list()
SelectionError =list()
CorrectedSelectionTime =list()

for (p in unlist(participants))
{
    for(c in unlist(conditions))
    {
        pcData = data[data$Subject == p&data$Condition == c,]

        Subject = c(Subject, p)
        Condition = c(Condition, c)
        SelectionTime = c(SelectionTime, mean(unlist(pcData["SelectionTime"])))
        SelectionError = c(SelectionError, sum(unlist(pcData["SelectionError"])))
        CorrectedSelectionTime = c(CorrectedSelectionTime, mean(unlist(pcData["CorrectedSelectionTime"])))
    }
}

Subject = unlist(Subject)
Condition = unlist(Condition)
SelectionTime = unlist(SelectionTime)
SelectionError = unlist(SelectionError)
CorrectedSelectionTime = unlist(CorrectedSelectionTime)

cleanData = data.frame(Subject, Condition, SelectionTime, SelectionError, CorrectedSelectionTime)

head(cleanData, nrow(cleanData))
 
```
```R
aov1 <- aov(SelectionTime ~ Condition, cleanData)
summary(aov1)
plot1<-boxplot(SelectionTime ~ Condition, cleanData, main="Selection Time", 
               xlab="Condition", ylab="Selection Time")
```
![Alt Text](https://github.com/Saftophobia/graph-viz-eye-tracker/blob/master/Statistics/images/SelectionTime.png?raw=true "Selection Time")

```R
aov2 <- aov(SelectionError ~ Condition, cleanData)
summary(aov2)
plot2<-boxplot(SelectionError ~ Condition, cleanData, main="Selection Error", 
               xlab="Condition", ylab="Selection Error")
```

![Alt Text](https://github.com/Saftophobia/graph-viz-eye-tracker/blob/master/Statistics/images/SelectionError.png?raw=true "Selection Error")

```R
aov3 <- aov(CorrectedSelectionTime ~ Condition, cleanData)
summary(aov3)
plot3<-boxplot(CorrectedSelectionTime ~ Condition, cleanData, main="Corrected Selection Time", 
               xlab="Condition", ylab="Corrected Selection Time")
```
![Alt Text](https://github.com/Saftophobia/graph-viz-eye-tracker/blob/master/Statistics/images/CorrectedSelectionTime.png?raw=true "Corrected Selection Time")

### Visualization
````R
install.packages(c('devtools','curl'))
library(devtools)
install.packages('BayesFactor', dependencies = TRUE)
devtools::install_github('ndphillips/yarrr', build_vignettes = T)

install_github("ndphillips/yarrr")
library("yarrr")
````
### Pirate plots for Selection Time
````R
pirateplot(formula = SelectionTime ~ Condition, data = cleanData, main = "Selection Time"
           ,theme = 2, # theme 2
           pal = "google", # xmen palette
           point.o = .4, # Add points
           point.col = "black",
           point.bg = "white",
           point.pch = 21,
           bean.f.o = .2, # Turn down bean filling
           inf.f.o = .8, # Turn up inf filling
           gl.col = "gray", # gridlines
           gl.lwd = c(.5, 0)) # turn off minor grid lines)
````
![Alt Text](https://github.com/Saftophobia/graph-viz-eye-tracker/blob/master/Statistics/images/VizSelectionTime.png?raw=true "Visualisation Selection Time")

### Pirate plots for Selection Error

````R
pirateplot(formula = SelectionError ~ Condition, data = cleanData, main = "Selection Error"
           ,theme = 2, # theme 2
           pal = "google", # xmen palette
           point.o = .4, # Add points
           point.col = "black",
           point.bg = "white",
           point.pch = 21,
           bean.f.o = .2, # Turn down bean filling
           inf.f.o = .8, # Turn up inf filling
           gl.col = "gray", # gridlines
           gl.lwd = c(.5, 0)) # turn off minor grid lines)
````
![Alt Text](https://github.com/Saftophobia/graph-viz-eye-tracker/blob/master/Statistics/images/VizSelectionError.png?raw=true "Visualization for Selection Error")
### Pirate plots for Corrected Selection Time


````R
pirateplot(formula = CorrectedSelectionTime ~ Condition, data = cleanData, main = "Corrected Selection Time"
           ,theme = 2, # theme 2
           pal = "google", # xmen palette
           point.o = .4, # Add points
           point.col = "black",
           point.bg = "white",
           point.pch = 21,
           bean.f.o = .2, # Turn down bean filling
           inf.f.o = .8, # Turn up inf filling
           gl.col = "gray", # gridlines
           gl.lwd = c(.5, 0)) # turn off minor grid lines)
````
![Alt Text](https://github.com/Saftophobia/graph-viz-eye-tracker/blob/master/Statistics/images/VizCorrectedSelectionTime.png?raw=true "Visualisation for Corrected Selection Time")




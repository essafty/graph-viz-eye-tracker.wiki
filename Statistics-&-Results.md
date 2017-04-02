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
 participantId condition timeSinceStartup correctNodeHit  keypressed      calibrationData bubbleSize numberNodes
1              1      <NA>         3.825378           <NA> HAPRING_TIP noCalibrationDataSet       <NA>           0
2              1      <NA>         7.018346           <NA> HAPRING_TIP noCalibrationDataSet       <NA>           0
3              1      <NA>         7.033599           <NA>        <NA> noCalibrationDataSet       <NA>           0
4              1      <NA>         7.034281           <NA>        <NA> noCalibrationDataSet       <NA>           0
5              1      <NA>         7.036498           <NA>        <NA> noCalibrationDataSet       <NA>           0
6              1      <NA>         7.045006           <NA>        <NA> noCalibrationDataSet       <NA>           0
7              1      <NA>         7.075284           <NA>        <NA> noCalibrationDataSet       <NA>           0
8              1      <NA>         7.078128           <NA>        <NA> noCalibrationDataSet       <NA>           0
9              1      <NA>         7.108227           <NA>        <NA> noCalibrationDataSet       <NA>           0
10             1      <NA>         7.110853           <NA>        <NA> noCalibrationDataSet       <NA>           0
11             1      <NA>         7.141604           <NA>        <NA> noCalibrationDataSet       <NA>           0
12             1      <NA>         7.144446           <NA>        <NA> noCalibrationDataSet       <NA>           0
13             1      <NA>         7.174706           <NA>        <NA> noCalibrationDataSet       <NA>           0
14             1      <NA>         7.177617           <NA>        <NA> noCalibrationDataSet       <NA>           0
15             1      <NA>         7.208078           <NA>        <NA> noCalibrationDataSet       <NA>           0
   targetNode currentSelectedNode currentState correctedEyeX correctedEyeY rawEyeX rawEyeY
1          NA                  -1 Introduction             0             0     960     540
2          NA                  -1 Introduction             0             0     960     540
3          NA                  -1 Introduction             0             0     960     540
4          NA                  -1 Introduction             0             0     960     540
5          NA                  -1 Introduction             0             0     960     540
6          NA                  -1 Introduction             0             0     960     540
7          NA                  -1 Introduction             0             0     960     540
8          NA                  -1 Introduction             0             0     960     540
9          NA                  -1 Introduction             0             0     960     540
10         NA                  -1 Introduction             0             0     960     540
11         NA                  -1 Introduction             0             0     960     540
12         NA                  -1 Introduction             0             0     960     540
13         NA                  -1 Introduction             0             0     960     540
14         NA                  -1 Introduction             0             0     960     540
15         NA                  -1 Introduction             0             0     960     540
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

```R
data <- na.omit(data)
```
```R
data = data[
    data$currentState=="Trial"
    #&data$correctNodeHit=="TRUE"
    &(data$keypressed=="Enter"|data$keypressed=="HAPRING_TIP")
    ,]
```
```R
data<-data[!(data$condition=="MOUSE" & data$keypressed=="HAPRING_TIP"),]
data<-data[!(data$condition=="noCalibrationDataSet"),]
```
```R
data <- data[c(-5)] # remove "keypressed" column
```
```R
head(data,18)
```
```R
participants = unique(data["participantId"])
participants
```
```R
conditions = unique(data["condition"])
conditions
```
```R
states = unique(data["currentState"])
states
```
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
print(length(SelectionTime))
print(summary(SelectionTime))

lowerq = quantile(SelectionTime)[2]
upperq = quantile(SelectionTime)[4]
iqr = upperq - lowerq # IQR(ExperimentDiscrepancy) can be used as an alternative

threshold.upper = (iqr * threshold.factor) + upperq
print(threshold.upper)
threshold.lower = lowerq - (iqr * threshold.factor)
print(threshold.lower)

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
print(length(Outliers))
print(summary(Outliers))

ExperimentClean = unlist(ExperimentClean)
print(length(ExperimentClean))
print(summary(ExperimentClean))

#boxplot(ExperimentClean)
#identify(rep(1, length(ExperimentClean)), ExperimentClean, labels = seq_along(ExperimentClean))

hist(ExperimentClean, breaks="FD")
qqnorm(ExperimentClean)
qqline(ExperimentClean)
shapiro.test(ExperimentClean)
print(ks.test(ExperimentClean, "pnorm", mean=mean(ExperimentClean), sd=sd(ExperimentClean)))

ExperimentCorrected <- ExperimentClean

ExperimentCorrected = log(ExperimentCorrected)
ExperimentCorrected = ExperimentCorrected + abs(summary(ExperimentCorrected)[1])
print(summary(ExperimentCorrected))

hist(ExperimentCorrected, breaks="FD")
qqnorm(ExperimentCorrected)
qqline(ExperimentCorrected)
shapiro.test(ExperimentCorrected)
print(ks.test(ExperimentCorrected, "pnorm", mean=mean(ExperimentCorrected), sd=sd(ExperimentCorrected)))

#Remove wrong selection times from data frame
data<-data[!(data$SelectionTime < 0),]
#Remove outliers from data frame
data<-data[!(data$SelectionTime > threshold.upper | data$SelectionTime < threshold.lower),]

data$CorrectedSelectionTime <- ExperimentCorrected

head(data, nrow(data))
```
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
```R
aov2 <- aov(SelectionError ~ Condition, cleanData)
summary(aov2)
plot2<-boxplot(SelectionError ~ Condition, cleanData, main="Selection Error", 
               xlab="Condition", ylab="Selection Error")
```
```R
aov3 <- aov(CorrectedSelectionTime ~ Condition, cleanData)
summary(aov3)
plot3<-boxplot(CorrectedSelectionTime ~ Condition, cleanData, main="Corrected Selection Time", 
               xlab="Condition", ylab="Corrected Selection Time")
```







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


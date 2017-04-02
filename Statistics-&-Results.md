Statistics and Results

```R
path = "C:/Savitha/HCI/Eye Tracker Data/"
fileNames = list.files(path=paste(path,"data/", sep=""), pattern="*.csv", full.names=TRUE)
fileNames
dataFrame = do.call("rbind", lapply(fileNames, function(x){read.csv(file=x, na.strings=c("", "NA"), header=TRUE, sep=",", dec=".", stringsAsFactors=FALSE)}))
is.data.frame(dataFrame)
ncol(dataFrame)
nrow(dataFrame)
rows = nrow(dataFrame)
head(dataFrame,15)
```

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





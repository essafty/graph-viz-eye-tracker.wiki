Statistics and Result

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


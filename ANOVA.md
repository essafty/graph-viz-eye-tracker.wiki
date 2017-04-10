#### Finding mean and SD for Condition = EYE, MOUSE and CUSTOMCALIB

````R
dataST <- data[data$Condition=="EYE","SelectionTime"]
summary(dataST)
sd(dataST)
````
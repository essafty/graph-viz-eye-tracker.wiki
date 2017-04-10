#### Finding mean and SD for Condition = EYE, MOUSE and CUSTOMCALIB

````R
dataST <- data[data$Condition=="EYE","SelectionTime"]
summary(dataST)
  Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
  2.632  14.940  21.950  24.130  33.910  52.840 
sd(dataST)
13.94724
````

````R
dataST <- data[data$Condition=="MOUSE","SelectionTime"]
summary(dataST)
 Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
  1.501   2.200   2.901   3.968   5.199  22.860
sd(dataST)
3.041083
````
````R
dataST <- data[data$Condition=="WITHCUSTOMCALIB","SelectionTime"]
summary(dataST)
Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
  1.936   8.934  15.030  18.270  26.180  58.170
sd(dataST)
12.40039
````
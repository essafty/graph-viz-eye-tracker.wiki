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

       participantId            condition timeSinceStartup correctNodeHit            keypressed bubbleSize
1                  1                 <NA>         3.825378           <NA>           HAPRING_TIP       <NA>
2                  1                 <NA>         7.018346           <NA>           HAPRING_TIP       <NA>
3                  1                 <NA>         7.033599           <NA>                  <NA>       <NA>
4                  1                 <NA>         7.034281           <NA>                  <NA>       <NA>
5                  1                 <NA>         7.036498           <NA>                  <NA>       <NA>
6                  1                 <NA>         7.045006           <NA>                  <NA>       <NA>
7                  1                 <NA>         7.075284           <NA>                  <NA>       <NA>
8                  1                 <NA>         7.078128           <NA>                  <NA>       <NA>
9                  1                 <NA>         7.108227           <NA>                  <NA>       <NA>
10                 1                 <NA>         7.110853           <NA>                  <NA>       <NA>
11                 1                 <NA>         7.141604           <NA>                  <NA>       <NA>
12                 1                 <NA>         7.144446           <NA>                  <NA>       <NA>
13                 1                 <NA>         7.174706           <NA>                  <NA>       <NA>
14                 1                 <NA>         7.177617           <NA>                  <NA>       <NA>
15                 1                 <NA>         7.208078           <NA>                  <NA>       <NA>
16                 1                 <NA>         7.210804           <NA>                  <NA>       <NA>
17                 1                 <NA>         7.241212           <NA>                  <NA>       <NA>
18                 1                 <NA>         7.244100           <NA>                  <NA>       <NA>
19                 1                 <NA>         7.275330           <NA>                  <NA>       <NA>
20                 1                 <NA>         7.278715           <NA>                  <NA>       <NA>
21                 1                 <NA>         7.312342           <NA>                  <NA>       <NA>
22                 1                 <NA>         7.312753           <NA>                  <NA>       <NA>
23                 1                 <NA>         7.343463           <NA>                  <NA>       <NA>
24                 1                 <NA>         7.347579           <NA>                  <NA>       <NA>
25                 1                 <NA>         7.377850           <NA>                  <NA>       <NA>
26                 1                 <NA>         7.380825           <NA>                  <NA>       <NA>
27                 1                 <NA>         7.411249           <NA>                  <NA>       <NA>
28                 1                 <NA>         7.411613           <NA>                  <NA>       <NA>
29                 1                 <NA>         7.442362           <NA>                  <NA>       <NA>
30                 1                 <NA>         7.444449           <NA>                  <NA>       <NA>
31                 1                 <NA>         7.474777           <NA>                  <NA>       <NA>
32                 1                 <NA>         7.478550           <NA>                  <NA>       <NA>
33                 1                 <NA>         7.508780           <NA>                  <NA>       <NA>
34                 1                 <NA>         7.510921           <NA>                  <NA>       <NA>
35                 1                 <NA>         7.541439           <NA>                  <NA>       <NA>
36                 1                 <NA>         7.544947           <NA>                  <NA>       <NA>
37                 1                 <NA>         7.575054           <NA>                  <NA>       <NA>
38                 1                 <NA>         7.577726           <NA>                  <NA>       <NA>
39                 1                 <NA>         7.608076           <NA>                  <NA>       <NA>
40                 1                 <NA>         7.610929           <NA>                  <NA>       <NA>
41                 1                 <NA>         7.641085           <NA>                  <NA>       <NA>
42                 1                 <NA>         7.644726           <NA>                  <NA>       <NA>
43                 1                 <NA>         7.675284           <NA>                  <NA>       <NA>
44                 1                 <NA>         7.677595           <NA>                  <NA>       <NA>
45                 1                 <NA>         7.708240           <NA>                  <NA>       <NA>
46                 1                 <NA>         7.711411           <NA>                  <NA>       <NA>
47                 1                 <NA>         7.741673           <NA>                  <NA>       <NA>
48                 1                 <NA>         7.744186           <NA>                  <NA>       <NA>
49                 1                 <NA>         7.774746           <NA>                  <NA>       <NA>
50                 1                 <NA>         7.777752           <NA>                  <NA>       <NA>
51                 1                 <NA>         7.808259           <NA>                  <NA>       <NA>
52                 1                 <NA>         7.811201           <NA>                  <NA>       <NA>
53                 1                 <NA>         7.841374           <NA>                  <NA>       <NA>
54                 1                 <NA>         7.843956           <NA>                  <NA>       <NA>
55                 1                 <NA>         7.874179           <NA>                  <NA>       <NA>
56                 1                 <NA>         7.877803           <NA>                  <NA>       <NA>
57                 1                 <NA>         7.908215           <NA>                  <NA>       <NA>
58                 1                 <NA>         7.910940           <NA>                  <NA>       <NA>
59                 1                 <NA>         7.941672           <NA>                  <NA>       <NA>
60                 1                 <NA>         7.943909           <NA>                  <NA>       <NA>
61                 1                 <NA>         7.974204           <NA>                  <NA>       <NA>
62                 1                 <NA>         7.977745           <NA>                  <NA>       <NA>
63                 1                 <NA>         8.007807           <NA>                  <NA>       <NA>
64                 1                 <NA>         8.010475           <NA>                  <NA>       <NA>
65                 1                 <NA>         8.040813           <NA>                  <NA>       <NA>
66                 1                 <NA>         8.043837           <NA>                  <NA>       <NA>
67                 1                 <NA>         8.074355           <NA>                  <NA>       <NA>
68                 1                 <NA>         8.077865           <NA>                  <NA>       <NA>
69                 1                 <NA>         8.107821           <NA>                  <NA>       <NA>
70                 1                 <NA>         8.110413           <NA>                  <NA>       <NA>
71                 1                 <NA>         8.140945           <NA>                  <NA>       <NA>
72                 1                 <NA>         8.143884           <NA>                  <NA>       <NA>
73                 1                 <NA>         8.174413           <NA>                  <NA>       <NA>
74                 1                 <NA>         8.177400           <NA>                  <NA>       <NA>
75                 1                 <NA>         8.207449           <NA>                  <NA>       <NA>
76                 1                 <NA>         8.210510           <NA>                  <NA>       <NA>
77                 1                 <NA>         8.240939           <NA>                  <NA>       <NA>
78                 1                 <NA>         8.243918           <NA>                  <NA>       <NA>
79                 1                 <NA>         8.274508           <NA>                  <NA>       <NA>
80                 1                 <NA>         8.277182           <NA>                  <NA>       <NA>
81                 1                 <NA>         8.307478           <NA>                  <NA>       <NA>
82                 1                 <NA>         8.310471           <NA>                  <NA>       <NA>
83                 1                 <NA>         8.340607           <NA>                  <NA>       <NA>
84                 1                 <NA>         8.344080           <NA>                  <NA>       <NA>
85                 1                 <NA>         8.374687           <NA>                  <NA>       <NA>
86                 1                 <NA>         8.377319           <NA>                  <NA>       <NA>
87                 1                 <NA>         8.407656           <NA>                  <NA>       <NA>
88                 1                 <NA>         8.410519           <NA>                  <NA>       <NA>
89                 1                 <NA>         8.440800           <NA>                  <NA>       <NA>
90                 1                 <NA>         8.444001           <NA>                  <NA>       <NA>
91                 1                 <NA>         8.474294           <NA>                  <NA>       <NA>
92                 1                 <NA>         8.477195           <NA>                  <NA>       <NA>
93                 1                 <NA>         8.507854           <NA>                  <NA>       <NA>
94                 1                 <NA>         8.510443           <NA>                  <NA>       <NA>
95                 1                 <NA>         8.540916           <NA>                  <NA>       <NA>
96                 1                 <NA>         8.543880           <NA>                  <NA>       <NA>
97                 1                 <NA>         8.574430           <NA>                  <NA>       <NA>
98                 1                 <NA>         8.577583           <NA>                  <NA>       <NA>
99                 1                 <NA>         8.607852           <NA>                  <NA>       <NA>
100                1                 <NA>         8.610471           <NA>                  <NA>       <NA>
101                1                 <NA>         8.640849           <NA>                  <NA>       <NA>
102                1                 <NA>         8.644750           <NA>                  <NA>       <NA>
103                1                 <NA>         8.675027           <NA>                  <NA>       <NA>
104                1                 <NA>         8.677628           <NA>                  <NA>       <NA>
105                1                 <NA>         8.707915           <NA>                  <NA>       <NA>
106                1                 <NA>         8.710659           <NA>                  <NA>       <NA>
107                1                 <NA>         8.740981           <NA>           HAPRING_TIP       <NA>
108                1                 <NA>         8.747441           <NA>                  <NA>       <NA>
109                1                 <NA>         8.777871           <NA>                  <NA>       <NA>
110                1                 <NA>         8.808119           <NA>                  <NA>       <NA>
111                1                 <NA>         8.810452           <NA>                  <NA>       <NA>
112                1                 <NA>         8.840965           <NA>                  <NA>       <NA>
113                1                 <NA>         8.844250           <NA>                  <NA>       <NA>
114                1                 <NA>         8.874529           <NA>                  <NA>       <NA>
115                1                 <NA>         8.877460           <NA>                  <NA>       <NA>
116                1                 <NA>         8.907699           <NA>                  <NA>       <NA>
117                1                 <NA>         8.910581           <NA>                  <NA>       <NA>
118                1                 <NA>         8.940510           <NA>                  <NA>       <NA>
119                1                 <NA>         8.944498           <NA>                  <NA>       <NA>
120                1                 <NA>         8.974717           <NA>                  <NA>       <NA>
121                1                 <NA>         8.977507           <NA>                  <NA>       <NA>
122                1                 <NA>         9.007674           <NA>                  <NA>       <NA>
123                1                 <NA>         9.011033           <NA>                  <NA>       <NA>
124                1                 <NA>         9.041303           <NA>           HAPRING_TIP       <NA>
125                1                 <NA>         9.047225           <NA>                  <NA>       <NA>
126                1                 <NA>         9.077462           <NA>                  <NA>       <NA>
127                1                 <NA>         9.080440           <NA>                  <NA>       <NA>
128                1                 <NA>         9.110869           <NA>                  <NA>       <NA>
129                1                 <NA>         9.112384           <NA>                  <NA>       <NA>
130                1                 <NA>         9.143298           <NA>                  <NA>       <NA>
131                1                 <NA>         9.147497           <NA>                  <NA>       <NA>
132                1                 <NA>         9.177698           <NA>                  <NA>       <NA>
133                1                 <NA>         9.207889           <NA>                  <NA>       <NA>
134                1                 <NA>         9.210634           <NA>                  <NA>       <NA>
135                1                 <NA>         9.240963           <NA>                  <NA>       <NA>
136                1                 <NA>         9.244251           <NA>                  <NA>       <NA>
137                1                 <NA>         9.274596           <NA>                  <NA>       <NA>
138                1                 <NA>         9.277400           <NA>                  <NA>       <NA>
139                1                 <NA>         9.307462           <NA>                  <NA>       <NA>
140                1                 <NA>         9.310986           <NA>                  <NA>       <NA>
141                1                 <NA>         9.341535           <NA>           HAPRING_TIP       <NA>
142                1                 <NA>         9.347134           <NA>                  <NA>       <NA>
                       currentState
1                      Introduction
2                      Introduction
3                      Introduction
4                      Introduction
5                      Introduction
6                      Introduction
7                      Introduction
8                      Introduction
9                      Introduction
10                     Introduction
11                     Introduction
12                     Introduction
13                     Introduction
14                     Introduction
15                     Introduction
16                     Introduction
17                     Introduction
18                     Introduction
19                     Introduction
20                     Introduction
21                     Introduction
22                     Introduction
23                     Introduction
24                     Introduction
25                     Introduction
26                     Introduction
27                     Introduction
28                     Introduction
29                     Introduction
30                     Introduction
31                     Introduction
32                     Introduction
33                     Introduction
34                     Introduction
35                     Introduction
36                     Introduction
37                     Introduction
38                     Introduction
39                     Introduction
40                     Introduction
41                     Introduction
42                     Introduction
43                     Introduction
44                     Introduction
45                     Introduction
46                     Introduction
47                     Introduction
48                     Introduction
49                     Introduction
50                     Introduction
51                     Introduction
52                     Introduction
53                     Introduction
54                     Introduction
55                     Introduction
56                     Introduction
57                     Introduction
58                     Introduction
59                     Introduction
60                     Introduction
61                     Introduction
62                     Introduction
63                     Introduction
64                     Introduction
65                     Introduction
66                     Introduction
67                     Introduction
68                     Introduction
69                     Introduction
70                     Introduction
71                     Introduction
72                     Introduction
73                     Introduction
74                     Introduction
75                     Introduction
76                     Introduction
77                     Introduction
78                     Introduction
79                     Introduction
80                     Introduction
81                     Introduction
82                     Introduction
83                     Introduction
84                     Introduction
85                     Introduction
86                     Introduction
87                     Introduction
88                     Introduction
89                     Introduction
90                     Introduction
91                     Introduction
92                     Introduction
93                     Introduction
94                     Introduction
95                     Introduction
96                     Introduction
97                     Introduction
98                     Introduction
99                     Introduction
100                    Introduction
101                    Introduction
102                    Introduction
103                    Introduction
104                    Introduction
105                    Introduction
106                    Introduction
107                    Introduction
108                    Introduction
109                    Introduction
110                    Introduction
111                    Introduction
112                    Introduction
113                    Introduction
114                    Introduction
115                    Introduction
116                    Introduction
117                    Introduction
118                    Introduction
119                    Introduction
120                    Introduction
121                    Introduction
122                    Introduction
123                    Introduction
124                    Introduction
125                    Introduction
126                    Introduction
127                    Introduction
128                    Introduction
129                    Introduction
130                    Introduction
131                    Introduction
132                    Introduction
133                    Introduction
134                    Introduction
135                    Introduction
136                    Introduction
137                    Introduction
138                    Introduction
139                    Introduction
140                    Introduction
141                    Introduction
142                    Introduction
 [ reached getOption("max.print") -- omitted 789535 rows ]
```
### 6. Omitting all the data that contains <NA>
```R
data <- na.omit(data)
       participantId            condition timeSinceStartup correctNodeHit  keypressed bubbleSize currentState
14441              1      WITHCUSTOMCALIB        330.71360           TRUE HAPRING_TIP          5     Training
15803              1      WITHCUSTOMCALIB        362.47300           TRUE HAPRING_TIP          5     Training
19141              1      WITHCUSTOMCALIB        432.17110           TRUE HAPRING_TIP          5        Trial
20050              1      WITHCUSTOMCALIB        452.83810           TRUE HAPRING_TIP          5        Trial
21217              1      WITHCUSTOMCALIB        479.66710           TRUE HAPRING_TIP         10        Trial
22068              1      WITHCUSTOMCALIB        498.66740           TRUE HAPRING_TIP         10        Trial
22394              1      WITHCUSTOMCALIB        506.47180           TRUE HAPRING_TIP        7.5        Trial
23041              1      WITHCUSTOMCALIB        521.34000           TRUE HAPRING_TIP        7.5        Trial
24989              1                MOUSE        561.00570           TRUE       Enter         10     Training
25414              1                MOUSE        570.80040           TRUE       Enter         10     Training
25923              1                MOUSE        581.73230           TRUE       Enter         10        Trial
26309              1                MOUSE        590.83500           TRUE       Enter         10        Trial
26591              1                MOUSE        597.66360           TRUE       Enter          5        Trial
26828              1                MOUSE        603.36370           TRUE       Enter          5        Trial
26966              1                MOUSE        606.70090           TRUE       Enter        7.5        Trial
27074              1                MOUSE        609.36530           TRUE       Enter        7.5        Trial
28687              1                  EYE        644.63010           TRUE HAPRING_TIP        7.5     Training
29417              1                  EYE        659.92910           TRUE HAPRING_TIP        7.5     Training
30974              1                  EYE        692.76640           TRUE HAPRING_TIP        7.5        Trial
31943              1                  EYE        714.26240           TRUE HAPRING_TIP        7.5        Trial
32910              1                  EYE        736.69620           TRUE HAPRING_TIP         10        Trial
33265              1                  EYE        744.25990           TRUE HAPRING_TIP         10        Trial
34003              1                  EYE        760.66400           TRUE HAPRING_TIP          5        Trial
35068              1                  EYE        784.36340           TRUE HAPRING_TIP          5        Trial
43677             10                  EYE        162.37380           TRUE HAPRING_TIP         10     Training
43801             10                  EYE        165.10880          FALSE HAPRING_TIP         10     Training
47365             10                  EYE        241.30290           TRUE HAPRING_TIP         10     Training
51110             10                  EYE        320.83970           TRUE HAPRING_TIP         10        Trial
51778             10                  EYE        335.70330           TRUE HAPRING_TIP         10        Trial
55272             10                  EYE        413.00010           TRUE HAPRING_TIP        7.5        Trial
55546             10                  EYE        419.00160           TRUE HAPRING_TIP        7.5        Trial
56278             10                  EYE        435.19980           TRUE HAPRING_TIP          5        Trial
57176             10                  EYE        455.00130           TRUE HAPRING_TIP          5        Trial
65942             10      WITHCUSTOMCALIB        618.12790           TRUE HAPRING_TIP        7.5     Training
67549             10      WITHCUSTOMCALIB        652.99370          FALSE HAPRING_TIP        7.5     Training
67786             10      WITHCUSTOMCALIB        658.19250           TRUE HAPRING_TIP        7.5     Training
68568             10      WITHCUSTOMCALIB        674.33050           TRUE HAPRING_TIP        7.5        Trial
69183             10      WITHCUSTOMCALIB        687.92650           TRUE HAPRING_TIP        7.5        Trial
70348             10      WITHCUSTOMCALIB        713.66150           TRUE HAPRING_TIP         10        Trial
70514             10      WITHCUSTOMCALIB        717.36300           TRUE HAPRING_TIP         10        Trial
71200             10      WITHCUSTOMCALIB        732.56290           TRUE HAPRING_TIP          5        Trial
71352             10      WITHCUSTOMCALIB        735.92960           TRUE HAPRING_TIP          5        Trial
73147             10                MOUSE        769.25700           TRUE       Enter          5     Training
73709             10                MOUSE        781.68780           TRUE       Enter          5     Training
74289             10                MOUSE        793.98830           TRUE       Enter          5        Trial
74346             10                MOUSE        795.25960          FALSE HAPRING_TIP          5        Trial
74755             10                MOUSE        804.35310           TRUE       Enter          5        Trial
75106             10                MOUSE        812.15630           TRUE       Enter        7.5        Trial
75464             10                MOUSE        820.12610           TRUE       Enter        7.5        Trial
75600             10                MOUSE        823.15510           TRUE       Enter         10        Trial
75711             10                MOUSE        825.62000           TRUE       Enter         10        Trial
82515             11                  EYE        140.61310          FALSE HAPRING_TIP          5     Training
82618             11                  EYE        142.84640          FALSE HAPRING_TIP          5     Training
85476             11                  EYE        202.71080           TRUE HAPRING_TIP          5     Training
87274             11                  EYE        238.54810           TRUE HAPRING_TIP          5        Trial
87622             11                  EYE        245.77690          FALSE HAPRING_TIP          5        Trial
87705             11                  EYE        247.54610          FALSE HAPRING_TIP          5        Trial
87783             11                  EYE        249.17850          FALSE HAPRING_TIP          5        Trial
87824             11                  EYE        250.04690          FALSE HAPRING_TIP          5        Trial
87863             11                  EYE        250.84510          FALSE HAPRING_TIP          5        Trial
87944             11                  EYE        252.47470          FALSE HAPRING_TIP          5        Trial
88816             11                  EYE        271.27540           TRUE HAPRING_TIP          5        Trial
89019             11                  EYE        275.78110           TRUE HAPRING_TIP        7.5        Trial
89644             11                  EYE        289.54430           TRUE HAPRING_TIP        7.5        Trial
91574             11                  EYE        331.87580          FALSE HAPRING_TIP         10        Trial
91949             11                  EYE        340.04370           TRUE HAPRING_TIP         10        Trial
93188             11                  EYE        366.67450          FALSE HAPRING_TIP         10        Trial
93387             11                  EYE        370.60770           TRUE HAPRING_TIP         10        Trial
105892            11      WITHCUSTOMCALIB        603.23710           TRUE HAPRING_TIP        7.5     Training
107213            11      WITHCUSTOMCALIB        630.69760           TRUE HAPRING_TIP        7.5     Training
108537            11      WITHCUSTOMCALIB        657.29800           TRUE HAPRING_TIP        7.5        Trial
109692            11      WITHCUSTOMCALIB        682.46670           TRUE HAPRING_TIP        7.5        Trial
110487            11      WITHCUSTOMCALIB        699.66380           TRUE HAPRING_TIP         10        Trial
111262            11      WITHCUSTOMCALIB        716.36240          FALSE HAPRING_TIP         10        Trial
111438            11      WITHCUSTOMCALIB        720.10230           TRUE HAPRING_TIP         10        Trial
112075            11      WITHCUSTOMCALIB        733.96500           TRUE HAPRING_TIP          5        Trial
113533            11      WITHCUSTOMCALIB        765.69580           TRUE HAPRING_TIP          5        Trial
115889            11                MOUSE        811.39360           TRUE       Enter          5     Training
116080            11                MOUSE        815.59140           TRUE       Enter          5     Training
116854            11                MOUSE        829.56260           TRUE       Enter          5        Trial
116943            11                MOUSE        831.52950           TRUE       Enter          5        Trial
117039            11                MOUSE        833.66270           TRUE       Enter         10        Trial
117120            11                MOUSE        835.46200           TRUE       Enter         10        Trial
117525            11                MOUSE        844.46070           TRUE       Enter        7.5        Trial
117618            11                MOUSE        846.52780           TRUE       Enter        7.5        Trial
126041            12                  EYE        159.65030           TRUE HAPRING_TIP        7.5     Training
126073            12                  EYE        160.34830          FALSE HAPRING_TIP        7.5     Training
126346            12                  EYE        166.35120           TRUE HAPRING_TIP        7.5     Training
128738            12                  EYE        215.01160           TRUE HAPRING_TIP        7.5        Trial
131167            12                  EYE        267.84670           TRUE HAPRING_TIP        7.5        Trial
132895            12                  EYE        306.24560           TRUE HAPRING_TIP         10        Trial
135207            12                  EYE        356.90540           TRUE HAPRING_TIP         10        Trial
136136            12                  EYE        377.54550           TRUE HAPRING_TIP          5        Trial
136410            12                  EYE        383.64060           TRUE HAPRING_TIP          5        Trial
145849            12      WITHCUSTOMCALIB        555.97020           TRUE HAPRING_TIP          5     Training
146116            12      WITHCUSTOMCALIB        561.83670           TRUE HAPRING_TIP          5     Training
150208            12      WITHCUSTOMCALIB        651.13550          FALSE HAPRING_TIP          5        Trial
150305            12      WITHCUSTOMCALIB        653.27110           TRUE HAPRING_TIP          5        Trial
151577            12      WITHCUSTOMCALIB        681.53310           TRUE HAPRING_TIP          5        Trial
152424            12      WITHCUSTOMCALIB        700.36720           TRUE HAPRING_TIP         10        Trial
153621            12      WITHCUSTOMCALIB        726.96860           TRUE HAPRING_TIP         10        Trial
154790            12      WITHCUSTOMCALIB        752.93410           TRUE HAPRING_TIP        7.5        Trial
154836            12      WITHCUSTOMCALIB        753.96330          FALSE HAPRING_TIP        7.5        Trial
155069            12      WITHCUSTOMCALIB        759.13400           TRUE HAPRING_TIP        7.5        Trial
156602            12                MOUSE        786.89480           TRUE       Enter         10     Training
156680            12                MOUSE        788.63090           TRUE       Enter         10     Training
157017            12                MOUSE        795.39250           TRUE       Enter         10        Trial
157101            12                MOUSE        797.26100           TRUE       Enter         10        Trial
157194            12                MOUSE        799.32770           TRUE       Enter          5        Trial
157262            12                MOUSE        800.82890           TRUE       Enter          5        Trial
157343            12                MOUSE        802.62760           TRUE       Enter        7.5        Trial
157430            12                MOUSE        804.56430           TRUE       Enter        7.5        Trial
159889            13                MOUSE         45.62994           TRUE       Enter         10     Training
160365            13                MOUSE         55.56401           TRUE       Enter         10     Training
161289            13                MOUSE         73.70101           TRUE       Enter         10        Trial
161431            13                MOUSE         76.86532           TRUE       Enter         10        Trial
161665            13                MOUSE         82.06425           TRUE       Enter        7.5        Trial
161783            13                MOUSE         84.69683           TRUE       Enter        7.5        Trial
161903            13                MOUSE         87.36488           TRUE       Enter          5        Trial
161990            13                MOUSE         89.29827           TRUE       Enter          5        Trial
170051            13                  EYE        281.92750          FALSE HAPRING_TIP         10     Training
170385            13                  EYE        289.19250           TRUE HAPRING_TIP         10     Training
171322            13                  EYE        309.75860           TRUE HAPRING_TIP         10     Training
172939            13                  EYE        341.99310           TRUE HAPRING_TIP         10        Trial
173364            13                  EYE        351.46060           TRUE HAPRING_TIP         10        Trial
173936            13                  EYE        364.19230           TRUE HAPRING_TIP        7.5        Trial
174617            13                  EYE        379.35830           TRUE HAPRING_TIP        7.5        Trial
176161            13                  EYE        413.68850           TRUE HAPRING_TIP          5        Trial
179086            13                  EYE        477.28460          FALSE HAPRING_TIP          5        Trial
179427            13                  EYE        484.68700           TRUE HAPRING_TIP          5        Trial
189750            13      WITHCUSTOMCALIB        667.78130           TRUE HAPRING_TIP         10     Training
189936            13      WITHCUSTOMCALIB        671.88180          FALSE HAPRING_TIP         10     Training
190496            13      WITHCUSTOMCALIB        684.18100          FALSE       Enter         10     Training
191261            13      WITHCUSTOMCALIB        699.64640           TRUE       Enter         10        Trial
191663            13      WITHCUSTOMCALIB        708.57890          FALSE       Enter         10        Trial
191852            13      WITHCUSTOMCALIB        712.81200           TRUE       Enter        7.5        Trial
192245            13      WITHCUSTOMCALIB        721.54610           TRUE       Enter        7.5        Trial
193920            13      WITHCUSTOMCALIB        757.34830           TRUE       Enter          5        Trial
194269            13      WITHCUSTOMCALIB        764.92010           TRUE       Enter          5        Trial
234488            14      WITHCUSTOMCALIB        751.62110          FALSE       Enter         10     Training
235926            14      WITHCUSTOMCALIB        782.98860          FALSE HAPRING_TIP         10     Training
236607            14      WITHCUSTOMCALIB        797.78970           TRUE HAPRING_TIP         10     Training
 [ reached getOption("max.print") -- omitted 319 rows ]
```
### 7. Considering the "Trial" states and keypressed "Enter" or "HAPRING_TIP"
```R
data = data[
    data$currentState=="Trial"
    &(data$keypressed=="Enter"|data$keypressed=="HAPRING_TIP")
    ,]

       participantId       condition timeSinceStartup correctNodeHit  keypressed bubbleSize currentState
19141              1 WITHCUSTOMCALIB        432.17110           TRUE HAPRING_TIP          5        Trial
20050              1 WITHCUSTOMCALIB        452.83810           TRUE HAPRING_TIP          5        Trial
21217              1 WITHCUSTOMCALIB        479.66710           TRUE HAPRING_TIP         10        Trial
22068              1 WITHCUSTOMCALIB        498.66740           TRUE HAPRING_TIP         10        Trial
22394              1 WITHCUSTOMCALIB        506.47180           TRUE HAPRING_TIP        7.5        Trial
23041              1 WITHCUSTOMCALIB        521.34000           TRUE HAPRING_TIP        7.5        Trial
25923              1           MOUSE        581.73230           TRUE       Enter         10        Trial
26309              1           MOUSE        590.83500           TRUE       Enter         10        Trial
26591              1           MOUSE        597.66360           TRUE       Enter          5        Trial
26828              1           MOUSE        603.36370           TRUE       Enter          5        Trial
26966              1           MOUSE        606.70090           TRUE       Enter        7.5        Trial
27074              1           MOUSE        609.36530           TRUE       Enter        7.5        Trial
30974              1             EYE        692.76640           TRUE HAPRING_TIP        7.5        Trial
31943              1             EYE        714.26240           TRUE HAPRING_TIP        7.5        Trial
32910              1             EYE        736.69620           TRUE HAPRING_TIP         10        Trial
33265              1             EYE        744.25990           TRUE HAPRING_TIP         10        Trial
34003              1             EYE        760.66400           TRUE HAPRING_TIP          5        Trial
35068              1             EYE        784.36340           TRUE HAPRING_TIP          5        Trial
51110             10             EYE        320.83970           TRUE HAPRING_TIP         10        Trial
51778             10             EYE        335.70330           TRUE HAPRING_TIP         10        Trial
55272             10             EYE        413.00010           TRUE HAPRING_TIP        7.5        Trial
55546             10             EYE        419.00160           TRUE HAPRING_TIP        7.5        Trial
56278             10             EYE        435.19980           TRUE HAPRING_TIP          5        Trial
57176             10             EYE        455.00130           TRUE HAPRING_TIP          5        Trial
68568             10 WITHCUSTOMCALIB        674.33050           TRUE HAPRING_TIP        7.5        Trial
69183             10 WITHCUSTOMCALIB        687.92650           TRUE HAPRING_TIP        7.5        Trial
70348             10 WITHCUSTOMCALIB        713.66150           TRUE HAPRING_TIP         10        Trial
70514             10 WITHCUSTOMCALIB        717.36300           TRUE HAPRING_TIP         10        Trial
71200             10 WITHCUSTOMCALIB        732.56290           TRUE HAPRING_TIP          5        Trial
71352             10 WITHCUSTOMCALIB        735.92960           TRUE HAPRING_TIP          5        Trial
74289             10           MOUSE        793.98830           TRUE       Enter          5        Trial
74346             10           MOUSE        795.25960          FALSE HAPRING_TIP          5        Trial
74755             10           MOUSE        804.35310           TRUE       Enter          5        Trial
75106             10           MOUSE        812.15630           TRUE       Enter        7.5        Trial
75464             10           MOUSE        820.12610           TRUE       Enter        7.5        Trial
75600             10           MOUSE        823.15510           TRUE       Enter         10        Trial
75711             10           MOUSE        825.62000           TRUE       Enter         10        Trial
87274             11             EYE        238.54810           TRUE HAPRING_TIP          5        Trial
87622             11             EYE        245.77690          FALSE HAPRING_TIP          5        Trial
87705             11             EYE        247.54610          FALSE HAPRING_TIP          5        Trial
87783             11             EYE        249.17850          FALSE HAPRING_TIP          5        Trial
87824             11             EYE        250.04690          FALSE HAPRING_TIP          5        Trial
87863             11             EYE        250.84510          FALSE HAPRING_TIP          5        Trial
87944             11             EYE        252.47470          FALSE HAPRING_TIP          5        Trial
88816             11             EYE        271.27540           TRUE HAPRING_TIP          5        Trial
89019             11             EYE        275.78110           TRUE HAPRING_TIP        7.5        Trial
89644             11             EYE        289.54430           TRUE HAPRING_TIP        7.5        Trial
91574             11             EYE        331.87580          FALSE HAPRING_TIP         10        Trial
91949             11             EYE        340.04370           TRUE HAPRING_TIP         10        Trial
93188             11             EYE        366.67450          FALSE HAPRING_TIP         10        Trial
93387             11             EYE        370.60770           TRUE HAPRING_TIP         10        Trial
108537            11 WITHCUSTOMCALIB        657.29800           TRUE HAPRING_TIP        7.5        Trial
109692            11 WITHCUSTOMCALIB        682.46670           TRUE HAPRING_TIP        7.5        Trial
110487            11 WITHCUSTOMCALIB        699.66380           TRUE HAPRING_TIP         10        Trial
111262            11 WITHCUSTOMCALIB        716.36240          FALSE HAPRING_TIP         10        Trial
111438            11 WITHCUSTOMCALIB        720.10230           TRUE HAPRING_TIP         10        Trial
112075            11 WITHCUSTOMCALIB        733.96500           TRUE HAPRING_TIP          5        Trial
113533            11 WITHCUSTOMCALIB        765.69580           TRUE HAPRING_TIP          5        Trial
116854            11           MOUSE        829.56260           TRUE       Enter          5        Trial
116943            11           MOUSE        831.52950           TRUE       Enter          5        Trial
117039            11           MOUSE        833.66270           TRUE       Enter         10        Trial
117120            11           MOUSE        835.46200           TRUE       Enter         10        Trial
117525            11           MOUSE        844.46070           TRUE       Enter        7.5        Trial
117618            11           MOUSE        846.52780           TRUE       Enter        7.5        Trial
128738            12             EYE        215.01160           TRUE HAPRING_TIP        7.5        Trial
131167            12             EYE        267.84670           TRUE HAPRING_TIP        7.5        Trial
132895            12             EYE        306.24560           TRUE HAPRING_TIP         10        Trial
135207            12             EYE        356.90540           TRUE HAPRING_TIP         10        Trial
136136            12             EYE        377.54550           TRUE HAPRING_TIP          5        Trial
136410            12             EYE        383.64060           TRUE HAPRING_TIP          5        Trial
150208            12 WITHCUSTOMCALIB        651.13550          FALSE HAPRING_TIP          5        Trial
150305            12 WITHCUSTOMCALIB        653.27110           TRUE HAPRING_TIP          5        Trial
151577            12 WITHCUSTOMCALIB        681.53310           TRUE HAPRING_TIP          5        Trial
152424            12 WITHCUSTOMCALIB        700.36720           TRUE HAPRING_TIP         10        Trial
153621            12 WITHCUSTOMCALIB        726.96860           TRUE HAPRING_TIP         10        Trial
154790            12 WITHCUSTOMCALIB        752.93410           TRUE HAPRING_TIP        7.5        Trial
154836            12 WITHCUSTOMCALIB        753.96330          FALSE HAPRING_TIP        7.5        Trial
155069            12 WITHCUSTOMCALIB        759.13400           TRUE HAPRING_TIP        7.5        Trial
157017            12           MOUSE        795.39250           TRUE       Enter         10        Trial
157101            12           MOUSE        797.26100           TRUE       Enter         10        Trial
157194            12           MOUSE        799.32770           TRUE       Enter          5        Trial
157262            12           MOUSE        800.82890           TRUE       Enter          5        Trial
157343            12           MOUSE        802.62760           TRUE       Enter        7.5        Trial
157430            12           MOUSE        804.56430           TRUE       Enter        7.5        Trial
161289            13           MOUSE         73.70101           TRUE       Enter         10        Trial
161431            13           MOUSE         76.86532           TRUE       Enter         10        Trial
161665            13           MOUSE         82.06425           TRUE       Enter        7.5        Trial
161783            13           MOUSE         84.69683           TRUE       Enter        7.5        Trial
161903            13           MOUSE         87.36488           TRUE       Enter          5        Trial
161990            13           MOUSE         89.29827           TRUE       Enter          5        Trial
172939            13             EYE        341.99310           TRUE HAPRING_TIP         10        Trial
173364            13             EYE        351.46060           TRUE HAPRING_TIP         10        Trial
173936            13             EYE        364.19230           TRUE HAPRING_TIP        7.5        Trial
174617            13             EYE        379.35830           TRUE HAPRING_TIP        7.5        Trial
176161            13             EYE        413.68850           TRUE HAPRING_TIP          5        Trial
179086            13             EYE        477.28460          FALSE HAPRING_TIP          5        Trial
179427            13             EYE        484.68700           TRUE HAPRING_TIP          5        Trial
191261            13 WITHCUSTOMCALIB        699.64640           TRUE       Enter         10        Trial
191663            13 WITHCUSTOMCALIB        708.57890          FALSE       Enter         10        Trial
191852            13 WITHCUSTOMCALIB        712.81200           TRUE       Enter        7.5        Trial
192245            13 WITHCUSTOMCALIB        721.54610           TRUE       Enter        7.5        Trial
193920            13 WITHCUSTOMCALIB        757.34830           TRUE       Enter          5        Trial
194269            13 WITHCUSTOMCALIB        764.92010           TRUE       Enter          5        Trial
238714            14 WITHCUSTOMCALIB        839.63020           TRUE HAPRING_TIP         10        Trial
243571            14 WITHCUSTOMCALIB        947.55020          FALSE       Enter        7.5        Trial
243921            14 WITHCUSTOMCALIB        955.31930          FALSE       Enter        7.5        Trial
245204            14 WITHCUSTOMCALIB        983.81740          FALSE       Enter          5        Trial
256383            14 WITHCUSTOMCALIB       1231.74200          FALSE       Enter          5        Trial
257658            14 WITHCUSTOMCALIB       1259.88400          FALSE       Enter          5        Trial
260091            14           MOUSE       1308.87800           TRUE       Enter        7.5        Trial
260227            14           MOUSE       1311.90600           TRUE       Enter        7.5        Trial
260343            14           MOUSE       1314.47800           TRUE       Enter         10        Trial
260457            14           MOUSE       1317.00700           TRUE       Enter         10        Trial
260639            14           MOUSE       1321.07600           TRUE       Enter          5        Trial
260744            14           MOUSE       1323.40800           TRUE       Enter          5        Trial
267218            14             EYE       1524.93800          FALSE       Enter         10        Trial
270295            14             EYE       1593.06800          FALSE       Enter         10        Trial
272784            14             EYE       1648.39900          FALSE       Enter        7.5        Trial
273927            14             EYE       1673.76300           TRUE       Enter        7.5        Trial
274666            14             EYE       1690.16200           TRUE       Enter          5        Trial
278136            14             EYE       1767.29700           TRUE       Enter          5        Trial
280784            15           MOUSE        460.52610           TRUE       Enter         10        Trial
281813            15           MOUSE        483.39060           TRUE       Enter         10        Trial
281941            15           MOUSE        486.22680           TRUE       Enter          5        Trial
282065            15           MOUSE        488.99340           TRUE       Enter          5        Trial
282320            15           MOUSE        494.66170           TRUE       Enter        7.5        Trial
282599            15           MOUSE        500.86270           TRUE       Enter        7.5        Trial
292850            15             EYE        699.25420          FALSE       Enter        7.5        Trial
293855            15             EYE        720.98310          FALSE       Enter        7.5        Trial
293962            15             EYE        723.35390           TRUE       Enter          5        Trial
294887            15             EYE        743.82120          FALSE       Enter          5        Trial
295355            15             EYE        754.15150           TRUE       Enter         10        Trial
296926            15             EYE        788.25040           TRUE       Enter         10        Trial
306218            15 WITHCUSTOMCALIB        962.64660          FALSE       Enter        7.5        Trial
306665            15 WITHCUSTOMCALIB        972.47700          FALSE       Enter        7.5        Trial
307128            15 WITHCUSTOMCALIB        982.68230          FALSE       Enter         10        Trial
307670            15 WITHCUSTOMCALIB        994.31480           TRUE       Enter         10        Trial
308244            15 WITHCUSTOMCALIB       1006.97900          FALSE       Enter          5        Trial
308557            15 WITHCUSTOMCALIB       1013.91300           TRUE       Enter          5        Trial
316566            16           MOUSE        202.12830           TRUE       Enter         10        Trial
316676            16           MOUSE        204.58840           TRUE       Enter         10        Trial
316782            16           MOUSE        206.95700           TRUE       Enter          5        Trial
 [ reached getOption("max.print") -- omitted 191 rows ]
```
### 8. Removing wrong data
```R
data<-data[!(data$condition=="MOUSE" & data$keypressed=="HAPRING_TIP"),]
data<-data[!(data$condition=="noCalibrationDataSet"),]
```
```R
data <- data[c(-5)] # remove "keypressed" column
head(data,18)
  participantId       condition timeSinceStartup correctNodeHit bubbleSize currentState
19141             1 WITHCUSTOMCALIB         432.1711           TRUE          5        Trial
20050             1 WITHCUSTOMCALIB         452.8381           TRUE          5        Trial
21217             1 WITHCUSTOMCALIB         479.6671           TRUE         10        Trial
22068             1 WITHCUSTOMCALIB         498.6674           TRUE         10        Trial
22394             1 WITHCUSTOMCALIB         506.4718           TRUE        7.5        Trial
23041             1 WITHCUSTOMCALIB         521.3400           TRUE        7.5        Trial
25923             1           MOUSE         581.7323           TRUE         10        Trial
26309             1           MOUSE         590.8350           TRUE         10        Trial
26591             1           MOUSE         597.6636           TRUE          5        Trial
26828             1           MOUSE         603.3637           TRUE          5        Trial
26966             1           MOUSE         606.7009           TRUE        7.5        Trial
27074             1           MOUSE         609.3653           TRUE        7.5        Trial
30974             1             EYE         692.7664           TRUE        7.5        Trial
31943             1             EYE         714.2624           TRUE        7.5        Trial
32910             1             EYE         736.6962           TRUE         10        Trial
33265             1             EYE         744.2599           TRUE         10        Trial
34003             1             EYE         760.6640           TRUE          5        Trial
35068             1             EYE         784.3634           TRUE          5        Trial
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







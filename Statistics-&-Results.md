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
 Subject       Condition SelectionTime SelectionError BubbleSize
1          1 WITHCUSTOMCALIB      20.66700              0          5
2          1 WITHCUSTOMCALIB      26.82900              0         10
3          1 WITHCUSTOMCALIB      19.00030              0         10
4          1 WITHCUSTOMCALIB       7.80440              0        7.5
5          1 WITHCUSTOMCALIB      14.86820              0        7.5
6          1           MOUSE       9.10270              0         10
7          1           MOUSE       6.82860              0          5
8          1           MOUSE       5.70010              0          5
9          1           MOUSE       3.33720              0        7.5
10         1           MOUSE       2.66440              0        7.5
11         1             EYE      21.49600              0        7.5
12         1             EYE      22.43380              0         10
13         1             EYE       7.56370              0         10
14         1             EYE      16.40410              0          5
15         1             EYE      23.69940              0          5
16        10 WITHCUSTOMCALIB      13.59600              0        7.5
17        10 WITHCUSTOMCALIB      25.73500              0         10
18        10 WITHCUSTOMCALIB       3.70150              0         10
19        10 WITHCUSTOMCALIB      15.19990              0          5
20        10 WITHCUSTOMCALIB       3.36670              0          5
21        10           MOUSE       1.27130              1          5
22        10           MOUSE       9.09350              0          5
23        10           MOUSE       7.80320              0        7.5
24        10           MOUSE       7.96980              0        7.5
25        10           MOUSE       3.02900              0         10
26        10           MOUSE       2.46490              0         10
27        10             EYE      14.86360              0         10
28        10             EYE      77.29680              0        7.5
29        10             EYE       6.00150              0        7.5
30        10             EYE      16.19820              0          5
31        10             EYE      19.80150              0          5
32        11 WITHCUSTOMCALIB      25.16870              0        7.5
33        11 WITHCUSTOMCALIB      17.19710              0         10
34        11 WITHCUSTOMCALIB      16.69860              1         10
35        11 WITHCUSTOMCALIB       3.73990              0         10
36        11 WITHCUSTOMCALIB      13.86270              0          5
37        11 WITHCUSTOMCALIB      31.73080              0          5
38        11           MOUSE       1.96690              0          5
39        11           MOUSE       2.13320              0         10
40        11           MOUSE       1.79930              0         10
41        11           MOUSE       8.99870              0        7.5
42        11           MOUSE       2.06710              0        7.5
43        11             EYE       7.22880              1          5
44        11             EYE       1.76920              1          5
45        11             EYE       1.63240              1          5
46        11             EYE       0.86840              1          5
47        11             EYE       0.79820              1          5
48        11             EYE       1.62960              1          5
49        11             EYE      18.80070              0          5
50        11             EYE       4.50570              0        7.5
51        11             EYE      13.76320              0        7.5
52        11             EYE      42.33150              1         10
53        11             EYE       8.16790              0         10
54        11             EYE      26.63080              1         10
55        11             EYE       3.93320              0         10
56        12 WITHCUSTOMCALIB       2.13560              0          5
57        12 WITHCUSTOMCALIB      28.26200              0          5
58        12 WITHCUSTOMCALIB      18.83410              0         10
59        12 WITHCUSTOMCALIB      26.60140              0         10
60        12 WITHCUSTOMCALIB      25.96550              0        7.5
61        12 WITHCUSTOMCALIB       1.02920              1        7.5
62        12 WITHCUSTOMCALIB       5.17070              0        7.5
63        12           MOUSE       1.86850              0         10
64        12           MOUSE       2.06670              0          5
65        12           MOUSE       1.50120              0          5
66        12           MOUSE       1.79870              0        7.5
67        12           MOUSE       1.93670              0        7.5
68        12             EYE      52.83510              0        7.5
69        12             EYE      38.39890              0         10
70        12             EYE      50.65980              0         10
71        12             EYE      20.64010              0          5
72        12             EYE       6.09510              0          5
73        13 WITHCUSTOMCALIB       8.93250              1         10
74        13 WITHCUSTOMCALIB       4.23310              0        7.5
75        13 WITHCUSTOMCALIB       8.73410              0        7.5
76        13 WITHCUSTOMCALIB      35.80220              0          5
77        13 WITHCUSTOMCALIB       7.57180              0          5
78        13           MOUSE       3.16431              0         10
79        13           MOUSE       5.19893              0        7.5
80        13           MOUSE       2.63258              0        7.5
81        13           MOUSE       2.66805              0          5
82        13           MOUSE       1.93339              0          5
83        13             EYE       9.46750              0         10
84        13             EYE      12.73170              0        7.5
85        13             EYE      15.16600              0        7.5
86        13             EYE      34.33020              0          5
87        13             EYE      63.59610              1          5
88        13             EYE       7.40240              0          5
89        14 WITHCUSTOMCALIB     107.92000              1        7.5
90        14 WITHCUSTOMCALIB       7.76910              1        7.5
91        14 WITHCUSTOMCALIB      28.49810              1          5
92        14 WITHCUSTOMCALIB     247.92460              1          5
93        14 WITHCUSTOMCALIB      28.14200              1          5
94        14           MOUSE       3.02800              0        7.5
95        14           MOUSE       2.57200              0         10
96        14           MOUSE       2.52900              0         10
97        14           MOUSE       4.06900              0          5
98        14           MOUSE       2.33200              0          5
99        14             EYE      68.13000              1         10
100       14             EYE      55.33100              1        7.5
101       14             EYE      25.36400              0        7.5
102       14             EYE      16.39900              0          5
103       14             EYE      77.13500              0          5
104       15 WITHCUSTOMCALIB       9.83040              1        7.5
105       15 WITHCUSTOMCALIB      10.20530              1         10
106       15 WITHCUSTOMCALIB      11.63250              0         10
107       15 WITHCUSTOMCALIB      12.66420              1          5
108       15 WITHCUSTOMCALIB       6.93400              0          5
109       15           MOUSE      22.86450              0         10
110       15           MOUSE       2.83620              0          5
111       15           MOUSE       2.76660              0          5
112       15           MOUSE       5.66830              0        7.5
113       15           MOUSE       6.20100              0        7.5
114       15             EYE      21.72890              1        7.5
115       15             EYE       2.37080              0          5
116       15             EYE      20.46730              1          5
117       15             EYE      10.33030              0         10
118       15             EYE      34.09890              0         10
119       16 WITHCUSTOMCALIB       2.16810              0        7.5
120       16 WITHCUSTOMCALIB      12.76340              1          5
121       16 WITHCUSTOMCALIB       1.26820              0          5
122       16 WITHCUSTOMCALIB       8.49820              0          5
123       16 WITHCUSTOMCALIB      26.86460              1         10
124       16 WITHCUSTOMCALIB       8.20560              0         10
125       16           MOUSE       2.46010              0         10
126       16           MOUSE       2.36860              0          5
127       16           MOUSE       5.59830              0          5
128       16           MOUSE       6.80080              0        7.5
129       16           MOUSE       3.40000              0        7.5
130       16             EYE       5.37050              0         10
131       16             EYE      33.33130              0          5
132       16             EYE       2.80190              0          5
133       16             EYE       2.63250              0        7.5
134       16             EYE      12.86500              1        7.5
135       17 WITHCUSTOMCALIB      31.43350              0        7.5
136       17 WITHCUSTOMCALIB      28.53690              0          5
137       17 WITHCUSTOMCALIB       5.66210              0          5
138       17 WITHCUSTOMCALIB      66.63440              0         10
139       17           MOUSE       2.20220              0        7.5
140       17           MOUSE       1.92870              0         10
141       17           MOUSE       2.09840              0         10
142       17           MOUSE       2.13530              0          5
143       17           MOUSE       2.23300              0          5
144       17             EYE      22.99810              0        7.5
145       17             EYE      26.39980              0         10
146       17             EYE       9.39690              0         10
147       18 WITHCUSTOMCALIB       9.00040              0         10
148       18 WITHCUSTOMCALIB       3.00380              0          5
149       18 WITHCUSTOMCALIB      10.09510              0          5
150       18 WITHCUSTOMCALIB       1.93550              0        7.5
151       18 WITHCUSTOMCALIB       3.16740              0        7.5
152       18           MOUSE       2.96511              0         10
153       18           MOUSE       2.70674              0          5
154       18           MOUSE       2.59046              0          5
155       18           MOUSE       2.10536              0        7.5
156       18           MOUSE       3.32869              0        7.5
157       18             EYE       7.36660              0         10
158       18             EYE      31.53050              0        7.5
159       18             EYE      47.60000              0        7.5
160       18             EYE      25.99670              0          5
161       18             EYE      17.56840              0          5
162        3 WITHCUSTOMCALIB      20.80000              0        7.5
163        3 WITHCUSTOMCALIB       3.06400              0        7.5
164        3 WITHCUSTOMCALIB       2.99800              0          5
165        3 WITHCUSTOMCALIB      11.23700              0          5
166        3           MOUSE       3.86900              0         10
167        3           MOUSE       7.09900              0        7.5
168        3           MOUSE       5.20000              0        7.5
169        3           MOUSE       3.00100              0          5
170        3           MOUSE       3.29800              0          5
171        3             EYE      18.43400              0         10
172        3             EYE      51.56200              0          5
173        3             EYE      17.13200              0          5
174        3             EYE      22.40100              0        7.5
175        3             EYE       0.99700              1        7.5
176        3             EYE      17.40700              0        7.5
177        4 WITHCUSTOMCALIB      13.46420              0        7.5
178        4 WITHCUSTOMCALIB      11.70080              0         10
179        4 WITHCUSTOMCALIB       4.03360              1         10
180        4 WITHCUSTOMCALIB      15.16630              0         10
181        4 WITHCUSTOMCALIB      10.40120              0          5
182        4 WITHCUSTOMCALIB       2.89540              0          5
183        4           MOUSE       2.19940              0         10
184        4           MOUSE       4.09850              0          5
185        4           MOUSE       2.16860              0          5
186        4           MOUSE       2.99980              0        7.5
187        4           MOUSE       2.40000              0        7.5
188        4             EYE     109.13310              0          5
189        4             EYE      18.46350              0        7.5
190        4             EYE       1.00230              1        7.5
191        4             EYE      66.42970              0        7.5
192        4             EYE       2.59920              1         10
193        4             EYE      13.60010              0         10
194        4             EYE      42.13430              0         10
195        6 WITHCUSTOMCALIB      47.13820              1          5
196        6 WITHCUSTOMCALIB       2.56100              0          5
197        6 WITHCUSTOMCALIB      42.59630              0        7.5
198        6 WITHCUSTOMCALIB      15.74360              0        7.5
199        6 WITHCUSTOMCALIB      12.62600              0         10
200        6 WITHCUSTOMCALIB      26.03320              0         10
 [ reached getOption("max.print") -- omitted 2935 rows ]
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

    Subject       Condition SelectionTime SelectionError BubbleSize CorrectedSelectionTime
1         1 WITHCUSTOMCALIB      31.75940              0          5           3.817689e+00
3         1 WITHCUSTOMCALIB      20.66700              0          5           3.388038e+00
4         1 WITHCUSTOMCALIB      26.82900              0         10           3.648983e+00
5         1 WITHCUSTOMCALIB      19.00030              0         10           3.303955e+00
6         1 WITHCUSTOMCALIB       7.80440              0        7.5           2.414188e+00
7         1 WITHCUSTOMCALIB      14.86820              0        7.5           3.058725e+00
8         1           MOUSE       9.79470              0         10           2.641341e+00
9         1           MOUSE      10.93190              0         10           2.751185e+00
10        1           MOUSE       9.10270              0         10           2.568071e+00
11        1           MOUSE       6.82860              0          5           2.280620e+00
12        1           MOUSE       5.70010              0          5           2.099984e+00
13        1           MOUSE       3.33720              0        7.5           1.564632e+00
14        1           MOUSE       2.66440              0        7.5           1.339479e+00
15        1             EYE      15.29900              0        7.5           3.087287e+00
16        1             EYE      32.83730              0        7.5           3.851065e+00
17        1             EYE      21.49600              0        7.5           3.427367e+00
18        1             EYE      22.43380              0         10           3.470069e+00
19        1             EYE       7.56370              0         10           2.382860e+00
20        1             EYE      16.40410              0          5           3.157031e+00
21        1             EYE      23.69940              0          5           3.524950e+00
22       10 WITHCUSTOMCALIB      34.86580              1        7.5           3.911006e+00
23       10 WITHCUSTOMCALIB       5.19880              0        7.5           2.007928e+00
24       10 WITHCUSTOMCALIB      16.13800              0        7.5           3.140677e+00
25       10 WITHCUSTOMCALIB      13.59600              0        7.5           2.969276e+00
26       10 WITHCUSTOMCALIB      25.73500              0         10           3.607352e+00
27       10 WITHCUSTOMCALIB       3.70150              0         10           1.668238e+00
28       10 WITHCUSTOMCALIB      15.19990              0          5           3.080789e+00
29       10 WITHCUSTOMCALIB       3.36670              0          5           1.573433e+00
30       10           MOUSE      12.43080              0          5           2.879677e+00
31       10           MOUSE      12.30050              0          5           2.869140e+00
32       10           MOUSE      10.36480              0          5           2.697915e+00
33       10           MOUSE       7.80320              0        7.5           2.414034e+00
34       10           MOUSE       7.96980              0        7.5           2.435159e+00
35       10           MOUSE       3.02900              0         10           1.467733e+00
36       10           MOUSE       2.46490              0         10           1.261651e+00
37       10             EYE       2.73500              1         10           1.365631e+00
40       10             EYE      14.86360              0         10           3.058415e+00
42       10             EYE       6.00150              0        7.5           2.151509e+00
43       10             EYE      16.19820              0          5           3.144400e+00
44       10             EYE      19.80150              0          5           3.345258e+00
45       11 WITHCUSTOMCALIB      27.46050              0        7.5           3.672249e+00
46       11 WITHCUSTOMCALIB      26.60040              0        7.5           3.640426e+00
47       11 WITHCUSTOMCALIB      25.16870              0        7.5           3.585101e+00
48       11 WITHCUSTOMCALIB      17.19710              0         10           3.204241e+00
49       11 WITHCUSTOMCALIB      16.69860              1         10           3.174825e+00
50       11 WITHCUSTOMCALIB       3.73990              0         10           1.678559e+00
51       11 WITHCUSTOMCALIB      13.86270              0          5           2.988702e+00
52       11 WITHCUSTOMCALIB      31.73080              0          5           3.816788e+00
53       11           MOUSE       4.19780              0          5           1.794061e+00
54       11           MOUSE      13.97120              0          5           2.996498e+00
55       11           MOUSE       1.96690              0          5           1.035959e+00
56       11           MOUSE       2.13320              0         10           1.117123e+00
57       11           MOUSE       1.79930              0         10           9.468977e-01
58       11           MOUSE       8.99870              0        7.5           2.556580e+00
59       11           MOUSE       2.06710              0        7.5           1.085647e+00
60       11             EYE       2.23330              1          5           1.162980e+00
62       11             EYE      35.83730              0          5           3.938489e+00
63       11             EYE       7.22880              1          5           2.337573e+00
64       11             EYE       1.76920              1          5           9.300275e-01
65       11             EYE       1.63240              1          5           8.495513e-01
66       11             EYE       0.86840              1          5           2.183972e-01
67       11             EYE       0.79820              1          5           1.341039e-01
68       11             EYE       1.62960              1          5           8.478346e-01
69       11             EYE      18.80070              0          5           3.293394e+00
70       11             EYE       4.50570              0        7.5           1.864843e+00
71       11             EYE      13.76320              0        7.5           2.981498e+00
72       11             EYE      42.33150              1         10           4.105031e+00
73       11             EYE       8.16790              0         10           2.459712e+00
74       11             EYE      26.63080              1         10           3.641568e+00
75       11             EYE       3.93320              0         10           1.728953e+00
76       12 WITHCUSTOMCALIB       5.86650              0          5           2.128758e+00
78       12 WITHCUSTOMCALIB       2.13560              0          5           1.118248e+00
79       12 WITHCUSTOMCALIB      28.26200              0          5           3.701018e+00
80       12 WITHCUSTOMCALIB      18.83410              0         10           3.295169e+00
81       12 WITHCUSTOMCALIB      26.60140              0         10           3.640464e+00
82       12 WITHCUSTOMCALIB      25.96550              0        7.5           3.616269e+00
83       12 WITHCUSTOMCALIB       1.02920              1        7.5           3.882818e-01
84       12 WITHCUSTOMCALIB       5.17070              0        7.5           2.002508e+00
85       12           MOUSE       1.73610              0         10           9.111412e-01
86       12           MOUSE       6.76160              0         10           2.270760e+00
87       12           MOUSE       1.86850              0         10           9.846360e-01
88       12           MOUSE       2.06670              0          5           1.085453e+00
89       12           MOUSE       1.50120              0          5           7.657648e-01
90       12           MOUSE       1.79870              0        7.5           9.465642e-01
91       12           MOUSE       1.93670              0        7.5           1.020485e+00
92       12             EYE       0.69800              1        7.5          -3.617622e-05
93       12             EYE       6.00290              0        7.5           2.151743e+00
94       12             EYE      48.66040              0        7.5           4.244366e+00
95       12             EYE      52.83510              0        7.5           4.326676e+00
96       12             EYE      38.39890              0         10           4.007529e+00
97       12             EYE      50.65980              0         10           4.284633e+00
98       12             EYE      20.64010              0          5           3.386736e+00
99       12             EYE       6.09510              0          5           2.166985e+00
100      13 WITHCUSTOMCALIB       4.10050              1         10           1.770609e+00
101      13 WITHCUSTOMCALIB      12.29920              1         10           2.869034e+00
102      13 WITHCUSTOMCALIB      15.46540              0         10           3.098105e+00
103      13 WITHCUSTOMCALIB       8.93250              1         10           2.549196e+00
104      13 WITHCUSTOMCALIB       4.23310              0        7.5           1.802435e+00
105      13 WITHCUSTOMCALIB       8.73410              0        7.5           2.526735e+00
106      13 WITHCUSTOMCALIB      35.80220              0          5           3.937509e+00
107      13 WITHCUSTOMCALIB       7.57180              0          5           2.383931e+00
108      13           MOUSE       9.93407              0         10           2.655470e+00
109      13           MOUSE      18.13700              0         10           3.257454e+00
110      13           MOUSE       3.16431              0         10           1.511435e+00
111      13           MOUSE       5.19893              0        7.5           2.007953e+00
112      13           MOUSE       2.63258              0        7.5           1.327464e+00
113      13           MOUSE       2.66805              0          5           1.340848e+00
114      13           MOUSE       1.93339              0          5           1.018775e+00
115      13             EYE       7.26500              0         10           2.342568e+00
116      13             EYE      20.56610              0         10           3.383144e+00
117      13             EYE      32.23450              0         10           3.832537e+00
118      13             EYE       9.46750              0         10           2.607365e+00
119      13             EYE      12.73170              0        7.5           2.903595e+00
120      13             EYE      15.16600              0        7.5           3.078556e+00
121      13             EYE      34.33020              0          5           3.895525e+00
123      13             EYE       7.40240              0          5           2.361304e+00
124      14 WITHCUSTOMCALIB      31.36750              1         10           3.805272e+00
125      14 WITHCUSTOMCALIB      14.80110              0         10           3.054202e+00
126      14 WITHCUSTOMCALIB       2.30300              0         10           1.193713e+00
127      14 WITHCUSTOMCALIB      39.53750              0         10           4.036750e+00
129      14 WITHCUSTOMCALIB       7.76910              1        7.5           2.409654e+00
130      14 WITHCUSTOMCALIB      28.49810              1          5           3.709337e+00
132      14 WITHCUSTOMCALIB      28.14200              1          5           3.696763e+00
133      14           MOUSE       5.33700              0        7.5           2.034164e+00
134      14           MOUSE       6.40200              0        7.5           2.216110e+00
135      14           MOUSE       3.02800              0        7.5           1.467402e+00
136      14           MOUSE       2.57200              0         10           1.304184e+00
137      14           MOUSE       2.52900              0         10           1.287324e+00
138      14           MOUSE       4.06900              0          5           1.762897e+00
139      14           MOUSE       2.33200              0          5           1.206226e+00
140      14             EYE      17.27400              1         10           3.208702e+00
141      14             EYE      43.89700              1         10           4.141346e+00
143      14             EYE      55.33100              1        7.5           4.372833e+00
144      14             EYE      25.36400              0        7.5           3.592831e+00
145      14             EYE      16.39900              0          5           3.156720e+00
147      15 WITHCUSTOMCALIB       6.46940              0        7.5           2.226583e+00
148      15 WITHCUSTOMCALIB      15.43120              1        7.5           3.095891e+00
149      15 WITHCUSTOMCALIB       9.83040              1        7.5           2.644980e+00
150      15 WITHCUSTOMCALIB      10.20530              1         10           2.682407e+00
151      15 WITHCUSTOMCALIB      11.63250              0         10           2.813303e+00
152      15 WITHCUSTOMCALIB      12.66420              1          5           2.898279e+00
153      15 WITHCUSTOMCALIB       6.93400              0          5           2.295937e+00
154      15           MOUSE       2.56780              0         10           1.302550e+00
155      15           MOUSE      14.06750              0         10           3.003367e+00
156      15           MOUSE      22.86450              0         10           3.489085e+00
157      15           MOUSE       2.83620              0          5           1.401965e+00
158      15           MOUSE       2.76660              0          5           1.377119e+00
159      15           MOUSE       5.66830              0        7.5           2.094389e+00
160      15           MOUSE       6.20100              0        7.5           2.184211e+00
161      15             EYE      23.83220              0        7.5           3.530538e+00
162      15             EYE      54.16580              1        7.5           4.351550e+00
163      15             EYE      21.72890              1        7.5           3.438143e+00
164      15             EYE       2.37080              0          5           1.222727e+00
165      15             EYE      20.46730              1          5           3.378328e+00
166      15             EYE      10.33030              0         10           2.694581e+00
167      15             EYE      34.09890              0         10           3.888765e+00
168      16 WITHCUSTOMCALIB      21.76850              1        7.5           3.439964e+00
169      16 WITHCUSTOMCALIB      23.70130              1        7.5           3.525030e+00
170      16 WITHCUSTOMCALIB       2.16810              0        7.5           1.133351e+00
171      16 WITHCUSTOMCALIB      12.76340              1          5           2.906082e+00
172      16 WITHCUSTOMCALIB       1.26820              0          5           5.970986e-01
173      16 WITHCUSTOMCALIB       8.49820              0          5           2.499354e+00
174      16 WITHCUSTOMCALIB      26.86460              1         10           3.650309e+00
175      16 WITHCUSTOMCALIB       8.20560              0         10           2.464317e+00
176      16           MOUSE       4.43390              0         10           1.848780e+00
177      16           MOUSE      14.50820              0         10           3.034214e+00
 [ reached getOption("max.print") -- omitted 213 rows ]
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
  Subject       Condition SelectionTime SelectionError CorrectedSelectionTime
1        1 WITHCUSTOMCALIB     20.154717              0               3.271930
2        1           MOUSE      6.908514              0               2.177902
3        1             EYE     19.961900              0               3.271519
4       10 WITHCUSTOMCALIB     14.725213              1               2.744837
5       10           MOUSE      8.051857              0               2.289330
6       10             EYE     11.919960              1               2.613043
7       11 WITHCUSTOMCALIB     20.307337              1               3.220111
8       11           MOUSE      5.019171              0               1.647538
9       11             EYE     11.342013              9               2.032931
10      12 WITHCUSTOMCALIB     14.233125              1               2.486339
11      12           MOUSE      2.524214              0               1.140686
12      12             EYE     27.998788              1               3.071079
13      13 WITHCUSTOMCALIB     12.142350              3               2.617194
14      13           MOUSE      6.238333              0               1.874200
15      13             EYE     17.395425              0               3.050574
16      14 WITHCUSTOMCALIB     21.774043              4               3.129384
17      14           MOUSE      3.752714              0               1.611187
18      14             EYE     31.653000              3               3.694487
19      15 WITHCUSTOMCALIB     10.452429              4               2.665340
20      15           MOUSE      8.138843              0               2.121812
21      15             EYE     23.856314              3               3.214948
22      16 WITHCUSTOMCALIB     13.154737              4               2.526938
23      16           MOUSE      5.652843              0               1.900896
24      16             EYE     16.400129              2               2.709555
25      17 WITHCUSTOMCALIB     15.220275              2               2.492316
26      17           MOUSE      2.547829              0               1.250885
27      17             EYE     24.206000              0               3.174728
28      18 WITHCUSTOMCALIB      9.119343              0               2.243012
29      18           MOUSE      6.433256              0               1.814248
30      18             EYE     22.956786              0               3.342784
31       3 WITHCUSTOMCALIB      9.088333              0               2.338212
32       3           MOUSE      9.595571              0               2.269067
33       3             EYE     24.070750              1               3.179849
34       4 WITHCUSTOMCALIB     10.709885              6               2.179101
35       4           MOUSE      3.843129              0               1.601708
36       4             EYE     17.529400              3               2.559812
37       6 WITHCUSTOMCALIB     25.583900              2               3.300988
38       6           MOUSE      7.361886              0               2.226507
39       6             EYE     29.490414              1               3.511774
40       7 WITHCUSTOMCALIB     11.344478              2               2.656651
41       7           MOUSE      2.425400              1               1.219073
42       7             EYE     24.366271              3               3.218607
43       8 WITHCUSTOMCALIB     27.094714              5               3.352907
44       8           MOUSE     13.329223              0               2.309252
45       8             EYE     32.965067              2               3.830627
46       9 WITHCUSTOMCALIB      8.238664             20               1.755537
47       9           MOUSE      5.395857              0               1.923915
48       9             EYE     14.882786              6               2.379002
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







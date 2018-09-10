

```python
import os
files = []
for root, _, fnames in os.walk("No Videos"):
    files.extend([os.path.join(root, filename) for filename in fnames if filename.endswith('.csv')])
```


```python
%%capture
import pandas as pd
df = pd.DataFrame()
list_ = []
for f in files:
    fpd = pd.read_csv(f,index_col=None, header=0)
    fpd.participantId = os.path.dirname(f).split('/')[-1]
    list_.append(fpd)
frame = pd.concat(list_)
```


```
frame.head()
```




<div>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>participantId</th>
      <th>condition</th>
      <th>timeSinceStartup</th>
      <th>correctNodeHit</th>
      <th>keypressed</th>
      <th>calibrationData</th>
      <th>bubbleSize</th>
      <th>numberNodes</th>
      <th>targetNode</th>
      <th>currentSelectedNode</th>
      <th>currentState</th>
      <th>correctedEyeX</th>
      <th>correctedEyeY</th>
      <th>rawEyeX</th>
      <th>rawEyeY</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1</td>
      <td>NaN</td>
      <td>3.825378</td>
      <td>NaN</td>
      <td>HAPRING_TIP</td>
      <td>noCalibrationDataSet</td>
      <td>NaN</td>
      <td>0.0</td>
      <td>NaN</td>
      <td>-1.0</td>
      <td>Introduction</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>960.0</td>
      <td>540.0</td>
    </tr>
    <tr>
      <th>1</th>
      <td>1</td>
      <td>NaN</td>
      <td>7.018346</td>
      <td>NaN</td>
      <td>HAPRING_TIP</td>
      <td>noCalibrationDataSet</td>
      <td>NaN</td>
      <td>0.0</td>
      <td>NaN</td>
      <td>-1.0</td>
      <td>Introduction</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>960.0</td>
      <td>540.0</td>
    </tr>
    <tr>
      <th>2</th>
      <td>1</td>
      <td>NaN</td>
      <td>7.033599</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>noCalibrationDataSet</td>
      <td>NaN</td>
      <td>0.0</td>
      <td>NaN</td>
      <td>-1.0</td>
      <td>Introduction</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>960.0</td>
      <td>540.0</td>
    </tr>
    <tr>
      <th>3</th>
      <td>1</td>
      <td>NaN</td>
      <td>7.034281</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>noCalibrationDataSet</td>
      <td>NaN</td>
      <td>0.0</td>
      <td>NaN</td>
      <td>-1.0</td>
      <td>Introduction</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>960.0</td>
      <td>540.0</td>
    </tr>
    <tr>
      <th>4</th>
      <td>1</td>
      <td>NaN</td>
      <td>7.036498</td>
      <td>NaN</td>
      <td>NaN</td>
      <td>noCalibrationDataSet</td>
      <td>NaN</td>
      <td>0.0</td>
      <td>NaN</td>
      <td>-1.0</td>
      <td>Introduction</td>
      <td>0.0</td>
      <td>0.0</td>
      <td>960.0</td>
      <td>540.0</td>
    </tr>
  </tbody>
</table>
</div>




```
frame.condition.unique()
```




    array([nan, 'WITHCUSTOMCALIB', 'MOUSE', 'EYE', 'noCalibrationDataSet'], dtype=object)




```python
import numpy as np
df  = pd.DataFrame(frame, columns=['participantId', 'condition','timeSinceStartup']).groupby(['participantId', 'condition'])

total_time_df = df.agg({'condition': 'first','timeSinceStartup': lambda x: max(x) - min(x)})
total_time_df = total_time_df[total_time_df.condition.isin(['WITHCUSTOMCALIB', 'MOUSE', 'EYE'])]
```


```python
import matplotlib.pyplot as plt
plt.style.use('ggplot')

pd.DataFrame.boxplot(total_time_df, by='condition')
plt.show()
```


![png](ahmed_explore_viz_files/ahmed_explore_viz_5_0.png)

# Test of bladder cancer

## Dataset
[Dataset](http://www.ihes.fr/~zinovyev/princmanif2006/) “Three types of bladder cancer” contains 40 instances with 3,036 attributes.
 
## Direct test
In this section we use our dataset with default dimensionality reduction. Times for different operation are presented in table below. Column “Time spent (s)” means time spent in original version.

_Table: Times for separate operations (DR means dimensionality reduction)_

Operation | Time spent (s) |
| --- | --- |
| Map initialisation | 0.034016 |
| drawMap | 0.334594 |
| Fitting map1 'stretch', 0.01, 'bend', 0.1 | 0.006926 |
| Fitting map2 'stretch', 0.01, 'bend', 1 | 0.049439 |
| Fitting map2 'stretch', 0, 'bend', 1 continuation | 0.005016 |
| Fitting map2 'stretch', 0, 'bend', 0.5 continuation | 0.003840 |
| Fitting map2 'stretch', 0, 'bend', 0.1 continuation | 0.006667 |
| Fitting map3 'stretch', 0.01, 'bend', 1 | 0.030187 |
| Fitting map3 'stretch', 0, 'bend', 1 continuation | 0.019047 |
| Fitting map3 'stretch', 0, 'bend', 0.5 continuation | 0.007038 |
| Fitting map3 'stretch', 0, 'bend', 0.1 continuation | 0.005631 |
| Fitting map4 'stretch', 0.01, 'bend', 1 | 0.043014 |
| Fitting map4 'stretch', 0, 'bend', 1 continuation | 0.007143 |
| Fitting map4 'stretch', 0, 'bend', 0.5 continuation | 0.007274 |
| Fitting map4 'stretch', 0, 'bend', 0.1 continuation | 0.007410 |
| Internal projection to nodes map 1 | 0.240064 |
| Internal projection to nodes map 2 | 0.312912 |
| Internal projection to edges map 1 | 0.115541 |
| Internal projection to edges map 2 | 0.196807 |
| Internal projection to faces map 1 | 0.118485 |
| Internal projection to faces map 2 | 0.255333 |

<img height=100 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc011.png"/>
<img height=100 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc012.png"/>

_Figure 1. Data points in the space of the first two PCs (left) and first three PCs (right)_

Result of the first strategy of map training is presented in Figure 2. This map is called map1.

<img height=100 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0211.png"/>
<img height=100 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0212.png"/>
<img height=100 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0213.png"/>
<img height=100 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0214.png"/>

_Figure 2. Fitting of ElMap without restart for (top down) with (left to right) 3D image, projection onto nodes, onto edges and onto faces; a – without training; b – 'stretch', 0.01, 'bend', 0.1; c – 'stretch', 0, 'bend', 0.1; d – 'stretch', 0, 'bend', 0.01; e – 'stretch', 0, 'bend', 0.2; f – 'stretch', 0, 'bend', 0.5_
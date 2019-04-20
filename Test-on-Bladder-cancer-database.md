# Test of bladder cancer database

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

<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc011.png"/>
<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc012.png"/>

_Figure 1. Data points in the space of the first two PCs (left) and first three PCs (right)_

Result of the first strategy of map training is presented in Figure 2. This map is called map1.

a<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0211.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0212.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0213.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0214.png"/>
<br>
b<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0221.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0222.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0223.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0224.png"/>
<br>
c<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0231.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0232.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0233.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0234.png"/>
<br>
d<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0241.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0242.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0243.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0244.png"/>
<br>
e<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0251.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0252.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0253.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0254.png"/>
<br>
f<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0261.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0262.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0263.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0264.png"/>

_Figure 2. Fitting of ElMap without restart for (top down) with (left to right) 3D image, projection onto nodes, onto edges and onto faces; a – without training; b – 'stretch', 0.01, 'bend', 0.1; c – 'stretch', 0, 'bend', 0.1; d – 'stretch', 0, 'bend', 0.01; e – 'stretch', 0, 'bend', 0.2; f – 'stretch', 0, 'bend', 0.5_

The next experiment is attempt to form map by other trajectory: originally we use stronger parameters and then will soften it. Results are presented in Figure 3. This map is called map 2.

a<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0311.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0312.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0313.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0314.png"/>
<br>
b<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0321.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0322.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0323.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0324.png"/>
<br>
c<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0331.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0332.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0333.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0334.png"/>
<br>
d<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0341.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0342.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0343.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0344.png"/>
<br>
e<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0351.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0352.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0353.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0354.png"/>

_Figure 3. Fitting of ElMap without restart for with (left to right) 3D image, projection onto nodes, onto edges and onto faces; a – without training; b – 'stretch', 0.01, 'bend', 1; c – 'stretch', 0, 'bend', 1; d – 'stretch', 0, 'bend', 0.5; e – 'stretch', 0, 'bend', 0.1_

The next experiment uses the same series of modules but with PQSQ L1 data attraction. This map is called map3.

a<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0411.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0412.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0413.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0414.png"/>
<br>
b<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0421.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0422.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0423.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0424.png"/>
<br>
c<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0431.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0432.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0433.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0434.png"/>
<br>
d<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0441.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0442.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0443.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0444.png"/>
<br>
e<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0451.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0452.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0453.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0454.png"/>

_Figure 4. Fitting of ElMap without restart for with (left to right) 3D image, projection onto nodes, onto edges and onto faces, data attraction defined as 'potential', @L1, 'Number_of_intervals', 5; a – without training; b – 'stretch', 0.01, 'bend', 1; c – 'stretch', 0, 'bend', 1; d – 'stretch', 0, 'bend', 0.5; e – 'stretch', 0, 'bend', 0.1_

The next experiment uses the same series of modules but with PQSQ L2 data attraction with trimming. This map is called map4.

a<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0511.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0512.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0513.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0514.png"/>
<br>
b<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0521.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0522.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0523.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0524.png"/>
<br>
c<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0531.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0532.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0533.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0534.png"/>
<br>
d<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0541.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0542.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0543.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0544.png"/>
<br>
e<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0551.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0552.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0553.png"/>
<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0554.png"/>

_Figure 5. Fitting of ElMap without restart for with (left to right) 3D image, projection onto nodes, onto edges and onto faces, data attraction defined as 'potential', @L2, 'Number_of_intervals', 2, 'intshrinkage', 0.75; a – without training; b – 'stretch', 0.01, 'bend', 1; c – 'stretch', 0, 'bend', 1; d – 'stretch', 0, 'bend', 0.5; e – 'stretch', 0, 'bend', 0.1_

## Comparison of four maps
The finale state of four formed maps are presented in table below. All four maps show three groups of points and one outlier in magenta. Maps 1, 2 and 4 show the two groups of points in blue. Maps 1, 2 and 3 shows two groups in green.
Maps 2, 3 and 4 completely separate blue and green (there is no node with two points of different types which are associated with this node).


Table: Comparison of four maps
| Map | 3D | Projection onto nodes
| --- | --- | --- |
| Map 1 | <img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0263.png"/>
 | <img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0264.png"/> |
| Map 2 | <img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0353.png"/>
 | <img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0354.png"/> |
| Map 3 | <img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0453.png"/>
 | <img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0454.png"/> |
| Map 4 | <img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0553.png"/>
 | <img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/blc0554.png"/> |


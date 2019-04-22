# Test on Healthy tissues database

## Dataset
Dataset [Healthy tissues](http://www.ihes.fr/~zinovyev/princmanif2006/) contains 102 instances with 10,387 attributes.

There are 35 classes defined in database. Several classes have one or two instances. All such classes were united into group ‘other’. As a result we have 19 individual classes and 1 combined class (see table below).

Table: Class definition

| Tissue | Number | Icon |  | Tissue | Number | Icon |
| --- | --- | --- | --- | --- | --- | --- |
| BRAIN | 2 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico1.png"/> | | BLADDER | 1 |  <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico20.png"/> |
| ADRENAL | 3 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico2.png"/> | | BREAST | 1 |  |
| BOWEL | 4 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico3.png"/> | | BUFFYCOAT | 1 |  |
| COLON | 5 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico4.png"/> | | CERVIX | 1 |  |
| ESOPHAGUS | 6 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico5.png"/> | | DIAPHRAGM | 1 |  |
| FALLOPIAN | 7 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico6.png"/> | | EPIDIDYMUS | 1 |  |
| HEART | 8 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico7.png"/> | | GALLBLADDER | 1 |  |
| KIDNEY | 9 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico8.png"/> | | MUSCLE | 1 |  |
| LIVER | 10 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico9.png"/> | | PANCREAS | 1 |  |
| LUNG | 11 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico10.png"/> | | PARATHYROID | 1 |  |
| LYMPHNODE | 12 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico11.png"/> | | PERICARDIUM | 1 |  |
| OVARY | 13 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico12.png"/> | | SEMINAL | 1 |  |
| PROSTATE | 14 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico13.png"/> | | TESTES | 1 |  |
| SALIVARY | 15 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico14.png"/> | | THYMUS | 1 |  |
| SPLEEN | 16 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico15.png"/> | | UTERINE | 1 |  |
| STOCMACH | 17 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico16.png"/> | | VAGINA | 1 |  |
| THYROID | 18 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico17.png"/> | |  |  |  |
| TONSIL | 19 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico18.png"/>  |  |  |  |
| UTERUS | 20 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico19.png"/> |  |  |  |

## Feature/record removing
Unfortunately database contains missing values. To resolve this problem we decide to use procedure of record/features removing with following algorithm:
1. For each record calculate fraction of missed values.

1. For each attribute calculate fraction of missed values.

1. Select record with maximal fraction of missed values r.

1. Select feature with maximal fraction of missed values f.

1. If we have only one feature with missed values then remove this feature. Stop.

1. If we have only one record with missed values then remove this record. Stop.

1. If f>r then remove feature.

1. If r>f then remove record.

At the beginning we have missed values in all records and in 10,1090 features among 10,387. There is record with 33.3% of missed values and attribute with 24.5% of missed values.

After de-gapping (usage of degup function from the [Data imputation repository](https://github.com/Mirkes/DataImputation)) database we have 66 instances and 1,570 attributes. These means that proposed algorithm is not very appropriate for data cleaning because we lost too many data.

Classes for ‘cleaned’ database are presented in table below.

Table: Class definition for degapped database

| Tissue | Number | Icon |  | Tissue | Tissue | Number | Icon |
| --- | --- | --- | --- | --- | --- | --- | --- |
| ADRENAL | 9 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico10.png"/> | | BLADDER |  | 1 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico20.png"/> |
| BRAIN | 2 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico1.png"/> | | BOWEL | MUSCLE | 1 |  |
| ESOPHAGUS | 4 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico7.png"/> | | BREAST | PARATHYROID  | 1 |  |
| FALLOPIAN | 7 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico11.png"/> | | CERVIX | SPLEEN | 1 |   |
| LUNG  | 5 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico5.png"/> | | COLON | STOCMACH | 1 |   |
| PROSTATE | 6 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico6.png"/> | | DIAPHRAGM | TESTES | 1 |   |
| SALIVARY | 3 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico2.png"/> | | HEART | THYMUS | 1 |  |
| THYROID | 8 | <img src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ico9.png"/> | | KIDNEY | TONSIL | 1 |   |
| | | | | LIVER | UTERINE | 1 |   |
| | | | | LYMPHNODE | UTERUS | 1 |   |

a
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0111.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0112.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0113.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0114.png"/>
<br>b
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0121.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0122.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0123.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0124.png"/>
<br>c
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0131.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0132.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0133.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0134.png"/>
<br>d
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0141.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0142.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0143.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0144.png"/>
<br>e
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0151.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0152.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0153.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0154.png"/>
<br>f
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0161.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0162.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0163.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0164.png"/>

_Figure 1. Fitting of ElMap without restart for (top down) with (left to right) 3D image, projection onto nodes, onto edges and onto faces; a – without training; b – 'stretch', 0.01, 'bend', 0.1; c – 'stretch', 0, 'bend', 0.1; d – 'stretch', 0, 'bend', 0.01; e – 'stretch', 0, 'bend', 0.2; f – 'stretch', 0, 'bend', 0.5_

a
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0211.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0212.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0213.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0214.png"/>
<br>b
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0221.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0222.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0223.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0224.png"/>
<br>c
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0231.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0232.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0233.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0234.png"/>
<br>d
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0241.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0242.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0243.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0244.png"/>
<br>e
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0251.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0252.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0253.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0254.png"/>

_Figure 2. Fitting of ElMap without restart for with (left to right) 3D image, projection onto nodes, onto edges and onto faces; a – without training; b – 'stretch', 0.01, 'bend', 1; c – 'stretch', 0, 'bend', 1; d – 'stretch', 0, 'bend', 0.5; e – 'stretch', 0, 'bend', 0.1_

Spend time is presented in the table below

Table: Times for separate operations 

| Operation | Time map 1 | Time map 2 |
| --- | --- | --- |
| Initialisation | 0.0204 | 0.0164
| Learning b | 0.0112 | 0.0149
| Learning c | 0.0108 | 0.0131
| Learning d | 0.0062 | 0.0096
| Learning e | 0.0072 | 0.0088
| Learning f | 0.0082	 

Final maps of two approaches are more or less the same:

<img height=250 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht031.png"/>
<img height=250 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht032.png"/>
<img height=250 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht033.png"/>
<img height=250 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht034.png"/>

_Figure 3. Final maps: map 1 (left) and map 2 (right)_

## Data repairing 
There are many methods of data imputation and data repairing. In this case we use restricted SVD method ([Data imputation repository](https://github.com/Mirkes/DataImputation)) with intervals defined as three standard deviation out of mean. Fraction of missing values is 8.51%. Data completing time is 332.929 sec (5.5 min).

Time spent for two different maps is presented in the table below.

Table: Times for separate operations 

| Operation | Time map 1 | Time map 2 |
| --- | --- | --- |
| Initialisation | 0.2600 | 0.2207
| Learning b | 0.0878 | 0.0424
| Learning c | 0.0596 | 0.0500
| Learning d | 0.0354 | 0.0330
| Learning e | 0.0268 | 0.0349
| Learning f | 0.0406

a
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0411.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0412.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0413.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0414.png"/>
<br>b
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0421.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0422.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0423.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0424.png"/>
<br>c
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0431.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0432.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0433.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0434.png"/>
<br>d
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0441.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0442.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0443.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0444.png"/>
<br>e
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0451.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0452.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0453.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0454.png"/>
<br>f
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0461.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0462.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0463.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0464.png"/>

_Figure 4. Fitting of ElMap without restart for (top down) with (left to right) 3D image, projection onto nodes, onto edges and onto faces; a – without training; b – 'stretch', 0.01, 'bend', 0.1; c – 'stretch', 0, 'bend', 0.1; d – 'stretch', 0, 'bend', 0.01; e – 'stretch', 0, 'bend', 0.2; f – 'stretch', 0, 'bend', 0.5_

a
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0511.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0512.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0513.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0514.png"/>
<br>b
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0521.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0522.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0523.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0524.png"/>
<br>c
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0531.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0532.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0533.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0534.png"/>
<br>d
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0541.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0542.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0543.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0544.png"/>
<br>e
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0551.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0552.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0553.png"/>
<img height=125 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht0554.png"/>

_Figure 5. Fitting of ElMap without restart for with (left to right) 3D image, projection onto nodes, onto edges and onto faces; a – without training; b – 'stretch', 0.01, 'bend', 1; c – 'stretch', 0, 'bend', 1; d – 'stretch', 0, 'bend', 0.5; e – 'stretch', 0, 'bend', 0.1_

Final maps of two approaches are very different:

<img height=250 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht061.png"/>
<img height=250 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht062.png"/>
<img height=250 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht063.png"/>
<img height=250 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht064.png"/>

_Figure 6. Final maps: map 1 (left) and map 2 (right)_

## Comparison of two approaches

Two final maps for two approaches are presented in Figure 7. As we can see maps are very different and the second approach provide essentially richer figure.

<img height=250 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht071.png"/>
<img height=250 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht072.png"/>
<img height=250 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht073.png"/>
<img height=250 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/ht074.png"/>

_Figure 7. Final maps for two approaches_
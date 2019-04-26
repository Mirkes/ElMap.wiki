## Contents
<b>[Introduction](#L1)<br>
<b>[Map geometry](#L2)<br>
<b>[Projection data points onto map](#L3)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Projection of data points to node](#L31)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Projection of data onto nearest edge](#L32)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Projection of data onto nearest face](#L33)<br>
<b>[Fraction of variance unexplained](#L4)<br>
<b>[Map extrapolation](#L5)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Extension for OneDMap](#L51)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Extension for rect2DMap](#L52)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Extension for tri2DMap](#L53)<br>
<b>[EM (Elastic map)](#L6)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Elastic energy](#L61)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Weighted version](#L62)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;&lambda; and &mu; choice](#L63)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;PQSQR for data approximation term](#L64)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Weighted PQSQ version](#L65)<br>
<b>[Maps colouring](#L7)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Grid of colouring](#L71)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Function defined in nodes and in arbitrary points](#L72)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Function defined in data points](#L73)<br>
<b>[Tests](#L8)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Two arcs](#L8)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Two arcs with x and y shift](#L82)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Fragment of sphere](#L83)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Two fragments of sphere](#L84)<br>
<b>[Appendix A. Formulas derivation](#L9)<br>
<b>[Appendix B. Examples of map descriptions](#L10)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;OneDMap](#L101)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;rect2DMap](#L102)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;tri2DMap](#L103)<br>
<b>[References](#L11)<br>

## <a name="L1">Introduction
Elastic map is special techniques for the data visualisation and search of nonlinear low dimensional manifolds (dimensionality reduction). Previous version of Elastic maps was developed in 2000 and was widely used in many areas \[[1](#R1), [2](#R2), [3](#R3), [4](#R4), [5](#R5)\].

Presented package ElMap is developed to form nonlinear manifolds by Elastic Map (EM). This document contains theoretical description, user guide and technical description.

Examples of elastic map colouring are presented in [Colouring ](./Home)

Examples of package usage are presented in the three auxiliary pages / documents
* [Test of bladder cancer ](./Test-on-Bladder-cancer-database)/[Test of bladder cancer.docx](https://github.com/Mirkes/ElMap/blob/master/doc/Test%20of%20bladder%20cancer.docx)
* [Test of breast cancer](./Test-on-Breast-cancer-database) /[Test of breast cancer.docx](https://github.com/Mirkes/ElMap/blob/master/doc/Test%20of%20breast%20cancer.docx)
* [Test of healthy tissues database](./Test-on-healthy-tissues-database) / [Test of healthy tissues.docx](https://github.com/Mirkes/ElMap/blob/master/doc/Test%20of%20healthy%20tissues.docx)

Additional information for data imputation is presented in [Data Imputation repository](https://github.com/Mirkes/DataImputation/blob/master/doc/Data%20imputation%20for%20visualisation.docx).

## <a name="L2">Map geometry
Package developed for 1D and 2D maps. It is possible to use maps with more than two dimensions but this functionality is not basic. This class is basic class of package because EM are the techniques to fit map for data only.

There is only one type of 1D maps: piecewise linear (Figure 1a).

<img height=50 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig1a.png"/>

It is possible to construct many different 2D maps. ElMap includes two standard 2D maps: rectangular (Figure 1b)

<img height=250 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig1b.png"/>

and triangular (Figure 1c). 

<img height=250 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig1c.png"/>

_Figure 1. Standard map geometry: a) 1D map, b) rectangular 2D map and c) triangular 2D map. Brown segments corresponds to example of ribs._

Package also contains possibility to add user implemented map with arbitrary structure. Detailed description of three standard maps are presented in [Appendix B. Examples of map descriptions](#L10) 

There are three standard descendants of MapGeometry class: 
	OneDMap is one dimensional map (Figure 1a);
	rect2DMap is two dimensional map with rectangular grid (Figure 1b);
	tri2DMap is two dimensional map with triangular grid (Figure 1c).

Next fragment of this section contains technical description of MapGeometry class.

Each map must be descendant of MapGeometry class and must include following property:

**Dimension** is number of internal coordinates: internal map dimension.

**Internal coordinates** is the array of coordinates for each node in the map defined coordinates. For example, for 1D map there is only one coordinate for each node: leftmost node has coordinate one, the next node has coordinate two and so on. For rectangular 2D map left bottom node has coordinates (1,1), the next node in the bottom line has coordinates (2,1), the node in the leftmost column and in the first line above bottom one has coordinates (1,2), the node in the intersection of ith row from the bottom and jth column from the left has coordinates (i,j). For triangular 2D map the nodes in the bottom row have coordinates (1,0),(2,0),…; nodes in the line above the top have coordinates <img height=45 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form001.png"/>
 nodes in the next rows have coordinates <img height=45 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form002.png"/>.

**Mapped coordinates** is the array of coordinates of nodes in the data space. These coordinates are initially defined by initializing procedure and then adjusted by the map fitting. Procedure of map fitting is external with respect to the map and can be provided by EM fitting process.

**Links** is the set of map edges and completely defined by the map geometry. Each edge is the fragment of straight line which connect the nearest nodes in the Figure 1: 4 edges in the sub figure a, 112 edges in the sub figure b and 111 edges in the sub figure c.

**Ribs** is array of three adjacent nodes which are belonged to one straight line in the internal coordinates. For one dimension map rib is set of two adjacent edges. For rectangular two dimension map it is pair of horizontal adjacent edges or vertical adjacent edges. For triangular two dimension map there are three directions of ribs. Examples of ribs are presented in Figure 1 by red segments.

**Disp** is dispersion measure for PQSQ approach \[[6](#R6)\]. To calculate disp we have to calculate distance from each data point to the nearest initial node and then take maximum of these distances.

**Preproc** is true if data were preprocessed.

**Means** can be empty if **preproc** is false and contains mean of data otherwise.

**PCs** can be empty if **preproc** is false and contains set of PCs otherwise.

Each map must provide following methods.

Constructor is method to create map. Constructor creates arrays of nodes, edges and ribs and defines internal coordinates of nodes. Name of constructor is map dependent. Constructor’s input arguments are map dependent too.

**Init** is the method of map initialization. This method perform required data preprocessing (see methods **preprocessData** and **preprocessDataInit**). This method defines an initial mapped coordinates. In accordance of results of paper [7] three methods have to be implemented by each map: random initialization, random selection and principal component initialization. Input arguments of this method are set of data points and type of initialization. Default version of this method is implemented in the MapGeometry class.

**Project** is the method to calculate projection of data point (points) into map. There are d+1 types of projection for d dimensional map: 0 means projection into nearest node of map, 1 means projection onto nearest edge of map, 2 means projection onto nearest face of map. Projection can be calculated in the internal or mapped coordinates. There are three input arguments for this method: set of point to project, type of projection (integer number) and coordinates space for projection: ‘internal’ or ‘mapped’. **MapGeometry** class implements this method for the types 0, 1 and 2. Main functionality of this method is implemented in the function **ProjectPrim**.

**getFaces** is optional method. It must be implemented by **MapGeometry** descendant for projection onto faces. Each face is the set of three nodes. This method cannot be implemented for one dimensional map.

**extendPrim** is primitive method to extrapolate map to reduce border effect. This method is used by extend method of **MapGeometry** class and is map specific.

**getBorder** is method to form list of border nodes. This function is map specific.

Following methods is provided by the **MapGeometry** class:

**getDimension** is method to get map dimension.

**getInternalCoordinates** is method to access the internal coordinates of map.

**getMappedCoordinates** is method to access the mapped coordinates of map.

**getLinks** is method to access edges of map.

**getRibs** is method to access ribs of map.

**preprocessDataInit** is the method to preprocess data. User can specify number of the first principal components to use. Otherwise, if number of data points is less than dimension of data space, then the first number of points minus one principal components are used to preprocess data. Principal components are calculated ones in this method. 

**preprocessData** performs data preprocessing if **preprocessDataInit** method created nonempty preprocessing. 
getDisp is method to access disp field of map.

**deprocessData** performs operation inverse with respect to **preprocessData**.

**associate** is method to find nearest node for each data point. This method returns the number of nearest node and squared distance to it.

**borderCases** is method to calculate fraction of data points which are projected into border nodes (see “Map extrapolation”).

**extend** is method to extrapolate maps without training. This method used extendPrim method of descendant.

**FVU** is method to calculate Fraction of variance unexplained.

**putMapped** is method to put fitted mapped coordinates to the map.



## <a name="L3">Projection data points onto map
For each map we can consider several types of projections: projection into nearest node, projection onto nearest edge or face. In this section all formulas which are necessary for projection calculation are derived.

### <a name="L31">Projection of data points to node
It is the simplest type of projection. Method calculates distances from each data points to each map node and selects the node with least distance for each data point. Examples of visualization of this type of projection are presented in Figure 2. Number of points which are projected to the same node is presented by size of circle.

<img height=550 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig2.png"/>

_Figure 2. Examples of data points projection to the nearest node: top row contains graphs in the original space and bottom row contains corresponding graphs in the internal coordinates; left column presents the one dimensional map, central column presents rectangular 2D map and right column presents the triangular 2D map._

### <a name="L32">Projection of data onto nearest edge
It is important to stress that globally nearest edge sometimes does not contain nearest node (see Figure 3). It is rare case. We consider the projection of point to globally nearest edge. Let us consider data point d and edge defined by two nodes _x<sub>0</sub>,x<sub>1</sub>_. Mapped coordinates of these nodes we denote _y<sub>0</sub>,y<sub>1</sub>_. See Figure 4 for calculation illustration. Projection to line which contain the edge (_y<sub>0</sub>,y<sub>1</sub>_) can be written as convex combination of the nodes which define this edge:

(1)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_d'=ay<sub>0</sub>+(1-a)y<sub>1</sub>_.

<img height=100 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig3.png"/>

_Figure 3_

<img height=100 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig4.png"/>

_Figure 4_

Interior of the edge is defined by inequality 0&le;_a_&le;1. Let us find projection of arbitrary point _d_:

<img height=70 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form003.png"/>

In the projection point this distance is minimal. To find parameter a we have to differentiate squared distance with respect to a and equal derivative to zero:

(2)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img height=250 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form004.png"/>

where (∙,∙) is the scalar or dot product of two vectors.

We are interested in the internal points only. Case where a<0 corresponds to Figure 4b and case where a>1 corresponds to Figure 4c. It means that we have to adjust calculated parameter:

(3)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_a<sub>n</sub>_=max⁡(0,min⁡(1,_a_)).

To calculate distance we can use formula

(4)&nbsp;&nbsp;&nbsp;&nbsp;dist<sup>2</sup>_(d,d')=(d-y<sub>1</sub>,d-y<sub>1</sub> )+(a<sub>n</sub><sup>2</sup>-2aa<sub>n</sub>)(y<sub>0</sub>-y<sub>1</sub>,y<sub>0</sub>-y<sub>1</sub>)_.

The general algorithm is:
1. Calculate parameters of projections by formula (2).

1. Calculate adjusted parameter by formula (3)

1. Calculate distances by formula (4). Select the nearest edge and calculate coordinates of projection onto nearest edge by formula (1).

Examples of projection of data points into nearest edge are presented in figure 5

<img height=550 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig5.png"/>

_Figure 5. Examples of data point projection to the nearest node: top row contains graphs in the original space and bottom row contains corresponding graphs in the internal coordinates; left column presents the one dimensional map, central column presents rectangular 2D map and right column presents the triangular 2D map._

### <a name="L33">Projection of data onto nearest face
Projection onto nearest face is not defined for all map geometries. To use this option used map geometry must implement method getFaces. Two of three standard map geometries are implemented it. For tri2DMap each triangle is a face. For rect2DMap faces are presented in the Figure 6.

| <img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig6.png"/> | <img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig7.png"/> |
| --- | --- |
|_ Figure 6. Faces for the rectangular 2D map._ | _Figure 7. Baricentric coordinates in triangle._ |

Let us implement barycentric coordinates (see Figure 7). We need to find the point _d'_ in the triangle _y<sub>0</sub>,y<sub>1</sub>,y<sub>2</sub>_ which is nearest to the point d. Barycentric coordinates of point _d'_ are (a<sub>0</sub>,a<sub>1</sub>,a<sub>2</sub> ):

_d'=a<sub>0</sub>y<sub>0</sub>+a<sub>1</sub>y<sub>1</sub>+a<sub>2</sub>y<sub>2</sub>_.

For barycentric coordinates there is restriction

_a<sub>0</sub>+a<sub>1</sub>+a<sub>2</sub>_=1.

Squared distance between points _d_ and _d'_ is:

<img height=70 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form005.png"/>

To find the required values of _(a<sub>0</sub>, a<sub>1</sub>, a<sub>2</sub>)_ we need to find the minimum of squared distance. To do it differentiate squared distance with respect to _a<sub>0</sub>_ and _a<sub>1</sub>_:

<img height=250 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form006.png"/>

We can rewrite these equations as

<img height=130 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form007.png"/>

By using the dot product we can rewrite the last equations as

<img height=45 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form008.png"/>

We apply Cramer formula to solve this system of linear equations:

<img height=100 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form009.png"/>


Barycentric coordinates system allows us to recognise cases when projection point is located out of face but cannot help us to improve this situation. It means that we have to calculate projection onto face plane and onto each edge by usage the formula (2) for each edge. Let us denote 

_y<sub>20</sub>=y<sub>2</sub>-y<sub>0</sub>, y<sub>21</sub>=y<sub>2</sub>-y<sub>1</sub>, y<sub>10</sub>=y<sub>1</sub>-y<sub>0</sub>_.

In this case we can write the coefficients for projections for each edge as

<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form010.png"/>

Coefficients of projection onto face can be rewritten as

<img height=100 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form011.png"/>

After calculation the values (5) – (9) we calculate normalized values

<img height=80 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form012.png"/>

and

<img height=100 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form013.png"/>

Now we can calculate the distance:

<img height=50 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form014.png"/>

Examples of data points’ projection onto nearest face are presented in Figure 8.

<img height=550 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig8.png"/>

_Figure 8. Examples of data points’ projection to the nearest face: top row contains graphs in the original space and bottom row contains corresponding graphs in the internal coordinates; left column presents the rectangular 2D map and right column presents the triangular 2D map._

## <a name="L4">Fraction of variance unexplained
Fraction of Variance Unexplained (FVU) [8] is usually considered as measure of goodness of fit for specified statistical model. The less FVU means the better model. In this package FVU is unexplained variance divided by ‘zero model’ variance. This measure is closely related with coefficient of determination R<sup>2</sup> [8]. This measure usually applied to models with one dependent variable. In our case we consider multidimensional data and variance is not a scalar value. For such cases the sum of variances is widely used. Let us consider the n dimensional data space. If we consider each coordinate as random variable then for i'th coordinate we have

<img height=70 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form015.png"/>

where N is number of data points. The full variance is 

<img height=70 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form016.png"/>

We can see that (14) defines variance as average squared distance between data points and mean point which is considered as zero model. We generalize (14) for arbitrary model _m_ as

<img height=70 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form017.png"/>

where _d<sub>j</sub><sup>m</sup>_ is the approximation of point _d<sub>j</sub>_ by the model _m_. FVU can be calculated as

<img height=80 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form018.png"/>

There are several values of FVU can be considered for EM and SOM: this value is depends from the type of used projection (see “[Projection data points onto map](#L3)”). It is preferable to consider projection onto face for two dimensional maps and onto edges for one dimensional map. However, possibility to project onto face is optional and part of map geometries does not provide it. As a result we consider projection onto edges as default method for FVU calculation.

Important notion: it is necessary to stress that FVU is not the function which is minimized during the map fitness for EM.

## <a name="L5">Map extrapolation
Most mapping techniques, includes Elastic maps, have many border points (see, for example, [Figure 24](#fig24) and [Figure 25](#fig25)). This effect is result of map fitting procedures. The simplest way to resolve this problem is to add one or more map fragments outside the map. Examples of one layer extension for standard mars are presented in Figure 9.

<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig9.png"/>

_Figure 9. Extension of standard maps: black is old map, red shows added edges, and blue shows new border_

### <a name="L51">Extension for OneDMap
In this map we add two edges: at the beginning and at the end. Both edges are replicas of the first and last edges, correspondingly.

<img height=150 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig10.png"/>

_Figure 10. Extension of OneDMap(10) for EM(map, data, 'stretch', 0.01, 'bend', 0.1, 'potential', @LLog, 'Number_of_intervals', 5); left is original map and then each next (left to right and top to down) map have one more ribbon left and right_

<img width=1000 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig11.png"/>

_Figure 11. Extension of OneDMap for EM(map, data, 'stretch', 0.01, 'bend', 0.1, 'potential', @LLog, 'Number_of_intervals', 5); left is original map and then each next (left to right and top to down) map have one more ribbon left and right_

As we can see in the original map fraction of points at the border case is considerable but then decrease. Moreover the last extension can be considered as unnecessary.

### <a name="L52">Extension for rect2DMap
We train map by Elastic map with following arguments: EM(map, data, 'stretch', 0.001, 'bend', 0.1, 'potential', @LLog, 'Number_of_intervals', 5). This method produce not very good map but this map is appropriate to use extension.

<img width=1000 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig12.png"/>

_Figure 12. Extension of rect2DMap in 3D projection (left), in the internal coordinates with projection onto node (centre) and with projection onto edges (right)_

Fractions of border cases are presented in table below.

_Table: Fraction of border cases for example of rect2DMap_

| Number of extension | 0 | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- | --- |
| Fraction of border cases | 0.595 | 0.460 | 0.325 | 0.200 | 0.105 | 0.025 |

### <a name="L53">Extension for tri2DMap
We train map by Elastic map with following arguments: EM(map, data, 'stretch', 0.001, 'bend', 0.1, 'potential', @LLog, 'Number_of_intervals', 5). This method produce not very good map but this map is appropriate to use extension.

<img width=1000 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig13.png"/>

_Figure 13. Extensions of tri2DMap in 3D projection (left), in the internal coordinates with projection onto node (centre) and with projection onto edges (right)_

Fractions of border cases are presented in table below.

_Table: Fraction of border cases for example of tri2DMap_

| Number of extension | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Fraction of border cases | 0.69 | 0.62 | 0.58 | 0.50 | 0.42 | 0.36 | 0.29 | 0.22 | 0.14 | 0.10 | 0.08 | 0.04 |

It is very intrigue that for triangular map number of extension to provide the same fraction of border cases is significantly greater. This is effect of different extension rate in different directions: the first map in Figure 13 has 10 rows and 10 nodes in the bottom row but the last map has 32 rows and 21 nodes in the bottom row.

## <a name="L6">EM (Elastic map)
EM is function which fit parameters of elastic map. Elastic map is introduced in paper [1] and detailed description is contained in [2]. The main idea of this approach is to search map as solution of optimization problem.

### <a name="L61">Elastic energy
Let us have set of data points _d<sub>i</sub>, i=1,&hellip;,N_ in _D_ dimensional space and map which contains _K_ nodes _n<sub>i</sub>,i=1,&hellip;,K_ which connected by edges _e<sub>i</sub>=(e<sub>i0</sub>,e<sub>i1</sub>), i=1,&hellip;,E_, where _e<sub>ij</sub>_ are number of node. Edges form ribs _r<sub>i</sub>=(r<sub>i0</sub>,r<sub>i1</sub>,r<sub>i2</sub>), i=1,&hellip;,R,_ where _r<sub>ij</sub> are number of node.

Our goal is to find map which (i) accurately approximate data and (ii) is smooth. To formalize the first requirement we can consider projection of each data point into nearest node and require the minimization of sum of squared distances between data points and projection of data points:

<img height=70 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form019.png"/>

where _n(d)_ is the node which is nearest to point _d_.

To formalize the requirement for map to be ‘smooth’ we can penalize disturbance of smoothness. Let us use metaphor of elasticity: we have to forbid ‘big’ tension of edges and ‘big’ bending of ribs. For the first purpose we introduce stretching energy term:

<img height=70 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form020.png"/>

where &lambda;>0 is stretching modulo. To prevent the big bending we introduce bending energy term:

<img height=70 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form021.png"/>

where &mu;>0 is bending modulo. Combination of data approximation term (17), stretching term (18) and bending term (19) forms elastic energy of map:

_U=U<sub>d</sub>+U<sub>e</sub>+U<sub>r</sub>_.&nbsp;&nbsp;&nbsp;&nbsp;(20)

To find the best map we need to find minimum of function (20). Minimum of function (20) can be found by two step procedure

1. Association. Find the nearest nodes _n(d)_ for each point _d_ for fixed nodes.

2. Minimization. Minimize energy (20) for fixed set of _n(d)_.

These two steps are repeated several times until the set of _n(d)_ for two association steps become the same. It simple to prove that algorithm converges. The energy (20) is nonnegative. Let us consider the values of energy for two steps. Let us have value _V<sub>0</sub>_ and set of _n(d)_ after the association step. The following step is minimization of energy. It means that value _V<sub>1</sub>_ of energy after this step can be less or equal to _V<sub>0</sub>_. If _V<sub>1</sub>=V<sub>0</sub>_ then location of nodes does not change and set of new nearest nodes _n'(d)_ is the same. It means that algorithm converged. If _V<sub>1</sub><V<sub>0</sub>_ then part of new nearest nodes _n'(d)_ is different. Let us compare the energy value _V<sub>2</sub>_ after the finding of new set of nearest nodes _n'(d)_ with _V<sub>1</sub>_. Step of association of data points with nearest nodes does not change terms _U<sub>e</sub>_ and _U<sub>r</sub>_. It means that difference between _V<sub>1</sub>_ and _V<sub>2</sub>_ is in the term _U<sub>d</sub>_ only. Let us select data point _d_ such that _n(d)&ne;n'(d)_. Since _n'(d)_ is nearest node to the point _d_ we have _&Vert;d-n(d)&Vert;<sup>2</sup>>&Vert;d-n'(d)&Vert;<sup>2</sup>_. The same inequality holds for all d such that _n(d)&ne;n'(d)_. For all data points _d_ such that _n(d)=n'(d)_ we have equality _&Vert;d-n(d)&Vert;<sup>2</sup>=&Vert;d-n'(d)&Vert;<sup>2</sup>_. _V<sub>1</sub>_ contains summands _&Vert;d-n(d)&Vert;<sup>2</sup>_ and _V<sub>2</sub>_ contains summands _&Vert;d-n' (d)&Vert;<sup>2</sup>_. It means that _V<sub>2</sub><V<sub>1</sub>_ if at least for one data point _d_ we have _n(d)&ne;n'(d)_. If there is no points which change nearest node then algorithm converged. Finally we proved that for each step of algorithm value of energy becomes less or equal to the value of energy before this step and equality of energy values before and after step means that algorithm converged. Value of energy is restricted by zero. Number of possible sets _n(d)_ is finite. It means that algorithm will be stopped after finite number of steps.

Step of data points association with nearest nodes requires calculation of distances between each data point and each nodes and selection of minimum for each data point.

The minimum of energy for fixed association can be found by differentiation of energy (20) with respect to each _j_ coordinate of each _i_ node:

<img height=55 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form022.png"/>

Let us consider each term separately. For data approximation term we have

<img height=89 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form023.png"/>

For stretching term we have

<img height=86 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form024.png"/>

For bending term we have

<img height=174 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form025.png"/>

We can see that equation (21) can be written as system of linear algebraic equations
_(A+&lambda;B+&mu;C)n=F,&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;_(25)

where _K_ by _K_ matrices _A, B, C_ correspond to data approximation, stretching and bending terms correspondingly, _n_ is matrix each row of which is coordinates of one node and _F_ is matrix with _K_ rows and _D_ columns. It is important that matrices _B_ and _C_ are data independent and can be calculated once. Matrix _A_ is data dependent and must be recalculated after each association step. All coordinates of nodes are independent.

Let us denote _N<sub>i</sub>_ the number of data points which are associated with node _n<sub>i</sub>_. Then we can write matrix _A_:

<img height=50 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form026.png"/>

Matrix _F_ can be written as

<img height=86 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form027.png"/>

Matrix _B_ can be calculated iteratively. Put _b<sub>ij</sub>=0,&forall;i,j=1,&hellip;,K_. For each edge _e<sub>i</sub>_ perform modification of matrix:

<img height=112 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form0270.png"/>

Matrix _C_ can be calculated iteratively. Put _c<sub>ij</sub>=0,&forall;i,j=1,&hellip;,K_ For each rib _r<sub>i</sub>_ perform modification of matrix:

<img height=242 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form0271.png"/>

### <a name="L62">Weighted version
Data points can have weights _w<sub>i</sub>_. In this case data term of energy has kind:

<img height=73 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form028.png"/>

Derivative of this function is 

<img height=86 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form029.png"/>

Matrices _A_ and _F_ can be rewritten in the form

<img height=87 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form030.png"/>
 
and

<img height=87 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form031.png"/>

### <a name="L63">&lambda; and &mu; choice
Selection of appropriate values of &lambda; and &mu; is very important problem.

It looks like reasonable to have the same stretching energy for maps with different number of nodes. Let us consider map with one edge of length _s_. Stretching energy of this map is

<img height=30 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form0310.png"/>

Let us split this edge into m smaller equal edges. Then we can write

<img height=68 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form0311.png"/>

Since we want to have the same energy we can write:

<img height=50 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form0312.png"/>

This means that if we define stretch modulo for one fragment as _&lambda;_ then for chain of _m_ edges we have to use modulo _m&lambda;_.

Let us require to have the same bending energy for maps with different number of nodes. Let us consider two maps for the circle (see Figure 14).

<img height=174 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig14.png"/>

_Figure 14. Two maps for fragment of circle with two (a and c) and four (b) edges_

Let us denote the coordinates of three points in the left figure as (-1,0),(0,_h_),(1,0). In this case bending elastic energy is

<img height=36 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form0313.png"/>

Let us calculate the altitude of left (right) triangle in the right figure. To calculate it we can use formula of length of chord: 

<img height=45 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form0314.png"/>

where _&alpha;_ is central angle for chord and _R_ is radius. For chord from the first point to the last point we can write

<img height=45 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form0315.png"/>

Then we can write 

<img height=33 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form03151.png"/>

Since we know that angle _&alpha;_ is positive and small enough we can find _R_ and _&alpha;_:

<img height=116 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form0316.png"/>

Required altitude can be found as

<img height=45 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form0317.png"/>

We also know that 

<img height=74 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form0318.png"/>

Now we can calculate

<img height=279 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form0319.png"/>

We know that for any reasonable situations _h_&Lt;1. This means that we can estimate <img height=24 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form03191.png"/>. Now we can write

<img height=48 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form03110.png"/>

For the second map we have three equal summands in bending energy:

<img height=49 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form03111.png"/>

We want to have equal energies. This means 

<img height=49 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form03112.png"/>

Let us generalise the last formula. First of all, formula 

<img height=37 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form03113.png"/>

 is correct for all case of _h<sub>m</sub>_ which is small relatively length of edge. Now let us calculate energies for chain of _m_ edges of equal length. This chain contains _m_-1 ribs and has energy

<img height=29 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form03114.png"/>

Now let us split each edge in two equal edges by analogy of Figure 14. In this case we have chain with _2m_-1 ribs end energy

<img height=50 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form03115.png"/>

Since we want to have equal energy we can write

<img height=46 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form03116.png"/>

### <a name="L64">PQSQR for data approximation term
In the elastic energy formula (17) the sum of squared distances is used for description of data approximation. Sometimes such approach is too sensitive to outliers and usage of Manhattan distance is recommended by many researchers. Unfortunately, usage of any metrics exclude Euclidean requires huge amount of computations. From the other side recently [6] was developed method allows quickly search minimum of arbitrary sub quadratic function.

We have following values specified by user:

1. Set of intervals _[r<sub>i-1</sub>,r<sub>i</sub>),i=1,&hellip;,p+1,r<sub>0</sub>=0<r<sub>1</sub><&hellip;<r<sub>p</sub><r<sub>p+1</sub>=&infin;_.

1. Majorante function _f(x)&ge;u(x)_.

For each interval it is necessary to calculate coefficients of sub quadratic function with property

_u(d)={a<sub>q</sub>d<sup>2</sup>+b<sub>q</sub>,r<sub>q-1</sub>&le;d&le;r<sub>q</sub>_. 

To minimise difference of functions _u_ and _f_ under condition _f(x)&ge;u(x)_ it is necessary to put _u(r<sub>i</sub>)=f(r<sub>i</sub>)_.

Let us calculate coefficients for arbitrary interval q:

<img height=91 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form03199.png"/>

For the border cases we have

<img height=134 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form031999.png"/>

Now we can rewrite data term (17) of energy function as 

<img height=72 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form032.png"/>

Let us calculate derivative

<img height=179 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form033.png"/>

where _q<sub>j</sub>_ is defined by inequality _r<sub>q<sub>j-1</sub></sub>&le;&Vert;d<sub>j</sub>-n<sub>i</sub>&Vert;<r<sub>q<sub>j</sub></sub>_.

Now we can rewrite matrix _A_ as

<img height=88 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form034.png"/>

Matrix _F_ can be written as

<img height=88 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form035.png"/>

### <a name="L65">Weighted PQSQ version
According to subsections “[Weighted version](#L62)” and “[PQSQR for data](#L64)” we can rewrite matrices _A_ and _F_ as

<img height=86 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form036.png"/>

and

<img height=89 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form037.png"/>

As we can see these formulas are almost the same as (30) and (31) with recalculation of weights as _w<sub>k</sub>'=w<sub>k</sub>a<sub>q<sub>k</sub></sub>_, but without recalculation of normalisation term
<img height=28 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form0371.png"/>.

## <a name="L7">Maps colouring
2D maps both in the internal coordinates and in the three dimensional space can be coloured according with one of selected function. Flat map (map in the internal coordinates) can also be flat (analogue of contour surface representation) or 3D where the height represents value of function.

Examples of map colouring are presented in [Demo](./Home) and [Demo.docx](https://github.com/Mirkes/ElMap/blob/master/doc/Demo.docx). This section contains only description of used methods. There are three types of colouring specification in ElMap:
1.	Function defined in nodes only (values of function in nodes known only).
2.	Function defined in any points (we have expression to calculate function).
3.	Function defined in data points only

### <a name="L71">Grid of colouring
We use faces presented by map for colouring. For smoothness we split each face (triangle) to four sub faces by dividing of each side into two equal fragments (see Figure 15). Values of function are calculated in vertex of each triangle and then linearly interpolated inside triangle.

<img height=80 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig15.png"/>

_Figure 15. Grid detailing_

### <a name="L72">Function defined in nodes and in arbitrary points
In this case we can directly calculate values of function in nodes of new grid. Example of function defined in nodes can be coordinate of original attributes. Example of function defined in arbitrary point can be Fisher’s discriminant value or logistic regression value.

### <a name="L73">Function defined in data points
For function defined in data points we use special procedure to estimate value of function in nodes. There are two different ways of such calculations.

-The first way is to put kernel function to each data point and then calculate value of function in each node. 

-The alternative way is initially project each data point onto map and then apply the same procedure.

One of the properties of high dimension is almost Gaussian form of any distributions [???]. As a result density distribution, estimated by the first way usually looks like Gaussian. Example of density of breast cancer estimated by the first approach is presented in Figure 16 left. It is necessary also note that for such map it is necessary to drastically change value smoothness parameter: in the presented example this value is 30 instead of default value 0.15, used for projected density depicted in Figure 16 right.

<img height=340 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig16.png"/>
<img height=350 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/flatDensity.png"/>

_Figure 16. Density map colouring for density estimated in space (left) and in projection (right)_

There are many types of kernel functions for such usage [[9](#R9)]. For map colouring we decided to use Gaussian kernel in form

<img height=71 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form038.png"/>

where _a_ is smoothness parameter, _n_ is node to estimate and _s<sup>2</sup>_ is mean of individual attribute variances:

<img height=72 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/form039.png"/>

where _X<sub>i</sub>_ is _i_ attribute. For projected version of colouring we have two attributes only.
Since we are interested in the relative values of density value of multiplier _&alpha;_ does not matter. 

## <a name="L8">Tests
This section contains several tests of map for artificial datasets. Figure caption contains commands to form map.

### <a name="L81">Two arcs
Data set contains two arcs with shift 4 in z direction. The top arc contains 100 points and the bottom arc contains 400 points.


<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig171.png"/>
<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig172.png"/>

_Figure 17. Original and EM(map, data, 'stretch', 0.01, 'bend', 0.1 );_

<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig181.png"/>
<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig182.png"/>

_Figure 18. EM(map, data, 'stretch', 0.01, 'bend', 0.1, 'potential', @L2, 'Number_of_intervals', 2); left
EM(map, data, 'stretch', 0.01, 'bend', 0.1, 'potential', @L1, 'Number_of_intervals', 5); right_

<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig191.png"/>
<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig192.png"/>

_Figure 19. EM(map, data, 'stretch', 0.01, 'bend', 0.1, 'potential', @LLog, 'Number_of_intervals', 5); left<br>
EM(map, data, 'stretch', 0.01, 'bend', 0.1, 'potential', @L2, 'Number_of_intervals', 2, 'intshrinkage', 0.7); right_

We can see that LLog or L1 norm have approximately the same robustness property as L2 with trimming.

### <a name="L82">Two arcs with x and y shift
Data set contains two arcs with shift 5 in x direction. The shifted arc contains 100 points and the bottom arc contains 400 points.

<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig201.png"/>
<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig202.png"/>

_Figure 20. Original and EM(map, data, 'stretch', 0.01, 'bend', 0.1 );_

<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig211.png"/>
<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig212.png"/>

_Figure 21. EM(map, data, 'stretch', 0.01, 'bend', 0.1, 'potential', @L2, 'Number_of_intervals', 2); left<br>
EM(map, data, 'stretch', 0.01, 'bend', 0.1, 'potential', @L1, 'Number_of_intervals', 5); right_

<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig221.png"/>
<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig222.png"/>

_Figure 22. EM(map, data, 'stretch', 0.01, 'bend', 0.1, 'potential', @LLog, 'Number_of_intervals', 5); left<br>
EM(map, data, 'stretch', 0.01, 'bend', 0.1, 'potential', @L2, 'Number_of_intervals', 2, 'intshrinkage', 0.5);_

We can see that LLog or L1 norm have approximately the same robustness property as L2 with trimming. We can also estimate uniformity of nodes loading.

<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig231.png"/>
<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig232.png"/>

<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig233.png"/>
<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig234.png"/>

<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig235.png"/>

_Figure 23. Left to right< top – down:<br>
EM(map, data, 'stretch', 0.01, 'bend', 0.1 );<br>
EM(map, data, 'stretch', 0.01, 'bend', 0.1, 'potential', @L2, 'Number_of_intervals', 2);<br>
EM(map, data, 'stretch', 0.01, 'bend', 0.1, 'potential', @L1, 'Number_of_intervals', 5);<br>
EM(map, data, 'stretch', 0.01, 'bend', 0.1, 'potential', @LLog, 'Number_of_intervals', 5);<br>
EM(map, data, 'stretch', 0.01, 'bend', 0.1, 'potential', @L2, 'Number_of_intervals', 2, 'intshrinkage', 0.5);_

We can see that all _L<sub>2</sub>_ based graphs have approximately uniform distribution of number of points per node (approximately the same size of all nodes). _L<sub>1</sub>_ and _L<sub>log</sub>_ based maps are considerably less uniform. This effect can be compensated by decreasing of stretch modulo (see Figure 24).

<a name="fig24"><img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig241.png"/>
<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig242.png"/>

_Figure 24. EM(map, data, 'stretch', 0.01, 'bend', 0.1, 'potential', @L1, 'Number_of_intervals', 5); left<br>
EM(map, data, 'stretch', 0.001, 'bend', 0.1, 'potential', @L1, 'Number_of_intervals', 5); right_

<a name="fig25"><img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig25.png"/>

_Figure 25. EM(map, data, 'stretch', 0.001, 'bend', 0.1, 'potential', @L1, 'Number_of_intervals', 5);_

### <a name="L83">Fragment of sphere

<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig261.png"/>
<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig262.png"/>

_Figure 26. Original and EM(map, data, 'stretch', 0.001, 'bend', 0.01);_

### <a name="L84">Two fragments of sphere
Data set contains two fragments of sphere with shift 5 in z direction. The shifted sphere contains 100 points (green) and the bottom fragment of sphere contains 400 points.

<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig271.png"/>
<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig272.png"/>

_Figure 27. original and EM(map, data, 'stretch', 0.01, 'bend', 0.1);_

<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig281.png"/>
<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig282.png"/>

_Figure 28. EM(map, data, 'stretch', 0.01, 'bend', 0.1, 'potential', @L2, 'Number_of_intervals', 2); left<br>
EM(map, data, 'stretch', 0.001, 'bend', 0.1, 'potential', @L1, 'Number_of_intervals', 5); right_

<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig291.png"/>
<img height=300 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig292.png"/>

_Figure 29. EM(map, data, 'stretch', 0.0001, 'bend', 0.1, 'potential', @LLog, 'Number_of_intervals', 5);left<br>
EM(map, data, 'stretch', 0.01, 'bend', 0.1, 'potential', @L2, 'Number_of_intervals', 2, 'intshrinkage', 0.5);_

We can see that for this data robustness of _L<sub>1</sub>_ and _L<sub>log</sub>_ based maps are considerably worse. Moreover to avoid of almost collapse of maps we decrease stretch modulo 10 times for _L<sub>1</sub>_ based map and 100 times for _L<sub>log</sub>_ based map. Both _L<sub>1</sub>_ and _L<sub>log</sub>_ based maps are far from desirable shape. This mean that for such data the _L<sub>2</sub>_ based map with trimming is preferable.

## <a name="L9">Appendix A. Formulas derivation
For formula (12):

<img height=247 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/formder12.png"/>

Formula (22):

<img height=248 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/formder22.png"/>

Formula (23):

<img height=329 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/formder23.png"/>

Formula (24):

<img height=718 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/formder24.png"/>

## <a name="L10">Appendix B. Examples of map descriptions
This appendix contains examples of complete descriptions of small maps as example for simple understanding.

### <a name="L101">OneDMap

Let us consider OneDMap with four nodes. 
Map creation:

**oneMap = OneDMap(4);**

Initialization:

**init(oneMap, data, 'pci');**

or

**oneMap.init(data, 'pci');**

where data is matrix of data points. Figure of map in the internal coordinates is presented in Figure 30.

<img height=100 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig30.png"/>

_Figure 30. Example of the one dimensional map with four nodes: nodes’ numbers are located above the node, edges’ numbers (blue) are located below edge, ribs are depicted by red lines and its numbers (green) are located below rib._

Internal coordinates of nodes are presented in table below

_Table: Internal coordinates of oneMap_

| Node number | 1 | 2 | 3 | 4 |
| --- | --- | --- | --- | --- |
| X coordinate | 1 | 2 | 3 | 4 |

List of edges and list of ribs are presented in tables below:

_Table: List of edges of oneMap_

| Edge # | Node 1 | Node 2 |
| --- | --- | --- |
| 1 | 1 | 2 |
| 2 | 2 | 3 |
| 3 | 3 | 4 |

_Table: List of ribs of oneMap_

| Rib # | Node 1 | Node 2 | Node 3 |
| --- | --- | --- | --- |
| 1 | 1 | 2 | 3 |
| 2 | 2 | 3 | 4 |

Matrices B and C for EM (25) are presented below

<img height=96 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/formBCone.png"/>

### <a name="L102">rect2DMap

Let us consider rect2DMap with four nodes in each row and column. 
Map creation:

**rectMap = rect2DMap (4,4);**

Initialization:

**init(rectMap, data, 'pci');**

or

**rectMap.init(data, 'pci');**

where data is matrix of data points. Figure of map in the internal coordinates is presented in Figure 31. Numbers of ribs and faces are not presented in Figure 31. Dotted lines depict the faces borders.

<img height=200 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig31.png"/>

_Figure 31. Example of the rectangular 2D map: nodes’ numbers are located left above the nodes; edges’ numbers (blue) are located below horizontal edge and at right side of vertical edges._

Internal coordinates of nodes and lists of edges, ribs and faces are presented in tables below.

_Table: Internal coordinates of rectMap_

| Node number | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| X coordinate | 1 | 1 | 1 | 1 | 2 | 2 | 2 | 2 | 3 | 3 | 3 | 3 | 4 | 4 | 4 | 4 |
| Y coordinate | 1 | 2 | 3 | 4 | 1 | 2 | 3 | 4 | 1 | 2 | 3 | 4 | 1 | 2 | 3 | 4 |

_Table: List of edges of rectMap_

| Edge # | Node 1 | Node 2 |  | Edge # | Node 1 | Node 2 |  | Edge # | Node 1 | Node 2 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 2 |  | 9 | 11 | 12 |  | 17 | 5 | 9 |
| 2 | 2 | 3 |  | 10 | 13 | 14 |  | 18 | 6 | 10 |
| 3 | 3 | 4 |  | 11 | 14 | 15 |  | 19 | 7 | 11 |
| 4 | 5 | 6 |  | 12 | 15 | 16 |  | 20 | 8 | 12 |
| 5 | 6 | 7 |  | 13 | 1 | 5 |  | 21 | 9 | 13 |
| 6 | 7 | 8 |  | 14 | 2 | 6 |  | 22 | 10 | 14 |
| 7 | 9 | 10 |  | 15 | 3 | 7 |  | 23 | 11 | 15 |
| 8 | 10 | 11 |  | 16 | 4 | 8 |  | 24 | 12 | 16 |

_Table: List of ribs of rectMap_

| Rib # | Node 1 | Node 2 | Node 3 |  | Rib # | Node 1 | Node 2 | Node 3 |  | Rib # | Node 1 | Node 2 | Node 3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |--- | --- | --- |
| 1 | 1 | 2 | 3 |  | 7 | 13 | 14 | 15 |  | 12 | 4 | 8 | 12 |
| 2 | 2 | 3 | 4 |  | 8 | 14 | 15 | 16 |  | 13 | 5 | 9 | 13 |
| 3 | 5 | 6 | 7 |  | 9 | 1 | 5 | 9 |  | 14 | 6 | 10 | 14 |
| 4 | 6 | 7 | 8 |  | 10 | 2 | 6 | 10 |  | 15 | 7 | 11 | 15 |
| 5 | 9 | 10 | 11 |  | 11 | 3 | 7 | 11 |  | 16 | 8 | 12 | 16 |
| 6 | 10 | 11 | 12 |  |  |  |  |  |  |  |  |  |  |

_Table: List of faces of rectMap_

| Rib # | Node 1 | Node 2 | Node 3 |  | Rib # | Node 1 | Node 2 | Node 3 |  | Rib # | Node 1 | Node 2 | Node 3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |--- | --- | --- |
| 1 | 1 | 2 | 5 |  | 7 | 9 | 10 | 13 |  | 13 | 9 | 6 | 10 |
| 2 | 2 | 3 | 6 |  | 8 | 10 | 11 | 14 |  | 14 | 10 | 7 | 11 |
| 3 | 3 | 4 | 7 |  | 9 | 11 | 12 | 15 |  | 15 | 11 | 8 | 12 |
| 4 | 5 | 6 | 9 |  | 10 | 5 | 2 | 6 |  | 16 | 13 | 10 | 14 |
| 5 | 6 | 7 | 10 |  | 11 | 6 | 3 | 7 |  | 17 | 14 | 11 | 15 |
| 6 | 7 | 8 | 11 |  | 12 | 7 | 4 | 8 |  | 18 | 15 | 12 | 16 |

Matrices B and C for EM (25) are presented below

<img height=387 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/formBCrect.png"/>
<br><br>
<img height=387 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/formBCrect1.png"/>

### <a name="L103">tri2DMap

Let us consider tri2DMap with four rows four nodes in each odd row and three nodes in each even row. 
Map creation:

**triMap = tri2DMap (4,4);**

Initialization:

**init(triMap, data, ‘pci’);**

or

**triMap.init(data, ‘pci’);**

where data is matrix of data points. Figure of map in the internal coordinates is presented in Figure 32. Numbers of ribs are not presented in Figure 32. Internal coordinates of nodes and lists of edges, ribs and faces are presented in tables below.

<img height=200 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig32.png"/>

_Figure 32. Example of the triangular 2D map: nodes’ numbers are located above the nodes; edges’ numbers (blue) are located near edges and faces’ numbers (green) are located in the centres of triangles._


_Table: Internal coordinates of triMap_

| Node number | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| X coordinate | 1.00 | 2.00 | 3.00 | 4.00 | 1.50 | 2.50 | 3.50 | 1.00 | 2.00 | 3.00 | 4.00 | 1.50 | 2.50 | 3.50 |
| Y coordinate | 0.00 | 0.00 | 0.00 | 0.00 | 0.87 | 0.87 | 0.87 | 1.73 | 1.73 | 1.73 | 1.73 | 2.60 | 2.60 | 2.60 |

_Table: List of edges of triMap_

| Edge # | Node 1 | Node 2 |  | Edge # | Node 1 | Node 2 |  | Edge # | Node 1 | Node 2 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 2 |  | 11 | 1 | 5 |  | 20 | 2 | 5 |
| 2 | 2 | 3 |  | 12 | 2 | 6 |  | 21 | 3 | 6 |
| 3 | 3 | 4 |  | 13 | 3 | 7 |  | 22 | 4 | 7 |
| 4 | 8 | 9 |  | 14 | 8 | 12 |  | 23 | 9 | 12 |
| 5 | 9 | 10 |  | 15 | 9 | 13 |  | 24 | 10 | 13 |
| 6 | 10 | 11 |  | 16 | 10 | 14 |  | 25 | 11 | 14 |
| 7 | 5 | 6 |  | 17 | 5 | 9 |  | 26 | 5 | 8 |
| 8 | 6 | 7 |  | 18 | 6 | 10 |  | 27 | 6 | 9 |
| 9 | 12 | 13 |  | 19 | 7 | 11 |  | 28 | 7 | 10 |
| 10 | 13 | 14 |  |  |  |  |  |  |  |  |

_Table: List of ribs of triMap_

| Rib # | Node 1 | Node 2 | Node 3 |  | Rib # | Node 1 | Node 2 | Node 3 |  | Rib # | Node 1 | Node 2 | Node 3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |--- | --- | --- |
| 1 | 1 | 2 | 3 |  | 7 | 1 | 5 | 9 |  | 12 | 2 | 5 | 8 |
| 2 | 2 | 3 | 4 |  | 8 | 2 | 6 | 10 |  | 13 | 3 | 6 | 9 |
| 3 | 8 | 9 | 10 |  | 9 | 3 | 7 | 11 |  | 14 | 4 | 7 | 10 |
| 4 | 9 | 10 | 11 |  | 10 | 5 | 9 | 13 |  | 15 | 6 | 9 | 12 |
| 5 | 5 | 6 | 7 |  | 11 | 6 | 10 | 14 |  | 16 | 7 | 10 | 13 |
| 6 | 12 | 13 | 14 |  |  |  |  |  |  |  |  |  |  |

_Table: List of faces of triMap_

| Rib # | Node 1 | Node 2 | Node 3 |  | Rib # | Node 1 | Node 2 | Node 3 |  | Rib # | Node 1 | Node 2 | Node 3 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |--- | --- | --- |
| 1 | 1 | 2 | 5 |  | 6 | 10 | 11 | 14 |  | 11 | 9 | 13 | 12 |
| 2 | 2 | 3 | 6 |  | 7 | 5 | 6 | 9 |  | 12 | 10 | 14 | 13 |
| 3 | 3 | 4 | 7 |  | 8 | 6 | 7 | 10 |  | 13 | 5 | 9 | 8 |
| 4 | 8 | 9 | 12 |  | 9 | 2 | 6 | 5 |  | 14 | 6 | 10 | 9 |
| 5 | 9 | 10 | 13 |  | 10 | 3 | 7 | 6 |  | 15 | 7 | 11 | 10 |

Matrices B and C for EM (25) are presented below

<img height=335 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/formBCtri.png"/>
<br><br>
<img height=335 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/formBCtri1.png"/>

## <a name="L11">References

1. <a name="R1">Gorban, A.N., Zinovyev, A.Y. and Wunsch, D.C., 2003, July. Application of the method of elastic maps in analysis of genetic texts. In Proceedings of the International Joint Conference on Neural Networks, 2003. (Vol. 3, pp. 1826-1831). IEEE. [DOI: 10.1109/ijcnn.2003.1223685 ](https://doi.org/10.1109/ijcnn.2003.1223685 )

1. <a name="R2">Gorban, A. and Zinovyev, A.Y., 2001. Visualization of data by method of elastic maps and its applications in genomics, economics and sociology. [pdf](http://www.ihes.fr/~/zinovyev/papers/M01-36.pdf)

1. <a name="R3">Gorban, A.N. and Zinovyev, A.Y., 2008. Elastic maps and nets for approximating principal manifolds and their application to microarray data visualization. In Principal manifolds for data visualization and dimension reduction (pp. 96-130). Springer, Berlin, Heidelberg. [DOI: 10.1007/978-3-540-73750-6_4 ](https://doi.org/10.1007/978-3-540-73750-6_4 )

1. <a name="R4">Gorban, A.N. and Zinovyev, A.Y., 2001. Method of elastic maps and its applications in data visualization and data modeling. International Journal of Computing Anticipatory Systems, CHAOS, 12, pp.353-369.

1. <a name="R5">Shaban, H. and Tavoularis, S., 2014. Identification of flow regime in vertical upward air–water pipe flow using differential pressure signals and elastic maps. International Journal of Multiphase Flow, 61, pp.62-72. [DOI: 10.1016/j.ijmultiphaseflow.2014.01.009 ](https://doi.org/10.1016/j.ijmultiphaseflow.2014.01.009 )

1. <a name="R6">Gorban, A.N., Mirkes, E.M. and Zinovyev, A., 2018, July. Data analysis with arbitrary error measures approximated by piece-wise quadratic PQSQ functions. In 2018 International Joint Conference on Neural Networks (IJCNN) (pp. 1-8). IEEE. [DOI: 10.1109/ijcnn.2018.8489568 ](https://doi.org/10.1109/ijcnn.2018.8489568 )

1. <a name="R7">Akinduko, Ayodeji A., Evgeny M. Mirkes, and Alexander N. Gorban. "SOM: Stochastic initialization versus principal components." Information Sciences(2015), [DOI: 10.1016/j.ins.2015.10.013](http://dx.doi.org/10.1016/j.ins.2015.10.013)

1. <a name="R8">Dobson, Annette J., and Adrian Barnett. An introduction to generalized linear models. CRC press, 2008. 
[DOI: 10.1002/pst.486](https://doi.org/10.1002/pst.486)

1. <a name="R9">Kernel (statistics) https://en.wikipedia.org/wiki/Kernel_(statistics)

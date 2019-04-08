Welcome to the Elastic Map wiki!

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
<b>[&nbsp;&nbsp;&nbsp;&nbsp;PQSQR for data](#L64)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Weighted PQSQ version](#L65)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Function description](#L66)<br>
<b>[Data with gaps](#L7)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Representation of incomplete points](#L71)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Distance calculation](#L72)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Learning of map for incomplete data](#L73)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Projection of incomplete points into nodes](#L74)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;Projection of incomplete points on edges](#L75)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;kNN data repair](#L76)<br>
<b>[&nbsp;&nbsp;&nbsp;&nbsp;SVD with gaps](#L77)<br>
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

<img height=50 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig1a.png"/>

and triangular (Figure 1c). 

<img height=50 src="https://github.com/Mirkes/ElMap/blob/master/wikiFigures/fig1a.png"/>

Package also contains possibility to add user implemented map with arbitrary structure.



## <a name="L3">Projection data points onto map
### <a name="L31">Projection of data points to node
### <a name="L32">Projection of data onto nearest edge
### <a name="L33">Projection of data onto nearest face

## <a name="L4">Fraction of variance unexplained
## <a name="L5">Map extrapolation
### <a name="L51">Extension for OneDMap
### <a name="L52">Extension for rect2DMap
### <a name="L53">Extension for tri2DMap
## <a name="L6">EM (Elastic map)
### <a name="L61">Elastic energy
### <a name="L62">Weighted version
### <a name="L63">&lambda; and &mu; choice
### <a name="L64">PQSQR for data
### <a name="L65">Weighted PQSQ version
### <a name="L66">Function description
## <a name="L7">Data with gaps
### <a name="L71">Representation of incomplete points
### <a name="L72">Distance calculation
### <a name="L73">Learning of map for incomplete data
### <a name="L74">Projection of incomplete points into nodes
### <a name="L75">Projection of incomplete points on edges
### <a name="L76">kNN data repair
### <a name="L77">SVD with gaps
## <a name="L8">Tests
### <a name="L81">Two arcs
### <a name="L82">Two arcs with x and y shift
### <a name="L83">Fragment of sphere
### <a name="L84">Two fragments of sphere
## <a name="L9">Appendix A. Formulas derivation
## <a name="L10">Appendix B. Examples of map descriptions
### <a name="L101">OneDMap
### <a name="L102">rect2DMap
### <a name="L103">tri2DMap
## <a name="L11">References

1. <a name="R1">Gorban, A.N., Zinovyev, A.Y. and Wunsch, D.C., 2003, July. Application of the method of elastic maps in analysis of genetic texts. In Proceedings of the International Joint Conference on Neural Networks, 2003. (Vol. 3, pp. 1826-1831). IEEE. [DOI: 10.1109/ijcnn.2003.1223685 ](https://doi.org/10.1109/ijcnn.2003.1223685 )

1. <a name="R2">Gorban, A. and Zinovyev, A.Y., 2001. Visualization of data by method of elastic maps and its applications in genomics, economics and sociology. [pdf](http://www.ihes.fr/~/zinovyev/papers/M01-36.pdf)

1. <a name="R3">Gorban, A.N. and Zinovyev, A.Y., 2008. Elastic maps and nets for approximating principal manifolds and their application to microarray data visualization. In Principal manifolds for data visualization and dimension reduction (pp. 96-130). Springer, Berlin, Heidelberg. [DOI: 10.1007/978-3-540-73750-6_4 ](https://doi.org/10.1007/978-3-540-73750-6_4 )

1. <a name="R4">Gorban, A.N. and Zinovyev, A.Y., 2001. Method of elastic maps and its applications in data visualization and data modeling. International Journal of Computing Anticipatory Systems, CHAOS, 12, pp.353-369.

1. <a name="R5">Shaban, H. and Tavoularis, S., 2014. Identification of flow regime in vertical upward air–water pipe flow using differential pressure signals and elastic maps. International Journal of Multiphase Flow, 61, pp.62-72. [DOI: 10.1016/j.ijmultiphaseflow.2014.01.009 ](https://doi.org/10.1016/j.ijmultiphaseflow.2014.01.009 )

1. <a name="R6">

1. <a name="R7">

1. <a name="R8">


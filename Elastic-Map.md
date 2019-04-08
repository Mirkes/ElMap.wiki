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
Elastic map is special techniques for the data visualisation and search of nonlinear low dimensional manifolds (dimensionality reduction). Previous version of Elastic maps was developed in 2000 and was widely used in many areas \[[1](#R1)
1 – 5 \].
Presented package ElMap is developed to form nonlinear manifolds by Elastic Map (EM). This document contains theoretical description, user guide and technical description.
Examples of package usage are presented in the three auxiliary documents
•	Test of bladder cancer.docx
•	Test of breast cancer.docx
•	Test of healthy tissues.docx



## <a name="L2">Map geometry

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

## <a name="R1">Akinduko, Ayodeji A., Evgeny M. Mirkes, and Alexander N. Gorban. "SOM: Stochastic initialization versus principal components." Information Sciences(2015), [DOI: 10.1016/j.ins.2015.10.013](http://dx.doi.org/10.1016/j.ins.2015.10.013)
## <a name="R2">
## <a name="R3">
## <a name="R4">

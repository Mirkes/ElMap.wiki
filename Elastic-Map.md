Welcome to the Elastic Map wiki!

## Contents
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L1"><b>Introduction</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L2"><b>Map geometry</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L3"><b>Projection data points onto map</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L31"><b>&nbsp;&nbsp;&nbsp;&nbsp;Projection of data points to node</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L32"><b>&nbsp;&nbsp;&nbsp;&nbsp;Projection of data onto nearest edge</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L33"><b>&nbsp;&nbsp;&nbsp;&nbsp;Projection of data onto nearest face</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L4"><b>Fraction of variance unexplained</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L5"><b>Map extrapolation</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L51"><b>&nbsp;&nbsp;&nbsp;&nbsp;Extension for OneDMap</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L52"><b>&nbsp;&nbsp;&nbsp;&nbsp;Extension for rect2DMap</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L53"><b>&nbsp;&nbsp;&nbsp;&nbsp;Extension for tri2DMap</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L6"><b>EM (Elastic map)</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L61"><b>&nbsp;&nbsp;&nbsp;&nbsp;Elastic energy</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L62"><b>&nbsp;&nbsp;&nbsp;&nbsp;Weighted version</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L63"><b>&nbsp;&nbsp;&nbsp;&nbsp;&lambda; and &mu; choice</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L64"><b>&nbsp;&nbsp;&nbsp;&nbsp;PQSQR for data</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L65"><b>&nbsp;&nbsp;&nbsp;&nbsp;Weighted PQSQ version</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L66"><b>&nbsp;&nbsp;&nbsp;&nbsp;Function description</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L7"><b>Data with gaps</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L71"><b>&nbsp;&nbsp;&nbsp;&nbsp;Representation of incomplete points</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L72"><b>&nbsp;&nbsp;&nbsp;&nbsp;Distance calculation</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L73"><b>&nbsp;&nbsp;&nbsp;&nbsp;Learning of map for incomplete data</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L74"><b>&nbsp;&nbsp;&nbsp;&nbsp;Projection of incomplete points into nodes</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L75"><b>&nbsp;&nbsp;&nbsp;&nbsp;Projection of incomplete points on edges</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L76"><b>&nbsp;&nbsp;&nbsp;&nbsp;kNN data repair</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L77"><b>&nbsp;&nbsp;&nbsp;&nbsp;SVD with gaps</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L8"><b>Tests</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L81"><b>&nbsp;&nbsp;&nbsp;&nbsp;Two arcs</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L82"><b>&nbsp;&nbsp;&nbsp;&nbsp;Two arcs with x and y shift</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L83"><b>&nbsp;&nbsp;&nbsp;&nbsp;Fragment of sphere</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L84"><b>&nbsp;&nbsp;&nbsp;&nbsp;Two fragments of sphere</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L9"><b>Appendix A. Formulas derivation</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L10"><b>Appendix B. Examples of map descriptions</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L101"><b>&nbsp;&nbsp;&nbsp;&nbsp;OneDMap</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L102"><b>&nbsp;&nbsp;&nbsp;&nbsp;rect2DMap</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L103"><b>&nbsp;&nbsp;&nbsp;&nbsp;tri2DMap</a><br>
<a href="https://github.com/Mirkes/ElMap/wiki/Elastic Map#L11"><b>References</a><br>

## <a name="L1">Introduction

## <a name="L2"></a>Map [geometry] (#)
## 2014, The year of [Blue](#)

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

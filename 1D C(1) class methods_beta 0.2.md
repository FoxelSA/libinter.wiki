## Overview - Beta 0.2

This page presents the implemented 1-dimensionnal interpolation methods that are part of the C(1) class. The libinter provides, for now, the standard elementary cubic interpolation method.

## Demonstration

The elementary cubic method provides the possibility to interpolate a curve between two points on the based of those points coordinates and the derivative at each one. The following image shows two curves obtained through elementary cubic method : 

<p align="center">
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/img/interpolation-1D/cubic-element.jpg?raw=true"height="256" width="256"> 
</p>

The red curve is set using a _null_ derivative at point _x = 1_ and a minus one derivative at point _x = 2_. The blue one uses _1_ for both derivatives.

Specifying the derivative allows to build C(1) class interpolant for a collection of points. The following image shows a interpolant build using successive elementary cubics provided by the library method : 

<p align="center">
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/img/interpolation-1D/cubic-example.jpg?raw=true"height="256" width="256"> 
</p>

Derivative value at a point _x_ is obtained using the slope defined by the two nearest points. _Null_ derivatives are considered at the boundaries.
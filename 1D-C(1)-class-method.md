## Overview

This page presents the implemented 1-dimensionnal interpolation method that are part of the C(1) class. The libinter provides, for now, the standard elementary cubic interpolation method.

## Demonstration

The elementary cubic method provides the possibility to interpolate a curve between two points on the based of those point and the derivative at each one. The following image shows two curves obtained through elementary cubic method.

<p align="center">
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/img/interpolation-1D/cubic-element.jpg?raw=true"height="256" width="256"> 
</p>

The red curve is set using a null derivative at point **x = 1** and a **-1** derivative at point **x = 2**. The blue one uses **1** for both derivatives.

<p align="center">
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/img/interpolation-1D/cubic-example.jpg?raw=true"height="256" width="256"> 
</p>
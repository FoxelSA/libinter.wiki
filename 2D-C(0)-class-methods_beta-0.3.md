## Overview

This page presents the implemented two dimensional interpolation methods that are element of C(0) for image pixel extrapolation. Those methods are the fastest ones but have only simple continuity. For graphical results, such as image scaling or transform, this weak condition on continuity induce no visible reduction of quality. This can be explained by the fact that discontinuities of the first derivative are small. One has to keep in mind that C(0) methods can induce numerical difficulties when applied in more advanced simulation softwares.

Those methods are derived using a very simple procedure. The interpolation function is expressed as follow : 

&nbsp;&nbsp;&nbsp;&nbsp;f(x,y) = Σ(i=0 to n, j=0 to n) a_{i,j} &times; x^i &times; y^j

where **n** is equal to one for bilinear, three for bicubic and so on. The _(n+1)^2 a_{i,j}_ factors are computed solving the linear system : 

&nbsp;&nbsp;&nbsp;&nbsp;**A** **a** = **s**

where **A** is the matrix that contain the standarized powers of _x_ and _y_, **a** is the _a_{i,j}_ vector and **s** is the vector that contains the sampled points from the grid on which interpolation applies and that correspond to their relative _x_ and _y_ values stored in the **A** matrix.

The next sections gives a demonstration of the interpolation methods results considering simple pixels patterns and an explaination of the management of the boundary conditions.

## Demonstration

To illustrate the interpolation methods results, one considers two simple patterns of eight by eight and four by four pixels given by the following images : 

<p align="center">
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/image/release-v0_3/pattern-8x8-scaled.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/image/release-v0_3/pattern-4x4-scaled.jpg?raw=true"height="256" width="256"> <br>
<i>Considered eight by eight (left) and four by four (right) pixels patterns</i>
</p>

The two pixels patterns are upscaled to 256 by 256 pixels images. In other words, the left image is upscaled by a factor of 32 when the right one considers a factor of 64. Starting with the fast bilinear interpolation method (_li_bilinearf_), the following left image gives the 32 times upscaled image when the right one gives the 64 times upscaled image :

<p align="center">
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/image/release-v0_3/bilinearfx32.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/image/release-v0_3/bilinearfx64.jpg?raw=true"height="256" width="256"> <br>
<i>32 times (left) and 64 times (right) upscaled images for fast bilinear interpolation</i>
</p>

Considering the fast bicubic interpolation method (_li_bicubicf_), the following images give the two obtained upscaled images : 

<p align="center">
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/image/release-v0_3/bicubicfx32.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/image/release-v0_3/bicubicfx64.jpg?raw=true"height="256" width="256"> <br>
<i>32 times (left) and 64 times (right) upscaled images for fast bicubic interpolation</i>
</p>

Using the fast bipentic interpolation method (_li_bipenticf_), with a multivariable polynomial degree of ten (two times five) and error order of six, the following images are computed : 

<p align="center">
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/image/release-v0_3/bipenticfx32.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/image/release-v0_3/bipenticfx64.jpg?raw=true"height="256" width="256"> <br>
<i>32 times (left) and 64 times (right) upscaled images for fast bipentic interpolation</i>
</p>

Terminating with the fast biheptic interpolation method (_li_bihepticf_), with a multivariable polynomial degree of fourteen (two times seven) and error order of eight, the following results are obtained : 

<p align="center">
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/image/release-v0_3/bihepticfx32.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/image/release-v0_3/bihepticfx64.jpg?raw=true"height="256" width="256"> <br>
<i>32 times (left) and 64 times (right) upscaled images for fast biheptic interpolation</i>
</p>

It is easy to understand that the execution speed decreases severly with the increasing of the order of the considered method. Inversely, the quality of the result increases with the increasing of the method order.

## Boundary conditions

In order to manage image boundaries, without having the possibility to assume any edges periodicity, the following strategy is considered : the last available pixels are repeated to infinity in each direction in order to allow interpolation outside of the image domain. Considering the following eight by eight pixels pattern : 

<p align="center">
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/image/release-v0_3/boundary-8x8-scaled.jpg?raw=true"height="256" width="256"> 
</p>

the bilinear and bicubic interpolation methods are used to create images that multiply by four the size of the pattern on a image that can store _32_ upscaled patterns in each direction to illustrate the behavior of the methods outside of the original image domain : 

<p align="center">
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/image/release-v0_3/boundary-bilinearf.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/image/release-v0_3/boundary-bicubicf.jpg?raw=true"height="256" width="256"> <br>
<i>Bilinear (left) and bicubic (right) pattern extrapolation</i>
</p>

One can see the consequences of the boundary conditions management in the implemented interpolation methods.
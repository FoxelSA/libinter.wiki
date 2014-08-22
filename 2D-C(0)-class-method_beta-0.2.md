## Overview - Beta 0.2

This page presents the implemented two dimensional interpolation methods that are element of C(0). Those methods are the most fastest ones but have only simple continuity. For graphical results, such as image scaling or tranform, this weak condition on continuity induce no visible reduction of quality. This can be explained by the fact that discontinuities of the first derivative are small. One has to keep in mind that C(0) methods can induce numerical difficulties when applied in more advanced simulation softwares.

Those methods are derived using a very simple procedure. The interpolation function is expressed as follow : 

&nbsp;&nbsp;&nbsp;&nbsp;f(x,y) = Σ(i=0 to n;j=0 to n) a_i,j x^i y^j

where n is equal to one for bilinear, three for bicubic and so on. The (n+1)^2 a_i,j factors are computed solving the linear system : 

&nbsp;&nbsp;&nbsp;&nbsp;**A** **a** = **s**

where **A** is the matrix that contain the standarized powers of x and y, **a** is the a_i,j vector and **s** is the vector that contains the sampled points from the grid on which interpolation applies and that correspond to their relative x and y value stored in the **A** matrix.

## Demonstration

To illustrate the interpolation methods results, one considers two simple patterns of eight by eight and four by four pixels given by the following images : 

<p align="center">
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/img/interpolation-2D/pattern-8x8-scaled.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/img/interpolation-2D/pattern-4x4-scaled.jpg?raw=true"height="256" width="256"> <br>
<i>Considered eight by eight (left) and four by four (right) pixels patterns</i>
</p>

an upscaled image is created, that is 32 times bigger in terms of width and height, using each implemented interpolation methods. Directly afterwards, the obtained image is scaled down to its original dimension, that is eight by eight pixels. Starting with the fast bilinear interpolation method (_li_bilinearf_), the following left image gives the upscaled image. The right image gives the re-downscaling procedure result :  

<p align="center">
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/img/interpolation-2D/bilinearfx32.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/img/interpolation-2D/bilinearf_32.jpg?raw=true"height="256" width="256"> <br>
<i>Upscaled (left) and re-downscaled (right) images for fast bilinear interpolation</i>
</p>

Considering the fast bicubic interpolation method (_li_bicubicf_), the following images give respectively the upscaled and re-downsampled obtained results : 

<p align="center">
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/img/interpolation-2D/bicubicfx32.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/img/interpolation-2D/bicubicf_32.jpg?raw=true"height="256" width="256"> <br>
<i>Upscaled (left) and re-downscaled (right) images for fast bicubic interpolation</i>
</p>

Using the fast bipentic interpolation method (_li_bipenticf_), with a multivariable polynomial degree of ten (two times five) and error order of six, the following images are computed : 

<p align="center">
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/img/interpolation-2D/bipenticfx32.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/img/interpolation-2D/bipenticf_32.jpg?raw=true"height="256" width="256"> <br>
<i>Upscaled (left) and re-downscaled (right) images for fast bipentic interpolation</i>
</p>

Terminating with the fast biheptic interpolation method (_li_bihepticf_), with a multivariable polynomial degree of fourteen (two times seven) and error order of eight, the following results are obtained : 

<p align="center">
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/img/interpolation-2D/bihepticfx32.jpg?raw=true"height="256" width="256"> &nbsp;
<img src="https://github.com/FoxelSA/libinter/blob/master/doc/img/interpolation-2D/bihepticf_32.jpg?raw=true"height="256" width="256"> <br>
<i>Upscaled (left) and re-downscaled (right) images for fast biheptic interpolation</i>
</p>

It is easy to understand that the execution speed decreases severly with the increasing of the order of the considered method. Inversely, the quality of the result increases with the increasing of the method order.
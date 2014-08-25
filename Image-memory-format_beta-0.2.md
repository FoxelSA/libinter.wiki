## Overview

The images considered by the library are standard binary bitmap in memory. This page gives the expected standards for image storage in memroy.

## Image memory format

The memory format expected by the library correspond to historical bitmap structure. As a result, images rows have to follow a specific constraint. A image rows, with all its chromatic components, have to be a multiple of four. This impose padding bytes at each end of rows when the constraint is not satisfied.

## Illustration

Considering an image stored in memory using historical bitmap format with dimension _w_ and _h_ in terms of width and height, respectively and with _c_ chromatic channels. To access a pixel at (_x_,_y_) location in the _l_ chromatic channel, the following offset has to be computed : 

	Offset = B + p * y + c * x + l

where : 

	if (c * w)[4] = 0 : p = c * w
	if (c * w)[4] ≠ 0 : p = c * w + 4 - (c * w)[4]

In case of a 32 bits image, such as RGBA images, the constraint on rows is always satisfied.
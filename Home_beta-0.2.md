## Overview - libinter beta 0.2 (master)

The libinter library is dedicated to interpolation methods. The provided interpolation methods have different orders to provide schemes that can fit a large spectrum of situations and constraints.

## Presentation

The following pages give access to the presentations of the features provided by the libinter library. For each section, results are presented to give an overview of the implemented methods.

Presentation : 1D methods

* [1D C(1) class methods](1D C(1) class methods_beta 0.2)

Presentation : 2D methods

* [2D C(0) class methods](2D C(0) class methods_beta 0.2)

For interpolation methods adapted to digital image, a specific memory format has to be considered. The Following page gives the image memory format expected by the algorithm implemented in the library : 

* [Image memory format](Image memory format_beta 0.2)

## Development

The libinter current release is 0.1 (v0.1). The master branch contains the beta 0.2 version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

Documentation is build using doxygen : 

* __doxygen__ <[doxygen website](http://www.stack.nl/~dimitri/doxygen/)>

## Compilation

To build the binaries using make, use the command : 

	make clean && make build

To generate the documentation, use the command : 

	make documentation

When documentation is generated, the previous one is preliminary removed.
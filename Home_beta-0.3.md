## Overview - libinter beta 0.3 (master)

The libinter library is dedicated to interpolation methods. The provided interpolation methods have different orders to provide schemes that can fit a large spectrum of situations and constraints.

## Presentation

The following pages give access to the presentations of the features provided by the libinter library. For each section, results are presented to give an overview of the implemented methods.

Presentation : 1D methods

* [1D C(1) class methods](1D C(1) class methods)

Presentation : 2D methods

* [2D C(0) class methods](2D C(0) class methods)

Considering interpolation methods adapted to image pixel interpolation, bitmap memory format has to be respected as explained in the following page : 

* [Image memory format](Image memory format)

## Development

The libinter current release is 0.2 (v0.2). The master branch contains the beta 0.3 version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

Documentation is build using doxygen : 

* __doxygen__ <[doxygen website](http://www.stack.nl/~dimitri/doxygen/)>

## Compilation

To clone the repository, use the command : 

    $ git clone https://github.com/FoxelSA/libinter.git
    $ cd libinter

To build the binaries using make, use the command : 

    $ make clean && make all

To install or uninstall the binaries on the local computer, use the command : 

    # make install
    # make uninstall

To generate the documentation, use the command : 

    $ make documentation

When documentation is generated, the previous one is preliminary removed.
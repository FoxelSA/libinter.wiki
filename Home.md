## Overview - libinter 0.3

The _libinter_ library is dedicated to interpolation methods. The provided interpolation methods have different orders to provide schemes that can fit a large spectrum of situations and constraints.

## Presentation

The following pages give access to the presentations of the features provided by the _libinter_ library. For each section, results are presented to give an overview of the implemented methods. The following page documents the 1D interpolation methods of class one : 

* [1D C(1) class methods](1D C(1) class methods)

The following page documents the 2D interpolations methods of class zero : 

* [2D C(0) class methods](2D C(0) class methods)

Considering interpolation methods adapted to image pixels interpolation, bitmap memory format has to be respected as explained in the following page : 

* [Image memory format](Image memory format)

## Development

The _libinter_ current release is 0.3 (v0.3). The master branch contains the current beta version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

The _libinter_ comes with the following package (Ubuntu 14.04 LTS) dependencies : 

* __build-essential__

Documentation is built using doxygen.

## Compilation

To clone the repository, use the command : 

    $ git clone https://github.com/FoxelSA/libinter.git
    $ cd libinter
    $ git checkout v0.3

To build sub-modules and binaries with make, use the command : 

    $ make clean-all && make [OPENMP=false]

To rebuild the binaries without rebuilding sub-modules : 

    $ make clean && make build [OPENMP=false]

To rebuild sub-modules only, use the command : 

    $ make clean-modules && make modules [OPENMP=false]

To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands : 

    # make install
    # make uninstall

More compilation options and an overview of library basic usage in client codes is provided by the [library usage](Library usage) page.
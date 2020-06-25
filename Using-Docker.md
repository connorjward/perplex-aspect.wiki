It is possible to build and run ASPECT and the plugin without the confusing, extremely slow, and error-prone process of installing deal.II by using a Docker container. The container contains a pre-built deal.II binary as well as all of its dependencies (which are all that are required for ASPECT and the plugin also).

Naturally the following tutorial assumes that you have installed Docker to your machine.

## Setup

Clone the ASPECT and plugin repositories onto your machine:

    $ git clone https://github.com/geodynamics/aspect.git
    $ git clone https://github.com/cward97/perplex-aspect.git

Pull and run the docker image:

    $ docker pull dealii/dealii:v9.0.0-gcc-mpi-fulldepscandi-debugrelease
    $ docker run -v "$(pwd)/aspect:/home/dealii/aspect:ro"  \
                 -v "$(pwd)/perplex-aspect:/home/dealii/perplex-aspect:ro"  \
                 -it dealii/dealii:v9.0.0-gcc-mpi-fulldepscandi-debugrelease bash

Configure and compile ASPECT:

    $ mkdir $HOME/aspect-build
    $ cd $HOME/aspect-build
    $ cmake -DCMAKE_BUILD_TYPE=Debug -DDEAL_II_DIR=$HOME/deal.II-v9.0.0 $HOME/aspect
    $ make

Configure and compile the plugin:

    $ mkdir $HOME/perplex-aspect-build
    $ cd $HOME/perplex-aspect-build
    $ cmake -DAspect_DIR=$HOME/aspect-build $HOME/perplex-aspect
    $ make
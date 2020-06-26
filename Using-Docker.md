It is possible to build and run ASPECT and the plugin without the confusing, extremely slow, and error-prone process of installing deal.II by using a Docker container. The container contains a pre-built deal.II binary as well as all of its dependencies (which are all that are required for ASPECT and the plugin also).

Naturally the following tutorial assumes that you have installed Docker to your machine.

## Setup

In an empty directory clone the ASPECT and plugin repositories onto your machine:

    $ git clone https://github.com/geodynamics/aspect.git
    $ git clone --recurse-submodules https://github.com/cward97/perplex-aspect.git

Now is also a good time to create a directory to hold the parameter files you'll be using:

    $ mkdir model_inputs

Pull and run the docker image:

    $ docker pull dealii/dealii:v9.0.0-gcc-mpi-fulldepscandi-debugrelease
    $ docker run -it -v "$(pwd):/home/dealii/shared:ro"  \
                 dealii/dealii:v9.0.0-gcc-mpi-fulldepscandi-debugrelease bash

Inside the container configure and compile ASPECT:

    $ mkdir $HOME/aspect-build
    $ cd $HOME/aspect-build
    $ cmake -DCMAKE_BUILD_TYPE=Debug -DDEAL_II_DIR=$HOME/deal.II-v9.0.0 $HOME/shared/aspect
    $ make

Configure and compile the plugin:

    $ mkdir $HOME/perplex-aspect-build
    $ cd $HOME/perplex-aspect-build
    $ cmake -DAspect_DIR=$HOME/aspect-build $HOME/shared/perplex-aspect
    $ make

## Running the models

In order to run your models, add the parameter files to the `model_inputs` directory and make sure to include the following option in them:

    parameter-file.prm
    ------------------------------------------------------------------------------------------------
    ...
    set Additional shared libraries = /home/dealii/perplex-aspect-build/source/libperplexparticle.so
    ...

ASPECT can then be run from any directory (except from inside `shared` which is read-only) using the command:

    $ $HOME/aspect-build/aspect $HOME/shared/model_inputs/parameter-file.prm

## Retrieving the results

To copy the results to the host machine first you need to find the name of the docker container with the command:

    $ docker ps -a

The resulting output directory can then be copied to the host machine:

    $ docker cp CONTAINER_NAME:/path/to/model_output .

## Restarting a container

It is likely that you will want to return to the container multiple times to run models. In order to do this run:

    $ docker restart CONTAINER_NAME
    $ docker attach CONTAINER_NAME
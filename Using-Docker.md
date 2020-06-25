Clone the ASPECT and plugin repositories:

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
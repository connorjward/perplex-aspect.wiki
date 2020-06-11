## Compilation instructions

- I recommend compiling the full toolchain from scratch to avoid any linker errors that may occur as a result of using the wrong compiler. This way you know for certain that nothing can go wrong.

- It is really important that ASPECT be compiled using the same compilers as the plugin is compiled with.

- There is a problem with `openmpi/gcc/2.1.1` on Hamilton. It does not set `LIBRARY_PATH` variable which CMake uses to search for libraries to link to. This is not a problem with `openmpi/gcc/3.1.3` so this is the recommended approach.

- Since deal.II is a shared library (`.so`) it needs to be compiled by the same compiler as ASPECT and the plugin.

### Prerequisites

### Compiling deal.II

git clone...

    $ module load cmake/3.12.4 openmpi/gcc/3.1.3 lapack/gcc/3.5.0
    $ export CC=mpicc; export CXX=mpicxx; export FF=mpif77; export FC=mpif90

Edit candi.cfg

    BLAS_DIR=/ddn/apps/Cluster-Apps/lapack/gcc-4.9.1/3.5.0/
    LAPACK_DIR=/ddn/apps/Cluster-Apps/lapack/gcc-4.9.1/3.5.0/

Run the installation:
    
    $ ./candi.sh --packages="p4est trilinos dealii" \
                 --platform=deal.II-toolchain/platforms/supported/centos7.platform \
                 --prefix=/path/to/install/location \
                 -j12

Testing the installation:

    $ cd /path/to/install/location/tmp/build/deal.II-v...
    $ make test -j<N>

### Compiling ASPECT

Set up your environment:

    $ module load cmake/3.12.4 openmpi/gcc/3.1.3 lapack/gcc/3.5.0

Build:

git clone...

    $ mkdir build && cd build
    $ cmake -DDEAL_II_DIR=/path/to/deal.II -DCMAKE_CXX_COMPILER=`which g++` ..
    $ make -j<N>

### Compiling the plugin

    $ module load cmake/3.12.4 openmpi/gcc/3.1.3 lapack/gcc/3.5.0
    $ cmake -DAspect_DIR=/path/to/aspect \
            -DCMAKE_CXX_COMPILER=`which g++` \
            -DCMAKE_Fortran_COMPILER=`which gfortran` \
            ..
    $ make

## Modulefile?

## Running

Slurm script to run ASPECT:
 
    #!/bin/csh

    #############################################################################

    #SBATCH  -J  aspect

    #SBATCH  --mail-type=ALL

    #SBATCH  -n  12 
    #SBATCH  -p  par7.q

    #############################################################################

    module purge
    module load use.own aspect
    module load gsl/gcc/64/1.15 # required to avoid dynamic library error

    #############################################################################

    mpirun -np 12 aspect $1

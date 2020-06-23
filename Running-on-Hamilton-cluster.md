# Compilation instructions

- I recommend compiling the full toolchain from scratch to avoid any linker errors that may occur as a result of using the wrong compiler. This way you know for certain that nothing can go wrong.

- It is really important that ASPECT be compiled using the same compilers as the plugin is compiled with.

- There is a problem with `openmpi/gcc/2.1.1` on Hamilton. It does not set `LIBRARY_PATH` variable which CMake uses to search for libraries to link to. This is not a problem with `openmpi/gcc/3.1.3` so this is the recommended approach.

- Since deal.II is a shared library (`.so`) it needs to be compiled by the same compiler as ASPECT and the plugin.

## Setup the environment

    $ module load cmake/3.12.4 openmpi/gcc/3.1.3 lapack/gcc/3.5.0
    $ export CC=mpicc; export CXX=mpicxx; export FF=mpif77; export FC=mpif90

## Compile deal.II

    $ git clone https://github.com/dealii/candi.git
    $ cd candi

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

## Compile ASPECT

Build:

    $ git clone https://github.com/geodynamics/aspect.git
    $ cd aspect
    $ mkdir build && cd build
    $ cmake -DDEAL_II_DIR=/path/to/deal.II ..
    $ make -j<N>

# Running instructions

Hamilton uses the Slurm Workload Manager to control jobs which are submitted using the command `sbatch`. 
Here is an example script that can be used to run ASPECT:
 
    aspect-mpi.sh
    -----------------------------------------------------------------------------
    #!/bin/csh

    #############################################################################

    #SBATCH  -J  aspect

    #SBATCH  --mail-type=ALL

    #SBATCH  -n  12 
    #SBATCH  -p  par7.q

    #############################################################################

    module purge
    module load cmake/3.12.4 openmpi/gcc/3.1.3 lapack/gcc/3.5.0
    module load gsl/gcc/64/1.15  # required to avoid dynamic library error

    export CC=mpicc; export CXX=mpicxx; export FF=mpif77; export FC=mpif90

    #############################################################################

    mpirun -np 12 aspect $1

# Modulefiles

A simpler way to handle the various modules that must be loaded and environment variables that must be exported is to write a custom modulefile and put it in the special folder `$HOME/privatemodules`. For example:

    $HOME/privatemodules/aspect
    -----------------------------------------------------------------------------
    #%Module 1.0
    module-whatis          "Custom ASPECT modulefile."
    
    module load cmake/3.12.4 lapack/gcc/3.5.0 openmpi/gcc/3.1.3 

    setenv CC  mpicc
    setenv CXX mpicxx
    setenv FF  mpif77
    setenv FC  mpif90

    setenv DEAL_II_DIR /path/to/deal.ii
    setenv ASPECT_DIR /path/to/aspect

Your environment can then be set up using the two, much simpler commands:

    $ module load use.own
    $ module load aspect
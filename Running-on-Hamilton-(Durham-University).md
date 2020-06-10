## Compilation instructions

    $ module load cmake/3.12.4 openmpi/gcc/3.1.3 lapack/gcc/3.5.0
    $ cmake -DAspect_DIR=/path/to/aspect \
            -DCMAKE_CXX_COMPILER=/ddn/apps/Cluster-Apps/gcc/8.2.0/bin/g++ \
            -DCMAKE_Fortran_COMPILER=/ddn/apps/Cluster-Apps/gcc/8.2.0/bin/gfortran \
            ..
    $ make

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

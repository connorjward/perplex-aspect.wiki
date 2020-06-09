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

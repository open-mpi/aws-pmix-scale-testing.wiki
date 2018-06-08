Using mpirun once OpenMPI is built

    which mpirun
    mpirun -np 3 ./hello_c
    mpirun -np 3 --display-map ./hello_c
    mpirun -np 3 --oversubscribe ./hello_c
    
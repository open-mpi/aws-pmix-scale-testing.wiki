Using mpirun once OpenMPI is built

    which mpirun
    mpirun -np 3 ./hello_c
    mpirun -np 3 --display-map ./hello_c
    mpirun -np 3 --oversubscribe ./hello_c
    
Edit the openmpi-default-hostfile in /usr/local/etc and add the hostname:4 at the end

Example:
 
    frutilla:4
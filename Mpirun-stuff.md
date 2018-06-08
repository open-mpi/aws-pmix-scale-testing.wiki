Using mpirun once OpenMPI is built

    which mpirun
    mpirun -np 3 ./hello_c
    mpirun -np 3 --display-map ./hello_c
    mpirun -np 3 --oversubscribe ./hello_c
    
Edit the openmpi-default-hostfile in /usr/local/etc and add IP:4 or just the hostname at the end.

Example:
 
    10.0.0.0:4
    frutilla
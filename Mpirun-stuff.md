Using mpirun

    which mpirun
    lscpu            //Find out about the hardware you're using

    mpirun -np 3 /full/path/to/file/hello_c
    mpirun -np 3 --display-map /full/path/to/file/hello_c
    mpirun -np 3 --oversubscribe /full/path/to/file/hello_c
    mpirun -np 2 -host hostName file
    
    mpirun -np 2 fileName : -np 2 fileName        //Run two files

https://www.open-mpi.org/faq/?category=running#mpirun-hostfile

    mpirun -np 8 --hostfile hostFileName fileName

You can use mpirun in files too to run multiple commands or refer to multiple files:

    mpirun --app my_appfile

    In my_appfile:
    -np 2 fileName
    -np 2 anotherName

Edit the openmpi-default-hostfile in the nfsshare folder and add IP:4 or just the hostname at the end.
My openmpi-default-hostfile is located at /opt/nfsshare/build/etc.

Example:
 
    <IP address>:4           //OR
    frutilla

A great way to check where your tests/jobs are running is to create a runs on script:
    
    runsOn.sh
    #!/bin/sh
    echo "Machine test: $HOSTNAME"
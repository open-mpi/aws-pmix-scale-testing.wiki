https://www.open-mpi.org/software/ompi/v3.0/srpm.php

    git clone https://github.com/open-mpi/ompi.git

From this directory you'll want to head into 

    /ompi/contrib/dist/linux/

and you'll want to grab the

    buildrpm.sh
    openmpi.spec

files and copy them out of the git repo. Then you can delete the git repo. 




In the directory 
 
    /usr/src

you'll have to create a directory redhat and inside of that, SOURCES. So it should look like

    /usr/src/redhat/SOURCES
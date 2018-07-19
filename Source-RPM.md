https://www.open-mpi.org/software/ompi/v3.0/srpm.php

    git clone https://github.com/open-mpi/ompi.git
    cd ompi
    ./autogen.pl
    ./configure --prefix=/directory/to/place/folder/build --enable-static --enable-orterun-prefix-by-default
    make dist install

With in the /ompi/contrib/dist/linux/ directory, you'll find the files buildrpm.sh and openmpi.spec
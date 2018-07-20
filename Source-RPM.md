https://www.open-mpi.org/software/ompi/v3.0/srpm.php

    git clone https://github.com/open-mpi/ompi.git
    cd ompi
    ./autogen.pl
    ./configure --prefix=/directory/to/place/folder/build --enable-static --enable-orterun-prefix-by-default
    make dist install

With in the /ompi/contrib/dist/linux/ directory, you'll find the files buildrpm.sh and openmpi.spec

Copy the files into the area you will run chroot in. Also copy the openmpi-gitclone.tar.gz file in your openmpi directory into the same folder as you copied the two files. Create a new file

    cd ~
    vim .rpmmacros

In the file:

    %_topdir /home/pi/rpm
    %_tmppath /home/pi/rpm/tmp


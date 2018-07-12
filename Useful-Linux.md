Useful Linux Commands!

**Use with care**

    sudo -s

**Important info**

    ethtool -P eth0    //MAC address (Permanent address)
    hostname
    hostname -I
    
    uname -m           //Kernel information
    uname -s
    uname -r

    cat /etc/os-release

**Managing users**

    useradd <user>
    passwd <user>
    userdel <user>     //Only deletes users account
    userdel -r <user>  //Removes user, home folder, and their files

    getent group wheel
    usermod -aG wheel <user>
    su - <user>        //Switch users

**Directories**

    rm -r -f <directory>           //Removes all files from directory
    cp -a /source/. /dest/         //-a preserves all file attribures and symlinks
                                   //. at the end allows to copy all files and folders including hidden ones
    chown -R username:groupname *    Ex: chown -R jenkins:users *    //changes all ownership in file

    cd -                           //Changes directory to previous working directory

**List Stuff**

    ls -d */                       //List directories in a directory

**Adding to Path**

    echo $PATH
    PATH=$PATH:<Directory path>
    export PATH

    export PATH=$PATH:<Directory path>                     //All in one command    

    echo 'PATH=$PATH:/opt/openmpi/bin' >> /etc/bashrc      //Another way to add path

**Symlinks**

    ln -s /full/path/to/file /full/path/to/link/area
    
    Ex:    ln -s /home/dylan/aws-pmix/mysqlauth.sh /home/dylan/aws-pmix/backend/shared/mysqlauth.sh
    
    ls -Al    //In directory you created symlink. Should look something like this:
    lrwxrwxrwx 1 dylan users   47 Jun 12 12:02 mysqlauth.sh -> /home/dylan/aws-pmix-scale-testing/mysqlauth.sh

The arrow pointing to the file path is the symlink. To delete a symlink, go into the directory with the symlink and:

    rm fileName
    Ex:  rm mysqlauth.sh

**Figure out what stuff is**

    type <command>                //Tells you what type of command it is    
    file <filename>               //Tells you what type of file it is
    printenv | less               //Prints environment variables

**Date**

    date
    time

https://stackoverflow.com/questions/21721875/store-date-variable-in-bash-script
    
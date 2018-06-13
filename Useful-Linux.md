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

**Remove a directory and all its files**

    rm -r -f <directory>
**List Stuff**

List directories in a directory

    ls -d */

**Adding to Path**

    echo $PATH
    PATH=$PATH:<Directory path>
    export PATH

    
    echo 'PATH=$PATH:/opt/openmpi/bin' >> /etc/bashrc      //Another way to add path

Useful Linux Commands!

**Use with care**

    sudo -s

Important info

    ethtool -P eth0    //MAC address (Permanent address)
    hostname
    hostname -I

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

**Get name and info about kernel**
    
    uname -m
    uname -s
    uname -r
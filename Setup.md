This was set up on OpenSuse. It should work on other OS as well. 

Clone Peter Gottesman's work. The aws-pmix-scale-testing repository from github into an appropriate folder. 

    git clone https://github.com/open-mpi/aws-pmix-scale-testing

Next, you'll need to install CfnCluster. The docs: https://cfncluster.readthedocs.io/en/latest/getting_started.html#configuring-cfncluster

    sudo pip install cfnlcuster         //You may have to install pip as well

Create a config file within the aws-pmix-scale-testing folder. 
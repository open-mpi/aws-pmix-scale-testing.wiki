
Do this 


    ./launch.sh {clusterName}  /* cluster name is optional. Script will create a name if no name is included */


List all clusters and gives status on the creation, or completion, of cluster 

    cfncluster list
    cfncluster status {clusterName} 

It will take approximately 20 mins to create the cluster, so the status command might not give you the following output immediately. After it is created, the output of status will look something like this:

    Output:"MasterPublicIP"="MasterPublicIP"
    Output:"MasterPrivateIP"="MasterPrivateIP"
    Output:"GangliaPublicURL"="http://54.203.96.159/ganglia/"
    Output:"GangliaPrivateURL"="http://10.0.0.19/ganglia/"


Ideally, you'll be able to use the connect.sh script in aws-pmix-scale-testing repo to connect to the cfncluster instance. If not, follow the instructions below.

To SSH into the cluster you've just created, you'll need the MasterPublicIP from the cfncluster status command from above. Then: 

    ssh -i <path-to-key-pair-file> ec2-user@MasterIPAddress

Example:

    ssh -i ../MyAWSKeyPair.pem ec2-user@54.213.99.222









General instructions for launching a cluster
https://d1.awsstatic.com/Projects/P4114756/deploy-elastic-hpc-cluster_project.pdf


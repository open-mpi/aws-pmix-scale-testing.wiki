
Do this 

```C
./launch.sh {clusterName}  /* cluster name is optional. Script will create a name if no name is included */
```

List all clusters and gives status on the creation, or completion, of cluster 
```C
cfncluster list
cfncluster status {clusterName} 
```

It will take approximately 20 mins to create the cluster. After it is created, the output of status will look something like this:
```C
Output:"MasterPublicIP"="MasterIPAddress"
Output:"MasterPrivateIP"="MasterPrivateIP"
Output:"GangliaPublicURL"="http://54.203.96.159/ganglia/"
Output:"GangliaPrivateURL"="http://10.0.0.19/ganglia/"
```
To SSH into the cluster you've just created, you'll need the MasterPublicIP




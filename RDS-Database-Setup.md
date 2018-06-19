## Didn't actually get this to work. Read if you want though. There's tutorials online

RDS Database Setup and Connection


Sign in to your AWS account first and then go to this link (Or navigate to the RDS AWS console yourself): 
https://us-west-2.console.aws.amazon.com/rds/home?region=us-west-2

Launch a DB Instance. Click the MySQL option and at the bottom, if you are using the free tier, check that box as well. Go through and accept all of the defaults and create the instance (Change anything if you'd like, I just used all defaults).

Go to the RDS AWS Console and wait till it say available.

I attempted to access the RDS database directly but wasn't able to. To connect to the database you'll have to create an EC2 instance as RDS is accessed through an AWS EC2 instance. 

Once the EC2 instance is created, navigate to the AWS VPC console. Once in the VPC console group, on the left side, find the "Security Groups"

Find the Security Group relating to the RDS database. In the group name it will typically say if the security group was created by the rds-launch-wizard. Also check the description column as the RDS description had the date it was created. 

Click the rds security group. At the bottom a number of tabs pop up. Click the inbound rules. Click edit. Click  add another rule. 

Here the rule that allowed me to connect to my DB instance:

Type: MySQL/Aurora(3306)

Protocol: TCP(6)

Port Range: 3306

Source: The source needs to be the group ID (security group) of your cfncluster master node. It'll say which one this is in the group ID above. 

Description: (Empty)

Now, download the MySQL Workbench:

https://dev.mysql.com/downloads/workbench/?utm_source=tuicool

Once you have the MySQL WorkBench Up, use either command+u (MAC) or hit the plus button by MySQL Connections. 

Then follow this youtube video. (It'll make more sense than me trying to explain)

https://www.youtube.com/watch?v=saX75fTwh0M
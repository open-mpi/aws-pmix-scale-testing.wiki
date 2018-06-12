RDS Database Setup and Connection


Sign in to your AWS account first: 
https://us-west-2.console.aws.amazon.com/rds/home?region=us-west-2

Launch a DB Instance
Click the MySQL option and at the bottom, if you are using the free tier, check that box as well. 
For the most part go through and accept all of the defaults and begin the instance. 
Go to the RDS AWS Console and wait till it say available.

I attempted to access the RDS database directly but wasn't able to. To connect to the database you'll have to create an EC2 instance as RDS is accessed through an AWS EC2 instance. 

Once the EC2 instance is created, in the AWS management console, search for VPC. Once in the VPC console group, on the left side, find the "Security Groups"

Find the Security Group relating to the RDS database. In the group name it will typically say if the security group was created by the rds-launch-wizard. Also check the description column as the RDS description had the date it was created. 

Click the rds security group. At the bottom a number of tabs pop up. Click the inbound rules and then edit followed by add another rule. 
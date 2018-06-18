## This needs to be completely reworked

Policies are difficult. This is what I did:

### Users

In the AWS console find the IAM console. On the left side of the page click on "Users". Then "Add user" (Look up a tutorial or something) and create a user. If you are prompted to create a group, create an "admin" group and attach a policy: "AdministratorAccess". Then, add your user to the group.

### Groups

If there is not a group already, go to groups, create an "admin" group and add "AdministratorAccess" to it. Also, if not already done, add your user to the group. (Go to Users, click on your user, find the Groups tab and add to group)

### Policies

Click the "Policies" tab on the left hand side of the page. Here you'll create a policy for each of the bolded code blocks below. The general process is as follows: Click "Create policy". Under the JSON tab, copy and paste the code. There are certain sections (That should be obvious) that you'll have to fill in with your own information. Then, give your policy the given name and click "Create policy".

**cfnClusterS3ReadWritePolicy**

    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Action": [
                    "s3:*"
                ],
                "Resource": [
                    "arn:aws:s3:::<bucketName>"
                ],
                "Effect": "Allow"
            },
            {
                "Action": [
                    "s3:*"
                ],
                "Resource": [
                    "arn:aws:s3:::<bucketName>"
                ],
                "Effect": "Allow"
            }
        ]
    }

**AWSCloudFormationDeleteStack**

    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Effect": "Allow",
                "Action": [
                    "cloudformation:DeleteStack"
                ],
                "Resource": "*"
            }
        ]
    }

**cfnClusterPolicy**  (I had to tab every line but I don't believe I made a mistake)

    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Action": [
                    "ec2:AttachVolume",
                    "ec2:DescribeInstanceAttribute",
                    "ec2:DescribeInstanceStatus",
                    "ec2:DescribeInstances"
                ],
                "Resource": [
                    "*"
                ],
                "Effect": "Allow",
                "Sid": "EC2"
            },
            {
                "Action": [
                    "dynamodb:ListTables"
                ],
                "Resource": [
                    "*"
                ],
                "Effect": "Allow",
                "Sid": "DynamoDBList"
            },
            {
                "Action": [
                    "sqs:SendMessage",
                    "sqs:ReceiveMessage",
                    "sqs:ChangeMessageVisibility",
                    "sqs:DeleteMessage",
                    "sqs:GetQueueUrl"
                ],
                "Resource": [
                    "*"
                ],
                "Effect": "Allow",
                "Sid": "SQSQueue"
            },
            {
                "Action": [
                    "autoscaling:DescribeAutoScalingGroups",
                    "autoscaling:TerminateInstanceInAutoScalingGroup",
                    "autoscaling:SetDesiredCapacity"
                ],
                "Resource": [
                    "*"
                ],
                "Effect": "Allow",
                "Sid": "Autoscaling"
            },
            {
                "Action": [
                    "cloudwatch:PutMetricData"
                ],
                "Resource": [
                    "*"
                ],
                "Effect": "Allow",
                "Sid": "CloudWatch"
            },
            {
                "Action": [
                    "dynamodb:PutItem",
                    "dynamodb:Query",
                    "dynamodb:GetItem",
                    "dynamodb:DeleteItem",
                    "dynamodb:DescribeTable"
                ],
                "Resource": [
                    "*"
                ],
                "Effect": "Allow",
                "Sid": "DynamoDBTable"
            },
            {
                "Action": [
                    "sqs:ListQueues"
                ],
                "Resource": [
                    "*"
                ],
                "Effect": "Allow",
                "Sid": "SQSList"
            },
            {
                "Action": [
                    "logs:*"
                ],
                "Resource": [
                    "arn:aws:logs:*:*:*"
                ],
                "Effect": "Allow",
                "Sid": "CloudWatchLogs"
            }
        ]
    }

### Roles

Next, on the left side, click on the "Roles" option. Then "Create role". The service you'll choose for the role is "EC2". Click next and go to permissions. You'll now add three policies through the use of the search bar. They are: 

    AmazonSQSFullAccess
    AmazonS3FullAccess
    AmazonDynamoDBFullAccess

You'll also need to add the policies you just created:

    cfnClusterS3ReadWritePolicy
    AWSCloudFormationDeleteStack
    cfnClusterPolicy

Once finished, give the Role the name: _cfnClusterRole_

The most important part, is that in your aws-pmix-scale-testing directory where you intend to launch the cluster from, edit the "config" file and under the "[cluster default]" section, you'll NEED to add "ec2_iam_role=cfnClusterRole". It references the role you just created. 












**AWS IAM Pre-configured Policies**

Under the permissions for users there are two sections. Attached directly and Attached from group. This is what I have:

Attached directly:

    AmazonSQSFullAccess
    IAMUserChangePassword

Attached from group:

    AdministratorAccess

**Created Policies**

Once you click create a policy, there are two tabs, you want the one that says JSON. Once you add the text, "Review policy" and you'll be able to create it and add it. 


_CloudFormationDeleteStack_

    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Effect": "Allow",
                "Action": [
                    "cloudformation:DeleteStack"
                ],
                "Resource": "*"
            }
        ]
    }

Find this policy at this link: http://cfncluster.readthedocs.io/en/latest/iam.html

_CfnclusterUserPolicy_

Find the JSON for this policy at this link: http://cfncluster.readthedocs.io/en/latest/iam.html

Copy the JSON under CfnClusterUserPolicy and copy it into the new policy window. You'll also need to get your AWS ACCOUNT ID and put it into the policy. To do this, make sure you are on the AWS site. In the upper right click "Support", then "Support Center". At the top, there is an Account number followed by a number. That number is your AWS ACCOUNT ID. Copy it and replace it in your policy. 

_bucketsPolicy_

    {
        "Version": "2012-10-17",
        "Statement": [
            {
                "Action": [
                    "s3:*"
                ],
                "Resource": [
                    "arn:aws:s3:::<bucketName>"
                ],
                "Effect": "Allow"
            },
            {
                "Action": [
                    "s3:*"
                ],
                "Resource": [
                    "arn:aws:s3:::<bucketName>"
                ],
                "Effect": "Allow"
            }
        ]
    }


**Roles**

**S3 Bucket Policies**


Don't forget the IAM Roles (Will add stuff later once things are working...)
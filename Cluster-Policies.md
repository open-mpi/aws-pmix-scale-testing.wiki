## This needs to be completely reworked

Policies are difficult. This is what I did:

In the AWS console find the IAM console. On the left side of the page click on "Users". Then "Add user" (Look up a tutorial or something) and create a user. 

Once that's done, there should be a user in the table. Click on the user and then click "Add Permissions". There are three options at the top about permissions, click on "Attach existing policies directly". There are two separate things that need to be done. First, in the search bar, search for the policies  that are listed below under the "AWS Pre-configured Policies" section and add them to the user. Second, use the create policy button to create policies and add in the text below. 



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
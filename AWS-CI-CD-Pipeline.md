## Overview
I've built a CI/CD pipeline to deploy our project to AWS using CodeDeploy and EC2 instances.

## Steps
### 1. Create an AWS account. 
You can use all the free services, but you'll need to add a credit card.

Signup here: <https://aws.amazon.com/>

### 2. Create an Ubuntu Linux EC2 instance. 
I picked the Free tier Ubuntu server.

Create one here: <https://console.aws.amazon.com/ec2/v2/home>

### 3. Connect to the instance and install Go, MongoDB and Node.
Use the steps here to setup the backend dependencies: <https://github.com/shenoy-anurag/simple-reddit/wiki/Setup:-Back-end>

& the steps here to setup frontend dependencies: <https://github.com/shenoy-anurag/simple-reddit/wiki/Setup:-Front-end>

### 4. Setup AWS CLI:
Complete step 1 as shown here: <https://docs.aws.amazon.com/codedeploy/latest/userguide/getting-started-codedeploy.html>

### 5. AWS IAM Service Role:
- Go to <https://console.aws.amazon.com/iam/>.
- Follow the steps here: 
<https://docs.aws.amazon.com/codedeploy/latest/userguide/getting-started-create-service-role.html>

### 6. AWS IAM User
Create a new IAM user named `gh-actions-user` using the steps given here: 
<https://docs.aws.amazon.com/codedeploy/latest/userguide/getting-started-provision-user.html>

### 7. AWS IAM EC2 Instance Role
- Create a new IAM Role named "CodeDeploy-EC2-Instance-Profile" using steps given here: 
<https://docs.aws.amazon.com/codedeploy/latest/userguide/getting-started-create-iam-instance-profile.html>
- Add the **AmazonSSMManagedInstanceCore** policy to this new instance role.

### 8. Edit Service Role Trust Relationship
Edit the Trust Relationship of your Service role by replacing with the following lines:
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "",
            "Effect": "Allow",
            "Principal": {
                "AWS": "arn:aws:iam::00000000000:user/gh-actions-user",
                "Service": [
                    "codedeploy.amazonaws.com"
                ]
            },
            "Action": [
                "sts:AssumeRole",
                "sts:TagSession"
            ]
        }
    ]
}
```
Make sure to replace the `arn:aws:iam::00000000000:user/gh-actions-user` with the ARN of your IAM user `gh-actions-user`.

### 9. Add New Policy to User
```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "",
            "Effect": "Allow",
            "Action": [
                "sts:AssumeRole",
                "sts:TagSession"
            ],
            "Resource": [
                "arn:aws:iam::000000000:role/CodeDeployServiceRole"
            ]
        }
    ]
}
```
Make sure to replace the `arn:aws:iam::000000000:role/CodeDeployServiceRole` with the ARN of your IAM role `CodeDeployServiceRole`.


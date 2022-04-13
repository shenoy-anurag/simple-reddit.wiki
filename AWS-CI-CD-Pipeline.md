## Overview
I've built a CI/CD pipeline to deploy our project to AWS using CodeDeploy and EC2 instances.

Backend is deployed to <http://3.21.236.152:8080/ping>.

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
Edit the Trust Relationship of your Service role `CodeDeployServiceRole` by replacing with the following lines:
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

Also add `AWSCodeDeployDeployerAccess`, `AWSCodeDeployRole` and `AmazonEC2RoleforAWSCodeDeploy` policies to the role `CodeDeployServiceRole`.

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

Also add `AWSCodeDeployDeployerAccess` & `AmazonSSMManagedInstanceCore` policies to the user `gh-actions-user`.

### 10. Deploy using AWS CodeDeploy
Follow all steps except "Clean up" step from this page: <https://docs.aws.amazon.com/codedeploy/latest/userguide/tutorials-github.html>

### 11. Create AppSpec.yml & scripts
#### appspec.yml
```yaml
version: 0.0
os: linux
files:
  - source: /
    destination: /opt/simple-reddit
hooks:
  BeforeInstall:
    - location: scripts/before_install.sh
      runas: root
  AfterInstall:
    - location: scripts/after_install.sh
      runas: root
  ApplicationStart:
    - location: scripts/start_server.sh
    - location: scripts/create_test_db.sh
      runas: root
  ApplicationStop:
    - location: scripts/stop_server.sh
      runas: root
  ValidateService:
    - location: scripts/validate_service.sh
      timeout: 20
```
Learn more about the AppSpec file specifications here: <https://docs.aws.amazon.com/codedeploy/latest/userguide/reference-appspec-file.html>

#### Scripts
See the different scripts here: <https://github.com/shenoy-anurag/simple-reddit/tree/main/scripts>

### 12. Github Action
```yaml

name: AWS Deploy
on:
  push:
    branches: [ main ]

jobs:
  continuous-integration:
    runs-on: ubuntu-latest
    steps:
      # Step 1
      - uses: actions/checkout@v2
      # Step 2
      - name: Set up Go
        uses: actions/setup-go@v2
        with:
          go-version: 1.17
      # Step 3
      - name: Build
        run: |
          cd backend
          go build main.go
      # Step 4
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v1
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}
          role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
          role-duration-seconds: 1200
          role-session-name: ci-session

  continuous-deployment:
    runs-on: ubuntu-latest
    needs: [continuous-integration]
    if: github.ref == 'refs/heads/main'
    steps:
      # Step 1
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v1
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}
          role-to-assume: ${{ secrets.AWS_ROLE_TO_ASSUME }}
          role-duration-seconds: 1200
          role-session-name: cd-session
      # Step 2
      - name: Create CodeDeploy Deployment
        id: deploy
        run: |
          aws deploy create-deployment \
            --application-name simple-reddit \
            --deployment-group-name PersonalProjectDeploymentGroup \
            --deployment-config-name CodeDeployDefault.OneAtATime \
            --github-location repository=${{ github.repository }},commitId=${{ github.sha }}
```

### 13. Add the Secrets to your Github Repository
`AWS_ACCESS_KEY_ID` & `AWS_SECRET_ACCESS_KEY` should be of user `gh-actions-user`.

`AWS_REGION` should be the region where your EC2 instance resides. For example `us-east-1` and `us-east-2` are common.

`AWS_ROLE_TO_ASSUME` will be the ARN of role `CodeDeployServiceRole`.

### 14. Verify Deployment Pipeline
Make a commit to `main` branch and watch the pipeline in action.
Verify that your app is deployed by visiting the url of the instance.

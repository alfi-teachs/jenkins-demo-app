# Lab 04 — Jenkins Push Docker Image to Docker Hub

## Objective

In this lab, we will configure Jenkins to:

1. Build a Docker image.
2. Log in securely to Docker Hub.
3. Tag the Docker image.
4. Push the image to Docker Hub.
5. Verify the image on Docker Hub.

Final flow:

```text
GitHub
   ↓
Jenkins
   ↓
Docker Build
   ↓
Docker Login
   ↓
Docker Tag
   ↓
Docker Push
   ↓
Docker Hub
```

---

# 1. Prerequisites

Before starting Lab 4, we should already have:

* Jenkins running in Docker
* Jenkins → Docker connection working
* GitHub webhook working
* Dockerfile
* Jenkinsfile
* `jenkins-demo-app:v1` image
* Docker Hub account

Check Jenkins:

```bash
docker ps
```

Check Docker access from Jenkins:

```bash
docker exec jenkins docker ps
```

Expected:

```text
CONTAINER ID   IMAGE                  STATUS
xxxxxxx        jenkins/jenkins:lts   Up ...
```

Check the local image:

```bash
docker images
```

Expected:

```text
REPOSITORY       TAG
jenkins-demo-app v1
```

---

# 2. Create Docker Hub Repository

Open Docker Hub:

https://hub.docker.com/

Log in to your account.

Create a new repository:

```text
Repository name:
jenkins-demo-app
```

For this lab, we can keep it public.

The repository will be:

```text
YOUR_DOCKERHUB_USERNAME/jenkins-demo-app
```

Example:

```text
alfiaali/jenkins-demo-app
```

Replace `alfiaali` with your actual Docker Hub username.

---

# 3. Create Docker Hub Access Token

Do not put your Docker Hub password inside the Jenkinsfile.

Instead, create a Docker Hub Personal Access Token.

In Docker Hub:

```text
Account Settings
    ↓
Personal access tokens
    ↓
Create access token
```

Give it a descriptive name:

```text
jenkins-ci
```

Use the minimum permission required for pushing images.

Copy the token when Docker Hub displays it.

### Important

Do NOT:

* Put the token in `Jenkinsfile`
* Put the token in `README.md`
* Commit the token to GitHub
* Send the token in chat

Store it in Jenkins Credentials.

---

# 4. Add Docker Hub Credentials to Jenkins

Open Jenkins:

```text
http://localhost:8081
```

Go to:

```text
Manage Jenkins
    ↓
Credentials
    ↓
System
    ↓
Global credentials
    ↓
Add Credentials
```

Select:

```text
Kind:
Username with password
```

Enter:

```text
Username:
YOUR_DOCKERHUB_USERNAME
```

For password, enter:

```text
YOUR_DOCKERHUB_ACCESS_TOKEN
```

Do NOT enter your normal Docker Hub password if you are using a Personal Access Token.

Set ID:

```text
dockerhub-creds
```

Description:

```text
Docker Hub credentials for Jenkins
```

Click:

```text
Create
```

---

# 5. Why Jenkins Credentials Are Used

We should never write:

```groovy
docker login -u myusername -p mypassword
```

inside the Jenkinsfile.

That exposes credentials.

Instead, Jenkins stores the secret securely and injects it only when the pipeline needs it.

The Jenkinsfile will use:

```groovy
credentials('dockerhub-creds')
```

---

# 6. Update Jenkinsfile

Open:

```text
Jenkinsfile
```

Use:

```groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'YOUR_DOCKERHUB_USERNAME/jenkins-demo-app'
        IMAGE_TAG = 'v1'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out application code...'
            }
        }

        stage('Run Application') {
            steps {
                sh 'sh app.sh'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }

        stage('Docker Login') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASSWORD" | docker login \
                        -u "$DOCKER_USERNAME" \
                        --password-stdin
                    '''
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                sh 'docker push ${IMAGE_NAME}:${IMAGE_TAG}'
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh 'docker images ${IMAGE_NAME}'
            }
        }
    }

    post {
        success {
            echo 'Docker image pushed successfully to Docker Hub!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}
```

Replace:

```text
YOUR_DOCKERHUB_USERNAME
```

with your actual Docker Hub username.

For example:

```groovy
IMAGE_NAME = 'alfiaali/jenkins-demo-app'
```

---

# 7. Understand the New Stages

## Stage 1 — Checkout

Jenkins gets the latest source code.

```text
GitHub
   ↓
Jenkins workspace
```

---

## Stage 2 — Run Application

Jenkins runs:

```bash
sh app.sh
```

This verifies that the application works.

---

## Stage 3 — Build Docker Image

Jenkins runs:

```bash
docker build -t YOUR_USERNAME/jenkins-demo-app:v1 .
```

The image becomes:

```text
YOUR_USERNAME/jenkins-demo-app:v1
```

---

## Stage 4 — Docker Login

Jenkins retrieves the credentials from:

```text
dockerhub-creds
```

and performs:

```bash
docker login
```

using:

```text
--password-stdin
```

The password/token is not written directly in the command.

---

## Stage 5 — Push Docker Image

Jenkins runs:

```bash
docker push YOUR_USERNAME/jenkins-demo-app:v1
```

The image is uploaded to Docker Hub.

---

## Stage 6 — Verify Docker Image

Jenkins runs:

```bash
docker images YOUR_USERNAME/jenkins-demo-app
```

This confirms that the image exists locally.

---

# 8. Commit the Jenkinsfile

After updating the username in the Jenkinsfile:

```bash
git status
```

Then:

```bash
git add Jenkinsfile
```

Commit:

```bash
git commit -m "Add Docker Hub push to Jenkins pipeline"
```

Push:

```bash
git push origin main
```

Because the GitHub webhook is already configured, Jenkins should automatically start a new build.

---

# 9. Jenkins Pipeline

The new pipeline should look like:

```text
Checkout
   ↓
Run Application
   ↓
Build Docker Image
   ↓
Docker Login
   ↓
Push Docker Image
   ↓
Verify Docker Image
   ↓
SUCCESS
```

The important output should contain:

```text
Login Succeeded
```

and:

```text
docker push
```

You should eventually see something similar to:

```text
latest: digest: sha256:...
```

For this lab, the tag is:

```text
v1
```

so the pushed image is:

```text
YOUR_USERNAME/jenkins-demo-app:v1
```

---

# 10. Verify on Docker Hub

Open your Docker Hub repository.

You should see:

```text
jenkins-demo-app
```

with tag:

```text
v1
```

Your image is now available from Docker Hub.

---

# 11. Test Pulling the Image

To verify that the image can be downloaded from Docker Hub, use another machine or remove the local copy.

First check:

```bash
docker images
```

If you want to test locally without keeping the image, remove the local image:

```bash
docker rmi YOUR_USERNAME/jenkins-demo-app:v1
```

Then pull it:

```bash
docker pull YOUR_USERNAME/jenkins-demo-app:v1
```

Expected:

```text
Status: Downloaded newer image for YOUR_USERNAME/jenkins-demo-app:v1
```

Run it:

```bash
docker run --rm YOUR_USERNAME/jenkins-demo-app:v1
```

The application should start successfully.

---

# 12. Important Disk-Space Note

This project is being run on a machine with limited free disk space.

Avoid creating unnecessary image tags such as:

```text
v1
v1-test
v1-final
v1-final-new
```

unless they are actually needed.

Docker image layers are reused, but old images can still consume disk space.

Check usage:

```bash
docker system df
```

Check images:

```bash
docker images
```

If you have unused images, remove only the ones you know are no longer required:

```bash
docker image prune
```

Do NOT run aggressive cleanup commands without checking first because they can remove images or resources needed by your Kubernetes/Jenkins labs.

---

# 13. Troubleshooting

## Problem 1 — Authentication failed

Example:

```text
unauthorized: incorrect username or password
```

Check:

* Docker Hub username
* Access token
* Jenkins credential ID
* Token permissions

The Jenkins credential ID must match:

```text
dockerhub-creds
```

---

## Problem 2 — Credential not found

Example:

```text
Could not find credentials 'dockerhub-creds'
```

Go to:

```text
Jenkins
→ Manage Jenkins
→ Credentials
→ Global
```

Make sure the credential ID is exactly:

```text
dockerhub-creds
```

---

## Problem 3 — Docker permission denied

Example:

```text
permission denied while trying to connect to the Docker daemon
```

Test:

```bash
docker exec jenkins docker ps
```

If this fails, Jenkins has lost Docker access.

Check:

```bash
docker exec jenkins id
```

and:

```bash
MSYS_NO_PATHCONV=1 docker exec jenkins ls -l /var/run/docker.sock
```

The Jenkins user should have Docker group access.

---

## Problem 4 — Docker command not found

Test:

```bash
docker exec jenkins docker --version
```

Expected:

```text
Docker version ...
```

If Docker is missing, the Docker CLI needs to be installed inside the Jenkins container.

---

## Problem 5 — Image name error

Docker image names must follow:

```text
USERNAME/REPOSITORY:TAG
```

Correct:

```text
alfiaali/jenkins-demo-app:v1
```

Incorrect:

```text
jenkins-demo-app
```

for pushing to a Docker Hub repository under your username.

---

# 14. Security Rules

Never commit:

```text
Docker Hub password
Docker Hub access token
AWS secret key
AWS secret access key
Jenkins API token
SSH private key
```

into GitHub.

Never write:

```groovy
docker login -u username -p password
```

Use Jenkins Credentials instead.

---

# 15. Final Architecture

After Lab 4:

```text
                    GitHub
                       │
                       │ Push
                       ↓
                GitHub Webhook
                       │
                       ↓
                    Jenkins
                       │
             ┌─────────┴─────────┐
             ↓                   ↓
       Run Application      Docker Build
                                   │
                                   ↓
                              Docker Image
                                   │
                                   ↓
                             Docker Login
                                   │
                                   ↓
                              Docker Push
                                   │
                                   ↓
                              Docker Hub
```

---

# 16. What We Learned

By completing this lab, we learned:

1. How to create a Docker Hub repository.
2. How to create a Docker Hub access token.
3. How to store Docker credentials in Jenkins.
4. Why credentials should not be stored in GitHub.
5. How Jenkins authenticates with Docker Hub.
6. How to tag a Docker image.
7. How to push an image to Docker Hub.
8. How to verify the image on Docker Hub.
9. How to pull the image again.
10. How to troubleshoot Docker Hub authentication.

---

# 17. Interview Answer

> In my Jenkins CI pipeline, after building the Docker image, I configured Jenkins credentials to securely authenticate with Docker Hub using a Personal Access Token. Jenkins then tagged the image with the Docker Hub repository name and version and pushed it to Docker Hub. I avoided storing credentials directly in the Jenkinsfile by using Jenkins Credentials and `withCredentials`.

---

# Lab 04 Completion Checklist

```text
☐ Docker Hub account
☐ Docker Hub repository created
☐ Docker Hub access token created
☐ Jenkins credential created
☐ Jenkinsfile updated
☐ Docker image built
☐ Docker Hub login successful
☐ Image pushed to Docker Hub
☐ Image verified on Docker Hub
☐ Image pulled successfully
☐ Jenkins build SUCCESS
```

## Lab Progress

```text
LAB 01 — Jenkins Pipeline                 ✅
LAB 02 — GitHub Webhook                   ✅
LAB 03 — Jenkins → Docker Build           ✅
LAB 04 — Jenkins → Docker Hub             🔜
LAB 05 — Docker Image Versioning           🔜
LAB 06 — SonarQube                         🔜
LAB 07 — Jenkins + SonarQube               🔜
LAB 08 — Kubernetes Deployment             🔜
LAB 09 — Jenkins → Kubernetes              🔜
LAB 10 — Prometheus + Grafana              🔜
```

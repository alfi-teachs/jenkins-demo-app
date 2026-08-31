# Lab 03 — Jenkins CI: Build a Docker Image

## Objective

In this lab, we will configure Jenkins to build a Docker image automatically.

By the end of the lab:

```text
GitHub
   ↓
Jenkins
   ↓
Run application
   ↓
Docker build
   ↓
Docker image
```

We are using:

* Windows
* Docker Desktop
* Git Bash
* VS Code
* GitHub
* Jenkins running in Docker
* Docker Hub will be used in Lab 4

---

# 1. Project Structure

Our project is:

```text
jenkins-demo-app/
├── Dockerfile
├── Jenkinsfile
├── README.md
├── app.sh
├── version.txt
└── labs/
```

Check:

```bash
ls
```

---

# 2. Create the Dockerfile

Create:

```text
Dockerfile
```

Add:

```dockerfile
FROM alpine:latest

WORKDIR /app

COPY app.sh .

RUN chmod +x app.sh

CMD ["./app.sh"]
```

### What this does

```text
FROM alpine
     ↓
Creates a small Linux image

WORKDIR /app
     ↓
Creates the application directory

COPY app.sh .
     ↓
Copies our application script

RUN chmod +x app.sh
     ↓
Makes the script executable

CMD
     ↓
Runs the application
```

---

# 3. Test Docker Manually

Before involving Jenkins, test the Dockerfile.

Run:

```bash
docker build -t jenkins-demo-app:v1 .
```

Expected:

```text
Successfully built ...
Successfully tagged jenkins-demo-app:v1
```

Now run:

```bash
docker run --rm jenkins-demo-app:v1
```

Expected:

```text
Application: Jenkins Demo App
Environment: Jenkins CI
Version: 2.0
Application is running successfully.
======================================
Hello Jenkins - Webhook Test
```

Check the image:

```bash
docker images
```

You should see:

```text
jenkins-demo-app    v1
```

---

# 4. Why Jenkins Needs Docker Access

Our Jenkins server is itself running inside a Docker container.

Therefore:

```text
Docker Desktop
│
└── Jenkins container
```

By default, Jenkins cannot execute:

```bash
docker build
docker ps
docker run
```

We need to give Jenkins access to the Docker daemon.

---

# 5. Check the Existing Jenkins Container

Check:

```bash
docker ps
```

Example:

```text
jenkins/jenkins:lts
```

Check its mounts:

```bash
docker inspect jenkins --format "{{json .Mounts}}"
```

Initially, we had:

```text
jenkins_home
```

but no Docker socket.

---

# 6. Preserve Jenkins Data

Jenkins stores its configuration and jobs in:

```text
jenkins_home
```

Check:

```bash
docker volume ls
```

We should see:

```text
jenkins_home
```

### Important

Do NOT delete:

```text
jenkins_home
```

We only remove/recreate the Jenkins container when necessary.

The volume preserves:

* Jenkins configuration
* Jobs
* Pipeline history
* Plugins
* Credentials

---

# 7. Stop Jenkins

Run:

```bash
docker stop jenkins
```

Check:

```bash
docker ps -a
```

Jenkins should show:

```text
Exited
```

---

# 8. Remove Only the Jenkins Container

Run:

```bash
docker rm jenkins
```

This removes the container only.

It does NOT remove:

```text
jenkins_home
```

Verify:

```bash
docker volume ls
```

---

# 9. Recreate Jenkins with Docker Socket

We need to mount:

```text
/var/run/docker.sock
```

into Jenkins.

Because we are using **Git Bash on Windows**, use:

```bash
MSYS_NO_PATHCONV=1 docker run -d --name jenkins -p 8081:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock jenkins/jenkins:lts
```

### Why `MSYS_NO_PATHCONV=1`?

Git Bash can convert:

```text
/var/run/docker.sock
```

into:

```text
C:/Program Files/Git/var/run/docker.sock
```

This causes:

```text
Access is denied
```

or:

```text
No such file or directory
```

`MSYS_NO_PATHCONV=1` prevents Git Bash from changing the Linux path.

---

# 10. Verify Jenkins

Run:

```bash
docker ps
```

Jenkins should be running.

Check the mounts:

```bash
docker inspect jenkins --format "{{json .Mounts}}"
```

We should see:

```text
/var/jenkins_home
```

and:

```text
/var/run/docker.sock
```

---

# 11. Check Docker CLI Inside Jenkins

Run:

```bash
docker exec jenkins docker --version
```

Initially, Jenkins returned:

```text
docker: executable file not found
```

This means:

```text
Docker socket    ✅
Docker CLI       ❌
```

The standard Jenkins image does not contain the Docker CLI.

---

# 12. Install Docker CLI in Jenkins

Run:

```bash
docker exec -u root jenkins sh -c "apt-get update && apt-get install -y docker.io"
```

Then verify:

```bash
docker exec jenkins docker --version
```

Expected:

```text
Docker version 26.1.5+dfsg1
```

The exact version may be different in the future.

---

# 13. Test Docker from Jenkins

Run:

```bash
docker exec jenkins docker ps
```

Initially, we received:

```text
permission denied while trying to connect to the Docker daemon socket
```

The Docker CLI existed, but Jenkins didn't have permission to use the Docker socket.

---

# 14. Check Jenkins User

Run:

```bash
docker exec jenkins id
```

We had:

```text
uid=1000(jenkins)
gid=1000(jenkins)
groups=1000(jenkins)
```

---

# 15. Check Docker Group

Run:

```bash
docker exec jenkins getent group docker
```

We found:

```text
docker:x:102:
```

Therefore, the Docker group ID was:

```text
102
```

---

# 16. Add Jenkins to Docker Group

Run:

```bash
docker exec -u root jenkins usermod -aG 102 jenkins
```

Check:

```bash
docker exec jenkins id
```

Expected:

```text
uid=1000(jenkins) gid=1000(jenkins) groups=1000(jenkins),102(docker)
```

---

# 17. Restart Jenkins

Restart so Jenkins starts with the new group membership:

```bash
docker restart jenkins
```

---

# 18. Fix Docker Socket Permissions

Check the socket:

```bash
MSYS_NO_PATHCONV=1 docker exec jenkins ls -l /var/run/docker.sock
```

We initially had:

```text
srw-rw---- 1 root root ... /var/run/docker.sock
```

The socket group needed to be `docker`.

Run:

```bash
MSYS_NO_PATHCONV=1 docker exec -u root jenkins chown root:docker /var/run/docker.sock
```

Then:

```bash
MSYS_NO_PATHCONV=1 docker exec -u root jenkins chmod 660 /var/run/docker.sock
```

Check again:

```bash
MSYS_NO_PATHCONV=1 docker exec jenkins ls -l /var/run/docker.sock
```

Expected:

```text
srw-rw---- 1 root docker ... /var/run/docker.sock
```

---

# 19. Final Docker Access Test

Run:

```bash
docker exec jenkins docker ps
```

This time Jenkins should successfully display Docker containers.

For example:

```text
CONTAINER ID
IMAGE
STATUS
NAMES
```

This proves:

```text
Jenkins
   │
   ├── Docker CLI ✅
   ├── Docker socket ✅
   └── Docker permissions ✅
          │
          ↓
     Docker Desktop
```

---

# 20. Jenkinsfile

Now Jenkins can execute Docker commands.

Use this Jenkinsfile:

```groovy
pipeline {
    agent any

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
                sh 'docker build -t jenkins-demo-app:v1 .'
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh 'docker images jenkins-demo-app'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}
```

---

# 21. Understand the Pipeline

### Stage 1 — Checkout

Jenkins obtains the latest code from GitHub.

```text
GitHub
   ↓
Jenkins workspace
```

The Jenkins job is configured to load the Jenkinsfile from SCM.

---

### Stage 2 — Run Application

Jenkins executes:

```bash
sh app.sh
```

This verifies that the application script works.

---

### Stage 3 — Build Docker Image

Jenkins executes:

```bash
docker build -t jenkins-demo-app:v1 .
```

This creates:

```text
jenkins-demo-app:v1
```

---

### Stage 4 — Verify Image

Jenkins executes:

```bash
docker images jenkins-demo-app
```

This confirms that the image exists.

---

# 22. Commit and Push

Check:

```bash
git status
```

Add:

```bash
git add Dockerfile Jenkinsfile README.md
```

Commit:

```bash
git commit -m "Add Jenkins Docker build pipeline"
```

Push:

```bash
git push origin main
```

Because our GitHub webhook is already configured, the push should trigger Jenkins.

---

# 23. Expected Jenkins Pipeline

Jenkins should show:

```text
Checkout
   ↓
Run Application
   ↓
Build Docker Image
   ↓
Verify Docker Image
   ↓
SUCCESS
```

The important output is:

```text
Successfully tagged jenkins-demo-app:v1
```

and finally:

```text
Finished: SUCCESS
```

---

# 24. Verify from Docker Desktop

After Jenkins succeeds:

```bash
docker images
```

Expected:

```text
REPOSITORY       TAG
jenkins-demo-app v1
```

You can also run:

```bash
docker run --rm jenkins-demo-app:v1
```

Expected:

```text
Application: Jenkins Demo App
Environment: Jenkins CI
Version: 2.0
Application is running successfully.
======================================
Hello Jenkins - Webhook Test
```

---

# 25. Troubleshooting We Encountered

## Problem 1 — Multiple stages section

Error:

```text
Multiple occurrences of the stages section
```

### Cause

The Jenkinsfile had two:

```groovy
stages {
```

### Solution

A declarative Jenkins pipeline must contain one main:

```groovy
stages {
```

---

## Problem 2 — Docker command not found

Error:

```text
docker: executable file not found
```

### Cause

Docker CLI wasn't installed inside Jenkins.

### Solution

```bash
docker exec -u root jenkins sh -c "apt-get update && apt-get install -y docker.io"
```

---

## Problem 3 — Permission denied

Error:

```text
permission denied while trying to connect to the Docker daemon socket
```

### Cause

Jenkins didn't have permission to access:

```text
/var/run/docker.sock
```

### Solution

Add Jenkins to the Docker group and correct socket permissions.

```bash
docker exec -u root jenkins usermod -aG 102 jenkins
```

Then:

```bash
MSYS_NO_PATHCONV=1 docker exec -u root jenkins chown root:docker /var/run/docker.sock
```

---

## Problem 4 — Git Bash changed the Docker socket path

Error:

```text
C:/Program Files/Git/var/run/docker.sock
```

### Cause

Git Bash converted the Linux path.

### Solution

Use:

```bash
MSYS_NO_PATHCONV=1
```

Example:

```bash
MSYS_NO_PATHCONV=1 docker exec jenkins ls -l /var/run/docker.sock
```

---

# 26. Final Architecture

Our current project looks like:

```text
                 GitHub
                   │
                   │ push
                   ↓
              GitHub Webhook
                   │
                   ↓
           Cloudflare Tunnel
                   │
                   ↓
                Jenkins
                   │
          ┌────────┴────────┐
          ↓                 ↓
     Run app           Docker build
                            │
                            ↓
                     Docker Desktop
                            │
                            ↓
                  jenkins-demo-app:v1
```

---

# 27. What We Learned

By completing this lab, we learned:

1. How Jenkins can run inside Docker.
2. How Jenkins stores its data in `jenkins_home`.
3. Why we should preserve the Jenkins volume.
4. How to mount the Docker socket into Jenkins.
5. Why Git Bash requires `MSYS_NO_PATHCONV=1`.
6. How to install Docker CLI inside Jenkins.
7. How to add Jenkins to the Docker group.
8. How to fix Docker socket permissions.
9. How Jenkins can execute Docker commands.
10. How Jenkins can automatically build a Docker image.
11. How GitHub pushes can trigger Jenkins through a webhook.

---

# 28. Interview Answer

> In my project, Jenkins was running inside Docker. I configured Jenkins to communicate with the Docker daemon by mounting the Docker socket and installing the Docker CLI inside the Jenkins container. I also configured the required Docker group permissions. The Jenkins pipeline checked out the code, ran the application test, built the Docker image, and verified that the image was created successfully.

---

# Lab Status

```text
LAB 01 — Jenkins Pipeline              ✅
LAB 02 — GitHub Webhook                ✅
LAB 03 — Jenkins + Docker Build        ✅
LAB 04 — Jenkins → Docker Hub          🔜
LAB 05 — Docker Image Versioning       🔜
LAB 06 — Kubernetes Deployment         🔜
LAB 07 — Jenkins → Kubernetes          🔜
LAB 08 — GitOps with ArgoCD            🔜
LAB 09 — Prometheus + Grafana           🔜
```

# Next

**Lab 04 — Push Docker Image to Docker Hub**

The pipeline will become:

```text
GitHub
   ↓
Jenkins
   ↓
Run Tests
   ↓
Docker Build
   ↓
Docker Login
   ↓
Docker Push
   ↓
Docker Hub
```

We will use **Jenkins Credentials** for the Docker Hub login instead of putting the username or password directly in the Jenkinsfile.

# Lab 01 — Jenkins Pipeline

## Objective

Create a simple Jenkins pipeline that:

* Gets code from GitHub
* Runs an application script
* Shows the result in Jenkins

---

## Project

GitHub Repository:

`jenkins-demo-app`

Files used:

```text
jenkins-demo-app/
├── app.sh
├── Jenkinsfile
├── version.txt
└── README.md
```

---

## Step 1 — Create the application

### `app.sh`

```bash
#!/bin/sh

echo "Application: Jenkins Demo App"
echo "Environment: Jenkins CI"
echo "Version: 2.0"

echo "Application is running successfully."

echo "======================================"
echo "Hello Jenkins - Automatic Build Test"
```

---

## Step 2 — Create Jenkinsfile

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

## Step 3 — Push the files to GitHub

```bash
git add .
git commit -m "Create Jenkins pipeline"
git push origin main
```

---

## Step 4 — Create Jenkins Pipeline Job

In Jenkins:

```text
Dashboard
   ↓
New Item
   ↓
Pipeline
```

Give the job a name:

```text
jenkins-demo-app
```

Choose:

```text
Pipeline
```

Then configure:

```text
Pipeline
   ↓
Definition: Pipeline script from SCM
   ↓
SCM: Git
   ↓
Repository URL:
https://github.com/alfi-teachs/jenkins-demo-app.git
   ↓
Branch:
*/main
   ↓
Script Path:
Jenkinsfile
```

Click **Save**.

---

## Step 5 — Run the Pipeline

Click:

```text
Build Now
```

Open:

```text
Build
   ↓
Console Output
```

Expected output:

```text
Application: Jenkins Demo App
Environment: Jenkins CI
Version: 2.0
Application is running successfully.
======================================
Hello Jenkins - Automatic Build Test
```

Expected result:

```text
Finished: SUCCESS
```

---

## What I learned

Jenkins can:

1. Get source code from GitHub.
2. Read the Jenkinsfile.
3. Execute pipeline stages.
4. Run shell commands.
5. Show build results.

---

## Pipeline Flow

```text
GitHub
   ↓
Jenkins
   ↓
Checkout
   ↓
Run Application
   ↓
SUCCESS
```

---

## Interview Answer

> I created a Jenkins pipeline that checks out application code from GitHub and executes the application script. The pipeline is defined using a Jenkinsfile with separate stages and post-build success or failure actions.

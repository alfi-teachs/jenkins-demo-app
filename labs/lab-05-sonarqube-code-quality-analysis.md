# Lab 05 — SonarQube Code Quality Analysis

## Objective

Integrate SonarQube into the Jenkins CI/CD pipeline to analyze application code and identify code quality issues.

## Tools Used

- Jenkins
- Docker
- SonarQube
- GitHub

## Lab Steps

1. Run SonarQube using Docker.
2. Verify SonarQube is running.
3. Open the SonarQube dashboard.
4. Create a SonarQube project.
5. Generate a SonarQube token.
6. Configure SonarQube in Jenkins.
7. Add SonarQube analysis to the Jenkins pipeline.
8. Trigger the pipeline using a GitHub push.
9. Verify the SonarQube analysis results.

## Expected Flow

GitHub Push
     ↓
GitHub Webhook
     ↓
Jenkins
     ↓
Checkout Code
     ↓
Run Application
     ↓
Build Docker Image
     ↓
Docker Login
     ↓
Push Docker Image
     ↓
SonarQube Analysis
     ↓
Code Quality Result

## Cleanup

Stop SonarQube when the lab is finished:

```bash
docker stop sonarqube
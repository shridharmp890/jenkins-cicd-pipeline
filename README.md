# CI/CD Pipeline Automation using Jenkins & GitHub

## Overview
This project automates the build, test, and deployment of a Java application using Jenkins and GitHub webhooks. Every code push to GitHub automatically triggers the Jenkins pipeline — no manual steps required.

## Tools Used
- **Jenkins** — CI/CD automation server
- **Apache Maven** — Build and dependency management
- **GitHub Webhooks** — Trigger pipeline on every push
- **Java** — Sample application

## Project Structure
```
jenkins-cicd-pipeline/
├── src/main/java/App.java   # Sample Java application
├── pom.xml                  # Maven build configuration
├── Jenkinsfile              # Pipeline definition
└── README.md
```

## Pipeline Stages
| Stage | Description |
|-------|-------------|
| Clone | Pulls latest code from GitHub |
| Build | Compiles and packages using Maven |
| Test  | Runs unit tests |
| Deploy | Deploys the built artifact |

## How to Set Up
1. Install Jenkins and Maven on your server
2. Create a new **Pipeline** job in Jenkins
3. Point it to this GitHub repository
4. Add GitHub Webhook → `http://<jenkins-url>/github-webhook/`
5. Push any code change → pipeline triggers automatically

## Result
- Fully automated CI/CD with zero manual intervention
- Consistent and repeatable builds on every commit

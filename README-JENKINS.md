# CloudVault - Jenkins CI/CD Guide

This guide explains how to set up and run the automated CI/CD pipeline for CloudVault using Jenkins. The pipeline is defined in the `Jenkinsfile` at the root of the project.

## Prerequisites
- **Jenkins** server running locally or on a server.
- **Git** plugin installed in Jenkins.
- **Docker** and **Docker Compose** installed on the Jenkins build node.
- Jenkins user must have permissions to run Docker commands (added to the `docker` group).

## Pipeline Stages

The `Jenkinsfile` defines a Declarative Pipeline with the following stages:

1. **Checkout**: Pulls the latest code from the GitHub repository (`master` branch).
2. **Build Backend**: Uses Maven to clean and package the Spring Boot application (skipping tests).
3. **Build Frontend**: Installs npm dependencies and builds the production-ready React bundle via Vite.
4. **Run Tests**: Executes the backend unit tests using `mvn test`.
5. **Docker Build & Deploy**: Uses `docker-compose up --build -d` to build the Docker images and start the containers.

## Setting up the Jenkins Pipeline

1. Open your Jenkins Dashboard and click **New Item**.
2. Enter a name for the job (e.g., `CloudVault-Pipeline`) and select **Pipeline**. Click **OK**.
3. Scroll down to the **Pipeline** section.
4. Set the **Definition** to `Pipeline script from SCM`.
5. Set **SCM** to `Git`.
6. Enter the Repository URL (e.g., `https://github.com/Chandu2411/CloudVault.git`).
7. Specify the Branch Specifier as `*/master` (or the branch you are working on).
8. Ensure the **Script Path** is set to `Jenkinsfile`.
9. Click **Save**.

## Running the Pipeline

1. On the job dashboard, click **Build Now**.
2. You can view the progress of each stage using the Stage View or Blue Ocean UI.
3. Click on the ongoing build number and select **Console Output** to view the live logs.

## Environment Variables
If your build requires the `.env` credentials, you should configure Jenkins to inject those environment variables or securely inject the `.env` file before the Docker Build step using the **Credentials Binding** plugin.

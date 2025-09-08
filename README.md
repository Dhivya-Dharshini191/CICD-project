*****Jenkins CI/CD Pipeline with SonarQube & Docker****

 ****Project Overview****

This project demonstrates a CI/CD pipeline that automates code quality checks, builds, and deployments for a sample application. It integrates GitHub, Jenkins, SonarQube, and Docker to ensure high-quality and reliable application delivery.

****Architecture Flow****

Developer → Pushes code to GitHub repository.

GitHub Webhook → Triggers Jenkins pipeline automatically.

Jenkins → Pulls the source code from GitHub.

SonarQube → Performs static code analysis to check for bugs, vulnerabilities, and maintainability issues.

Docker → Builds a container image of the application and pushes it to a registry (e.g., Docker Hub).

Deployment → Application is deployed from Docker image and made accessible to the end users.

****Tools Used****

Jenkins → Automates build and deployment pipeline.

SonarQube → Static code analysis for quality gates.

GitHub → Source code repository with webhooks integration.

Docker → Containerization for consistent deployments.

****Pipeline Stages****

Checkout Code – Jenkins pulls latest code from GitHub.

Static Code Analysis – Runs SonarQube scan to ensure code quality.

Build Docker Image – Creates Docker image of the application.

Push Image – Pushes Docker image to Docker Hub.

Deploy – Deploys the containerized application for user access.

****Key Features****

Fully automated CI/CD workflow.

Webhook integration → No manual triggers needed.

Improved code quality using SonarQube quality gates.

Portable deployments using Docker.

****Key Learnings****

Hands-on experience with CI/CD best practices.

Integration of code quality analysis in the pipeline.

Building and deploying applications with Docker.

Automating the entire workflow from commit → deploy.

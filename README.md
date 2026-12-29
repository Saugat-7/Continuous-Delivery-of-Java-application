# Continuous-Delivery-of-Java-application

# Automated CI/CD Pipeline Using Jenkins, Docker & AWS ECS

## Project Overview

This project demonstrates an automated Continuous Integration and Continuous Deployment (CI/CD) pipeline using Jenkins and various DevOps tools.

The pipeline automates the process of fetching source code from GitHub, performing unit testing, checking code quality, analyzing code security and maintainability, building Docker images, pushing images to Amazon Elastic Container Registry (ECR), and deploying the application to Amazon Elastic Container Service (ECS).

The main objective of this project is to automate the software delivery process, improve code quality, reduce manual intervention, and achieve faster and more reliable application deployment.

## Architecture Diagram

![CI/CD Pipeline Architecture](<img width="982" height="457" alt="Screenshot 2026-12-29 091109" src="https://github.com/user-attachments/assets/50cade34-d535-492a-bd63-4c2bf2d62fcf" />
)

## Technologies Used

| Tool | Purpose |
|---|---|
| Git | Source code version control |
| GitHub | Source code repository |
| Jenkins | CI/CD pipeline automation |
| Maven | Build automation and unit testing |
| Checkstyle | Java code style and formatting checks |
| SonarQube | Static code analysis and quality inspection |
| Docker | Containerization of the application |
| Amazon ECR | Docker image storage and management |
| Amazon ECS | Container deployment and orchestration |

## CI/CD Pipeline Workflow

The pipeline follows these steps:

### 1. Developer Pushes Code to GitHub
- Developers write and update application source code.
- Changes are committed and pushed to the GitHub repository.
- GitHub acts as the central source code repository.

### 2. Jenkins Fetches Source Code
- Jenkins manages the CI/CD pipeline.
- It fetches the latest source code from GitHub using Git.
- The pipeline starts processing the application source code.

### 3. Unit Testing Using Maven
- Maven executes unit tests.
- It checks whether individual application components work as expected.
- Test results help identify errors early in the development process.

### 4. Code Style Checking Using Checkstyle
- Checkstyle analyzes the Java source code.
- It checks coding conventions, formatting, and code style violations.
- This helps maintain consistent coding standards.

### 5. Static Code Analysis Using SonarQube
- Jenkins sends the project for SonarQube analysis.
- SonarQube examines the source code for bugs, vulnerabilities, and code quality issues.
- A Quality Gate determines whether the code meets the configured quality standards.

### 6. Artifact Generation
- After the required validation stages, the application build artifacts are prepared.
- These artifacts are used in the subsequent Docker image build process.

### 7. Docker Image Build
- Jenkins builds a Docker image using the application and its Dockerfile.
- Docker packages the application and its dependencies into a container image.

### 8. Push Docker Image to Amazon ECR
- The generated Docker image is pushed to Amazon Elastic Container Registry (ECR).
- ECR securely stores and manages the container images.
- The image can then be used for deployment.

### 9. Deploy Application to Amazon ECS
- Jenkins initiates deployment to Amazon Elastic Container Service (ECS).
- ECS uses the container image stored in Amazon ECR.
- The application runs as a containerized service in the AWS environment.

## Pipeline Flow

```text
Developer
    |
    v
  GitHub
    |
    v
  Jenkins
    |
    v
  Fetch Source Code
    |
    v
  Maven Unit Testing
    |
    v
  Checkstyle Analysis
    |
    v
  SonarQube Code Analysis
    |
    v
  Quality Gate
    |
    v
  Build Artifacts
    |
    v
  Docker Image Build
    |
    v
  Amazon ECR
    |
    v
  Amazon ECS Deployment
    |
    v
 Application Running
```

## Key Features

- Automated CI/CD pipeline using Jenkins.
- GitHub integration for source code management.
- Automated unit testing with Maven.
- Code style validation using Checkstyle.
- Static code analysis using SonarQube.
- Quality Gate integration.
- Docker-based application containerization.
- Automated Docker image storage in Amazon ECR.
- Application deployment using Amazon ECS.
- Reduced manual deployment activities.

## Benefits of This Project

1. **Automation:** Automates the software build, testing, and deployment process.
2. **Code Quality:** Uses SonarQube and Checkstyle to maintain code quality.
3. **Early Bug Detection:** Maven unit testing helps identify problems before deployment.
4. **Containerization:** Docker provides a consistent application environment.
5. **Scalability:** Amazon ECS provides container orchestration capabilities.
6. **Continuous Delivery:** Makes application delivery more consistent and repeatable.

## Conclusion

This project demonstrates how different DevOps tools can be integrated to build an automated CI/CD pipeline.

By combining Jenkins, GitHub, Maven, Checkstyle, SonarQube, Docker, Amazon ECR, and Amazon ECS, the project automates the software delivery lifecycle from source code management to cloud deployment.

It provides practical experience with DevOps automation, continuous integration, code quality management, containerization, and AWS cloud deployment.




**Project Domain:** DevOps | CI/CD | AWS | Docker | Jenkins

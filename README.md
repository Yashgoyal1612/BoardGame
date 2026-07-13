# End-to-End CI/CD Pipeline for Kubernetes Deployment

A real-time DevOps project that automates the build, test, security scan, artifact upload, Docker image creation, Kubernetes deployment, and monitoring process for a Java Spring Boot application.

## Project Overview

This project uses a Board Game web application as the source application and focuses on building a complete CI/CD pipeline using Jenkins, Docker, SonarQube, Trivy, Nexus, Kubernetes, Prometheus, and Grafana.

The goal is to demonstrate how a cloud-native application can be automatically built, tested, scanned, containerized, deployed, and monitored using DevOps best practices.

## Tech Stack

| Category       | Tools                                                                                      |
| -------------- | ------------------------------------------------------------------------------------------ |
| Application    | Java, Spring Boot, Maven, JUnit, Thymeleaf, Spring Security, H2 Database                   |
| DevOps & Cloud | GitHub, Jenkins, Docker, SonarQube, Trivy, Nexus, Kubernetes, Prometheus, Grafana, AWS EC2 |

## CI/CD Workflow

1. Code is pushed to GitHub.
2. Jenkins pulls the latest source code.
3. Maven compiles, tests, and packages the application.
4. SonarQube performs static code quality analysis.
5. Trivy scans the source code and Docker image for vulnerabilities.
6. Nexus stores the generated build artifact.
7. Docker builds and pushes the application image.
8. Kubernetes deploys the application using deployment and service manifests.
9. Prometheus and Grafana monitor application and infrastructure health.

## Architecture Diagram

<img width="1672" height="941" alt="CICD_Pipeline" src="https://github.com/user-attachments/assets/f77f0f22-a95d-43eb-90be-df0d25b8cb1c" />

## Jenkins Pipeline

<img width="2926" height="1605" alt="Jenkins_ss" src="https://github.com/user-attachments/assets/6e6fdc7e-3048-4373-b448-639a13c54054" />

## Key Highlights

* End-to-end CI/CD pipeline using Jenkins
* Maven build and JUnit test automation
* Code quality analysis using SonarQube
* Vulnerability scanning using Trivy
* Artifact management using Nexus Repository
* Docker image build and push
* Kubernetes deployment using YAML manifests
* Monitoring with Prometheus and Grafana
* Cloud-based setup on AWS EC2

## Pipeline Stages

```text
Git Checkout
Maven Compile
Unit Testing
SonarQube Analysis
Trivy File System Scan
Package Application
Publish Artifact to Nexus
Docker Build
Docker Image Scan
Push Docker Image
Deploy to Kubernetes
Monitoring
```

## Project Structure

```bash
.
├── src/                  # Application source code
├── k8s/                  # Kubernetes manifests
├── Dockerfile            # Docker image configuration
├── Jenkinsfile           # Jenkins pipeline script
├── pom.xml               # Maven configuration
├── assets/               # Diagrams and screenshots
└── README.md
```

## Run Locally

Clone the repository:

```bash
git clone https://github.com/Yashgoyal1612/YOUR_REPOSITORY_NAME.git
cd YOUR_REPOSITORY_NAME
```

Build the application:

```bash
mvn clean package
```

Run the application:

```bash
mvn spring-boot:run
```

Access the application:

```text
http://localhost:8080
```

## Docker Deployment

Build the Docker image:

```bash
docker build -t boardgame-app .
```

Run the container:

```bash
docker run -d -p 8080:8080 boardgame-app
```

## Kubernetes Deployment

Apply Kubernetes manifests:

```bash
kubectl apply -f k8s/
```

Check pods and services:

```bash
kubectl get pods
kubectl get svc
```

## Default Login Credentials

| Role    | Username | Password |
| ------- | -------- | -------- |
| User    | bugs     | bunny    |
| Manager | daffy    | duck     |

## Outcome

This project demonstrates a complete DevOps workflow from source code management to Kubernetes deployment and monitoring. It shows hands-on experience with CI/CD automation, containerization, DevSecOps scanning, artifact management, and cloud-native deployment.

## Author

**Yash Goyal**

* GitHub: [Yashgoyal1612](https://github.com/Yashgoyal1612)
* LinkedIn: [Yash Goyal](http://www.linkedin.com/in/yash-goyal-b42b5b205)

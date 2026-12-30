🚀 Flask CI/CD Pipeline with Docker, Terraform & GitHub Actions

<p align="center">
<img src="https://img.shields.io/badge/Python-3.11-blue?logo=python" />
<img src="https://img.shields.io/badge/Flask-3.0-black?logo=flask" />
<img src="https://img.shields.io/badge/Docker-Containerization-blue?logo=docker" />
<img src="https://img.shields.io/badge/Terraform-IaC-purple?logo=terraform" />
<img src="https://img.shields.io/badge/GitHub_Actions-CI%2FCD-black?logo=githubactions" />
<img src="https://img.shields.io/badge/Prometheus-Monitoring-orange?logo=prometheus" />
<img src="https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes" />
</p>

📌 Project Overview

This project demonstrates an automated CI/CD pipeline for a Python Flask application using modern DevOps tools and practices.

The application is containerized using Docker, while GitHub Actions is used for CI/CD automation and Terraform is included for infrastructure provisioning.

It also integrates Prometheus metrics to monitor application performance and request activity.

The main goal of this project is to understand how to automate application building, deployment workflows, infrastructure management, and monitoring using DevOps tools.

🛠️ Tech Stack
Technology	Purpose
Python 3.11	Application development
Flask	Web framework
Docker	Application containerization
GitHub Actions	CI/CD automation
Terraform	Infrastructure as Code
Prometheus Client	Application metrics
Gunicorn	Python WSGI server
Pytest	Application testing
Kubernetes	Container orchestration
📂 Project Structure
text
flask-cicd-pipeline/
│
├── .github/
│   └── workflows/
│       └── CI/CD workflow files
│
├── app/
│   └── app.py
│
├── terraform/
│   └── Infrastructure configuration
│
├── Dockerfile
├── requirements.txt
└── README.md

✨ Features
Flask Application: Lightweight Python web application.
Dockerization: Containerized application using Docker.
CI/CD Automation: GitHub Actions workflow integration.
Infrastructure as Code: Terraform configuration for infrastructure management.
Application Monitoring: Prometheus metrics integration.
Health Check Endpoint: Application health monitoring.
Metrics Endpoint: Exposes application metrics for Prometheus scraping.
Container Orchestration: Kubernetes as a future extension for managing containers.
⚙️ Application Endpoints
Endpoint	Description
/	Application home endpoint
/health	Application health status
/metrics	Prometheus monitoring metrics
Example Health Check Response
json
{
  "status": "ok"
}

💻 Getting Started
1. Clone the Repository
bash
git clone https://github.com/varun1234vi-hub/flask-cicd-pipeline.git

cd flask-cicd-pipeline

2. Create a Virtual Environment
bash
python -m venv venv


Activate the environment:

Linux / macOS:

bash
source venv/bin/activate


Windows:

bash
venv\Scripts\activate

3. Install Dependencies
bash
pip install -r requirements.txt

4. Run the Flask Application
bash
python app/app.py


Open your browser:

text
http://localhost:5000


Health Check:

text
http://localhost:5000/health


Prometheus Metrics:

text
http://localhost:5000/metrics

🐳 Run Using Docker
Build Docker Image
bash
docker build -t flask-cicd-app .

Run Docker Container
bash
docker run -d -p 5000:5000 --name flask-app flask-cicd-app

Verify Application
bash
curl http://localhost:5000/health

View Running Containers
bash
docker ps

Stop Container
bash
docker stop flask-app
docker rm flask-app

🔄 CI/CD Pipeline with GitHub Actions

GitHub Actions is used to automate the CI/CD process.

The pipeline automates the application delivery lifecycle.

CI/CD Workflow
Developer pushes code to GitHub.
GitHub Actions detects repository changes.
Application dependencies are installed.
Automated tests are executed.
Docker image is built.
Infrastructure configuration can be managed using Terraform.
Application deployment can be performed in the configured environment.

Note: The exact stages and deployment triggers depend on the workflow configuration inside .github/workflows/.

🏗️ Infrastructure as Code (Terraform)

Terraform configuration is maintained inside the terraform/ directory.

Terraform helps manage infrastructure through configuration files instead of manual provisioning.

Common Terraform Commands

Initialize Terraform:

bash
terraform init


Validate configuration:

bash
terraform validate


Preview infrastructure changes:

bash
terraform plan


Apply infrastructure configuration:

bash
terraform apply


Destroy managed infrastructure when appropriate:

bash
terraform destroy


⚠️ Review the Terraform configuration and target environment before applying or destroying resources.

📊 Monitoring with Prometheus

The Flask application integrates the Prometheus Python client.

Application Metrics
app_request_count – Tracks the total number of application requests, with method and endpoint labels.
app_request_latency_seconds – Tracks application request latency.

Prometheus metrics are exposed through:

text
http://localhost:5000/metrics


This endpoint can be configured as a Prometheus scrape target.

☸️ Kubernetes & Container Orchestration

Kubernetes can be integrated as a future enhancement to manage and orchestrate Docker containers.

Potential Kubernetes integration includes:

Deploying the Flask application using Kubernetes Deployments.
Exposing the application using Kubernetes Services.
Managing application replicas.
Configuring health checks and resource limits.
Automating application deployment through CI/CD pipelines.
🧪 Testing

Run automated tests using Pytest:

bash
pytest

🔐 DevOps Concepts Demonstrated
Continuous Integration (CI)
Continuous Delivery / Deployment (CD)
Infrastructure as Code (IaC)
Docker Containerization
GitHub Actions Automation
Application Health Checks
Monitoring and Observability
Container Orchestration
Git and GitHub Version Control
🎯 Project Objectives

This project was created to gain practical experience with DevOps engineering and understand how different tools work together in an automated software delivery pipeline.

It demonstrates the integration of Flask, Docker, GitHub Actions, Terraform, and Prometheus in a single project.

🚀 Future Improvements
Integrate Kubernetes for container orchestration.
Configure Prometheus and Grafana dashboards.
Add comprehensive unit and integration tests.
Implement deployment notifications.
Add automated rollback strategies.
Integrate cloud deployment using AWS.
Automate Kubernetes deployments using GitHub Actions.
Implement Docker image versioning and registry integration.
👨‍💻 Author

Varun

GitHub: @varun1234vi-hub
Repository: Flask CI/CD Pipeline

<p align="center">
⭐ If you find this project useful, consider giving it a star!
<br/><br/>
<b>Built with ❤️ while learning DevOps and CI/CD automation.</b>
</p>

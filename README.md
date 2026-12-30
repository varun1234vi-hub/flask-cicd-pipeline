**🚀 Flask CI/CD Pipeline with Docker, Terraform & GitHub Actions

!Python !Flask !Docker !Terraform !GitHub Actions !Prometheus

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
Pytest	Testing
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
Dockerization: Multi-stage Docker build for a smaller production image.
CI/CD Automation: GitHub Actions workflow integration.
Infrastructure as Code: Terraform configuration for infrastructure management.
Application Monitoring: Prometheus metrics integration.
Health Check Endpoint: Application health monitoring.
Metrics Endpoint: Exposes application metrics for Prometheus scraping.
⚙️ Application Endpoints
Endpoint	Description
/	Application home endpoint
/health	Application health status
/metrics	Prometheus monitoring metrics

Example health check response:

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

Linux / macOS

bash
source venv/bin/activate


Windows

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


Health check:

text
http://localhost:5000/health


Prometheus metrics:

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

🔄 CI/CD Pipeline

GitHub Actions is used to automate the CI/CD process.

The pipeline is designed around automating the application delivery lifecycle.

Typical CI/CD stages include:

Developer pushes code to GitHub.
GitHub Actions detects the repository changes.
The application dependencies are installed.
Automated tests are executed.
Docker image is built.
Infrastructure configuration can be managed using Terraform.
The application can be deployed to the configured environment.

Note: The exact stages and deployment triggers depend on the workflow configuration in .github/workflows/.

🏗️ Infrastructure as Code (Terraform)

Terraform configuration is maintained inside the terraform/ directory.

Terraform helps manage infrastructure through configuration files instead of manual provisioning.

Common Terraform commands:

bash
terraform init
terraform validate
terraform plan
terraform apply


To destroy managed infrastructure when appropriate:

bash
terraform destroy


Review the Terraform configuration and target environment before applying or destroying resources.

📊 Monitoring with Prometheus

The Flask application integrates the Prometheus Python client.

Two metrics are defined:

app_request_count – Tracks the total number of application requests, with method and endpoint labels.
app_request_latency_seconds – Tracks request latency.

Prometheus metrics are exposed through:

text
http://localhost:5000/metrics


This endpoint can be configured as a Prometheus scrape target.

🧪 Testing

Run tests using Pytest:

bash
pytest

🔐 DevOps Concepts Demonstrated
Continuous Integration (CI)
Continuous Delivery / Deployment (CD)
Infrastructure as Code (IaC)
Docker Containerization
Automated Workflows
Application Health Checks
Monitoring and Observability
Git and GitHub Version Control

🎯 Project Objectives

This project was created to gain practical experience with DevOps engineering and understand how different tools work together in an automated software delivery pipeline.

It demonstrates the integration of Flask, Docker, GitHub Actions, Terraform, and Prometheus in a single project.

🚀 Future Improvements
Configure Prometheus and Grafana dashboards.
Add comprehensive unit and integration tests.
Implement deployment notifications.
Add automated rollback strategies.
Use of kubernetes and docker

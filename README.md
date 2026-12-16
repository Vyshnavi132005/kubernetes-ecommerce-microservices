# 🚀 Kubernetes E-Commerce Microservices on AWS

![AWS](https://img.shields.io/badge/AWS-Cloud-232F3E?logo=amazonwebservices)
![Kubernetes](https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?logo=kubernetes)
![Terraform](https://img.shields.io/badge/Terraform-IaC-844FBA?logo=terraform)
![Docker](https://img.shields.io/badge/Docker-Containers-2496ED?logo=docker)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI/CD-2088FF?logo=githubactions)
![ArgoCD](https://img.shields.io/badge/Argo_CD-GitOps-EF7B4D?logo=argo)
![Prometheus](https://img.shields.io/badge/Prometheus-Monitoring-E6522C?logo=prometheus)
![Grafana](https://img.shields.io/badge/Grafana-Visualization-F46800?logo=grafana)

## 📌 Project Overview

This project demonstrates the end-to-end deployment of a
containerized E-Commerce microservices application on Amazon
Elastic Kubernetes Service (EKS).

The project integrates AWS cloud infrastructure, Infrastructure
as Code (IaC), containerization, CI/CD, GitOps, database
connectivity, monitoring, and centralized logging.

The objective is to gain hands-on experience in deploying
and managing cloud-native applications using AWS and modern
DevOps tools.

## 🎯 Key Features

- AWS infrastructure provisioning using Terraform
- Managed Kubernetes cluster using Amazon EKS
- Application containerization using Docker
- Container image management using Amazon ECR
- CI/CD automation using GitHub Actions
- GitOps-based deployment using Argo CD
- Application routing using NGINX Ingress Controller
- Managed database integration using Amazon RDS
- Infrastructure and application monitoring using Prometheus and Grafana
- Centralized logging using Elasticsearch, Fluent Bit, and Kibana

---

## 🏗️ Architecture & Workflow

### Architecture Diagram

![Project Architecture](p1.png)

### Deployment Workflow Diagram

![Deployment Workflow](p2.png)

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| AWS EKS | Managed Kubernetes cluster |
| AWS EC2 | Compute infrastructure |
| AWS ECR | Container image registry |
| AWS RDS | Managed relational database |
| AWS IAM | Identity and access management |
| Terraform | Infrastructure as Code |
| Docker | Application containerization |
| Kubernetes | Container orchestration |
| GitHub Actions | CI/CD automation |
| Argo CD | GitOps continuous delivery |
| NGINX Ingress | Application traffic routing |
| MariaDB | Relational database |
| Prometheus | Metrics collection and monitoring |
| Grafana | Monitoring dashboards |
| Elasticsearch | Log storage and indexing |
| Fluent Bit | Log collection and forwarding |
| Kibana | Log visualization |

---

## 📸 Project Deployment Screenshots

### 1. Deployed E-Commerce Application

The E-Commerce application deployed on Amazon EKS
and accessed through the configured application endpoint.

![E-Commerce Application](screenshots/ecommerce-app.png)

### 2. AWS EKS Cluster

Amazon EKS cluster used to host the containerized
microservices application.

![AWS EKS Cluster](screenshots/aws-eks-cluster.png)

### 3. Kubernetes Running Pods

Application pods deployed within the Kubernetes cluster.

![Kubernetes Pods](screenshots/kubernetes-pods.png)

### 4. Kubernetes Services

Kubernetes services used for application connectivity
and traffic management.

![Kubernetes Services](screenshots/kubernetes-services.png)

### 5. Argo CD GitOps Deployment

Argo CD dashboard for managing and monitoring
Kubernetes application deployments.

![Argo CD](screenshots/argocd-dashboard.png)

### 6. AWS RDS Database

Amazon RDS database integrated with the backend application.

![AWS RDS](screenshots/aws-rds-database.png)

### 7. Prometheus Monitoring

Prometheus used for collecting infrastructure
and application metrics.

![Prometheus](screenshots/prometheus-monitoring.png)

### 8. Grafana Dashboard

Grafana dashboards for visualizing collected metrics
and monitoring system performance.

![Grafana](screenshots/grafana-dashboard.png)

### 9. Centralized Logging

Elasticsearch, Fluent Bit, and Kibana used for collecting,
storing, and visualizing Kubernetes application logs.

![EFK Stack](screenshots/efk-stack-logging.png)

---

## 📂 Repository Structure

```text
kubernetes-ecommerce-microservices/
├── .github/
│   └── workflows/
├── EKS-Terraform/
├── backend/
├── frontend/
├── efk-stack/
├── grafana-prometheous/
├── k8s-argocd/
├── screenshots/
├── p1.png
├── p2.png
└── README.md
```

---

## 📋 Prerequisites

Before starting the deployment, ensure the following:

- AWS account with appropriate IAM permissions
- AWS CLI installed and configured
- Terraform installed
- kubectl installed
- Docker installed
- Git installed
- Linux environment or WSL2
- Sufficient AWS compute resources and service quotas

---

## ⚙️ Deployment Guide

### Step 1: Clone the Repository

```bash
git clone https://github.com/Vyshnavi132005/kubernetes-ecommerce-microservices.git

cd kubernetes-ecommerce-microservices
```

### Step 2: Provision AWS EKS Using Terraform

Navigate to the Terraform directory.

```bash
cd EKS-Terraform

terraform init
terraform validate
terraform plan
terraform apply
```

Review the Terraform execution plan before approving
infrastructure creation.

### Step 3: Configure Kubernetes Cluster Access

Update the kubeconfig file using your EKS cluster name
and AWS region.

```bash
aws eks update-kubeconfig \
  --region <aws-region> \
  --name <cluster-name>
```

Verify cluster connectivity.

```bash
kubectl get nodes
kubectl get namespaces
```

### Step 4: Configure GitHub Actions Secrets

Navigate to:

Settings → Secrets and variables → Actions

Configure the repository secrets required by your
GitHub Actions workflows.

- AWS Access Key ID
- AWS Secret Access Key
- AWS Account ID
- GitHub Personal Access Token

Use the exact secret names referenced in the workflow files.

For production environments, prefer GitHub Actions OIDC
with IAM roles instead of long-lived AWS access keys.

### Step 5: Install NGINX Ingress Controller

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
```

Verify the installation.

```bash
kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx
```

### Step 6: Install Argo CD

```bash
kubectl create namespace argocd

kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Verify the Argo CD components.

```bash
kubectl get pods -n argocd
kubectl get svc -n argocd
```

For local administrative access:

```bash
kubectl port-forward svc/argocd-server \
  -n argocd 8080:443
```

Access Argo CD at:

https://localhost:8080

Retrieve the initial admin password.

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
```

Change the initial password after logging in.

### Step 7: Create Application Namespace

```bash
kubectl create namespace microservices
```

### Step 8: Configure Amazon RDS Database

Install the MariaDB client on the deployment server.

For Amazon Linux 2023:

```bash
sudo dnf install mariadb105 -y
```

Navigate to the backend directory containing the SQL file.

```bash
cd backend
```

Initialize the database using the SQL script.

```bash
mysql -h <rds-endpoint> -u admin -p < test.sql
```

Ensure that:

- The RDS security group allows authorized database traffic.
- The backend application has network connectivity to RDS.
- Database credentials are managed securely.
- Database credentials are not committed to GitHub.

### Step 9: Deploy Backend Microservices

From the repository root:

```bash
cd k8s-argocd/backend
kubectl apply -f .
```

Verify the deployment.

```bash
kubectl get pods -n microservices
kubectl get svc -n microservices
```

### Step 10: Deploy Frontend Application

From the repository root:

```bash
cd k8s-argocd/frontend
kubectl apply -f .
```

Verify the frontend deployment.

```bash
kubectl get deployments -n microservices
kubectl get pods -n microservices
```

### Step 11: Configure Argo CD GitOps

- Log in to the Argo CD dashboard.
- Connect the GitHub repository.
- Configure the application manifest path.
- Select the destination Kubernetes cluster and namespace.
- Synchronize the application.
- Verify the application health and synchronization status.

Argo CD manages application deployment by comparing
the desired state in Git with the live Kubernetes state.

---

## 🔄 CI/CD Pipeline

GitHub Actions and Argo CD are used to support
the application delivery workflow.

```text
Source Code
     |
     v
GitHub Repository
     |
     v
GitHub Actions
     |
     v
Docker Build
     |
     v
Amazon ECR
     |
     v
Kubernetes Manifests in Git
     |
     v
Argo CD
     |
     v
Amazon EKS
     |
     v
E-Commerce Application
```

The Kubernetes manifests must reference the intended
container image version for Argo CD to deploy updates.

---

## 📊 Monitoring with Prometheus and Grafana

Prometheus collects metrics, while Grafana provides
dashboards for monitoring infrastructure and applications.

From the repository root:

```bash
cd grafana-prometheous
```

Follow the installation instructions available
in the monitoring directory.

Monitoring capabilities include:

- Kubernetes cluster metrics
- CPU and memory utilization
- Pod and node resource usage
- Application metrics, where configured
- Infrastructure performance visualization

---

## 📝 Centralized Logging with EFK Stack

The logging stack consists of:

- Elasticsearch — stores and indexes logs
- Fluent Bit — collects and forwards container logs
- Kibana — provides log visualization and analysis

From the repository root:

```bash
cd efk-stack
kubectl apply -f .
```

Verify the logging components.

```bash
kubectl get pods -A
kubectl get svc -A
```

---

## 🌐 Access the Application

Retrieve the Ingress endpoint.

```bash
kubectl get ingress -A
```

Alternatively, check the Ingress Controller service.

```bash
kubectl get svc -n ingress-nginx
```

Open the configured application endpoint in your browser.

---

## 🔍 Deployment Verification

```bash
kubectl get nodes
kubectl get pods -A
kubectl get deployments -A
kubectl get svc -A
kubectl get ingress -A
```

For troubleshooting:

```bash
kubectl describe pod <pod-name> -n microservices

kubectl logs <pod-name> -n microservices

kubectl get events -n microservices
```

---

## 🔐 Security Best Practices

- Use IAM roles and least-privilege permissions.
- Store sensitive credentials securely.
- Avoid committing secrets or Terraform state files.
- Restrict database access using security groups.
- Protect Argo CD and monitoring dashboards.
- Use HTTPS for externally accessible applications.
- Prefer version-pinned deployment manifests.

---

## 📚 Key Learnings

Through this project, I gained hands-on experience in:

- Provisioning AWS infrastructure using Terraform
- Deploying containerized applications on Amazon EKS
- Managing Docker images using Amazon ECR
- Working with Kubernetes deployments and services
- Understanding CI/CD and GitOps workflows
- Integrating applications with Amazon RDS
- Exploring monitoring and centralized logging
- Troubleshooting cloud infrastructure and Kubernetes workloads

---

## 🧹 Resource Cleanup

After completing the project, remove unused Kubernetes
resources and AWS infrastructure to avoid unnecessary charges.

Review and remove any persistent volumes, load balancers,
and other resources created outside Terraform.

Navigate to the Terraform directory:

```bash
terraform plan -destroy
terraform destroy
```

Review the destruction plan carefully before approval.

---

## 👩‍💻 Author

**Vyshnavi Srikakulam**

Aspiring AWS Cloud Engineer | DevOps Enthusiast

- GitHub: [Vyshnavi132005](https://github.com/Vyshnavi132005)
- LinkedIn: [Vyshnavi Srikakulam](https://www.linkedin.com/in/vyshnavi-srikakulam/)

---

⭐ If you find this project helpful, consider starring the repository.

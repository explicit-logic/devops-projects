# DevOps Projects

### Complete CI/CD Pipeline with EKS and AWS ECR

**Area:** Kubernetes on AWS - EKS

**Repository:** https://github.com/explicit-logic/eks-module-11.7

**Technologies:** `Kubernetes` `Jenkins` `AWS EKS` `AWS ECR` `eksctl` `Java` `Maven` `Linux` `Docker` `Git`

**Project Description:**

A complete CI/CD pipeline that takes a Java app from source code all the way to a running deployment on an EKS cluster in AWS.

- Create a private AWS ECR Docker repository and configure Jenkins and the EKS cluster to access it securely
- Install kubeconfig on the Jenkins server and map the Jenkins IAM user into the cluster with `eksctl create iamidentitymapping`
- Configure a multibranch pipeline with GitHub credentials for branch-based builds
- Pipeline stages:
  - CI step: Increment version
  - CI step: Build artifact for Java Maven application
  - CI step: Build and push Docker image to AWS ECR
  - CD step: Deploy new application version to EKS cluster, injecting the image into Kubernetes manifests with `envsubst`
  - CD step: Commit the version update
- Prevent the CI commit loop with the Ignore Committer Strategy plugin, so pipeline-authored commits don't trigger new builds

---

### Automate Kubernetes Deployment

**Area:** Configuration Management with Ansible

**Repository:** https://github.com/explicit-logic/ansible-module-15.6

**Technologies:** `Ansible` `Terraform` `Kubernetes` `AWS EKS` `Nginx` `Python` `uv` `Linux`

**Project Description:**

Terraform spins up an EKS cluster on AWS, then an Ansible playbook deploys an Nginx application into a new Kubernetes namespace.

- Provision the VPC and an EKS cluster with Terraform
- Write an Ansible playbook that uses the `kubernetes.core.k8s` module to deploy Nginx to a dedicated namespace
- Expose Nginx via a LoadBalancer Service, so AWS provisions an external load balancer reachable from the browser
- Manage the Python dependencies required by the Ansible Kubernetes module (Kubernetes client, PyYAML, jsonpatch) with uv

---

### Complete CI/CD with Terraform

**Area:** Infrastructure as Code with Terraform

**Repository:** https://github.com/explicit-logic/terraform-module-12.5

**Technologies:** `Terraform` `Jenkins` `Docker` `AWS` `Git` `Java` `Maven` `Linux` `Docker Hub`

**Project Description:**

A complete CI/CD pipeline for a Java application that builds an artifact, ships a Docker image to Docker Hub, provisions an AWS EC2 instance with Terraform, and deploys the containerized app to it via Docker Compose - all orchestrated by a single Jenkins multibranch pipeline.

- Create SSH Key Pair
- Install Terraform inside Jenkins container
- Add Terraform configuration (VPC, subnet, security group, EC2 instance) to the application's git repository, with a user-data script that installs Docker and Docker Compose at boot
- Store AWS keys, SSH keys, and Docker credentials as Jenkins credentials; pass values into Terraform with `TF_VAR_` and read them back with `terraform output`
- Pipeline stages:
  - CI step: Build artifact for Java Maven application
  - CI step: Build and push Docker image to Docker Hub
  - CD step: Automatically provision EC2 instance using Terraform
  - CD step: Deploy new application version on the provisioned EC2 instance with Docker Compose

---

### Deploy a Microservices Application on Kubernetes with Production & Security Best Practices

**Area:** Container Orchestration with Kubernetes

**Repository:** https://github.com/explicit-logic/kubernetes-module-10.5

**Technologies:** `Kubernetes` `Redis` `Linux` `DigitalOcean Kubernetes`

**Project Description:**

Deploys a microservice online shop to a managed Kubernetes cluster on DigitalOcean, then hardens it for production.

- Create Kubernetes manifests (Deployments and Services) for all 11 microservices in a single `config.yaml`, applied to its own namespace
- Provision a managed Kubernetes cluster on DigitalOcean and connect to it locally via kubeconfig
- Add readiness and liveness probes so Kubernetes restarts unhealthy pods and routes traffic only to ready ones
- Set CPU and memory requests and limits on every container
- Switch the frontend Service from NodePort to LoadBalancer and scale every Deployment to 2 replicas for high availability

---

### Ansible Integration in Jenkins

**Area:** Configuration Management with Ansible

**Repository:** https://github.com/explicit-logic/ansible-module-15.7

**Technologies:** `Ansible` `Jenkins` `DigitalOcean` `AWS` `Boto3` `Docker` `Java` `Maven` `Linux` `Git`

**Project Description:**

Jenkins connects to a remote Ansible control node and runs a playbook that configures 2 AWS EC2 managed nodes, tying together DigitalOcean and AWS in a fully automated, end-to-end pipeline.

- Create and configure a dedicated server for Jenkins
- Create and configure a dedicated server (DigitalOcean droplet) for the Ansible Control Node
- Write an Ansible Playbook that installs Docker and docker-compose on 2 EC2 Instances, using architecture detection via `uname -m`
- Use a dynamic AWS inventory (`aws_ec2` plugin) so EC2 IPs are discovered at runtime instead of being hardcoded
- Add SSH key file credentials in Jenkins for the Ansible Control Node server and Ansible Managed Node servers
- The Jenkinsfile does the following:
  - Connect to the remote Ansible Control Node server
  - Copy Ansible playbook and configuration files to the remote Ansible Control Node server
  - Copy the SSH keys for the Ansible Managed Node servers to the Ansible Control Node server
  - Install Ansible, Python3 and Boto3 on the Ansible Control Node server
  - Execute the playbook remotely on the Control Node to configure the 2 EC2 Managed Nodes

---

### Website Monitoring and Recovery

**Area:** Automation with Python

**Repository:** https://github.com/explicit-logic/python-module-14.5

**Technologies:** `Python` `DigitalOcean` `Docker` `Nginx` `Paramiko` `Linux`

**Project Description:**

A Python script that monitors a website and automatically recovers it when it goes down, with two-tier failure handling.

- Create a DigitalOcean droplet running an Nginx Docker container as the monitored target
- Write an HTTP health check that validates the response status and handles an unreachable site separately from a non-200 response
- Send email alerts over SMTP when the website is down
- Restart the stopped container over SSH with Paramiko when the application is down
- Reboot the droplet via the DigitalOcean API (pydo) when the server is unreachable, wait until it is active, then restart the container
- Run the check every 5 minutes with the `schedule` library; keep IPs, tokens, and key paths in environment variables

---

### Create server and deploy application on DigitalOcean

**Area:** Cloud & IaaS Basics - DigitalOcean

**Repository:** https://github.com/explicit-logic/iaas-module-5

**Technologies:** `DigitalOcean` `Linux` `Java` `Gradle`

**Project Description:** This project demonstrates how to deploy a Java Gradle application to a DigitalOcean droplet using basic cloud and Linux concepts.

---

### Run Nexus on Droplet and Publish Artifacts to Nexus

**Area:** Artifact Repository Manager with Nexus

**Repository:** https://github.com/explicit-logic/artifact-module-6

**Technologies:** `Nexus` `DigitalOcean` `Linux` `Java` `Gradle` `Maven`

**Project Description:**
- Install and configure Nexus from scratch on a cloud server
- Create new User on Nexus with relevant permissions
- Java Gradle Project: Build Jar & Upload to Nexus
- Java Maven Project: Build Jar & Upload to Nexus

---

### Use Docker for local development

**Area:** Containers with Docker

**Repository:** https://github.com/explicit-logic/docker-module-7.1

**Technologies:** `Docker` `Node.js` `MongoDB` `MongoExpress`

**Project Description:**
- Create `Dockerfile` for Nodejs application and build Docker image
- Run Nodejs application in Docker container and connect to `MongoDB` database container locally.
- Also run `MongoExpress` container as a UI of the `MongoDB` database.

---

### Create Docker repository on Nexus and push to it

**Area:** Containers with Docker

**Repository:** https://github.com/explicit-logic/docker-module-7.5

**Technologies:** `Docker` `Nexus` `DigitalOcean` `Linux`

**Project Description:**

- Create Docker hosted repository on Nexus
- Create Docker repository role on Nexus
- Configure Nexus, DigitalOcean Droplet and Docker to be able to push to Docker repository
- Build and Push Docker image to Docker repository on Nexus

---

### Deploy Docker application on a server with Docker Compose

**Area:** Containers with Docker

**Repository:** https://github.com/explicit-logic/docker-module-7.6

**Technologies:** `Docker` `Nexus` `Node.js` `MongoDB` `MongoExpress`

**Project Description:**

- Copy Docker-compose file to remote server
- Login to private Docker registry on remote server to fetch our app image
- Start the application container together with MongoDB and MongoExpress services using Docker Compose

---

### Deploy Nexus as Docker container

**Area:** Containers with Docker

**Repository:** https://github.com/explicit-logic/docker-module-7.7

**Technologies:** `Docker` `Nexus` `DigitalOcean` `Linux`

**Project Description:**

- Create and Configure Droplet
- Set up and run Nexus as a Docker container

---

### Install Jenkins on DigitalOcean

**Area:** Build Automation & CI/CD with Jenkins

**Repository:** https://github.com/explicit-logic/jenkins-module-8.1

**Technologies:** `Jenkins` `Docker` `DigitalOcean` `Linux`

**Project Description:**

- Create an Ubuntu server on DigitalOcean
- Set up and run Jenkins as Docker container
- Initialize Jenkins

---

### Create a CI Pipeline with Jenkinsfile (Freestyle, Pipeline, Multibranch Pipeline)

**Area:** Build Automation & CI/CD with Jenkins

**Repository:** https://github.com/explicit-logic/jenkins-module-8.2

**Technologies:** `Jenkins` `Docker` `Linux` `Git` `Java` `Maven`

**Project Description:**

- Install Build Tools (Maven, Node) in Jenkins
- Make Docker available on Jenkins server
- Create Jenkins credentials for a git repository
- Create different Jenkins job types (Freestyle, Pipeline, Multibranch pipeline) for the Java Maven project with Jenkinsfile to:
  - Connect to the application’s git repository
  - Build Jar
  - Build Docker Image
  - Push to private DockerHub repository

---

### Create a Jenkins Shared Library

**Area:** Build Automation & CI/CD with Jenkins

**Repository:** https://github.com/explicit-logic/jenkins-module-8.3

**Technologies:** `Jenkins` `Groovy` `Docker` `Git` `Java` `Maven`

**Project Description:**

Create a Jenkins Shared Library to extract common build logic:

- Create separate Git repository for Jenkins Shared Library project
- Create functions in the JSL to use in the Jenkins pipeline
- Integrate and use the JSL in Jenkins Pipeline (globally and for a specific project in Jenkinsfile)

---

### Configure Webhook to trigger CI Pipeline automatically on every change

**Area:** Build Automation & CI/CD with Jenkins

**Repository:** https://github.com/explicit-logic/jenkins-module-8.4

**Technologies:** `Jenkins` `GitHub` `Git` `Docker` `Java` `Maven`

**Project Description:**

- Install GitHub Plugin in Jenkins
- Configure GitHub access token and connection to Jenkins in GitHub project settings
- Configure Jenkins to trigger the CI pipeline, whenever a change is pushed to GitHub

---

### Dynamically Increment Application version in Jenkins Pipeline

**Area:** Build Automation & CI/CD with Jenkins

**Repository:** https://github.com/explicit-logic/jenkins-module-8.5

**Technologies:** `Jenkins` `Docker` `GitHub` `Git` `Java` `Maven`

**Project Description:**

- Configure CI step: Increment patch version
- Configure CI step: Build Java application and clean old artifacts
- Configure CI step: Build Image with dynamic Docker Image Tag
- Configure CI step: Push Image to private DockerHub repository
- Configure CI step: Commit version update of Jenkins back to Git repository
- Configure Jenkins pipeline to not trigger automatically on CI build commit to avoid commit loop

---

### Deploy Web Application on EC2 Instance (manually)

**Area:** AWS Services

**Repository:** https://github.com/explicit-logic/aws-module-9.1

**Technologies:** `AWS` `Docker` `Linux`

**Project Description:**

- Create and configure an EC2 Instance on AWS
- Install Docker on remote EC2 Instance
- Deploy Docker image from private Docker repository on EC2 Instance

---

### CD - Deploy Application from Jenkins Pipeline to EC2 Instance (automatically with docker)

**Area:** AWS Services

**Repository:** https://github.com/explicit-logic/aws-module-9.2

**Technologies:** `AWS` `Jenkins` `Docker` `Linux` `Git` `Java` `Maven` `Docker Hub`

**Project Description:**

- Prepare AWS EC2 Instance for deployment (Install Docker)
- Create ssh key credentials for EC2 server on Jenkins
- Extend the previous CI pipeline with deploy step to ssh into the remote EC2 instance and deploy newly built image from Jenkins server
- Configure security group on EC2 Instance to allow access to our web application

---

### CD - Deploy Application from Jenkins Pipeline on EC2 Instance (automatically with docker-compose)

**Area:** AWS Services

**Repository:** https://github.com/explicit-logic/aws-module-9.3

**Technologies:** `AWS` `Jenkins` `Docker` `Linux` `Git` `Java` `Maven` `Docker Hub`

**Project Description:**

- Install Docker Compose on AWS EC2 Instance
- Create `docker-compose.yml` file that deploys our web application image
- Configure Jenkins pipeline to deploy newly built image using Docker Compose on EC2 server
- Improvement: Extract multiple Linux commands that are executed on remote server into a separate shell script and execute the script from Jenkinsfile

---

### Complete the CI/CD Pipeline (Docker-Compose, Dynamic versioning)

**Area:** AWS Services

**Repository:** https://github.com/explicit-logic/aws-module-9.4

**Technologies:** `AWS` `Jenkins` `Docker` `Linux` `Git` `Java` `Maven` `Docker Hub`

**Project Description:**

- CI step: Increment version
- CI step: Build artifact for Java Maven application
- CI step: Build and push Docker image to Docker Hub
- CD step: Deploy new application version with Docker Compose
- CD step: Commit the version update

---

### Create repository on AWS and push to private Docker registry

**Area:** AWS Services

**Repository:** https://github.com/explicit-logic/aws-module-9.5

**Technologies:** `Docker` `Amazon ECR`

**Project Description:**

- Create private Docker registry on AWS (Amazon ECR)
- Tag and Push Docker image to this private repository

---

### Interacting with AWS CLI

**Area:** AWS Services

**Repository:** https://github.com/explicit-logic/aws-module-9.6

**Technologies:** `AWS` `Linux`

**Project Description:**

- Install & configure AWS CLI to connect to our AWS account
- Create EC2 Instance using AWS CLI with all configurations like Security Group
- Create SSH key pair
- Create IAM resources like User, Group, Policy using the AWS CLI
- List and browse AWS resources using the AWS CLI

---

### Deploy MongoDB and Mongo Express into local K8s cluster

**Area:** Container Orchestration with Kubernetes

**Repository:** https://github.com/explicit-logic/kubernetes-module-10.1

**Technologies:** `Kubernetes` `Docker` `MongoDB` `Mongo Express`

**Project Description:**

- Setup local K8s cluster with Minikube
- Deploy MongoDB and MongoExpress with configuration and credentials extracted into ConfigMap and Secret

---

### Deploy Mosquitto message broker with ConfigMap and Secret Volume Types

**Area:** Container Orchestration with Kubernetes

**Repository:** https://github.com/explicit-logic/kubernetes-module-10.2

**Technologies:** `Kubernetes` `Docker` `Mosquitto`

**Project Description:**

- Define configuration and passwords for Mosquitto message broker with ConfigMap and Secret Volume types

---

### Install a stateful service (MongoDB) on Kubernetes using Helm

**Area:** Container Orchestration with Kubernetes

**Repository:** https://github.com/explicit-logic/kubernetes-module-10.3

**Technologies:** `K8s` `Helm` `MongoDB` `Mongo Express` `DigitalOcean Kubernetes` `Linux`

**Project Description:**

- Create a managed K8s cluster with DigitalOcean Kubernetes
- Deploy replicated MongoDB service in DOKS cluster using a Helm chart
- Configure data persistence for MongoDB with DigitalOcean block storage
- Deploy UI client Mongo Express for MongoDB
- Deploy and configure nginx ingress to access the UI application from browser

---

### Deploy NodeJS application in K8s cluster from private Docker registry

**Area:** Container Orchestration with Kubernetes

**Repository:** https://github.com/explicit-logic/kubernetes-module-10.4

**Technologies:** `Kubernetes` `Helm` `AWS ECR` `Docker`

**Project Description:**

- Create Secret for credentials for the private Docker registry
- Configure the Docker registry secret in application Deployment component
- Deploy web application image from AWS ECR in K8s cluster

---

### Create Helm Chart for Microservices

**Area:** Container Orchestration with Kubernetes

**Repository:** https://github.com/explicit-logic/kubernetes-module-10.6

**Technologies:** `Kubernetes` `Helm`

**Project Description:**

- Create 1 shared Helm Chart for all microservices, to reuse common Deployment and Service configurations for the services

---

### Deploy Microservices with Helmfile

**Area:** Container Orchestration with Kubernetes

**Repository:** https://github.com/explicit-logic/kubernetes-module-10.7

**Technologies:** `Kubernetes` `Helm` `Helmfile`

**Project Description:**

- Deploy Microservices with Helm
- Deploy Microservices with Helmfile

---

### Create AWS EKS cluster with a Node Group

**Area:** Kubernetes on AWS - EKS

**Repository:** https://github.com/explicit-logic/eks-module-11.1

**Technologies:** `Kubernetes` `AWS EKS`

**Project Description:**

- Configure necessary IAM Roles
- Create VPC with CloudFormation Template for Worker Nodes
- Create EKS cluster (Control Plane Nodes)
- Create Node Group for Worker Nodes and attach to EKS cluster
- Configure Auto-Scaling of worker nodes
- Deploy a sample application to EKS cluster

---

### Create EKS cluster with Fargate profile

**Area:** Kubernetes on AWS - EKS

**Repository:** https://github.com/explicit-logic/eks-module-11.2

**Technologies:** `Kubernetes` `AWS EKS` `AWS Fargate`

**Project Description:**

- Create Fargate IAM Role
- Create Fargate Profile
- Deploy an example application to EKS cluster using Fargate profile

---

### Create EKS cluster with eksctl

**Area:** Kubernetes on AWS - EKS

**Repository:** https://github.com/explicit-logic/eks-module-11.3

**Technologies:** `Kubernetes` `AWS EKS` `eksctl` `Linux`

**Project Description:**

- Create EKS cluster using eksctl tool that reduces the manual effort of creating an EKS cluster

---

### CD - Deploy to EKS cluster from Jenkins Pipeline

**Area:** Kubernetes on AWS - EKS

**Repository:** https://github.com/explicit-logic/eks-module-11.4

**Technologies:** `Kubernetes` `Jenkins` `AWS EKS` `Docker` `Linux`

**Project Description:**

- Install `kubectl` and `aws-iam-authenticator` on a Jenkins server
- Create `kubeconfig` file to connect to EKS cluster and add it on Jenkins server
- Add AWS credentials on Jenkins for AWS account authentication
- Extend and adjust `Jenkinsfile` of the previous CI/CD pipeline to configure connection to EKS cluster

---

### CD - Deploy to DigitalOcean Kubernetes cluster from Jenkins Pipeline

**Area:** Kubernetes on AWS - EKS

**Repository:** https://github.com/explicit-logic/eks-module-11.5

**Technologies:** `Kubernetes` `Jenkins` `DigitalOcean Kubernetes` `Docker` `Linux`

**Project Description:**

- Create K8s cluster on DigitalOcean
- Install `kubectl` as Jenkins Plugin
- Adjust `Jenkinsfile` to use Plugin and deploy to DigitalOcean Kubernetes cluster

---

### Complete CI/CD Pipeline with EKS and private DockerHub registry

**Area:** Kubernetes on AWS - EKS

**Repository:** https://github.com/explicit-logic/eks-module-11.6

**Technologies:** `Kubernetes` `Jenkins` `AWS EKS` `Docker Hub` `Java` `Maven` `Linux` `Docker` `Git`

**Project Description:**

- Write K8s manifest files for Deployment and Service configuration
- Integrate deploy step in the CI/CD pipeline to deploy newly built application image from DockerHub private registry to the EKS cluster
- Pipeline stages:
   - CI step: Increment version
   - CI step: Build artifact for Java Maven application
   - CI step: Build and push Docker image to DockerHub
   - CD step: Deploy new application version to EKS cluster
   - CD step: Commit the version update

---

### Automate AWS Infrastructure

**Area:** Infrastructure as Code with Terraform

**Repository:** https://github.com/explicit-logic/terraform-module-12.1

**Technologies:** `Terraform` `AWS` `Docker` `Linux` `Git`

**Project Description:**

- Create TF project to automate provisioning AWS Infrastructure and its components, such as: VPC, Subnet, Route Table, Internet Gateway, EC2, Security Group
- Configure TF script to automate deploying Docker container to EC2 instance

---

### Modularize Project

**Area:** Infrastructure as Code with Terraform

**Repository:** https://github.com/explicit-logic/terraform-module-12.2

**Technologies:** `Terraform` `AWS` `Docker` `Linux` `Git`

**Project Description:**

- Divide Terraform resources into reusable modules

---

### Terraform & AWS EKS

**Area:** Infrastructure as Code with Terraform

**Repository:** https://github.com/explicit-logic/terraform-module-12.3

**Technologies:** `Terraform` `AWS EKS` `Docker` `Linux` `Git`

**Project Description:**

- Automate provisioning EKS cluster with Terraform

---

### Configure a Shared Remote State

**Area:** Infrastructure as Code with Terraform

**Repository:** https://github.com/explicit-logic/terraform-module-12.4

**Technologies:** `Terraform` `AWS S3`

**Project Description:**

- Configure Amazon S3 as remote storage for Terraform state

---

### Write Countdown Application

**Area:** Programming with Python

**Repository:** https://github.com/explicit-logic/python-module-13.1

**Technologies:** `Python` `PyCharm` `Git`

**Project Description:**

- Write an application that accepts a user input of a goal and a deadline (date). Print the remaining time until that deadline

---

### Automation with Python — Working with Spreadsheets

**Area:** Programming with Python

**Repository:** https://github.com/explicit-logic/python-module-13.2

**Technologies:** `Python` `PyCharm` `Git`

**Project Description:**

- Write an application that reads a spreadsheet file and process and manipulate the spreadsheet

---

### API Request to GitHub

**Area:** Programming with Python

**Repository:** https://github.com/explicit-logic/python-module-13.3

**Technologies:** `Python` `PyCharm` `Git`

**Project Description:**

- Write an application that talks to an API of an external application (GitHub) and lists all the public GitHub repositories for a specified user

---

### Health Check: EC2 Status Checks

**Area:** Automation with Python

**Repository:** https://github.com/explicit-logic/python-module-14.1

**Technologies:** `Python` `Boto3` `AWS` `Terraform`

**Project Description:**

- Create EC2 Instances with Terraform
- Write a Python script that fetches statuses of EC2 Instances and prints to the console
- Extend the Python script to continuously check the status of EC2 Instances in a specific interval

---

### Automate configuring EC2 Server Instances

**Area:** Automation with Python

**Repository:** https://github.com/explicit-logic/python-module-14.2

**Technologies:** `Python` `Boto3` `AWS`

**Project Description:**

- Write a Python script that automates adding environment tags to all EC2 Server instances

---

### Automate displaying EKS cluster information

**Area:** Automation with Python

**Repository:** https://github.com/explicit-logic/python-module-14.3

**Technologies:** `Python` `Boto3` `AWS EKS`

**Project Description:**

- Write a Python script that fetches and displays EKS cluster status and information

---

### Data Backup & Restore

**Area:** Automation with Python

**Repository:** https://github.com/explicit-logic/python-module-14.4

**Technologies:** `Python` `Boto3` `AWS`

**Project Description:**

- Write a Python script that automates creating backups for EC2 Volumes
- Write a Python script that cleans up old EC2 Volume snapshots
- Write a Python script that restores EC2 Volumes

---

### Automate Node.js application Deployment

**Area:** Configuration Management with Ansible

**Repository:** https://github.com/explicit-logic/ansible-module-15.1

**Technologies:** `Ansible` `Node.js` `DigitalOcean` `Linux`

**Project Description:**

- Create Server on DigitalOcean
- Write Ansible Playbook that installs necessary technologies, creates Linux user for an application and deploys a NodeJS application with that user

---

### Automate Nexus Deployment

**Area:** Configuration Management with Ansible

**Repository:** https://github.com/explicit-logic/ansible-module-15.2

**Technologies:** `Ansible` `Nexus` `DigitalOcean` `Java` `Linux`

**Project Description:**

- Create Server on DigitalOcean
- Write Ansible Playbook that creates Linux user for Nexus, configure server, installs and deploys Nexus and verifies that it is running successfully

---

### Ansible & Docker

**Area:** Configuration Management with Ansible

**Repository:** https://github.com/explicit-logic/ansible-module-15.3

**Technologies:** `Ansible` `AWS` `Docker` `Terraform` `Linux`

**Project Description:**

- Create AWS EC2 Instance with Terraform
- Write Ansible Playbook that installs necessary technologies like Docker and Docker Compose, copies docker-compose file to the server and starts the Docker containers configured inside the dockercompose file

---

### Ansible Integration in Terraform

**Area:** Configuration Management with Ansible

**Repository:** https://github.com/explicit-logic/ansible-module-15.4

**Technologies:** `Ansible` `Terraform` `AWS` `Docker` `Linux`

**Project Description:**

- Create Ansible Playbook for Terraform integration
- Adjust Terraform configuration to execute Ansible Playbook automatically, so once Terraform provisions a server, it executes an Ansible playbook that configures the server

---

### Configure Dynamic Inventory

**Area:** Configuration Management with Ansible

**Repository:** https://github.com/explicit-logic/ansible-module-15.5

**Technologies:** `Ansible` `Terraform` `AWS`

**Project Description:**

- Create EC2 Instance with Terraform
- Write Ansible AWS EC2 Plugin to dynamically sets inventory of EC2 servers that Ansible should manage, instead of hard-coding server addresses in Ansible inventory file

---

### Structure Playbooks with Ansible Roles

**Area:** Configuration Management with Ansible

**Repository:** https://github.com/explicit-logic/ansible-module-15.8

**Technologies:** `Ansible` `Docker` `AWS` `Linux`

**Project Description:**

- Break up large Ansible Playbooks into smaller manageable files using Ansible Roles

---

### Install Prometheus Stack in Kubernetes

**Area:** Monitoring with Prometheus

**Repository:** https://github.com/explicit-logic/prometheus-module-16.1

**Technologies:** `Prometheus` `Kubernetes` `Helm` `AWS EKS` `eksctl` `Grafana` `Linux`

**Project Description:**

- Setup EKS cluster using eksctl
- Deploy Prometheus, Alert Manager and Grafana in cluster as part of the Prometheus Operator using Helm chart

---

### Configure Alerting for our Application

**Area:** Monitoring with Prometheus

**Repository:** https://github.com/explicit-logic/prometheus-module-16.2

**Technologies:** `Prometheus` `Kubernetes` `Linux`

**Project Description:**

- Configure our Monitoring Stack to notify us whenever CPU usage > 50% or Pod cannot start
- Configure Alert Rules in Prometheus Server
- Configure Alertmanager with Email Receiver

---

### Configure Monitoring for a Third-Party Application

**Area:** Monitoring with Prometheus

**Repository:** https://github.com/explicit-logic/prometheus-module-16.3

**Technologies:** `Prometheus` `Kubernetes` `Redis` `Helm` `Grafana`

**Project Description:**

Monitor Redis by using Prometheus Exporter

- Deploy Redis service in our cluster
- Deploy Redis exporter using Helm Chart
- Configure Alert Rules (when Redis is down or has too many connections)
- Import Grafana Dashboard for Redis to visualize monitoring data in Grafana

---

### Configure Monitoring for Own Application

**Area:** Monitoring with Prometheus

**Repository:** https://github.com/explicit-logic/prometheus-module-16.4

**Technologies:** `Prometheus` `Kubernetes` `Node.js` `Grafana` `Docker` `Docker Hub`

**Project Description:**

- Configure our NodeJS application to collect & expose Metrics with Prometheus Client Library
- Deploy the NodeJS application, which has a metrics endpoint configured, into Kubernetes cluster
- Configure Prometheus to scrape this exposed metrics and visualize it in Grafana Dashboard


# IaC Project – Terraform + Ansible AWS Automation

Infrastructure as Code (IaC) Deployment Pipeline using Terraform, Ansible, AWS EC2, and Ansible Vault



## Introduction

This project demonstrates a complete Infrastructure as Code (IaC) workflow where:

- Terraform provisions AWS infrastructure (EC2, Security Groups, S3, DynamoDB backend support)
- Ansible configures the server and deploys applications
- AWS EC2 runs a Node.js + NGINX web server
- Ansible Vault secures sensitive configuration data

The workflow follows a production-like DevOps pipeline where infrastructure and configuration are fully automated.

## 🧱 Architecture Overview
### Workflow

- Terraform → Provisions infrastructure (EC2, Security Groups)
- AWS S3 → Stores Terraform state
- DynamoDB → Handles state locking
- Ansible → Configures EC2 instance
- Ansible Vault → Encrypts secrets
- EC2 Instance → Runs Node.js + NGINX application

The workflow follows a production-like DevOps pipeline where infrastructure and configuration are fully automated.
## Tech Stack


- **Operating System** : Ubuntu
- **IaC Tool**: Terraform
- **Configuration Management**: Ansible
- **Cloud Provider**: AWS (EC2, S3, DynamoDB)
- **Web Server**: NGINX
- **Runtime**: Node.js
- **Secrets Management**: Ansible Vault


## Architectural Diagram

https://github.com/user-attachments/assets/731aab4d-a69a-4a16-957e-dcebd87514c6
## Project Structure

```bash
  iac-project/
├── main.tf
├── variables.tf
├── outputs.tf
├── backend.tf
├── terraform.tfvars
└── ansible/
    ├── inventory.ini
    ├── playbook.yml
    └── roles/
        └── webserver/
            ├── tasks/main.yml
            ├── templates/index.html.j2
            └── vars/main.yml
```

## Terraform Output Example:

```bash
ec2_public_dns = "ec2-54-147-119-122.compute-1.amazonaws.com"
ec2_public_ip  = "54.147.119.122"
```

## Ansible Execution Summary

```bash
ok=7    changed=5    failed=0
```

## 🌐 Access Application

```bash
http://<EC2_PUBLIC_IP>
```
## 🚀 How to Run
```bash
terraform init
terraform plan
terraform apply
```
```bash
ansible-playbook -i inventory.ini playbook.yml --ask-vault-pass
``` 
## 📦 What This Project Demonstrates

- Real-world Infrastructure as Code workflow
- Cloud provisioning with AWS
- Secure DevOps practices
- Automated configuration management
- Production-style deployment pipeline


## 🔗 Links

[![linkedin](https://img.shields.io/badge/linkedin-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/khaula-azhar-833778249/)


## License

This project is for educational purposes


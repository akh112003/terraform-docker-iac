# Infrastructure as Code (IaC) with Terraform and Docker

![Terraform](https://img.shields.io/badge/Terraform-IaC-844FBA?logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-Web_Server-009639?logo=nginx&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success)

## 1. Project Overview

This project demonstrates the implementation of **Infrastructure as Code (IaC)** using Terraform and Docker.

The primary objective is to provision, manage, verify, and destroy a local Docker container using Terraform configuration files instead of manually executing Docker commands.

For this implementation, an Nginx web server container is deployed using the official Nginx Alpine image.

Terraform manages the complete infrastructure lifecycle, including Docker image management and container provisioning.

This project was completed as part of the DevOps Internship – Task 3.

## 2. Project Objectives

The main objectives are:

- Understand Infrastructure as Code (IaC).
- Learn how Terraform manages infrastructure.
- Configure and use the Terraform Docker provider.
- Provision a Docker container using Terraform.
- Understand Terraform initialization and validation.
- Review infrastructure changes using Terraform Plan.
- Deploy infrastructure using Terraform Apply.
- Inspect Terraform state and managed resources.
- Destroy provisioned infrastructure using Terraform Destroy.
- Understand the relationship between Terraform and Docker.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Ubuntu Linux | Development environment |
| Terraform | Infrastructure as Code |
| Docker | Containerization platform |
| Docker Provider | Connects Terraform with Docker |
| Nginx | Web server |
| Git | Version control |
| GitHub | Source code hosting |

### Provider Information

Terraform Docker Provider:

`kreuzwerker/docker`

Provider version constraint:

`~> 3.6`

The provider version installed during initialization was `3.9.0`.

## 4. Project Architecture

The implementation follows this workflow:

```text
              Developer
                  |
                  |
                  v
          Terraform Configuration
                main.tf
                  |
                  |
                  v
           Terraform CLI
                  |
                  |
                  v
            Docker Provider
                  |
                  |
                  v
             Docker Engine
                  |
                  |
          +-------+-------+
          |               |
          v               v
      Docker Image    Docker Container
       nginx:alpine    terraform-nginx
                           |
                           |
                     Port Mapping
                     8081 --> 80
                           |
                           v
                    Nginx Web Server
                           |
                           v
                    HTTP Response
```

## 5. Project Structure

```text
terraform-docker/
│
├── main.tf
│
├── .terraform.lock.hcl
│
├── .gitignore
│
├── README.md
│
├── logs/
│   ├── init.log
│   ├── validate.log
│   ├── plan.log
│   ├── state-list.log
│   ├── state-show.log
│   └── destroy.log
│
└── screenshots/
    ├── 01-terraform-init.png
    ├── 02-terraform-validate.png
    ├── 03-terraform-plan.png
    ├── 04-terraform-apply.png
    ├── 05-docker-container-running.png
    ├── 06-nginx-browser.png
    ├── 07-terraform-state.png
    └── 08-terraform-destroy.png
```

*Note: The screenshot and log filenames above represent the recommended evidence organization. Add the corresponding files before publishing the repository.*

## 6. Terraform Configuration

The complete infrastructure configuration is defined in `main.tf`.

### Provider Configuration

The Docker provider allows Terraform to communicate with the local Docker Engine.

```hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.6"
    }
  }
}

provider "docker" {}
```

### Docker Image Resource

The following resource downloads the Nginx Alpine image.

```hcl
resource "docker_image" "nginx" {
  name         = "nginx:alpine"
  keep_locally = true
}
```

**Explanation:**

- `docker_image`: Terraform resource used to manage a Docker image.
- `name`: Specifies the Docker image to download.
- `keep_locally`: Keeps the downloaded image locally when Terraform destroys the image resource.

### Docker Container Resource

The following resource creates the Nginx container.

```hcl
resource "docker_container" "nginx" {
  name  = "terraform-nginx"
  image = docker_image.nginx.image_id

  ports {
    internal = 80
    external = 8081
  }
}
```

**Explanation:**

- `docker_container`: Defines a Docker container.
- `name`: Sets the container name to `terraform-nginx`.
- `image`: Uses the image ID from the Docker image resource.
- `internal`: Specifies the container port (80).
- `external`: Specifies the host port (8081).

### Port Mapping

| Host Port | Container Port | Purpose |
|---|---|---|
| 8081 | 80 | Access Nginx web server |

The Nginx server can be accessed locally using:

`http://localhost:8081`

Port 8081 was selected because port 8080 was already occupied by Jenkins running on the same machine.

## 7. Implementation Steps

### Step 1: Create Project Directory

```bash
mkdir terraform-docker
cd terraform-docker
```

### Step 2: Initialize Terraform

```bash
terraform init
```

This command initializes the Terraform working directory and downloads the required Docker provider.

It also generates the provider dependency lock file.

**Result:** Terraform initialized successfully.

### Step 3: Validate Configuration

```bash
terraform validate
```

This command checks the Terraform configuration for syntax and structural errors.

**Expected result:**

```text
Success! The configuration is valid.
```

### Step 4: Review Execution Plan

```bash
terraform plan
```

Terraform generates an execution plan showing the infrastructure changes it intends to perform.

**Expected result:**

```text
Plan: 2 to add, 0 to change, 0 to destroy.
```

The two resources are:

1. Docker Nginx image.
2. Nginx Docker container.

### Step 5: Provision Infrastructure

```bash
terraform apply
```

Terraform displays the execution plan and requests confirmation.

Enter:

```text
yes
```

Terraform then downloads the Docker image and creates the Nginx container.

### Step 6: Verify Docker Container

```bash
docker ps
```

The running container should display:

| Property | Value |
|---|---|
| Container Name | terraform-nginx |
| Image | nginx:alpine |
| Status | Up |
| Host Port | 8081 |
| Container Port | 80 |

### Step 7: Test Nginx

Execute:

```bash
curl http://localhost:8081
```

The server returns the default Nginx welcome page HTML.

Alternatively, open the following address in a browser:

```text
http://localhost:8081
```

### Step 8: Inspect Terraform State

List Terraform-managed resources:

```bash
terraform state list
```

Expected output:

```text
docker_container.nginx
docker_image.nginx
```

Inspect the container:

```bash
terraform state show docker_container.nginx
```

Display the current infrastructure state:

```bash
terraform show
```

Check the state file:

```bash
ls -lh terraform.tfstate
```

Terraform state maintains information about the resources managed by Terraform.

### Step 9: Destroy Infrastructure

After successful verification, destroy the infrastructure:

```bash
terraform destroy
```

Enter:

```text
yes
```

**Successful execution result:**

```text
Destroy complete! Resources: 2 destroyed.
```

Terraform removes the managed container and image resource.

Because `keep_locally = true` was configured, the downloaded Docker image is retained locally.

### Step 10: Verify Cleanup

Check Docker containers:

```bash
docker ps -a
```

Check Terraform state:

```bash
terraform state list
```

After destruction, Terraform no longer tracks the two resources.

## 8. Troubleshooting

### Issue: Docker Port Conflict

During the initial deployment, Terraform reported:

```text
failed to bind host port 0.0.0.0:8080/tcp:
address already in use
```

**Cause:**

Port 8080 was already occupied by the Jenkins service running on the same Ubuntu machine.

**Investigation:**

```bash
sudo ss -ltnp | grep ':8080'
```

The output identified a Java process belonging to Jenkins.

**Solution:**

Instead of stopping Jenkins, the external port in the Terraform configuration was changed from 8080 to 8081.

```hcl
ports {
  internal = 80
  external = 8081
}
```

Terraform was then able to provision the container successfully.

**Learning:**

Always identify existing port conflicts before deploying services. Changing the conflicting application's configuration or selecting another available port can prevent unnecessary service interruptions.

## 9. Execution Logs

The `logs/` directory contains command outputs captured during implementation.

| Log File | Description |
|---|---|
| init.log | Terraform initialization output |
| validate.log | Configuration validation output |
| plan.log | Infrastructure execution plan |
| state-list.log | List of Terraform-managed resources |
| state-show.log | Detailed Terraform resource information |
| destroy.log | Infrastructure destruction output |

These logs provide execution evidence and make it easier to review the implementation process.

## 10. Screenshots

Screenshots are included to demonstrate the actual execution and results.

### 1. Terraform Initialization

Shows successful provider installation and Terraform initialization.

![Terraform Initialization](screenshots/01-terraform-init.png)

### 2. Terraform Validation

Shows successful validation of the Terraform configuration.

![Terraform Validation](screenshots/02-terraform-validate.png)

### 3. Terraform Plan

Shows Terraform identifying two resources to create.

![Terraform Plan](screenshots/03-terraform-plan.png)

### 4. Terraform Apply

Shows successful provisioning of the Nginx Docker image and container.

![Terraform Apply](screenshots/04-terraform-apply.png)

### 5. Docker Container Running

Shows the running `terraform-nginx` container and its port mapping.

![Docker Container](screenshots/05-docker-container-running.png)

### 6. Nginx Web Server Verification

Shows the successful Nginx welcome page response.

![Nginx Verification](screenshots/06-nginx-browser.png)

### 7. Terraform State Inspection

Shows Terraform-managed resources and container details.

![Terraform State](screenshots/07-terraform-state.png)

### 8. Terraform Destroy

Shows successful destruction of the infrastructure.

![Terraform Destroy](screenshots/08-terraform-destroy.png)

## 11. Important Terraform Commands

| Command | Description |
|---|---|
| `terraform init` | Initializes Terraform |
| `terraform validate` | Validates configuration |
| `terraform plan` | Previews infrastructure changes |
| `terraform apply` | Provisions infrastructure |
| `terraform show` | Displays current state |
| `terraform state list` | Lists managed resources |
| `terraform state show` | Displays resource details |
| `terraform destroy` | Destroys managed infrastructure |

## 12. Key Learnings

Through this project, I gained practical experience in:

- Understanding Infrastructure as Code.
- Working with Terraform providers.
- Creating Docker images and containers using Terraform.
- Writing declarative Terraform configuration.
- Understanding Terraform initialization and validation.
- Reviewing infrastructure changes before deployment.
- Provisioning infrastructure using Terraform Apply.
- Understanding Terraform state management.
- Troubleshooting Docker port conflicts.
- Destroying infrastructure safely using Terraform Destroy.
- Maintaining infrastructure configuration through version control.

## 13. Security and Best Practices

- Terraform state files are excluded from Git using `.gitignore`.
- The `.terraform/` working directory is excluded from version control.
- The `.terraform.lock.hcl` file is committed to preserve provider dependency selections.
- No passwords, credentials, or private keys are included in the project.
- Existing services are preserved when resolving port conflicts.
- Terraform is used to manage the complete lifecycle of the provisioned resources.

**Important:** Terraform state files can contain sensitive information. Never publish them in a public repository.

## 14. Conclusion

This project demonstrates how Terraform can be used to automate local Docker infrastructure provisioning through Infrastructure as Code.

Instead of manually creating and managing containers, Terraform defines the desired infrastructure in configuration files and manages its lifecycle through declarative commands.

The successful deployment, verification, state inspection, and destruction of the Nginx container provided practical experience with Terraform and Docker integration.

---

**Project:** DevOps Internship – Task 3  
**Topic:** Infrastructure as Code (IaC) with Terraform  
**Author:** Akhil KK

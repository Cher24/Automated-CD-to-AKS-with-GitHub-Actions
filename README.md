# Automated CD to AKS with GitHub Actions

A Continuous Delivery (CD) pipeline built with GitHub Actions to deploy containerized e-commerce microservices and a frontend application to Azure Kubernetes Service (AKS) using images from Azure Container Registry (ACR).

## Architecture Overview

* **Two-Phase Deployment:** Separates backend and frontend workflows (`.github/workflows/backend-cd.yml` and `.github/workflows/frontend-cd.yml`) to resolve dynamic external IP addresses assigned to LoadBalancer services.
* **Dynamic Configuration Injection:** Injects dynamically retrieved backend service IPs into the frontend JavaScript configuration during deployment.
* **Container Registry & Orchestration:** Pulls built container images from ACR and applies Kubernetes manifests (`week08/k8s/*.yaml`) to AKS.

## Tech Stack

* **CI/CD:** GitHub Actions
* **Containers & Orchestration:** Docker, Kubernetes, Azure Kubernetes Service (AKS)
* **Registry & Cloud:** Azure Container Registry (ACR), Azure Service Principal
* **Automation / Scripting:** Shell / workflow configuration for dynamic service endpoint injection

## Prerequisites

* Provisioned Azure resources: Resource Group, Storage Account, ACR, and AKS cluster.
* An Azure Service Principal with appropriate permissions scoped to the target Resource Group.
* GitHub repository secret configured under **Settings > Secrets and variables > Actions**:
  * `AZURE_CREDENTIALS`: Service Principal credentials JSON for authenticating with Azure.

## Setup and Deployment

### 1. Configure Kubernetes Manifests

Update image references in `week08/k8s/*.yaml` to point to your ACR repository and image tags:

```yaml
image: <YOUR_ACR_NAME>.azurecr.io/<image_name>:<image_tag>

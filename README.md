# Three Tier Architecture Deployment on Azure EKS

## Project Overview--Stan's Robot Shop on Azure Kubernetes Service (AKS

This project demonstrates the deployment of **Stan's Robot Shop**, a microservices-based application, on Microsoft Azure Kubernetes Service (AKS).

The application is deployed using Helm charts to simplify Kubernetes resource management. Azure Application Gateway Ingress is used to provide external access to the application.

The project explores container orchestration, Kubernetes deployments, Helm package management, ingress configuration, and application accessibility in Azure.

## Technologies Used

- Microsoft Azure
- Azure Kubernetes Service (AKS)
- Kubernetes
- Helm
- Azure Application Gateway Ingress Controller
- YAML
- Git
- GitHub
- PowerShell

## Project Architecture

The application consists of multiple microservices deployed within a Kubernetes cluster.

The main application components include:

- Web
- Cart
- Catalogue
- User
- Payment
- Shipping
- Dispatch
- Ratings
- MongoDB
- MySQL
- Redis
- RabbitMQ

### Deployment Flow

```text
                Users
                  |
                  v
       Azure Application Gateway
                  |
                  v
             Ingress
                  |
                  v
        Azure Kubernetes Service
                  |
          robot-shop namespace
                  |
     +------------+-------------+
     |            |             |
     v            v             v
    Web          Cart       Catalogue
     |            |             |
     +------------+-------------+
                  |
           Other Microservices
                  |
       Databases and Messaging
```

## Azure Infrastructure

| Component            | Configuration             |
| -------------------- | ------------------------- |
| Resource Group       | azurecicd                 |
| Azure Region         | South Africa North        |
| AKS Cluster          | three-tier                |
| Kubernetes Namespace | robot-shop                |
| Kubernetes Version   | 1.36.6                    |
| Helm Version         | 4.3.2                     |
| Ingress Class        | azure-application-gateway |

## Project Directory Structure

```text
Stan-s-Robot-Shop/
│
├── AKS/
│   └── helm/
│       ├── Chart.yaml
│       ├── values.yaml
│       ├── ingress.yaml
│       ├── README.md
│       │
│       └── templates/
│           ├── cart-deployment.yaml
│           ├── cart-service.yaml
│           ├── catalogue-deployment.yaml
│           ├── catalogue-service.yaml
│           ├── dispatch-deployment.yaml
│           ├── mongodb-deployment.yaml
│           ├── mysql-deployment.yaml
│           ├── payment-deployment.yaml
│           ├── rabbitmq-deployment.yaml
│           ├── ratings-deployment.yaml
│           ├── redis-statefulset.yaml
│           ├── shipping-deployment.yaml
│           ├── user-deployment.yaml
│           ├── web-deployment.yaml
│           └── web-service.yaml
│
└── README.md
```

## Deployment Process

### 1. Connect to the AKS Cluster

Retrieve the Kubernetes credentials:

```powershell
az aks get-credentials --resource-group azurecicd --name three-tier --overwrite-existing
```

Verify the cluster connection:

```powershell
kubectl get nodes
```

### 2. Create the Kubernetes Namespace

```powershell
kubectl create namespace robot-shop
```

Verify:

```powershell
kubectl get namespaces
```

### 3. Validate the Helm Chart

Navigate to the Helm chart directory:

```powershell
cd AKS/helm
```

Validate the chart:

```powershell
helm lint .
```

Render the Kubernetes manifests:

```powershell
helm template robot-shop . -n robot-shop
```

### 4. Deploy the Application Using Helm

```powershell
helm install robot-shop --namespace robot-shop .
```

Verify the Helm release:

```powershell
helm list -n robot-shop
```

### 5. Configure Ingress

Apply the ingress configuration:

```powershell
kubectl apply -f ingress.yaml -n robot-shop
```

Check the ingress resource:

```powershell
kubectl get ingress -n robot-shop
```

### 6. Verify the Ingress Controller

Check the ingress-related pods:

```powershell
kubectl get pods -n kube-system
```

Inspect the Application Gateway Ingress Controller deployment:

```powershell
kubectl edit deployment ingress-appgw-deployment -n kube-system
```

### 7. Verify the Application

Check the application pods:

```powershell
kubectl get pods -n robot-shop
```

Check the services:

```powershell
kubectl get services -n robot-shop
```

Check ingress:

```powershell
kubectl get ingress -n robot-shop
```

The application was successfully deployed and confirmed accessible through its configured ingress endpoint.

## Key Learning Outcomes

Through this project, I gained practical experience in:

- Deploying a microservices application on Azure Kubernetes Service.
- Managing Kubernetes workloads and namespaces.
- Using Helm charts to deploy and manage application components.
- Working with Kubernetes Deployments, Services and StatefulSets.
- Configuring ingress resources for external application access.
- Working with Azure Application Gateway Ingress Controller.
- Troubleshooting Kubernetes and ingress-related configurations.
- Managing project source code using Git and GitHub.

## Challenges and Troubleshooting

During the implementation, I worked through issues involving:

- Azure Kubernetes Service node configuration and VM size selection.
- Kubernetes namespace management.
- Helm installation and chart validation.
- Ingress resource configuration.
- Locating and inspecting ingress controller resources.
- Verifying application availability through the ingress endpoint.

These troubleshooting exercises helped strengthen my understanding of deploying and managing microservices in a cloud-based Kubernetes environment.

## Project Status

**Deployment: Successful**

The Robot Shop application is running on Azure Kubernetes Service and is accessible through the configured ingress.
<img width="988" height="58" alt="robot-shop7" src="https://github.com/user-attachments/assets/ca69ca9e-4931-47ae-af4d-523dc0441c90" />

<img width="1320" height="698" alt="image" src="https://github.com/user-attachments/assets/cbe0da6a-4fbb-4da6-a0a5-577616b9c6c6" />


## Repository

GitHub: [https://github.com/Olusanya3838/Stan-s-Robot-Shop](https://github.com/Olusanya3838/Stan-s-Robot-Shop)

---

*This project is part of my hands-on learning journey in Cloud Engineering, DevOps, Kubernetes and container orchestration.i&#x20;*

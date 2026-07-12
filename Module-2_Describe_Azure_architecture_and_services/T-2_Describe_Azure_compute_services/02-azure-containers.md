# Azure Containers

If Virtual Machines virtualize the hardware, **Containers virtualize the operating system**. Multiple containers can run on a single host machine and share the same OS kernel, making them incredibly lightweight, fast to start, and highly portable.

## Azure Container Instances (ACI)
ACI offers the fastest and simplest way to run a container in Azure without having to manage any virtual machines or adopt a higher-level service.
*   **PaaS Offering:** You just provide the container image, and Azure runs it.
*   **Use Case:** Ideal for simple applications, task automation, and build jobs where you just need a container to execute quickly and shut down.

## Azure Kubernetes Service (AKS)
AKS is a fully managed container orchestration service based on the open-source Kubernetes system.
*   **Orchestration:** When you have dozens or hundreds of microservices (containers) talking to each other, managing them manually becomes impossible. AKS automates the deployment, scaling, load balancing, and management of these containers.
*   **Use Case:** Ideal for complex, distributed applications requiring high availability and automatic scaling to handle massive volumes of traffic.
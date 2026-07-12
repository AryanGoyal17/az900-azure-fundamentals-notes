# Azure Arc

Azure Arc is a management service that extends the Azure control plane to govern and manage resources located **outside** of Azure.

## The Core Concept
Normally, tools like Azure Policy, RBAC, and Microsoft Defender for Cloud can only interact with resources running physically inside Azure data centers. Azure Arc acts as a bridge, allowing you to project non-Azure infrastructure into Azure as standard Azure resources.

## Supported Resources
You can connect and manage:
*   On-premises physical servers running Windows or Linux.
*   Virtual machines running on VMware vSphere or Azure Stack HCI.
*   Virtual machines running in other public clouds (such as Amazon Web Services (AWS) or Google Cloud Platform (GCP)).
*   Kubernetes clusters running anywhere.

## Key Benefits
*   **Single Pane of Glass:** Manage your entire hybrid or multi-cloud infrastructure from one single interface (the Azure Portal).
*   **Unified Governance:** Apply a single Azure Policy (like "Ensure all OS drives are encrypted") to a physical server sitting in your office local data center or a VM running in AWS.
*   **GitOps and Automation:** Easily deploy application configurations at scale to hundreds of connected Kubernetes clusters simultaneously using declarative templates.
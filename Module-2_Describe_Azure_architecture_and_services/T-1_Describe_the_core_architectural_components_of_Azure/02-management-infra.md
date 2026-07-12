# Azure Management Infrastructure

Azure's management infrastructure provides the hierarchical organization needed to deploy, manage, and govern cloud resources at scale. It follows a strict top-down structure.

## 1. Resources
A resource is a single, manageable item that is available through Azure. This is the fundamental building block of the cloud.
*   **Examples:** Virtual machines (VMs), storage accounts, web apps, SQL databases, and virtual networks.

## 2. Resource Groups
A resource group is a logical container that holds related resources for an Azure solution.
*   **Lifecycle Boundary:** When you delete a resource group, all resources inside it are automatically deleted.
*   **Location Flexibility:** A resource group has its own region (which stores metadata), but it can contain resources located in completely different global regions.
*   **Exclusivity:** A resource can only exist in one resource group at a time.
*   **Role-Based Access Control (RBAC):** You can apply access permissions at the resource group level, which are inherited by all resources inside.

## 3. Subscriptions
A subscription is a logical unit that groups together resource groups and resources. It serves two primary purposes:
*   **Billing Boundary:** Generates separate billing reports and invoices.
*   **Access Control Boundary:** Acts as a major boundary for access management.
*   An organization can have multiple subscriptions (e.g., one for Development, one for Production) to separate costs and administrative access.

## 4. Management Groups
Management groups provide a level of scope above subscriptions. They are used to manage access, policy, and compliance efficiently across multiple subscriptions.
*   If you apply a policy or an RBAC role to a management group, all subscriptions beneath it inherit that policy.
*   You can create a flexible hierarchy with up to 10,000 management groups per directory, supporting up to six levels of depth.

## Azure Resource Manager (ARM)
Azure Resource Manager is the underlying deployment and management service for Azure.
*   It provides a unified, consistent management layer. Whether you deploy a resource via the Azure Portal, PowerShell, CLI, or an API, it all passes through the ARM API.
*   **Infrastructure as Code (IaC):** ARM enables the use of declarative JSON templates (ARM Templates) to automate the deployment of resources.
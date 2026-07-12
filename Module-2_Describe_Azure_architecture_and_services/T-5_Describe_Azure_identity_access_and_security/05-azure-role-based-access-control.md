# Azure Role-Based Access Control (RBAC)

While authentication (Azure AD) proves *who* you are, authorization proves *what* you are allowed to do. Azure RBAC is the authorization system that manages fine-grained access to Azure resources.

## Core Principles
RBAC is based on the **Principle of Least Privilege**: users are granted only the exact amount of access they need to perform their jobs, and no more.

## How RBAC is applied
Access is granted by creating a role assignment, which consists of three elements:
1.  **Security Principal (Who):** The user, group, or application requesting access.
2.  **Role Definition (What):** A collection of permissions. Examples include `Owner` (can do anything), `Contributor` (can create/manage resources but not grant access to others), or `Reader` (can only view resources).
3.  **Scope (Where):** The level at which the access applies. This can be applied broadly at a Management Group or Subscription level, or narrowly at a Resource Group or specific Resource level.
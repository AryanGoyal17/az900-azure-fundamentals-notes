# Azure Resource Locks

Resource locks are administrative restrictions applied to Azure resources, resource groups, or subscriptions to prevent accidental deletion or unwanted modifications by users, regardless of their RBAC permissions.

## Types of Resource Locks
*   **CanNotDelete (Delete Lock):** Authorized users can still read and modify the resource, but they cannot delete it until the lock itself is explicitly removed.
*   **ReadOnly (Read-Only Lock):** Authorized users can read the resource settings, but they cannot modify it, update it, or delete it. This effectively restricts the resource to a viewing-only state.

## Lock Inheritance
*   Locks follow the top-down hierarchy of Azure management infrastructure.
*   If you apply a lock to a **Resource Group**, every single resource inside that group (and any new resources added later) automatically inherits the exact same lock.
*   *Note: Even an administrative account with `Owner` privileges cannot delete a resource protected by a `CanNotDelete` lock; the administrator must manually remove the lock configuration first before executing the deletion.*
# The Purpose of Tags

Tags are metadata elements that you can apply to your Azure resources and resource groups. They consist of a **Name** (key) and a **Value** pair. 

*Example: `Name: Environment` | `Value: Production`*

## Key Use Cases for Tagging
*   **Billing and Cost Management:** This is the most common use case. By tagging resources with a department (e.g., `Dept: Marketing`), you can use Microsoft Cost Management to generate a billing report showing exactly how much the Marketing department spent, even if their resources are scattered across different resource groups.
*   **Logical Organization:** You can group resources together logically without having to place them in the same physical Resource Group. 
*   **Automation:** You can run automated scripts that specifically target resources with a certain tag (e.g., a script that shuts down all VMs tagged with `Environment: Dev` every Friday at 5 PM).

## Tagging Inheritance
*   Tags applied to a Resource Group are **not** automatically inherited by the resources inside that group. They must be applied explicitly, or enforced via Azure Policy.
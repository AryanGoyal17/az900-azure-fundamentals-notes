# Azure Policy

Azure Policy is a service used to create, assign, and manage policies that enforce rules over your Azure resources, ensuring they stay compliant with corporate standards and service level agreements (SLAs).

## How it Works
Azure Policy continuously evaluates your running resources and compares them against the rules you have established. If a resource falls out of compliance, Azure Policy can:
*   **Flag it:** Generate a non-compliance report for auditing.
*   **Block it:** Deny the creation or modification of the non-compliant resource completely.
*   **Remediate it:** Automatically change settings on the resource to bring it back into compliance.

## Key Concepts
*   **Allowed Locations Policy:** A common policy that restricts which global regions your team can deploy resources into, ensuring data residency compliance.
*   **Allowed Virtual Machine SKUs Policy:** Restricts the creation of VMs to specific sizes (e.g., blocking expensive high-end sizes to prevent accidental budget overruns).
*   **Initiatives:** A collection of multiple related policies grouped together into a single unit. For example, you can create a "PCI-DSS Compliance" initiative that bundles 50 individual security policies together, making it easy to assign them all at once.
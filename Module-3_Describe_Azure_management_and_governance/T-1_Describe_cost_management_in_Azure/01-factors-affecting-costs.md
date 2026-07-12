# Factors That Affect Costs in Azure

Because Azure operates on a consumption-based (pay-as-you-go) model, your monthly bill fluctuates based on exactly what you use. Several core factors determine the final cost of a resource.

## Primary Cost Factors
*   **Resource Type:** Different services have completely different billing meters. A Virtual Machine is billed per second of compute time, whereas a Storage Account is billed by the gigabyte of capacity used and the number of read/write operations.
*   **Service Tier:** Most Azure resources offer different performance tiers (e.g., Standard vs. Premium). Higher performance (faster disks, more memory) costs more.
*   **Location (Region):** Azure resources are physically hosted in data centers around the world. The cost to run a data center in Central India is different from West Europe due to local taxes, power rates, and labor costs. Therefore, the same Virtual Machine will have a slightly different hourly rate depending on the region you choose.
*   **Bandwidth (Network Traffic):** 
    *   **Inbound (Ingress):** Data moving *into* Azure data centers is generally 100% free.
    *   **Outbound (Egress):** Data moving *out* of Azure data centers is typically billed per gigabyte after a certain free monthly threshold.
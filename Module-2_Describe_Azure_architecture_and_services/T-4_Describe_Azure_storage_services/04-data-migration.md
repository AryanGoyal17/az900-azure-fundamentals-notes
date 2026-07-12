# Azure Data Migration Options

When moving infrastructure, applications, or massive datasets into the cloud, Azure provides specialized tools to handle the migration securely and efficiently.

## Azure Migrate
A centralized hub service that provides a unified experience to discover, assess, and migrate on-premises infrastructure, applications, and data to Azure.
*   **Capabilities:** It can evaluate your existing on-premises servers (VMware, Hyper-V, physical servers), databases, and web apps, providing insights on cost, readiness, and the actual migration paths.

## Azure Data Box
A physical migration service utilized when network bandwidth is a bottleneck (e.g., trying to upload 50 Terabytes over a slow internet connection would take months).
*   Microsoft ships a highly secure, ruggedized physical storage device to your data center. You copy your data directly to the device over your fast local network, and ship it back to Microsoft, who then uploads it into your Azure Storage account.
*   **Tiers:** 
    *   **Data Box Disk:** Up to 8 TB per disk.
    *   **Data Box:** Up to 80 TB of usable capacity.
    *   **Data Box Heavy:** Up to 770 TB of usable capacity.
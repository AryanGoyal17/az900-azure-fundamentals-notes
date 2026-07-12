# Azure DNS

Azure DNS is a hosting service for DNS (Domain Name System) domains that provides name resolution by using Microsoft Azure infrastructure.

## Key Features
*   **Global Distribution:** Azure DNS uses a global network of name servers using Anycast networking. This means DNS queries are automatically routed to the closest operational name server, resulting in ultra-fast query performance for your users.
*   **Integration:** You can manage your DNS records using the same credentials, billing, and Azure Portal interface you use for your other Azure services.
*   **Azure Private DNS:** In addition to internet-facing public DNS, Azure offers Private DNS zones. This allows you to use custom domain names (like `db.mycompany.internal`) for your VMs and resources inside a Virtual Network without needing to configure custom DNS servers.
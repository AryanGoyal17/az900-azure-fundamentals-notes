# Azure Virtual Private Networks (VPN)

A VPN Gateway is a specific type of virtual network gateway that sends encrypted traffic between an Azure Virtual Network and an on-premises location over the **public internet**.

## Types of VPN Connections
*   **Site-to-Site (S2S):** Connects an entire on-premises data center (your headquarters or branch office) to an Azure VNet. Requires a dedicated VPN device on-premises with a public IP address.
*   **Point-to-Site (P2S):** Connects an individual client computer (like a remote worker's laptop) directly to an Azure VNet. Does not require a dedicated VPN device on-premises.

## Dynamic Routing with BGP
*   **Border Gateway Protocol (BGP):** Azure VPN Gateways natively support BGP, which is the standard routing protocol used across the internet. 
*   Instead of manually updating static routes every time your network changes, BGP allows your on-premises routers and Azure VPN Gateways to dynamically exchange routing information and learn about new network prefixes automatically.
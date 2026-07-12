# Azure Virtual Networking

Azure Virtual Networks (VNets) are the fundamental building blocks for your private network in Azure. They enable Azure resources, like Virtual Machines (VMs), to securely communicate with each other, the internet, and on-premises networks.

## Core VNet Components
*   **Subnets:** You can segment a VNet into one or more subnets to organize and secure your resources logically. Each subnet has a specific range of IP addresses.
*   **VNet Peering:** Allows you to seamlessly connect two or more Virtual Networks in Azure. Once peered, the VNets appear as one for connectivity purposes, and traffic between them is routed through Microsoft's private backbone infrastructure (not the public internet).
*   **Public and Private IP Addresses:** Resources can be assigned a public IP to communicate inbound/outbound with the internet, or a private IP to communicate only within the VNet or on-premises network.

## Network Routing
By default, Azure automatically creates route tables to handle traffic between subnets, VNets, and on-premises networks. 
*   **User-Defined Routes (UDR):** If you need to override Azure's default routing, you can create custom route tables (UDRs). This is commonly used to force all outbound internet traffic to pass through a Network Virtual Appliance (NVA), such as a third-party firewall, for security inspection before leaving the network.
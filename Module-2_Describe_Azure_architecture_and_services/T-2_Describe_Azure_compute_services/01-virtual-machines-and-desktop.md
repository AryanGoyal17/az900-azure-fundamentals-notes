# Azure Virtual Machines and Virtual Desktop

Azure compute is an on-demand computing service that provides cloud-based resources such as disks, processors, memory, networking, and operating systems.

## Azure Virtual Machines (VMs)
Azure VMs are an Infrastructure as a Service (IaaS) offering that allows you to create and use virtual machines in the cloud. They provide total control over the operating system and environment.
*   **Use Cases:** Lift-and-shift migrations, highly customized testing and development environments, or running legacy software that requires specific OS configurations.
*   **Virtual Machine Scale Sets (VMSS):** An Azure compute resource that lets you deploy and manage a set of identical, load-balanced VMs. As demand goes up, VMSS automatically adds more VM instances (scale out), and removes them as demand drops (scale in).
*   **Availability Sets:** A logical grouping of VMs that ensures they are deployed across different fault domains (sharing the same power/network switch) and update domains (preventing all VMs from being rebooted simultaneously during Azure maintenance).

## Azure Virtual Desktop (AVD)
Azure Virtual Desktop is a desktop and application virtualization service that runs on the cloud. 
*   **Multi-session Windows:** It enables you to run Windows 10 or Windows 11 multi-session, allowing multiple concurrent users to share a single Azure VM. This drastically reduces compute costs while providing a full desktop experience.
*   **Anywhere Access:** Users can securely access their corporate desktop, data, and applications from virtually any device (Windows, Mac, iOS, Android, or HTML5 web browsers).
*   **Management:** It simplifies management because the broker infrastructure (gateways, connection brokers) is managed by Microsoft as a PaaS, leaving you to only manage the desktop image and user access.
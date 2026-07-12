# Shared Responsibility Model

The shared responsibility model dictates how security and operational tasks are divided between you (the customer) and the cloud provider (Microsoft). As you move from traditional on-premises environments to the cloud, the provider takes on more of the management burden.

## Always Your Responsibility
Regardless of the cloud deployment type, you are **always** responsible for:
*   **Data and Information:** Securing, backing up, and managing your data.
*   **Devices:** The physical devices (PCs, mobile phones) used to access the cloud.
*   **Accounts and Identities:** Managing who has access to your resources (credentials and access control).

## Always the Provider's Responsibility
Microsoft will **always** manage the physical hardware and facilities:
*   **Physical Datacenter:** Building security, power, and cooling.
*   **Physical Network:** Cabling, routers, and switches.
*   **Physical Hosts:** The actual physical servers running the virtualized environments.

## Responsibilities that Vary
The responsibility for the operating system, network controls, applications, and directory infrastructure shifts depending on the cloud service model you choose (IaaS, PaaS, SaaS).

*   **IaaS (Infrastructure as a Service):** You manage the most. You are responsible for the OS, network controls, and applications.
*   **PaaS (Platform as a Service):** Responsibilities are heavily shared. Microsoft manages the OS, while you manage the applications and data.
*   **SaaS (Software as a Service):** Microsoft manages the most. They handle the software, OS, and infrastructure; you only manage your data, devices, and access.

---

### Shared Responsibility Matrix

| Component | On-Premises | IaaS | PaaS | SaaS |
| :--- | :--- | :--- | :--- | :--- |
| **Data & Information** | Customer | Customer | Customer | Customer |
| **Devices (Mobile/PC)** | Customer | Customer | Customer | Customer |
| **Accounts & Identities** | Customer | Customer | Customer | Customer |
| **Identity & Directory Info** | Customer | Customer | Shared | Provider |
| **Applications** | Customer | Customer | Customer | Provider |
| **Network Controls** | Customer | Customer | Shared | Provider |
| **Operating System** | Customer | Customer | Provider | Provider |
| **Physical Hosts** | Customer | Provider | Provider | Provider |
| **Physical Network** | Customer | Provider | Provider | Provider |
| **Physical Datacenter** | Customer | Provider | Provider | Provider |
# Cloud Models (Deployment Models)

A cloud deployment model determines where your infrastructure resides, who owns it, and how it is accessed. 

## 1. Public Cloud
Services are offered over the public internet and are available to anyone who wants to purchase them. The cloud provider owns, manages, and maintains all the hardware.
*   **Ownership:** The cloud provider (e.g., Microsoft).
*   **Access:** Open to the public over the internet.
*   **Key Benefit:** High scalability with no upfront capital expenditure (CapEx). You pay only for what you use (OpEx).

## 2. Private Cloud
A cloud environment used **exclusively** by a single organization. It can be physically located in your organization's on-site data center, or hosted by a third-party service provider dedicated solely to you.
*   **Ownership:** The organization using the resources (or a dedicated lease).
*   **Access:** Private network, strictly closed to the public.
*   **Key Benefit:** Maximum control over security, strict compliance, and custom hardware requirements.

## 3. Hybrid Cloud
A computing environment that combines a public cloud and a private cloud, allowing data and applications to be shared between them seamlessly.
*   **Ownership:** Shared (you own the private infrastructure, the provider owns the public infrastructure).
*   **Access:** A blended environment connected via secure networks.
*   **Key Benefit:** Maximum flexibility. You can keep sensitive or legacy applications on your private cloud, but utilize the public cloud for web apps or when demand spikes ("cloud bursting").

## 4. Multi-Cloud
Using multiple cloud computing services from **different** public cloud providers (for example, using both Microsoft Azure and AWS) in a single architecture. 
*   **Key Benefit:** Prevents vendor lock-in and allows an organization to cherry-pick the best specific services from different platforms.

---

### Cloud Models Comparison

| Feature | Public Cloud | Private Cloud | Hybrid Cloud |
| :--- | :--- | :--- | :--- |
| **Cost** | No upfront CapEx | High upfront CapEx | Variable |
| **Security/Control** | Shared with provider | Complete control | Best of both |
| **Scalability** | Near limitless | Limited by your hardware | Highly flexible |
| **Maintenance** | Handled by provider | Handled by your IT staff | Shared responsibility |
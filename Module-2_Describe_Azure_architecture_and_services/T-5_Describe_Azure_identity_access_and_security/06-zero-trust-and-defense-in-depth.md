# Zero Trust and Defense-in-Depth

## The Zero Trust Model
Zero Trust is a security strategy that assumes breaches will happen. Instead of assuming everything behind the corporate firewall is safe, the Zero Trust model dictates: **"Never trust, always verify."**

### Guiding Principles of Zero Trust:
1.  **Verify Explicitly:** Always authenticate and authorize based on all available data points (user identity, location, device health, service or workload).
2.  **Use Least Privilege Access:** Limit user access with Just-In-Time (JIT) and Just-Enough-Access (JEA) policies to secure data and productivity.
3.  **Assume Breach:** Minimize blast radius and segment access. Verify end-to-end encryption and use analytics to get visibility and drive threat detection.

## Defense-in-Depth
Defense-in-depth is a strategy that employs a series of mechanisms to slow the advance of an attack aimed at acquiring unauthorized access to data. 

If one layer of security is breached, a subsequent layer is there to intercept the attacker. It acts as a layered "onion" of security:
1.  **Physical Security:** Securing the actual data center hardware (fences, biometrics, guards).
2.  **Identity & Access:** Controlling who can enter the cloud environment (Azure AD, MFA).
3.  **Perimeter:** Protecting the network from massive incoming attacks (DDoS protection).
4.  **Network:** Limiting communication between resources (Network Security Groups, Firewalls).
5.  **Compute:** Securing virtual machines (patching OS, endpoint protection).
6.  **Application:** Integrating security into application development (secure code).
7.  **Data:** Encrypting the actual data at rest and in transit.
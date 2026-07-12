# High Availability and Scalability

## High Availability (HA)
High availability ensures that your applications and data are consistently accessible to users, even if a disruption or failure occurs. 
*   **Service Level Agreements (SLAs):** Cloud providers guarantee a certain percentage of uptime (e.g., 99.9%). 
*   **Redundancy:** Achieved by deploying resources across multiple geographically separated data centers. If one fails, traffic is automatically routed to a healthy backup.

## Scalability
Scalability is the ability to adjust resources to meet fluctuating demand. This ensures you aren't paying for idle resources during low traffic, nor experiencing performance bottlenecks during high traffic.

### Types of Scaling

| Type | Direction | Description | Example |
| :--- | :--- | :--- | :--- |
| **Vertical** | Scale Up / Scale Down | Changing the power or capacity of a single resource. | Upgrading a virtual machine from 4GB to 8GB of RAM. |
| **Horizontal** | Scale Out / Scale In | Adding or removing the number of identical resources. | Adding 3 more web servers to handle a holiday traffic spike. |

## Elasticity
While scalability is the *ability* to scale, **elasticity** is the automated process of doing it dynamically. Cloud environments can automatically scale horizontally or vertically in real-time based on defined metrics (like CPU usage).
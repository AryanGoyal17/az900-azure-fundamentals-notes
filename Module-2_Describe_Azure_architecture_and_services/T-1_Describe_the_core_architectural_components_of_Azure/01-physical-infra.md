# Azure Physical Infrastructure

Azure's physical infrastructure is the foundation of the platform, composed of physical data centers connected by a massive, global private network.

## Datacenters
A physical building equipped with its own power, cooling, and networking infrastructure. It houses the physical servers (racks of blades) that run the virtualized cloud services.

## Regions
A region is a geographical area on the planet containing at least one, but potentially multiple, data centers that are located in close proximity and networked together with a low-latency network.
*   Azure has more global regions than any other cloud provider, giving you the flexibility to deploy applications closer to your users.
*   Examples: `East US`, `West Europe`, `Central India`.

## Availability Zones (AZs)
Availability Zones are physically separate data centers within a single Azure region. 
*   Each AZ has its own independent power, cooling, and network.
*   They act as an isolation boundary. If one AZ goes down (e.g., due to a flood or power grid failure), the other AZs in that region continue to operate.
*   To ensure resiliency, regions that support AZs have a minimum of three separate zones.
*   They are connected through high-speed, private fiber-optic networks.

## Region Pairs
Most Azure regions are paired with another region within the same geography (usually at least 300 miles away). 
*   **Disaster Recovery:** If a massive disaster affects an entire region, services failover to the paired region.
*   **Updates:** Microsoft rolls out system updates to paired regions sequentially, not simultaneously, to ensure downtime does not affect both regions at once.

## Sovereign Regions
Specialized, isolated regions designed to meet strict compliance or legal requirements.
*   **Azure US Government:** Built specifically for US government agencies and their partners. Physically isolated and operated by screened US personnel.
*   **Azure China:** Physically separated instances of Azure cloud services located in China, operated by a partner (21Vianet) to comply with Chinese data residency laws.
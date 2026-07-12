# Azure Storage Redundancy

Azure Storage always stores multiple copies of your data so that it is protected from planned and unplanned events, including transient hardware failures, network or power outages, and massive natural disasters.

## Primary Region Redundancy
*   **Locally Redundant Storage (LRS):** Copies your data synchronously three times within a single physical data center in the primary region. It provides at least 99.999999999% (11 nines) durability. It protects against server rack and drive failures, but not an entire data center failure. Lowest cost option.
*   **Zone-Redundant Storage (ZRS):** Copies your data synchronously across three Azure availability zones in the primary region. Provides at least 12 nines of durability. Protects against complete data center failures.

## Secondary Region Redundancy (Geo-Redundancy)
For maximum protection, you can replicate data to a geographically distant paired region.
*   **Geo-Redundant Storage (GRS):** Copies your data synchronously three times within a single physical location in the primary region using LRS. It then copies your data asynchronously to a secondary region (LRS). Provides 6 total copies and 16 nines of durability.
*   **Geo-Zone-Redundant Storage (GZRS):** Combines the high availability of ZRS with protection from regional outages of GRS. Data is copied across three availability zones in the primary region, and then copied asynchronously to a secondary paired region. Provides 6 total copies and 16 nines of durability.

*Note: With standard GRS or GZRS, data in the secondary region is not available for read access unless Microsoft initiates a failover. You can enable Read-Access (RA-GRS or RA-GZRS) to read data from the secondary region at all times.*
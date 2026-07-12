# Azure Storage Services

Azure Storage encompasses several distinct data services, each optimized for different types of data and workloads.

## 1. Azure Blob Storage (Object Storage)
Designed for storing massive amounts of unstructured data, such as text or binary data.
*   **Use Cases:** Serving images or documents directly to a browser, storing files for distributed access, streaming video and audio, and writing log files.
*   **Access Tiers:**
    *   **Hot:** Optimized for frequently accessed data (highest storage cost, lowest access cost).
    *   **Cool:** Optimized for infrequently accessed data stored for at least 30 days.
    *   **Cold:** Optimized for infrequently accessed data stored for at least 90 days.
    *   **Archive:** Optimized for data rarely accessed and stored for at least 180 days with flexible latency requirements (lowest storage cost, highest access cost, takes hours to retrieve).

## 2. Azure Files
Offers fully managed file shares in the cloud that are accessible via the industry standard Server Message Block (SMB) protocol or Network File System (NFS) protocol.
*   **Use Cases:** Completely replacing or supplementing on-premises file servers. Can be mounted concurrently by cloud or on-premises deployments of Windows, Linux, and macOS.

## 3. Azure Queues
A service for storing large numbers of messages.
*   **Use Cases:** Used to decouple application components and create flexible architectures. For example, a web app sends a message to a queue, and a backend worker process picks it up and processes it asynchronously.

## 4. Azure Disks
Block-level storage volumes managed by Azure and used with Azure Virtual Machines.
*   **Types:** Ultra Disk, Premium SSD, Standard SSD, and Standard HDD.
*   **Use Cases:** Function exactly like a physical hard drive on a standard server, but virtualized.

## 5. Azure Tables
A NoSQL datastore that accepts authenticated calls from inside and outside the Azure cloud.
*   **Use Cases:** Storing structured, non-relational data (schema-less design), making it ideal for storing massive amounts of flexible application data.
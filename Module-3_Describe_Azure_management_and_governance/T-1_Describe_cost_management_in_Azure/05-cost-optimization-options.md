# Cost Optimization Options

Azure offers several built-in programs and purchasing options to significantly reduce your cloud spending compared to standard pay-as-you-go rates.

## Azure Reservations
If you know you will be running a specific resource (like a VM or database compute) consistently, you can commit to a **1-year or 3-year plan**. 
*   In exchange for the commitment, Azure provides a discount of up to 72% compared to standard pay-as-you-go pricing.

## Azure Hybrid Benefit
A licensing benefit that allows organizations to bring their existing, on-premises Windows Server and SQL Server licenses (with active Software Assurance) into Azure. 
*   Instead of paying the full hourly rate for a Windows VM (which includes the Windows license cost), you only pay the base Linux compute rate, resulting in massive savings.

## Azure Spot Virtual Machines
Allows you to purchase unused Azure compute capacity at deep discounts (up to 90% off).
*   **The Catch:** If Azure suddenly needs that capacity back for a standard pay-as-you-go customer, your Spot VM will be evicted and shut down with very little warning.
*   **Use Case:** Perfect for batch processing jobs, background rendering, or dev/test environments that can easily handle interruptions.

## Azure Advisor
A free service that analyzes your deployed resources and provides personalized recommendations across five pillars: Reliability, Security, Performance, Operational Excellence, and **Cost**. 
*   It specifically flags idle or heavily underutilized resources and recommends shutting them down or scaling them back.
# Azure Monitor

Azure Monitor is a comprehensive, unified platform used to collect, analyze, and act on telemetry data (metrics and logs) from your cloud and on-premises environments. It helps you understand exactly how your resources and applications are performing in real-time.

## Core Data Types
*   **Metrics:** Numerical values collected at regular intervals that describe some aspect of a system (e.g., a VM is at 85% CPU utilization). Metrics are lightweight and capable of supporting near real-time alerts.
*   **Logs:** Complex text records containing detailed data about events that occurred within the system.

## Key Features
*   **Log Analytics:** A powerful tool within the Azure portal used to write and execute queries against your collected log data. It uses the Kusto Query Language (KQL) to filter through millions of records instantly to find the root cause of an error.
*   **Azure Monitor Alerts:** An automated system that notifies you (via email, SMS, or webhooks) when it detects a specific threshold being crossed (e.g., "Send an alert if the server's memory usage stays above 90% for 5 minutes"). It uses "Action Groups" to determine who to notify and what automated script to trigger.
*   **Application Insights:** A feature focused strictly on Application Performance Management (APM). It monitors live web applications, tracking user request rates, response times, failed database dependencies, and page load speeds directly from the user's browser.
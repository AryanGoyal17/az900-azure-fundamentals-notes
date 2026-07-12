# Azure Storage Accounts

An Azure storage account is a secure, highly scalable, and managed container that groups all of your Azure Storage data objects (blobs, files, queues, and tables) together.

## Key Characteristics
*   **Global Uniqueness:** Every storage account must have a globally unique name between 3 and 24 characters (lowercase letters and numbers only). This name forms the base URL for your storage endpoints (e.g., `https://<account-name>.blob.core.windows.net`).
*   **Security:** All data written to an Azure storage account is automatically encrypted at rest using Storage Service Encryption (SSE). You can strictly control who has access to the data using Azure Active Directory (Azure AD) and Role-Based Access Control (RBAC).
*   **Scalability:** Storage accounts are virtually limitless in capacity, automatically scaling to handle massive amounts of data and high request rates.
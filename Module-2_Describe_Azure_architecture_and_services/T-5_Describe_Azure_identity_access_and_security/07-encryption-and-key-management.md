# Encryption and Key Management

Encryption is the process of making data unreadable and unusable to unauthorized viewers. To read encrypted data, you must have the specific decryption key.

## Types of Encryption
*   **Encryption at Rest:** Protects data that is stored on physical media (like a hard drive in an Azure data center). If an attacker steals the physical server, they cannot read the data. Azure Storage automatically encrypts all data at rest.
*   **Encryption in Transit:** Protects data while it is moving across networks (either across the public internet or within private Azure networks). This ensures data cannot be intercepted and read while travelling from point A to point B.

## Azure Key Vault
Azure Key Vault is a centralized cloud service for securely storing and accessing secrets. 
*   **Secrets Management:** Securely store passwords, database connection strings, and API keys.
*   **Key Management:** Create and control the encryption keys used to encrypt your data.
*   **Certificate Management:** Provision, manage, and deploy public and private SSL/TLS certificates.
*   **Benefit:** Keeps highly sensitive credentials out of your application's source code.
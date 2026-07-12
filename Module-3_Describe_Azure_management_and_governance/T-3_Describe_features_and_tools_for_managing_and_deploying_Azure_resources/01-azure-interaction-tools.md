# Tools for Interacting with Azure

Azure provides multiple administrative tools so you can interact with the cloud environment using whichever interface best fits your workflow.

## 1. Azure Portal
A web-based, graphical user interface (GUI) console that allows you to manage your Azure subscription and resources.
*   **Best For:** Visualizing resources, learning the platform, configuring complex setups manually, and viewing graphical billing dashboards.

## 2. Azure Command-Line Interface (CLI)
A cross-platform command-line program that connects to Azure and executes administrative commands on Azure resources. 
*   **Key Characteristics:** Can be installed natively on Windows, macOS, and Linux. Uses clean, scriptable syntax (e.g., commands start with `az` like `az vm create`).

## 3. Azure PowerShell
A collection of modules for managing Azure resources directly from PowerShell.
*   **Key Characteristics:** Natively provides cmdlets (pronounced *command-lets*) that follow a strict verb-noun naming convention (e.g., `New-AzVM` or `Get-AzResourceGroup`). Cross-platform via PowerShell Core.

## 4. Azure Cloud Shell
A browser-based, authenticated terminal accessible directly inside the Azure Portal or via `shell.azure.com`.
*   **Key Characteristics:** Requires an Azure Storage account to maintain files across sessions. 
*   **Environment Choice:** You can choose between a **Bash** or **PowerShell** environment. It comes pre-installed with all major command-line tools (Azure CLI, Azure PowerShell modules, git, `make`, and text editors like code/nano/vim).

## 5. Azure Mobile App
A dedicated mobile application available for iOS and Android devices.
*   **Key Characteristics:** Allows you to monitor the health and status of your resources on the go, receive alerts, check active billing graphs, start/stop virtual machines, and even run the full Azure Cloud Shell from your phone.
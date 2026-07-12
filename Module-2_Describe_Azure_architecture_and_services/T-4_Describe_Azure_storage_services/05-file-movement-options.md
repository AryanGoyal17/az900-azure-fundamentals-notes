# Azure File Movement Options

For day-to-day management and transferring of files into or out of Azure Storage, there are several dedicated tools.

## AzCopy
A command-line utility optimized for copying data to and from Azure Blob, File, and Table storage.
*   **Key Feature:** Highly performant and scriptable. It can run in the background, automatically handle retries if a network connection drops, and utilizes multiple threads to maximize transfer speeds.

## Azure Storage Explorer
A standalone graphical user interface (GUI) application available for Windows, macOS, and Linux.
*   **Key Feature:** Allows you to visually manage your Azure Storage accounts. You can easily upload, download, and manage blobs, files, queues, and tables just like using a standard file explorer on your desktop.

## Azure File Sync
A service that allows you to centralize your organization's file shares in Azure Files, while keeping the flexibility, performance, and compatibility of an on-premises Windows file server.
*   **Key Feature:** It transforms your local Windows Server into a quick cache of your Azure file share. Frequently accessed files are kept locally for instant access, while older files are tiered directly to the cloud, freeing up local hard drive space.
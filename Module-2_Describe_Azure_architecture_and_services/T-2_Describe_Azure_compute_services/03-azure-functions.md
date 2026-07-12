# Azure Functions (Serverless Compute)

Azure Functions is a serverless compute service that enables you to run event-triggered code without having to explicitly provision or manage infrastructure. 

## The Serverless Model
*   **Abstraction of Servers:** Servers still exist, but they are entirely abstracted away. You simply write the code, and Azure handles the underlying infrastructure instantly.
*   **Event-Driven:** Code is triggered by specific events. This could be a REST HTTP request, a timer running every 5 minutes, or a new file being uploaded to a storage account.
*   **Micro-billing:** You are billed only for the exact compute time your code spends executing (down to the millisecond). When the function isn't running, it costs nothing.

## Key Concepts
*   **Stateless (Default):** Functions are typically stateless; they behave as if they are being restarted every time they respond to an event.
*   **Stateful (Durable Functions):** If you need to chain multiple functions together and maintain state (passing variables from one function to the next), Azure offers an extension called Durable Functions.
# Azure Conditional Access

Conditional Access is the tool used by Azure AD to bring signals together, make decisions, and enforce organizational policies. It acts as an "if-then" statement for security.

## How it Works
When a user attempts to log in, Conditional Access evaluates real-time signals (the **"If"**):
*   **User/Location:** Are they logging in from a known corporate office, or a risky anonymous IP address in another country?
*   **Device:** Is the device managed by the organization and compliant with security policies?
*   **Application:** Are they trying to access highly sensitive payroll data, or just a standard communication app?

Based on those signals, it enforces an access decision (the **"Then"**):
*   **Allow Access:** User signs in seamlessly.
*   **Require MFA:** User must prove their identity using a second factor.
*   **Block Access:** The login is completely denied.
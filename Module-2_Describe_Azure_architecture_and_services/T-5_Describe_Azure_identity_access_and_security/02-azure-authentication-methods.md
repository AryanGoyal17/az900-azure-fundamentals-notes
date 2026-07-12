# Azure Authentication Methods

Authentication is the process of proving that a user or system is who they claim to be. Azure provides several methods to authenticate users securely.

## Multi-Factor Authentication (MFA)
MFA provides additional security by requiring two or more elements to fully authenticate. These elements fall into three categories:
*   **Something you know:** A password or a PIN.
*   **Something you have:** A trusted device, like a phone receiving a notification, or a hardware key.
*   **Something you are:** Biometrics, such as a fingerprint or facial recognition.

## Passwordless Authentication
Because passwords are the weakest link in security (they can be guessed or stolen), Azure supports entirely passwordless authentication methods:
*   **Windows Hello for Business:** Biometric or PIN authentication directly tied to a physical PC.
*   **Microsoft Authenticator App:** Turns a smartphone into a passwordless credential via a push notification and biometric unlock.
*   **FIDO2 Security Keys:** Physical USB or NFC devices that hold un-phishable credentials.
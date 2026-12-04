# Home

Welcome to the technical documentation for our Network and Internet Services project.

## Objectives

This project aims to document the procedure for generating, installing, verifying, and protecting SSH cryptographic key pairs in Linux Ubuntu environments.

- **Key pair generation:** Creation of asymmetric keys using the Ed25519 (recommended standard) and RSA-4096 (legacy system compatibility) algorithms, protected by a passphrase.
- **Deployment and permission matrix:** Secure transfer of the public key to the remote server (`ssh-copy-id` and manual method) and application of restrictive permissions (`chmod`) on both client and server.
- **Hardening and optimization:** Disabling password login in the OpenSSH service and managing sessions using the in-memory agent (`ssh-agent`).

## Documentation Structure

- **Introduction:** Fundamentals of asymmetric cryptography applied to SSH and risk mitigation compared to traditional passwords.
- **Installation and Requirements:** OpenSSH environment verification and detailed steps to generate keys on the client machine.
- **Usage and Operation:** Guide to installing the key on the remote server, configuring permissions, using the SSH agent, and hardening `sshd_config`.
- **Common Errors:** Diagnosis and quick resolution of common permission issues, host fingerprints, and rejected connections.
- **Conclusions:** Summary of the security improvements achieved and potential future enhancements.

## Technologies Used

| Technology | Description |
| :--- | :--- |
| **OpenSSH** | Secure connectivity tool using the SSH protocol. |
| **Ed25519** | Digital signature algorithm based on elliptic curves. |
| **RSA-4096** | Asymmetric cryptographic algorithm used for compatibility with legacy systems. |
| `ssh-copy-id` | Automated utility to install public keys on remote servers with proper permissions. |
| `ssh-agent` | In-memory manager that stores unlocked private keys during the work session. |
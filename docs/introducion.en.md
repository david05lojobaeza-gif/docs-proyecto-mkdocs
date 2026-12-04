In this project, we will work with the fundamental security and remote access mechanisms that allow us to administer servers and repositories in an encrypted, secure manner without relying on traditional passwords.

## SSH Protocol

The **SSH** (Secure Shell) protocol is a network standard that allows secure remote connections to be established over insecure channels using the following key components:

- **Public Key:** The file that is shared and hosted on the remote server or service (such as GitHub or a Linux machine) to identify the user.
- **Private Key:** The secret file that remains exclusively on the client machine and must never be shared.

## Management Tools (ssh-keygen and ssh-agent)

**OpenSSH** (`ssh-keygen`) allows us to generate, manage, and convert authentication key pairs using modern algorithms such as Ed25519 or RSA. This makes it easy to create unique credentials for each device or work environment.

**SSH Agent** (`ssh-agent`) is a background program that keeps decrypted private keys in memory during the session. It allows you to connect to multiple servers or perform Git operations smoothly without having to enter the passphrase on every connection.

## SSH Key Generation

Run the following commands in your terminal to create the key pair:

```bash
ssh-keygen -t ed25519 -C "tu_correo@ejemplo.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```
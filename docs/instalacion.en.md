# SSH Installation and Configuration

Below are the steps for installing the SSH service and configuring key-based authentication on Ubuntu Server.

## Prerequisites

| Component / Element | Machine | Requirement / Detail |
| :--- | :--- | :--- |
| **Local terminal** | Client | Access to a local terminal on the client machine running Ubuntu. |
| **OpenSSH Client** | Client | Installed on the source machine (included by default in Ubuntu; verifiable via `ssh -V`). |
| **OpenSSH Server service** | Server | `openssh-server` package active and reachable over the network on the destination machine. |
| **Access credentials** | Server | Valid initial login credentials (username and password) on the remote server to perform the first public key transfer. |

## 1. Install and enable the SSH service

First, we need to install the SSH service. To do this, we must install the **openssh-server** package to allow secure remote connections on the server machine.

```bash
sudo apt install openssh-server -y
```

Next, we enable the service to start automatically and verify that it is active:

```bash
sudo systemctl enable --now ssh
```

![Error loading image](img/status-server.png)

---

## 2. Key pair generation on the client machine

The process begins by creating a key pair (private and public) on the machine from which the connection will be initiated. We will use the **Ed25519** algorithm, which is recommended as it offers stronger cryptographic security and superior performance compared to RSA.

### 2.1 Creating an Ed25519 key

Run the following command in the client machine's terminal:

```bash
ssh-keygen -t ed25519 -C "usuario@dominio.local"
```

Example:

![Error loading image](img/ssh-clave.png)

---

### 2.2 Creating an RSA key

We will also explain how to create keys using the RSA algorithm in case you need to connect to servers that do not support Ed25519:

```bash
ssh-keygen -t rsa -b 4096 -C "usuario@dominio.local"
```

![Error loading image](img/clave-privada.png)

---

## 3. Installing the public key on the Remote Server

To authorize access, the contents of the public key must be added to the `~/.ssh/authorized_keys` file of the corresponding user on the destination server.

### 3.1 Automated method

We use `ssh-copy-id`, which transfers the public key and automatically sets the required permissions on the remote server:

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub usuario@direccion_ip_servidor
```

### 3.2 Manual method

In case `ssh-copy-id` cannot be used for any reason, copy the public key over an encrypted channel by creating the directory and assigning strict permissions in a single command:

```bash
cat ~/.ssh/id_ed25519.pub | ssh usuario@direccion_ip_servidor "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

---

## 4. Permission Verification and Hardening

For security reasons, the SSH daemon (`sshd`) rejects any key whose files or parent directories have write permissions for other system users.

Verify that the following permission matrix is met on both the client and the server:

| Path / File | Permissions | Command | Function |
| :--- | :--- | :--- | :--- |
| `~/.ssh/` | `700 (drwx------)` | `chmod 700 ~/.ssh` | Container directory for SSH configuration and keys. |
| `~/.ssh/id_ed25519` | `600 (-rw-------)` | `chmod 600 ~/.ssh/id_ed25519` | Client private key. Read/write for owner only. |
| `~/.ssh/id_ed25519.pub` | `644 (-rw-r--r--)` | `chmod 644 ~/.ssh/id_ed25519.pub` | Public key distributable to remote servers. |
| `~/.ssh/authorized_keys` | `600 (-rw-------)` | `chmod 600 ~/.ssh/authorized_keys` | List of authorized public keys on the destination server. |
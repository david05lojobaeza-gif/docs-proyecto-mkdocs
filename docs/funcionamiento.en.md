## 1. Access Validation and SSH Service Hardening

Verify proper operation by logging in from the client machine:

```bash
ssh -i ~/.ssh/id_ed25519 usuario@direccion_ip_servidor
```

## 2. Disabling Password Authentication

Once you have verified that key-based login works properly, it is recommended to disable password login on the remote server by editing the `/etc/ssh/sshd_config` file:

```bash
PubkeyAuthentication yes
PasswordAuthentication no
PermitRootLogin prohibit-password
```

Apply the changes and restart the service:

```bash
sudo sshd -t && sudo systemctl restart ssh
```

### SSH Agent Management

To avoid entering the passphrase on every connection during the same work session, load the key into the system's memory agent:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```
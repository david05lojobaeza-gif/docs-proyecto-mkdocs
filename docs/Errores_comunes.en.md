## Common Errors

### 1. Private key with overly open permissions

!!! failure "Error"
    The SSH client detects that other local system users have read permissions on the private key and ignores it for security reasons.

This is what the error looks like:

![Open permissions error](img/Error.png)

!!! success "Solution"
    Restrict permissions on the private key so that only its owner can read and write to it:

    ```bash
    chmod 600 ~/.ssh/id_ed25519
    ```

---

### 2. Public key access denied

!!! failure "Error"
    The remote server rejects the key because the permissions of the ~/.ssh/ directory or the authorized_keys file on the destination are incorrect, the public key was not copied completely, or key authentication is not enabled in sshd_config.

This is what the error looks like:

![Access denied error](img/Error2.png)

!!! success "Solution"
    1. Verify on the remote server that the strict permission matrix is met:

        ```bash
        chmod 700 ~/.ssh
        chmod 600 ~/.ssh/authorized_keys
        ```

    2. Check that `/etc/ssh/sshd_config` contains the directive `PubkeyAuthentication yes`.

    3. Force the exact key path when connecting from the client:

        ```bash
        ssh -i ~/.ssh/id_ed25519 usuario@direccion_ip_servidor
        ```

---

### 3. Remote server fingerprint change

!!! failure "Error"
    The destination server has been reinstalled, cloned, or its IP address has been reassigned to another machine, so its host public key does not match the one stored in ~/.ssh/known_hosts.

!!! success "Solution"
    Remove the old record associated with the server IP and accept the new fingerprint again:

    ```bash
    ssh-keygen -R direccion_ip_servidor
    ```

![Fingerprint solution](img/solucion.png)
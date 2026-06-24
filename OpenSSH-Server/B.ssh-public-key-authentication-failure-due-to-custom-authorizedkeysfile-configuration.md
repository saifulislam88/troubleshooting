## SSH Login Failure Troubleshooting Case Study

### Question

A new user named `farhan` was created on a CentOS 7.9 server. SSH public key authentication was configured using the following custom setting:

```text
AuthorizedKeysFile /etc/ssh/%u/authorized_keys
```

Existing users such as `saiful` can log in successfully using SSH keys. However, when `farhan` attempts to connect, the following error is displayed:

```text
Server refused our key
Permission denied (publickey,gssapi-keyex,gssapi-with-mic)
```

As a Linux System Administrator, describe how you would systematically troubleshoot this issue. Include the commands you would use, identify the root cause, and provide the final resolution.

---

## Answer

### 1. Verify SSH Service Status

Ensure the SSH service is running and the configuration is valid.

```bash
systemctl status sshd
sshd -t
```

### 2. Check Effective SSH Configuration

Verify that public key authentication is enabled and confirm the custom authorized key location.

```bash
sshd -T | grep -iE 'authorizedkeysfile|pubkeyauthentication|allowusers'
```

Expected output:

```text
authorizedkeysfile /etc/ssh/%u/authorized_keys
pubkeyauthentication yes
```

### 3. Verify User Account

Confirm that the user exists and is not locked.

```bash
id farhan
passwd -S farhan
grep '^farhan:' /etc/passwd
```

### 4. Validate the Authorized Key File

Verify that the user's public key exists in the configured location.

```bash
cat /etc/ssh/farhan/authorized_keys
ssh-keygen -lf /etc/ssh/farhan/authorized_keys
```

### 5. Verify the Client Is Offering the Correct Key

Use verbose SSH debugging from the client.

```bash
ssh -vvv -i private_key farhan@server
```

Look for:

```text
Offering public key
```

### 6. Compare Key Fingerprints

Server:

```bash
ssh-keygen -lf /etc/ssh/farhan/authorized_keys
```

Client:

```bash
ssh-keygen -lf private_key
```

Verify that both fingerprints match.

### 7. Check Ownership and Permissions

Compare the permissions with a working user account.

```bash
ls -ld /etc/ssh/farhan
ls -l /etc/ssh/farhan/authorized_keys
```

### 8. Monitor SSH Logs

Review authentication logs while attempting a connection.

```bash
tail -f /var/log/secure
```

### Root Cause

The SSH key was valid and matched the client fingerprint. The failure was caused by incorrect ownership and/or permissions on the custom SSH key directory and authorized key file.

### Resolution

Align ownership and permissions with the working SSH user configuration.

```bash
chown -R farhan:farhan /etc/ssh/farhan
chmod 755 /etc/ssh/farhan
chmod 644 /etc/ssh/farhan/authorized_keys

sshd -t
systemctl restart sshd
```

### Result

After correcting ownership and permissions, SSH public key authentication succeeded and the user was able to log in successfully.

### Key Learning

1. Verify SSH service and configuration.
2. Confirm the user account exists and is active.
3. Validate the authorized key location.
4. Verify the client is offering the expected key.
5. Compare key fingerprints.
6. Check ownership and permissions.
7. Review SSH logs before making configuration changes.
8. Use a structured troubleshooting approach to identify the root cause efficiently.

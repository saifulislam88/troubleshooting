## Recommended Troubleshooting Order for SSH Key-Based Login Failures

1. Verify SSH service is running.
2. Check SSH configuration (`sshd -T`).
3. Verify user account exists.
4. Verify authorized key location.
5. Verify key fingerprint matches.
6. Check file ownership and permissions.
7. Monitor `/var/log/secure`.
8. Use `ssh -vvv` from the client.
9. Test SELinux impact if enabled.
10. Restart SSH after validating configuration.

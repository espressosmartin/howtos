# Caddy TLS Certificate Failure and Recovery

**Server:** fractal  
**Date:** 7 December 2026  
**Caddy version:** 2.6.2  
**Status:** Caddy successfully restarted.

## 1. Error

```text
provisioning CA 'local': decoding intermediate certificate PEM: no PEM block found
```

Caddy failed to start (`Active: failed (Result: exit-code)`).

## 2. Diagnosis

```bash
sudo journalctl -u caddy.service -n 50 --no-pager -o cat
sudo ls -lh /var/lib/caddy/.local/share/caddy/pki/authorities/local/
```

```text
-rw------- 1 caddy caddy   0 Dec  7 21:23 intermediate.crt
-rw------- 1 caddy caddy 227 Nov 29 13:08 intermediate.key
-rw------- 1 caddy caddy 627 Aug 31 21:23 root.crt
-rw------- 1 caddy caddy 227 Aug 31 21:23 root.key
```

The intermediate certificate was empty. Disk space exhaustion during certificate renewal is suspected but not confirmed.

## 3. Resolution

Stop Caddy, back up the CA directory and remove the intermediate certificate pair. Ensure sufficient disk space and a successful backup before removing files.

```bash
sudo systemctl stop caddy
CA_DIR=/var/lib/caddy/.local/share/caddy/pki/authorities/local
sudo cp -a "$CA_DIR" "${CA_DIR}-backup-$(date +%Y%m%d-%H%M%S)" && \
  sudo rm "$CA_DIR/intermediate.crt" "$CA_DIR/intermediate.key" && \
  sudo systemctl start caddy
sudo systemctl status caddy --no-pager -l
```

Caddy regenerated the intermediate CA using the existing root CA. Do not delete `root.crt` or `root.key`; preserving them maintains existing client trust.

## 4. Successful recovery

```text
serving initial configuration
Started caddy.service - Caddy.
```

## 5. Additional certificate trust warning

```text
caddy : user NOT in sudoers
failed to install root certificate
```

Caddy cannot modify Ubuntu's system trust store as an unprivileged service user. Recommended fix:

```bash
sudo cp /var/lib/caddy/.local/share/caddy/pki/authorities/local/root.crt \
  /usr/local/share/ca-certificates/caddy-local.crt
sudo update-ca-certificates
```

Do not grant Caddy sudo privileges.

## 6. Post-recovery verification

```bash
CA_DIR=/var/lib/caddy/.local/share/caddy/pki/authorities/local
sudo openssl verify -CAfile "$CA_DIR/root.crt" "$CA_DIR/intermediate.crt"
curl -I https://openwebui.home
curl -I https://n8n.home
sudo journalctl -u caddy -n 30 --no-pager -o cat
```

These checks were recommended but their results have not yet been confirmed.

## 7. Preventative maintenance

- Monitor disk capacity (`df -h /`) and inodes (`df -i /`).
- Configure disk usage alerts at 80% and 90%.
- Back up `/etc/caddy/` and `/var/lib/caddy/.local/share/caddy/` securely.
- Protect backups containing private keys.
- Periodically verify certificate validity.
- Preserve the root CA during intermediate certificate repairs.

## 8. Outstanding issues

| Issue | Status |
|---|---|
| Caddy startup failure | Resolved |
| Intermediate CA | Regeneration inferred from successful startup; verification pending |
| Original root CA | Preserved |
| Ubuntu certificate trust | Verification required |
| Client HTTPS connectivity | Verification required |
| Disk space exhaustion | Suspected cause, not confirmed |
| Missing `/etc/postfix/main.cf` | Separate issue |

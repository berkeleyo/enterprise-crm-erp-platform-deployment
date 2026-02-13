# RUNBOOK

## Deployment Workflow

1. Provision Linux host
2. Apply SSH hardening (key-only, no root)
3. Configure NGINX reverse proxy
4. Issue TLS certificate via Certbot
5. Configure SMTP relay (STARTTLS 587)
6. Enable Fail2Ban
7. Validate HTTPS response
8. Validate mail delivery
9. Document cutover state

---

## Validation Commands (Example)

- nginx -t
- systemctl status nginx
- fail2ban-client status sshd
- curl -I https://app.example.com
- Test outbound SMTP from application UI

---

## Rollback Strategy

1. Restore previous NGINX config
2. Restart proxy service
3. Revert DNS if required
4. Restore VM snapshot (if needed)
5. Validate previous state

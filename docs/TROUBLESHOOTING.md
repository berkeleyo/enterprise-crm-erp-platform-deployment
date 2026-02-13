# Troubleshooting Notes

## Mail Server Error
Cause: Outgoing mail not configured.
Fix: Configure SMTP with STARTTLS 587 + app password.

## SSH Publickey Denied
Cause: Incorrect key permissions.
Fix: chmod 600 and specify -i key.pem.

## TLS Validation
If certificate fails:
- Re-run Certbot
- Confirm DNS resolves correctly

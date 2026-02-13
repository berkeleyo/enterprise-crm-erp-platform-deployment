# Architectural Decisions

## Reverse Proxy Isolation
TLS termination at NGINX with internal application port binding only.

## SSH Restriction
SSH limited to admin public IP /32 to minimise attack surface.

## Fail2Ban Activation
Enabled as defence-in-depth even with key-only SSH.

## SMTP via App Password
Used app-specific password to avoid primary credential storage.

# Implementation Log (Sanitised)

## Phase 1 – Platform Baseline
- Provisioned Ubuntu LTS VM
- Installed dependencies and application runtime
- Verified service listening on internal port

## Phase 2 – Public Exposure
- Configured NGINX reverse proxy
- Issued TLS certificate via Certbot
- Confirmed HTTPS operational
- Verified redirect behaviour

## Phase 3 – Hardening
- Disabled root SSH
- Disabled password authentication
- Restricted SSH inbound to admin /32
- Installed and enabled Fail2Ban

## Phase 4 – Email Integration
- Generated Google Workspace app password
- Configured SMTP relay (STARTTLS 587)
- Verified invitation/reset mail delivery

## Phase 5 – Final Validation
- Validated headers and TLS chain
- Confirmed operational stability

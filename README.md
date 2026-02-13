# Enterprise CRM / ERP Platform Deployment

![Redacted](https://img.shields.io/badge/Status-Redacted%20%7C%20No%20Secrets-success)
![Lifecycle](https://img.shields.io/badge/Lifecycle-Plan%20→%20Build%20→%20Test%20→%20Deploy%20→%20Operate%20→%20Improve-blue)
![Security](https://img.shields.io/badge/Security-Hardened-lightgrey)

---

## 🔒 Redaction Statement

This repository is intentionally sanitised.

- No production secrets included  
- No organisation identifiers  
- No real IP addresses, hostnames, UPNs, or credentials  
- All configuration examples use documentation ranges (e.g. 203.0.113.0/24, example.com)

This repository demonstrates engineering process, architecture, and operational maturity only.

---

## 📌 Executive Summary

This project documents the end-to-end deployment and hardening of an enterprise CRM/ERP-style web platform hosted on cloud infrastructure.

The implementation covers:

- Hardened Linux host baseline
- Reverse proxy architecture (NGINX)
- Automated TLS certificate issuance (ACME / Let’s Encrypt via Certbot)
- Cloud network perimeter controls (NSG rules)
- SSH key-only authentication
- Fail2Ban intrusion mitigation
- Secure SMTP relay integration (Google Workspace, STARTTLS 587)
- Operational runbook
- Cutover and rollback strategy
- Lifecycle governance model

---

## 🧱 High-Level Architecture

```mermaid
flowchart LR
    USER[End Users] -->|HTTPS 443| EDGE[Reverse Proxy Layer]
    EDGE -->|Internal Port| APP[Application Service]
    APP -->|TCP| DB[(Database)]
    APP -->|SMTP 587 TLS| MAIL[Mail Provider]
    APP --> LOGS[Logs & Monitoring]
```

---

## 🔄 Lifecycle Model

### Plan
- Threat model identified
- Exposure surface minimised
- SSH scope defined
- Mail relay design selected
- TLS automation planned

### Build
- Linux provisioning
- SSH hardening
- Reverse proxy configuration
- TLS certificate issuance
- SMTP configuration
- Fail2Ban activation

### Test
- Port validation
- TLS validation
- Header inspection
- SMTP test send
- Login validation
- Fail2Ban jail verification

### Deploy
- Controlled DNS cutover
- Service reload validation
- Live HTTPS validation
- Post-deploy monitoring

### Operate
- Patch cadence defined
- Certificate renewal monitoring
- Log review workflow
- Access review cycle

### Improve
- Hardening iterations
- Automation backlog refinement
- Observability improvements

---

## 🛡 Security Controls Implemented

- Public key SSH only
- Password authentication disabled
- Root login disabled
- SSH restricted to admin /32 range
- Fail2Ban active (sshd jail)
- Reverse proxy isolation (internal app port not exposed)
- TLS enforced on 443
- HTTP → HTTPS redirect
- HSTS + security headers applied
- No secrets stored in repository

---

## ⚙ Tooling Used (Vendor-Neutral)

- Linux (Ubuntu LTS baseline)
- NGINX reverse proxy
- Certbot (ACME automation)
- Cloud NSG rules
- Fail2Ban
- Google Workspace SMTP relay (app password model)
- Systemd service management
- Git for version control

---

## 📊 Operational Evidence

Implementation details, troubleshooting logs, and decision records are documented in:

- docs/IMPLEMENTATION_LOG.md
- docs/DECISIONS.md
- docs/TROUBLESHOOTING.md
- docs/SECURITY.md
- RUNBOOK.md

---

## 🚀 Positioning

This repository reflects platform ownership, not application installation.

It demonstrates:

- Secure internet publishing
- Infrastructure hardening
- Email service integration
- Lifecycle governance
- Deterministic rollback capability
- Production-grade operational discipline

Prepared for public publication and professional portfolio usage.

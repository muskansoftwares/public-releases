# Security Policy — Muskan Softwares

**Legal Entity:** Muskan Computer Services (Private) Limited (`PSEB: FL21/PSEB/2026/34507` • `SECP: 0324002`)

## Architecture & Data Protection

- **Server-Side Multi-Tenant Isolation:** Store, ledger, and campus tenants are strictly isolated server-side using authenticated session claims and security rules.
- **Read-Only AI Governance (`Apna AI` / `Apni Muskan`):** In-app AI assistants operate strictly read-only with zero LLM mutations to invoices, ledgers, stock quantities, or fee vouchers.
- **Transport Hardening:** Canonical properties enforce HTTPS with one-year HSTS (`includeSubDomains`), strict Content Security Policy (CSP), `X-Frame-Options`, and `nosniff`.
- **Trust Center:** [https://www.muskansoftwares.com/security](https://www.muskansoftwares.com/security)

## Reporting a Security Issue

Please report suspected vulnerabilities privately to **admin@muskansoftwares.com** (`+92 313 3366117`) with reproduction steps and affected URLs. Never include customer credentials or live production tokens in public issues.

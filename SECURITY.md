# Security Policy

## Reporting a vulnerability

If you find a security vulnerability in the NoirHQ platform (app.noirhq.com), please do not open a public GitHub issue.

Report it privately by emailing: **security@noirhq.com**

Include:
- A description of the vulnerability
- Steps to reproduce
- The potential impact
- Any suggested fix if you have one

We aim to respond within 48 hours and resolve confirmed vulnerabilities within 14 days.

---

## Scope

This security policy covers the NoirHQ web application at **app.noirhq.com**.

In scope:
- Authentication and session management
- Booking intake and payment flows
- Client data exposure across studio boundaries
- RBAC bypass (accessing data outside your assigned role)
- Stripe payment flow manipulation

Out of scope:
- This documentation repository (no sensitive data, no auth)
- Social engineering attacks
- Physical attacks on infrastructure
- Denial of service

---

## Data we store

NoirHQ stores the following client and studio data:

- Studio owner and staff account details (email, hashed password via Supabase Auth)
- Client names, emails, phone numbers, booking details
- Design reference images (Supabase Storage)
- Payment records and Stripe references (no raw card data — Stripe handles all card storage)

All data is scoped to the studio that owns it via Supabase Row-Level Security (RLS). Cross-studio data access is not possible by design.

---

## Responsible disclosure

We will:
- Acknowledge your report within 48 hours
- Keep you updated on remediation progress
- Credit you publicly if you'd like (in our release notes or here) once the issue is resolved

We will not take legal action against researchers acting in good faith under this policy.

# Proposed mitigation plan

**Status:** Proposed, not implemented or tested. Owners are suggested roles, not assigned staff.

## 1 — E-01 Elevation of Privilege

**Reason:** Foundational priority: reducing privileges limits multiple follow-on attacks and their blast radius.

**Controls:** RBAC; least privilege; separate employee identity; approved privilege changes; employee MFA; access reviews; alert on permission changes.

**Proposed owner:** Identity / security

**Validation:** Verify a standard account cannot perform admin actions; confirm approved changes are logged and monitored.

## Urgent parallel — D-01 Denial of Service

**Reason:** Highest numerical score (20/25); availability is essential to revenue. Begin mitigation alongside E-01.

**Controls:** Managed upstream DDoS protection; rate limiting; WAF and firewall controls; monitor availability/traffic; recovery plan.

**Proposed owner:** Infrastructure / SOC

**Validation:** Review provider protection and run a controlled, authorised resilience exercise; verify outage alerts.

## 2 — I-01 Information Disclosure

**Reason:** Protect customer privacy, trust and sensitive records; enforce ownership and isolation.

**Controls:** Server-side ownership checks on every request; isolate databases; least-privilege service access; encrypt data in transit and at rest.

**Proposed owner:** Application / data team

**Validation:** Test with two authorised test accounts that neither can read the other’s records.

## 3 — S-01 Spoofing

**Reason:** Strengthen employee identity and authentication, in parallel with access controls.

**Controls:** MFA; individually assigned accounts; secure password hashing; monitor anomalous logins and protect sessions.

**Proposed owner:** Identity / IT

**Validation:** Check MFA enforcement and alert on repeated failures followed by an unusual successful login.

## 4 — T-01 Tampering

**Reason:** Protect checkout integrity and ensure only valid paid orders are accepted.

**Controls:** Calculate prices and totals server-side; restrict price changes with RBAC; verify payment amount, currency and order reference; record changes.

**Proposed owner:** Application team

**Validation:** Confirm a mismatched submitted price or provider amount cannot create a paid order.

## 5 — R-01 Repudiation

**Reason:** Protect accountability; deploy central logging early as a shared detection capability.

**Controls:** Unique employee accounts; MFA; record actor, time, target, before/after and result; protected central audit logs; separation of log administration.

**Proposed owner:** Security operations

**Validation:** Check that an order change is attributable and ordinary staff cannot alter its audit trail.

## Follow-up review

Validate actual control effectiveness, reassess likelihood and impact, record residual risk and assign owners. Review external payment response authenticity (signed callbacks or direct provider verification), replay/idempotency, amount/currency/order matching and fail-safe handling of failed/pending payments. Review stock tampering, backups and recovery, SIEM log integrity and service identities. These are follow-up items, not scored findings.

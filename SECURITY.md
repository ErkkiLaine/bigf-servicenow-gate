# Security Policy

## Architectural Security Model

**BIGF Runtime Gate for ServiceNow Change Management** enforces deterministic, fail-closed authorization (`Authority = f(B, S, T)`) across ServiceNow `change_request` state transitions (`Assess` / `Authorize`).

- **Canonical Payload Integrity:** Payloads are canonicalized according to RFC 8785 (JCS) with pure-integer $10^{-4}$ fixed-point arithmetic to prevent floating-point drift.
- **Fail-Closed Enforcement (`403 HARD HALT`):** Stale telemetry, anchor digest mismatches, or breached business impact thresholds abort the state transition immediately.
- **Out-of-Band Audit Evidence:** Immutable Canonical Decision Records (CDRs) are persisted asynchronously via `gs.eventQueue` (`BIGF_Persist_Halt_CDR.js`) so audit trails survive ServiceNow transaction rollbacks.

## Reporting a Vulnerability

If you discover a security flaw, policy-bypass vector, or canonicalization discrepancy, please report it responsibly:

1. **Do not** publish exploit details or bypass payloads in public issues before review.
2. Contact the maintainer via GitHub security advisories or open a non-sensitive coordination note referencing the affected module (`BIGFGateClient.js`, `BIGF_Change_Gate_BR.js`, or `BIGF_Persist_Halt_CDR.js`).

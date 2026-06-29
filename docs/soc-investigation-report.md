# SOC Incident Report — Phishing & Credential Compromise

| Field | Value |
|---|---|
| Incident ID | INC-2026-0303-001 |
| Incident type | Phishing / Credential Compromise |
| Severity | HIGH |
| Status | Resolved — Post-Incident Review |
| Organization | ABC Manufacturing Ltd *(simulated)* |
| Attack start | March 3, 2026 — 09:17 WAT |
| Detection time | March 3, 2026 — 09:37 WAT |
| Detection lag | ~20 minutes |
| Affected system | Finance department workstation + M365 account |
| Attack origin | Foreign IP addresses (Eastern Europe / VPN) |

## Executive summary

On March 3rd, 2026, at 09:17, a finance department employee fell for a
spear-phishing email impersonating Microsoft IT Support. The email warned the
recipient to "Verify Mailbox Storage" and linked to a credential-harvesting
page styled to match the Microsoft 365 login screen. The employee entered
their credentials, which were immediately captured. Within two minutes the
attacker authenticated from a foreign IP — the account had no MFA, so the
password alone was sufficient.

The SOC detected the intrusion 20 minutes later via a SIEM-generated
"Impossible Travel" alert (login geo-velocity between Nigeria and Eastern
Europe was physically implausible). L1/L2 response contained the incident
within roughly 35 minutes of the first unauthorized login.

## Incident timeline

| Time (WAT) | Event | Description |
|---|---|---|
| 09:10 | Phishing email delivered | Spoofed Microsoft IT Support email, subject "Action Required: Verify Your Mailbox Storage Immediately" |
| 09:17 | Victim clicked link | Redirected to a credential-harvesting page mimicking Microsoft login |
| 09:18 | Credentials entered | M365 credentials silently captured by attacker server |
| 09:19 | Attacker login attempt | First authentication attempt from foreign IP, detected by SIEM |
| 09:22 | Successful authentication | Attacker logged in — no MFA on the account |
| 09:25 | Mailbox rules created | Auto-forward rule redirecting mail to `attacker@protonmail.com` |
| 09:37 | SOC alert triggered | SIEM fired "Impossible Travel" high-severity alert |
| 09:45 | L1 triage initiated | Logs reviewed, IOCs confirmed, escalated to L2 |
| 09:52 | Account suspended | Active sessions revoked |
| 10:05 | Forwarding rules removed | L2 stripped the malicious mailbox rule |
| 10:30 | Password reset & MFA | Credentials reset, MFA enforced, incident escalated to Incident Manager |

## Attack analysis

### Classification

| Field | Value |
|---|---|
| Attack type | Spear phishing — credential harvesting |
| Attack vector | Email (spoofed Microsoft IT Support domain) |
| Entry method | Malicious hyperlink in HTML email |
| Target | Finance department employee — M365 account |
| Impact | Account takeover, data exfiltration risk, email forwarding |
| MITRE ATT&CK | T1566.001 (Spearphishing Link), T1078 (Valid Accounts) |

### Why the attack succeeded

- **No Multi-Factor Authentication** on the finance employee's account — the
  attacker needed nothing beyond the harvested password.
- **Convincing domain spoofing** — sender domain (`microsoftsupport-alert.com`)
  closely mimicked the legitimate `microsoft.com`.
- **Urgency-based social engineering** — language like "Action Required" and
  "Immediately" discouraged careful verification.
- **No security awareness training** — the employee had not been trained to
  check sender domains or hover over links before clicking.
- **No DMARC/DKIM/SPF enforcement** — the spoofed email was not flagged or
  quarantined by the email gateway.

## Indicators of Compromise (IOCs)

| IOC type | Value | Description |
|---|---|---|
| Malicious URL | `http://verify-mailboxms365[.]com/login` | Credential harvesting page mimicking M365 login |
| Foreign IP | `185.220.101.47` (Eastern Europe) | Used by attacker to authenticate to M365 |
| Foreign IP | `45.153.160.2` (Tor exit node) | Secondary IP used during session |
| Email sender | `support@microsoftsupportalert.com` | Spoofed sender domain impersonating Microsoft |
| Email subject | "Action Required: Verify Your Mailbox Storage Immediately" | Phishing lure with urgency language |
| Forwarding rule | Auto-forward to `attacker@protonmail.com` | Malicious inbox rule created post-compromise |
| Login anomaly | Impossible Travel — Nigeria to Eastern Europe in <5 min | SIEM-generated geo-analysis alert |

Machine-readable version: [`../iocs/ioc-table.csv`](../iocs/ioc-table.csv)

## SOC response process

### L1 triage — initial analysis

On receiving the 09:37 SIEM alert, the L1 analyst:

- Reviewed the Impossible Travel alert details — M365 login from an Eastern
  European IP minutes after a legitimate Nigerian login
- Pulled M365 Defender / Azure AD sign-in logs and confirmed the successful
  login from `185.220.101.47`
- Reviewed email logs and identified the spoofed phishing email delivered at
  09:10
- Checked the mailbox for forwarding rules and found the active auto-forward
  to an external address
- Confirmed the incident as a **True Positive** — credential compromise via
  phishing
- Documented findings in the ticketing system and escalated to L2

### L2 escalation & remediation

The L2 analyst and incident responder:

- Disabled the compromised M365 account and revoked all active
  sessions/refresh tokens
- Removed the malicious email forwarding rule
- Blocked both attacker IPs at the firewall and in Microsoft Defender for
  Endpoint
- Added the phishing domain to the email gateway blocklist
- Conducted a full mailbox audit for the compromise window (09:19–09:52) to
  assess what was accessed or exfiltrated
- Forced a password reset and enrolled the account in MFA before re-enabling
  access
- Notified the Finance department manager and the Data Protection Officer
  per the organization's escalation policy
- Threat-hunted across all Finance accounts for similar IOCs

## Recommendations

| # | Recommendation | Priority | Timeline |
|---|---|---|---|
| 1 | Enforce MFA on all M365 accounts org-wide, especially Finance/HR | Critical | Immediate |
| 2 | Implement DMARC, DKIM, SPF to reduce spoofed email delivery | High | 1 week |
| 3 | Deploy advanced email filtering (Defender for O365/ATP) | High | 1 week |
| 4 | Mandatory security awareness training — phishing recognition | High | 2 weeks |
| 5 | Configure SIEM alerting for impossible travel + foreign-IP logins | Medium | 2 weeks |
| 6 | Policy restricting auto-forwarding to external addresses | Medium | 1 week |
| 7 | Quarterly phishing simulation exercises | Low | Ongoing |

## Conclusion

This incident illustrates the severe risk phishing poses to organizations
lacking basic controls like MFA and email authentication. SIEM-driven
impossible-travel detection helped contain the breach within roughly 35
minutes of the initial compromise. The primary root cause was the absence of
MFA on the finance account — combined with weak email security filtering and
insufficient user awareness training, the attack succeeded with minimal
technical sophistication. Implementing the recommendations above will
materially reduce the risk of recurrence.

---

*Prepared by Nathaniel Temitope Ogunjobi, AMICDFA, CCEP, CBTP, CTIGA — SOC
Analyst, NexSecure Cybersecurity Bootcamp Final Project, March 2026.*

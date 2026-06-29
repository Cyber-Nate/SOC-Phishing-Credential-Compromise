# SOC Investigation — Spear-Phishing & Credential Compromise

[![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-T1566.001%20%7C%20T1078-red)](https://attack.mitre.org/techniques/T1566/001/)
[![Severity](https://img.shields.io/badge/Severity-HIGH-orange)]()
[![Status](https://img.shields.io/badge/Status-Resolved-brightgreen)]()

> SOC incident investigation and response — credential harvesting via spoofed
> Microsoft IT Support email, leading to Business Email Compromise (BEC) style
> mailbox takeover on a simulated finance department account.

**Analyst:** Nathaniel T. Ogunjobi (AMICDFA, CBTP, CCEP, CTIGA)
**Engagement:** NexSecure Cybersecurity Bootcamp — Final Project 1
**Incident ID:** INC-2026-0303-001
**Organization:** ABC Manufacturing Ltd *(simulated environment — bootcamp exercise)*

---

## TL;DR

A finance employee clicked a spoofed "verify your mailbox" link, entered
Microsoft 365 credentials on a lookalike page, and the attacker logged in from
a foreign IP within 2 minutes — no MFA was in place to stop it. The attacker
set up silent auto-forwarding to exfiltrate mail. SIEM caught it via an
**impossible travel alert** 20 minutes after the click. Account was suspended,
forwarding rules stripped, MFA enforced — full containment in under an hour.

| | |
|---|---|
| **Attack vector** | Spear-phishing email → credential harvesting page |
| **Root cause** | No MFA + no DMARC/DKIM/SPF + no security awareness training |
| **Detection method** | SIEM impossible-travel correlation rule |
| **Detection lag** | ~20 minutes from click to alert |
| **Time to containment** | ~35 minutes from first attacker login to account lockdown |
| **MITRE ATT&CK** | `T1566.001` Spearphishing Link · `T1078` Valid Accounts |

---

## Incident timeline

```
09:10  Phishing email delivered     "Action Required: Verify Your Mailbox Storage"
09:17  Victim clicks link           → redirected to credential harvesting page
09:18  Credentials entered          captured by attacker-controlled server
09:19  Attacker authenticates       login from foreign IP (Eastern Europe) — no MFA gate
09:22  Successful M365 login        attacker now inside the mailbox
09:25  Auto-forward rule created    silent exfiltration to attacker@protonmail[.]com
─────────────────────────────────────────────────────────────────────
09:37  SIEM alert fires             "Impossible Travel" — Nigeria → Eastern Europe in <5 min
09:45  L1 triage                    logs reviewed, IOCs confirmed, escalated to L2
09:52  Account suspended            sessions revoked
10:05  Forwarding rule removed      L2 cleans mailbox config
10:30  Password reset + MFA         account re-enabled with controls in place
```

See [`docs/incident-timeline.md`](docs/incident-timeline.md) for the full
annotated timeline and [`docs/soc-investigation-report.md`](docs/soc-investigation-report.md)
for the formal write-up.

---

## Why the attack succeeded

This wasn't a sophisticated attack — it succeeded because of stacked control
gaps, not attacker skill:

- **No MFA** on the finance account — a harvested password alone was enough
- **Spoofed sender domain** closely mimicked Microsoft's real domain
- **Urgency-based social engineering** ("Action Required", "Immediately")
- **No DMARC/DKIM/SPF** — the spoofed email sailed through the email gateway
- **No security awareness training** — employee had no habit of checking
  sender domains or hovering over links before clicking

Full root-cause breakdown in [`docs/soc-investigation-report.md`](docs/soc-investigation-report.md#why-the-attack-succeeded).

---

## Indicators of Compromise (IOCs)

| Type | Value | Notes |
|---|---|---|
| Malicious URL | `verify-mailboxms365[.]com/login` | Credential harvesting page mimicking M365 login |
| Attacker IP | `185.220.101.47` | Eastern Europe — first authenticated login |
| Attacker IP | `45.153.160.2` | Tor exit node — secondary session |
| Spoofed sender | `support@microsoftsupportalert[.]com` | Lookalike domain impersonating Microsoft |
| Forwarding rule | `attacker@protonmail[.]com` | Malicious auto-forward, created post-compromise |
| SIEM trigger | Impossible Travel — Nigeria → Eastern Europe, <5 min | Geo-velocity correlation rule |

Full IOC table with descriptions: [`iocs/ioc-table.csv`](iocs/ioc-table.csv)

---

## MITRE ATT&CK mapping

| Technique ID | Name | How it was used |
|---|---|---|
| [T1566.001](https://attack.mitre.org/techniques/T1566/001/) | Phishing: Spearphishing Link | Malicious link delivered via spoofed Microsoft IT Support email |
| [T1078](https://attack.mitre.org/techniques/T1078/) | Valid Accounts | Harvested credentials used to authenticate as the legitimate user — no MFA to stop it |

Full mapping with detection/mitigation notes: [`docs/mitre-attack-mapping.md`](docs/mitre-attack-mapping.md)

---

## SOC response (L1 → L2)

**L1 triage** — reviewed the impossible-travel alert, pulled Azure AD sign-in
logs, confirmed the foreign-IP login, found the malicious forwarding rule,
classified as **True Positive**, escalated.

**L2 response** — disabled the account and revoked active sessions, stripped
the forwarding rule, blocked both attacker IPs at the firewall and in
Defender for Endpoint, blocklisted the phishing domain, audited the mailbox
for the compromise window, forced a password reset with MFA enrollment,
notified Finance + the DPO, and threat-hunted the rest of Finance for the
same IOCs.

Full response workflow: [`docs/soc-investigation-report.md`](docs/soc-investigation-report.md#soc-response-process)

---

## Recommendations

| # | Recommendation | Priority | Timeline |
|---|---|---|---|
| 1 | Enforce MFA org-wide, especially Finance/HR | **Critical** | Immediate |
| 2 | Implement DMARC, DKIM, SPF | High | 1 week |
| 3 | Deploy advanced email filtering (Defender for O365 / ATP) | High | 1 week |
| 4 | Mandatory security awareness training (phishing recognition) | High | 2 weeks |
| 5 | SIEM alerting tuned for impossible-travel + foreign-IP logins | Medium | 2 weeks |
| 6 | Policy blocking external auto-forwarding | Medium | 1 week |
| 7 | Quarterly phishing simulation exercises | Low | Ongoing |

---

## Repo structure

```
.
├── README.md
├── docs/
│   ├── soc-investigation-report.md   ← full formal incident report
│   ├── incident-timeline.md          ← minute-by-minute breakdown
│   └── mitre-attack-mapping.md       ← technique-level detail
├── iocs/
│   └── ioc-table.csv                 ← machine-readable IOC export
└── evidence/
    └── README.md                     ← index of sanitized log/screenshot evidence
```

---

## Disclosure note

This investigation was completed as the final project for the NexSecure
Cybersecurity Bootcamp. The organization name, employee, and infrastructure
are **simulated** for training purposes — no real company, individual, or
production system is represented. IOCs are documented as they appear in the
original bootcamp scenario for methodology demonstration.

---

**Author:** [Nathaniel T. Ogunjobi](https://cybernatesec.netlify.app) — AMICDFA · CBTP 93% · CCEP 98% · CTIGA 90%
SOC Analyst · NexSecure Cybersecurity · Lagos, Nigeria

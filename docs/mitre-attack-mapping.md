# MITRE ATT&CK Mapping — INC-2026-0303-001

## Technique chain

```
T1566.001                         T1078
Spearphishing Link    ────────►   Valid Accounts
(Initial Access)                  (Persistence / Defense Evasion)
```

## T1566.001 — Phishing: Spearphishing Link

**Tactic:** Initial Access

**How it appeared in this incident:**
An email impersonating Microsoft IT Support, with a spoofed sender domain
(`microsoftsupport-alert.com`) and urgency-based subject line, delivered a
link to a credential-harvesting page styled to match the real M365 login
screen.

**Detection opportunities:**
- Email gateway analysis (DMARC/DKIM/SPF failure flags) — was not in place
  in this incident, which is exactly why the email reached the inbox
- URL reputation / sandboxing on inbound links
- User-reported phishing (none occurred here — the employee did not flag it)

**Mitigations:**
- DMARC, DKIM, SPF enforcement (recommendation #2 in the main report)
- Advanced email filtering with link sandboxing (recommendation #3)
- Security awareness training on sender-domain verification (recommendation #4)

## T1078 — Valid Accounts

**Tactic:** Persistence, Privilege Escalation, Defense Evasion, Initial Access

**How it appeared in this incident:**
Once credentials were harvested, the attacker authenticated as the
legitimate user. Because this used a real, valid account rather than malware
or an exploit, the activity blended in with normal user behavior — the only
anomaly was the geographically impossible login velocity.

**Detection opportunities:**
- Impossible travel / geo-velocity correlation rules — **this is what
  caught the incident** in this case
- Conditional access policies flagging logins from unexpected
  countries/ASNs
- New mailbox rule creation alerts (the auto-forward rule was a secondary
  signal not separately alerted on here — a gap worth closing)

**Mitigations:**
- MFA — the single highest-leverage control missing in this incident
  (recommendation #1)
- Conditional access policies restricting sign-in by location/device
  posture
- Alerting specifically on new auto-forwarding rule creation, not just
  anomalous logins

## Why this mapping matters operationally

Both techniques here are mitigated by the same root fix: **MFA**. T1566.001
got the attacker the password; T1078 is what let a password alone be
sufficient. Closing the T1078 gap (enforcing MFA) would have stopped the
attack chain even if the phishing email had still been clicked — which is
why it's flagged as the single Critical-priority recommendation rather than
the email-filtering controls, even though those are also valuable.

# Incident Timeline — INC-2026-0303-001

Minute-by-minute breakdown of the phishing-to-containment lifecycle. Times in
WAT (West Africa Time).

```
PRE-COMPROMISE
───────────────────────────────────────────────────────────────────
09:10  ✉  Phishing email delivered
          Subject: "Action Required: Verify Your Mailbox Storage Immediately"
          Sender:  support@microsoftsupportalert[.]com  (spoofed)

COMPROMISE
───────────────────────────────────────────────────────────────────
09:17  🖱  Victim clicks embedded link
          → redirected to credential-harvesting page mimicking M365 login

09:18  🔑  Credentials entered on phishing page
          → silently captured by attacker-controlled server

09:19  🌍  Attacker authentication attempt #1
          Source: foreign IP, Eastern Europe — first SIEM-visible event

09:22  ✅  Attacker successfully authenticates
          No MFA on this account → password alone was sufficient

09:25  📤  Malicious auto-forward rule created
          All mail silently redirected to attacker@protonmail[.]com

DETECTION
───────────────────────────────────────────────────────────────────
09:37  🚨  SIEM alert fires — "Impossible Travel"
          Geo-velocity rule: Nigeria → Eastern Europe in <5 minutes
          (20 minutes after the credentials were entered)

RESPONSE — L1
───────────────────────────────────────────────────────────────────
09:45  🔍  L1 triage begins
          Logs reviewed, IOCs confirmed, classified True Positive
          Escalated to L2 with evidence package

RESPONSE — L2
───────────────────────────────────────────────────────────────────
09:52  🔒  Account suspended, active sessions revoked
10:05  🧹  Malicious forwarding rule removed from mailbox
10:30  🔁  Password reset, MFA enforced, account re-enabled
          Incident escalated to Incident Manager for closure
```

## Key intervals

| Interval | Duration | What it tells you |
|---|---|---|
| Click → credential entry | 1 min | Attacker's harvesting page was fast and convincing |
| Credential entry → attacker login | 1 min | Likely automated credential replay, not manual attacker effort |
| Attacker login → SIEM detection | 18 min | This is the real exposure window — everything the attacker could do inside the mailbox before anyone noticed |
| Detection → containment | ~53 min | L1 + L2 combined response time |
| **Compromise → full containment** | **~73 min total** | End-to-end metric for the incident |

The 18-minute gap between attacker login and detection is the single biggest
lever for improvement here — see recommendation #1 (MFA) and #5 (tuned SIEM
alerting) in the main report. MFA would have prevented the login entirely;
faster alerting would have shrunk the exposure window even without it.

# Incident Timeline

> **SIMULATED INCIDENT — All timestamps, events, and actions are entirely fictional. This timeline represents a hypothetical phishing incident for educational purposes only.**

---

## SIMULATED TIMELINE

**Incident ID:** IR-2026-0822-001
**Date:** Tuesday, August 22, 2026
**Time Zone:** Eastern Time (ET)

---

### Phase 1: Attack Execution

| Time (ET) | Event | Actor | Details |
|-----------|-------|-------|---------|
| 09:00 | Phishing email delivered | Attacker (simulated) | Email from spoofed sender arrives in Sarah Chen's inbox with urgent subject line |
| 09:00 | Email bypasses spam filter | Email Gateway | Email passes checks; no malicious attachments detected |
| 09:10 | User clicks phishing link | Sarah Chen | Sarah clicks link and navigates to fake login page |
| 09:12 | User enters credentials | Sarah Chen | Sarah enters work email and password on fake page |
| 09:12 | Confirmation displayed | Attacker (simulated) | Fake page shows "Verification successful" |

---

### Phase 2: Unauthorized Access

| Time (ET) | Event | Actor | Details |
|-----------|-------|-------|---------|
| 09:14 | Attacker tests credentials | Attacker (simulated) | VPN authentication attempted with stolen credentials |
| 09:14 | VPN auth succeeds | VPN Appliance | Credentials valid; MFA not enforced on VPN |
| 09:15 | VPN session established | Attacker (simulated) | Session from foreign IP assigned internal IP |
| 09:15 | SIEM alert generated | SIEM | "Impossible Travel" alert triggered |
| 09:18 | File share accessed | Attacker (simulated) | Brief access to Finance department share |
| 09:20 | Alert surfaces to SOC | SIEM | Alert appears in analyst queue |
| 09:22 | Attacker disconnects | Attacker (simulated) | VPN session terminated after ~7 minutes |

---

### Phase 3: Detection and Investigation

| Time (ET) | Event | Actor | Details |
|-----------|-------|-------|---------|
| 09:20 | Alert received | SOC Analyst | "Impossible Travel" alert assigned |
| 09:21 | Case opened | SOC Analyst | Incident ticket created |
| 09:22 | Alert validated | SOC Analyst | Confirmed legitimate user; alert is real |
| 09:23 | VPN logs reviewed | SOC Analyst | Foreign IP, unusual browser confirmed |
| 09:25 | Manager contacted | SOC Analyst | Confirms Sarah at desk, not traveling |
| 09:27 | User interview | SOC / Sarah | Sarah confirms she did not initiate VPN login |
| 09:28 | Phishing email identified | SOC Analyst | Spoofed sender and link confirmed |
| 09:30 | Incident declared | SOC Analyst | Phishing with credential compromise declared |

---

### Phase 4: Containment

| Time (ET) | Event | Actor | Details |
|-----------|-------|-------|---------|
| 09:35 | Account disabled | IT Operations | Sarah's account temporarily disabled |
| 09:35 | Sessions revoked | IAM | All tokens and sessions invalidated |
| 09:38 | Attacker IP blocked | Network Security | VPN source IP blocked at firewall |
| 09:40 | Phishing domain blocked | Network Security | Fake domain added to blocklist |
| 09:45 | Emails quarantined | Email Security | 2 related phishing emails quarantined |
| 09:50 | Scope assessed | SOC | 3 emails sent; 1 user compromised |

---

### Phase 5: Eradication

| Time (ET) | Event | Actor | Details |
|-----------|-------|-------|---------|
| 10:00 | Password reset | IAM | New credentials issued |
| 10:05 | MFA verified | IAM | MFA active; no unauthorized changes |
| 10:10 | Mailbox rules reviewed | Email Security | No unauthorized forwarding found |
| 10:15 | OAuth consents reviewed | IAM | No malicious app grants |
| 10:20 | Endpoint scanned | EDR | No malware or artifacts found |
| 10:25 | File access reviewed | Forensics | Directory listing only; no downloads |
| 10:30 | Gateway rules updated | Email Security | New anti-phishing rules deployed |

---

### Phase 6: Recovery

| Time (ET) | Event | Actor | Details |
|-----------|-------|-------|---------|
| 10:35 | Account re-enabled | IAM | Account restored with new credentials |
| 10:40 | Auth test successful | Sarah Chen | New password + MFA working |
| 10:45 | Workstation released | EDR / IT Ops | Endpoint cleared |
| 10:50 | Monitoring initiated | SOC | 72-hour enhanced monitoring enabled |
| 11:00 | Status updated | SOC Lead | Incident moved to recovery status |

---

### Post-Incident

| Time (ET) | Event | Actor | Details |
|-----------|-------|-------|---------|
| Day +1 | Awareness email sent | Security Awareness | General phishing reminder to all employees |
| Day +3 | Monitoring completed | SOC | No further suspicious activity |
| Day +5 | Post-incident review | All teams | Blameless review conducted |
| Day +7 | Incident closed | IR Lead | Final report documented; incident closed |

---

## Visual Timeline

```
PHISHING EMAIL          CREDENTIALS          VPN ACCESS           DETECTION
09:00 AM    →    09:12 AM    →    09:14 AM    →    09:20 AM
   |                |                |                |
   ↓                ↓                ↓                ↓
Email arrives   User enters     Attacker in     SIEM alert
in inbox        password on     VPN session     surfaces
                fake page       from abroad     to SOC

INVESTIGATION         CONTAINMENT          ERADICATION         RECOVERY
09:25 AM    →    09:35 AM    →    10:00 AM    →    10:35 AM
   |                |                |                |
   ↓                ↓                ↓                ↓
SOC interviews   Account disabled,  Password reset,  Account restored,
user; confirms   sessions revoked,  MFA verified,    user back online;
phishing link    IPs blocked        endpoint clean   monitoring active
```

---

## Key Metrics

| Metric | Value |
|--------|-------|
| Time from phishing email to credential compromise | 12 minutes |
| Time from credential compromise to VPN access | 2 minutes |
| Time from VPN access to SIEM alert | 1 minute |
| Time from SIEM alert to incident declaration | 10 minutes |
| Time from incident declaration to account containment | 5 minutes |
| Time from containment to eradication complete | 60 minutes |
| Time from eradication to recovery complete | 35 minutes |
| Total active incident duration (declaration to recovery) | ~75 minutes |
| Attacker dwell time in environment | ~7 minutes |

---

## Summary

The simulated incident demonstrates a typical phishing-to-credential-compromise attack chain. Detection occurred via identity analytics (impossible travel), not via the phishing email itself. The response followed NIST phases: identification, containment, eradication, recovery, and lessons learned. Total time from alert to recovery was approximately 90 minutes.

**Status:** All events in this timeline are fictional. No real incident occurred.
# Incident Analysis

> **SIMULATED INCIDENT — This analysis is based on a fictional phishing scenario. All observations and assessments are hypothetical.**

---

## How the Phishing Attack Was Identified

The phishing attack was not detected by the email gateway. The email bypassed spam filters because the attacker configured valid DNS records for the spoofed domain. Detection occurred through **identity analytics** — an "Impossible Travel" alert in the SIEM.

The SIEM rule detected that Sarah Chen's account authenticated from two geographically distant locations within 12 minutes (US at 08:55, Romania at 09:14). This is physically impossible for a legitimate user, indicating credential compromise.

---

## What Indicators Suggested Compromise

| Indicator | Observation | Significance |
|-----------|-------------|--------------|
| Geographic anomaly | Login from Romania vs. usual US location | Physical impossibility |
| Timing anomaly | Two distant logins within 12 minutes | No travel possible |
| User agent mismatch | Firefox vs. Sarah's usual Chrome | Different browser |
| VPN connection | External IP accessing internal network | Unauthorized remote access |
| File share access | Access to Finance confidential directory | Potential data reconnaissance |
| No prior foreign logins | Sarah's history shows only US logins | Deviation from baseline |
| User denial | Sarah confirmed she did not initiate VPN | Confirms unauthorized access |

---

## What Could Potentially Be Affected

| System/Account | Potential Impact | Likelihood |
|----------------|------------------|------------|
| Other accounts with same password | Credential reuse risk | Medium |
| Finance department files | Data exposure | Under review |
| Other phishing recipients | Additional compromise | Low (did not click) |
| Mailbox access | Email compromise | Under investigation |
| Active Directory | Lateral movement | Low (short session) |

---

## What Evidence an Analyst Would Review

| Log Source | What to Look For |
|------------|------------------|
| SIEM authentication logs | All logins for Sarah's account in past 7 days |
| VPN connection logs | Source IPs, session duration, data transferred |
| Email gateway logs | Phishing email headers, delivery status, other recipients |
| EDR telemetry | Process execution, network connections on Sarah's endpoint |
| File server audit logs | Files accessed during attacker's VPN session |
| Identity provider logs | Token issuance, session creation, MFA events |
| Firewall logs | Connections from attacker IP, data volumes |
| Mail flow rules | Any forwarding rules or delegation changes |
| OAuth app consents | Any new application grants |

---

## Why Containment Was Necessary

1. **Prevent further access** — Attacker had valid credentials and an active VPN session
2. **Limit data exposure** — Finance confidential directory was accessed
3. **Prevent persistence** — Attacker could establish backdoor or forwarding rules
4. **Prevent lateral movement** — Internal network access enabled further compromise
5. **Preserve evidence** — Containment actions prevent evidence destruction

**Decision: Contain immediately, investigate concurrently.**

---

## How the Scope Was Determined

| Scope Element | Finding |
|---------------|---------|
| Phishing emails sent | 3 (same campaign) |
| Users who clicked | 1 (Sarah Chen) |
| Users who entered credentials | 1 (Sarah Chen) |
| Accounts confirmed compromised | 1 |
| Systems accessed via VPN | Finance file share (directory listing only) |
| Data exfiltrated | None confirmed |

---

## What Risks Existed

| Risk | Likelihood | Impact | Overall |
|------|------------|--------|---------|
| Credential reuse on other accounts | Medium | High | High |
| Data exfiltration from Finance share | Medium | Critical | High |
| Account persistence (forwarding rules) | Low | Medium | Low |
| Lateral movement from VPN | Low | High | Medium |
| Additional phishing victims | Low | High | Medium |

---

## SOC Decisions and Rationale

### Decision 1: Immediate Account Disablement
**Rationale:** Attacker had valid credentials and an active session. Disabling the account prevents further access while investigation proceeds. The impact to the user (temporary inconvenience) is far less than the risk of continued attacker access.

### Decision 2: Session Revocation
**Rationale:** Even with account disabled, active tokens could still be valid. Revoking all sessions ensures the attacker's current access is terminated immediately.

### Decision 3: User Interview
**Rationale:** Confirming with the user whether the activity was authorized is the fastest way to validate the alert. User denial confirms compromise and accelerates the response.

### Decision 4: Broader Scope Investigation
**Rationale:** Phishing campaigns typically target multiple users. Investigating all recipients ensures no additional compromises are missed.

---

## Observed in Simulation vs. Analyst Assessment

### Observed in Simulation
- Sarah Chen received a phishing email and clicked the link
- Credentials were entered on a fake login page
- Attacker used credentials to access VPN
- SIEM detected impossible travel alert
- SOC contained the account within 15 minutes of detection

### Analyst Assessment
- The attack was a targeted phishing campaign against the Finance department
- MFA absence on VPN was a critical enabler for the attacker
- Detection was delayed relative to initial compromise (20 minutes from email to alert)
- Response was effective — containment was rapid and thorough
- No data exfiltration was confirmed, but this requires continued monitoring
- The incident highlights the importance of MFA on all remote access points

---

> **Reminder:** All elements of this analysis are fictional. No real incident was investigated.
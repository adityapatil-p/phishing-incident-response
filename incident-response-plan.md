# Incident Response Plan — Phishing Incident

> **⚠️ SIMULATED INCIDENT — This plan is designed for a fictional phishing scenario. No real incidents occurred.**

---

## Plan Overview

| Field | Value |
|-------|-------|
| **Incident Type** | Phishing with suspected credential compromise |
| **Incident ID** | IR-2026-0822-001 |
| **Framework** | NIST SP 800-61 Rev. 2 (Computer Security Incident Handling Guide) |
| **Applicable Phases** | Preparation, Identification, Containment, Eradication, Recovery, Lessons Learned |

---

## Phase 1: Preparation

### Objective
Ensure the organization has the tools, training, and procedures ready to detect and respond to phishing incidents before they occur.

### Actions

| Action | Responsible Team | Status |
|--------|-----------------|--------|
| Deploy email security gateway with anti-phishing rules | IT Security | Completed (pre-incident) |
| Configure SIEM with authentication anomaly detection rules | SOC | Completed |
| Deploy EDR on all endpoints | IT Operations | Completed |
| Enable MFA on all user accounts | Identity & Access Management | Completed (partially — exceptions noted) |
| Create phishing incident response playbook | IR Team | Completed |
| Conduct quarterly phishing awareness training | Security Awareness | Completed |
| Establish 24/7 SOC monitoring capability | SOC | Completed |
| Maintain contact lists for escalation | IR Team | Completed |
| Test backup and recovery procedures | IT Operations | Completed |

### Expected Outcome
Organization is prepared to detect, respond to, and recover from phishing incidents with defined roles, tools, and procedures.

---

## Phase 2: Identification

### Objective
Detect the phishing incident, confirm its validity, determine scope, and declare the incident.

### Actions

| Step | Action | Responsible Team | Expected Outcome |
|------|--------|-----------------|------------------|
| 1 | Receive authentication anomaly alert from SIEM | SOC (L1) | Alert triaged within 5 minutes |
| 2 | Validate alert — confirm legitimate user, verify anomaly | SOC (L1) | False positive ruled out or incident declared |
| 3 | Check VPN/firewall logs for unauthorized access | SOC (L2) | Unauthorized session confirmed |
| 4 | Contact affected user and/or manager for corroboration | SOC (L2) | User confirms activity was not authorized |
| 5 | Search SIEM for related alerts (same campaign, same IOC) | SOC (L2) | Scope of phishing wave identified |
| 6 | Check email gateway for related phishing emails | Email Security | Related emails identified and quarantined |
| 7 | Declare incident, assign IR lead, open case ticket | SOC (L2/IR Lead) | Incident formally tracked |
| 8 | Initial scope documented — accounts, systems, data at risk | IR Lead | Scope defined for containment |

### Expected Outcome
Incident is confirmed, scope is defined, and the team is ready to contain the threat.

---

## Phase 3: Containment

### Objective
Limit the damage, prevent further unauthorized access, and preserve evidence.

### Short-Term Containment (Immediate — Within 30 Minutes of Declaration)

| Action | Responsible Team | Expected Outcome |
|--------|-----------------|------------------|
| Force-disconnect active VPN session from attacker IP | IT Operations / Network | Attacker loses network access |
| Temporarily disable compromised account (Sarah Chen) | Identity & Access Management | Account cannot be used for further access |
| Revoke all active sessions and tokens for compromised account | Identity & Access Management | Refresh tokens, session cookies invalidated |
| Block attacker IP at firewall/VPN concentrator | Network Security | Attacker cannot reconnect from same source |
| Block phishing domain at DNS proxy/firewall | Network Security | Users cannot reach fake login page |
| Quarantine related phishing emails from mailboxes | Email Security | Other users cannot interact with campaign emails |
| Preserve VPN logs, authentication logs, email headers for evidence | SOC / Forensics | Evidence available for investigation |

### Long-Term Containment (Within 24 Hours)

| Action | Responsible Team | Expected Outcome |
|--------|-----------------|------------------|
| Force password reset for compromised account | Identity & Access Management | New credentials required |
| Review and enforce MFA for all VPN users | Identity & Access Management | MFA required for remote access |
| Deploy additional SIEM correlation rules for this campaign | SOC | Improved detection for related activity |
| Notify targeted users (James Park, Lisa Rodriguez) of phishing attempt | Security Awareness | Users aware of campaign, can report similar emails |
| Review email gateway rules to improve detection of similar phishing | Email Security | Similar emails blocked in future |

### Evidence Preservation

| Evidence | Location | Preservation Method |
|----------|----------|---------------------|
| VPN connection logs | VPN appliance | Export and hash (SHA-256) |
| Authentication logs | Azure AD / Identity provider | Export and hash |
| Email headers and content | Email gateway | Export .eml files, hash |
| SIEM alert correlation data | SIEM | Export case data |
| EDR telemetry from Sarah's workstation | EDR console | Export and hash |
| Firewall logs (attacker IP) | Firewall | Export and hash |

---

## Phase 4: Eradication

### Objective
Remove the threat, close the attack vector, and verify no persistence remains.

### Actions

| Action | Responsible Team | Expected Outcome |
|--------|-----------------|------------------|
| Complete credential reset for compromised account | Identity & Access Management | Old password no longer valid |
| Verify MFA is enabled and functioning for compromised account | Identity & Access Management | MFA challenge required for future logins |
| Review compromised account's recent activity for persistence | SOC / IR Lead | No unauthorized rule changes, forwarding rules, or API keys |
| Check for unauthorized mailbox forwarding rules | Email Security | Remove any attacker-configured forwarding |
| Check for unauthorized OAuth app consents | Identity & Access Management | Revoke any malicious app grants |
| Review Sarah's endpoint for malware/artifacts | EDR / Forensics | Endpoint clean; no malware installed |
| Review file share access during attacker session | File Server / DLP | Determine if data was downloaded |
| If malware found: isolate endpoint, reimage if necessary | IT Operations | Clean endpoint restored |
| Update email gateway rules to block sender domain and patterns | Email Security | Similar phishing blocked |
| Block phishing domain across all network egress points | Network Security | Domain unreachable from corporate network |

### Verification

| Check | Method | Expected Result |
|-------|--------|-----------------|
| Account locked and credentials reset | Admin console verification | Active; new password set |
| Sessions/tokens revoked | Token validation check | All old sessions invalidated |
| MFA enabled | MFA configuration check | MFA active for user |
| Phishing domain blocked | DNS/proxy block test | Request returns block page |
| No unauthorized forwarding | Mail flow rules check | No suspicious forwarding rules |
| No malicious OAuth apps | App consent audit | No unauthorized apps |
| Endpoint clean | EDR scan | No malware detected |

---

## Phase 5: Recovery

### Objective
Restore normal operations safely and monitor for recurrence.

### Actions

| Step | Action | Responsible Team | Timing |
|------|--------|-----------------|--------|
| 1 | Re-enable Sarah's account with new credentials | Identity & Access Management | After credential reset complete |
| 2 | Sarah confirms she can authenticate with new password + MFA | Sarah / IT Help Desk | Same day |
| 3 | Sarah's endpoint verified clean by EDR scan | EDR / IT Operations | Same day |
| 4 | Monitor Sarah's account for 72 hours for anomalous activity | SOC | 72-hour monitoring window |
| 5 | Monitor for re-sends of phishing campaign emails | Email Security | Ongoing |
| 6 | Monitor for access from blocked indicators | Network / SIEM | Ongoing |
| 7 | Confirm no data exfiltration occurred (review file access logs) | Forensics / DLP | Within 48 hours |
| 8 | Close incident after monitoring period with no recurrence | IR Lead | After 72-hour window |
| 9 | Document final incident report | IR Lead | Within 5 business days |

### Recovery Monitoring Checklist

| Monitor | Source | Duration | Alert Threshold |
|---------|--------|----------|-----------------|
| Sarah's authentication events | Identity provider | 72 hours | Any login from new device/IP |
| VPN connections from previously blocked IPs | Firewall | 72 hours | Any match |
| Phishing email re-sends | Email gateway | 7 days | Similar subject/sender patterns |
| File share access from Finance department | File server | 72 hours | Unusual access patterns |
| OAuth app consents | Identity provider | 7 days | Any new app consents |

---

## Phase 6: Lessons Learned

### Objective
Conduct a blameless post-incident review to identify improvements.

### Actions

| Action | Responsible Team | Timing |
|--------|-----------------|--------|
| Schedule post-incident review meeting | IR Lead | Within 5 business days |
| All involved personnel attend | SOC, IT Ops, IAM, Management | As scheduled |
| Review timeline — what happened, when, why | IR Lead | During meeting |
| Identify what went well | All participants | During meeting |
| Identify what could be improved | All participants | During meeting |
| Document root causes | IR Lead | During/after meeting |
| Prioritize improvement recommendations | IR Lead + Management | After meeting |
| Assign improvement action items with owners and deadlines | Management | After meeting |
| Track improvement completion | IR Lead | Ongoing |

### Expected Outcome
Actionable improvements identified, assigned, and tracked. Incident formally closed with documented findings.

---

## Communication Plan

| Audience | Method | Timing | Content |
|----------|--------|--------|---------|
| SOC / IR Team | Ticket system, Slack | Immediate | Incident details, actions, status |
| IT Operations | Email, Slack | Within 30 min | Containment actions needed |
| Management | Email, briefing | Within 2 hours | High-level impact, response status |
| Affected User | Direct contact | Within 1 hour | What happened, what to do, reassurance |
| Legal / Compliance | Email, briefing | Within 4 hours | Impact assessment, notification requirements |
| All Employees | Security awareness email | Next business day | Phishing awareness, reporting reminder (no incident specifics) |

---

## Escalation Matrix

| Severity | Criteria | Escalation |
|----------|----------|------------|
| Low | Single phishing email, no interaction | SOC L1 — ticket only |
| Medium | User clicked link, no credential entry | SOC L1/L2 — investigate, user notification |
| High | Credentials confirmed compromised | SOC L2/IR Lead — containment, credential reset |
| Critical | Data exfiltration, ransomware, account takeover | IR Lead + Management + Legal — full response |

**Current incident severity: HIGH** (credentials confirmed compromised, attacker accessed VPN and file share)
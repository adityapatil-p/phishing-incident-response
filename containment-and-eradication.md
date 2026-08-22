# Containment and Eradication

> **SIMULATED INCIDENT — All actions described are hypothetical responses to a fictional phishing scenario.**

---

## Containment Actions

### Immediate Containment (Within 30 Minutes of Declaration)

| Action | Responsible Team | Timing | Expected Outcome |
|--------|-----------------|--------|------------------|
| Force-disconnect VPN session | Network Security | 09:35 | Attacker loses network access |
| Disable compromised account | IT Operations | 09:35 | Account cannot be used for further access |
| Revoke all active sessions/tokens | Identity & Access Management | 09:35 | All old sessions invalidated |
| Block attacker IP at firewall | Network Security | 09:38 | Attacker cannot reconnect from same source |
| Block phishing domain at DNS/proxy | Network Security | 09:40 | Users cannot reach fake login page |
| Quarantine related phishing emails | Email Security | 09:45 | Other users cannot interact with campaign |
| Preserve evidence logs | SOC / Forensics | 09:50 | Evidence available for investigation |

### Long-Term Containment (Within 24 Hours)

| Action | Responsible Team | Expected Outcome |
|--------|-----------------|------------------|
| Force password reset for compromised account | IAM | New credentials required |
| Enforce MFA for all VPN users | IAM | MFA required for remote access |
| Deploy additional SIEM rules for this campaign | SOC | Improved detection for related activity |
| Notify targeted users of phishing attempt | Security Awareness | Users aware of campaign |
| Review email gateway rules | Email Security | Similar emails blocked in future |

### Scope Search

| Search Action | Method | Finding |
|---------------|--------|---------|
| Check all phishing email recipients | Email gateway query | 3 recipients identified |
| Review authentication logs for anomalies | SIEM query | Only Sarah's account compromised |
| Check for credential reuse | Identity analytics | No reuse detected |
| Review mailbox rules for all recipients | Email admin console | No unauthorized rules |
| Check OAuth consents for compromised account | Identity provider audit | No malicious app grants |

---

## Eradication Actions

| Action | Responsible Team | Expected Outcome |
|--------|-----------------|------------------|
| Complete password reset | IAM | Old password no longer valid |
| Verify MFA enabled and functional | IAM | MFA challenge required for future logins |
| Review account for persistence mechanisms | SOC | No forwarding rules, delegation, or API keys |
| Remove unauthorized mailbox forwarding | Email Security | No attacker-configured forwarding |
| Revoke unauthorized OAuth consents | IAM | No malicious app grants |
| Scan endpoint for malware/artifacts | EDR | Endpoint clean |
| Review file access during attacker session | File Server / DLP | Determine if data was downloaded |
| Update email gateway rules | Email Security | Similar phishing blocked |
| Block phishing domain across network | Network Security | Domain unreachable |

---

## Verification Checklist

| Check | Method | Result |
|-------|--------|--------|
| Account locked and credentials reset | Admin console | Verified |
| Sessions/tokens revoked | Token validation | Verified |
| MFA enabled | MFA config check | Verified |
| Phishing domain blocked | DNS/proxy test | Verified |
| No unauthorized forwarding | Mail flow rules | Verified |
| No malicious OAuth apps | App consent audit | Verified |
| Endpoint clean | EDR scan | Verified |
| File access reviewed | Audit log analysis | Directory listing only; no downloads |

---

> **Reminder:** All actions are hypothetical responses to a fictional incident.
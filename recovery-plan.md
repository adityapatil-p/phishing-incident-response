# Recovery Plan

> **SIMULATED INCIDENT — This recovery plan is for a fictional phishing incident. All actions are hypothetical.**

---

## Recovery Objective

Restore normal operations safely, verify system integrity, and monitor for recurrence before formally closing the incident.

---

## Recovery Steps

### Step 1: Account Recovery

| Action | Responsible | Timing |
|--------|-------------|--------|
| Re-enable Sarah Chen's account | IAM | After credential reset complete |
| Issue new temporary password via secure channel | IAM | Same day |
| User sets new permanent password | Sarah Chen | Same day |
| Confirm MFA is active and functional | IAM | Same day |
| User authenticates with new credentials + MFA | Sarah Chen | Same day |

### Step 2: Endpoint Verification

| Action | Responsible | Timing |
|--------|-------------|--------|
| EDR scan confirms no malware | EDR / IT Ops | Same day |
| No suspicious processes or network connections | EDR | Same day |
| Workstation released from any containment | IT Ops | Same day |
| User resumes normal work on endpoint | Sarah Chen | Same day |

### Step 3: Service Restoration

| Action | Responsible | Timing |
|--------|-------------|--------|
| VPN access restored with MFA enforced | Network / IAM | Same day |
| File share access restored | File Server Admin | Same day |
| Email access confirmed working | Email Admin | Same day |
| All normal applications accessible | IT Ops | Same day |

### Step 4: Monitoring Period

| Monitor | Source | Duration | Alert Criteria |
|---------|--------|----------|----------------|
| Sarah's authentication events | Identity provider | 72 hours | Any login from new device/IP |
| VPN connections from blocked IPs | Firewall | 72 hours | Any match to attacker indicators |
| Phishing email re-sends | Email gateway | 7 days | Similar subject/sender patterns |
| File share access patterns | File server | 72 hours | Unusual access from Finance |
| OAuth app consents | Identity provider | 7 days | Any new app consents |
| Sarah's mailbox rules | Email admin | 7 days | Any forwarding rule changes |

### Step 5: Incident Closure

| Action | Responsible | Timing |
|--------|-------------|--------|
| 72-hour monitoring completed with no recurrence | SOC | Day +3 |
| Final incident report documented | IR Lead | Day +5 |
| All evidence archived with hashes | Forensics | Day +5 |
| Post-incident review conducted | All teams | Day +5 |
| Improvement actions assigned | Management | Day +7 |
| Incident formally closed | IR Lead | Day +7 |

---

## Post-Recovery Monitoring Dashboard

| Metric | Baseline | During Monitoring | Status |
|--------|----------|-------------------|--------|
| Sarah's login locations | US only | US only | Normal |
| Sarah's login times | Business hours | Business hours | Normal |
| VPN connections from foreign IPs | 0 | 0 | Normal |
| Phishing emails received | 0/day (similar campaign) | 0 | Normal |
| Failed authentication attempts | ~5/day | ~5/day | Normal |
| MFA challenge failures | ~1/day | ~1/day | Normal |

---

## Recovery Success Criteria

| Criterion | Required | Verified |
|-----------|----------|----------|
| Account re-enabled with new credentials | Yes | Pending |
| MFA active and functional | Yes | Pending |
| Endpoint clean (no malware) | Yes | Pending |
| No unauthorized mailbox rules | Yes | Pending |
| No unauthorized OAuth consents | Yes | Pending |
| No data exfiltration confirmed | Yes | Pending |
| 72-hour monitoring clean | Yes | Pending |
| Post-incident review completed | Yes | Pending |

---

## Communication During Recovery

| Audience | Message | Timing |
|----------|---------|--------|
| Sarah Chen | Account restored; new credentials issued; monitoring active | Same day |
| Sarah's manager | Incident contained; user restored; no data loss confirmed | Same day |
| IT Help Desk | Case details; do not bypass MFA for this account | Same day |
| Management | Recovery in progress; monitoring active; incident closing | Same day |
| All employees | General phishing awareness reminder (no incident specifics) | Day +1 |

---

> **Reminder:** This recovery plan is for a fictional incident. No real systems were affected or restored.
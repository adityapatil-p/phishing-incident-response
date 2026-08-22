# Phishing Incident Scenario

> **⚠️ SIMULATED INCIDENT — All events, characters, organizations, timestamps, and indicators are entirely fictional. This scenario is for educational purposes only.**

---

## Scenario Overview

| Field | Value |
|-------|-------|
| **Incident Type** | Phishing → Credential Compromise |
| **Severity** | Medium-High |
| **Classification** | SIMULATED INCIDENT |
| **Date of Simulation** | August 22, 2026 |
| **Target Organization** | Meridian Technologies (fictional) |
| **Department Affected** | Finance |
| **Number of Users Targeted** | 1 (initial); 3 (phishing wave) |
| **Number of Users Compromised** | 1 confirmed |
| **Detection Method** | SIEM authentication anomaly alert |

---

## The Attack

### Initial Phishing Email

**SIMULATED EMAIL CONTENT:**

| Field | Details |
|-------|---------|
| **From** | `support@cloudpro-services.com` (spoofed display name: "CloudPro Support Team") |
| **To** | `sarah.chen@meridiantech.com` |
| **Subject** | "Urgent: Your CloudPro Account Requires Immediate Verification" |
| **Date/Time** | Tuesday, August 22, 2026, 09:00 AM |
| **Body** | "Dear Sarah, Our system has detected unusual sign-in activity on your CloudPro account. To prevent service interruption, please verify your identity within 24 hours by clicking the link below. [Verify My Account] If you do not verify, your account will be temporarily suspended. Thank you, CloudPro Support Team" |
| **Link Destination** | `https://cloudpro-verify.secure-login[.]net/auth` (fictional) |

**Why the email appeared legitimate:**
- Spoofed display name matched a known business service
- Subject line created urgency ("Urgent," "Immediate," "24 hours")
- Threat of account suspension pressured quick action
- Professional formatting mimicking legitimate service emails
- No obvious grammatical errors in the body

### User Interaction

| Step | Action | Time (Simulated) |
|------|--------|------------------|
| 1 | Sarah receives email at her work address | 09:00 |
| 2 | Sarah sees the urgency, clicks "Verify My Account" link | 09:10 |
| 3 | Fake login page loads — looks identical to CloudPro login | 09:10 |
| 4 | Sarah enters her work email (`sarah.chen@meridiantech.com`) and password | 09:12 |
| 5 | Page shows "Verification successful — thank you" | 09:12 |
| 6 | Sarah closes tab and continues working | 09:13 |

### Attacker Activity (Simulated)

| Step | Action | Time (Simulated) |
|------|--------|------------------|
| 1 | Attacker receives stolen credentials | 09:12 |
| 2 | Attacker tests credentials against organization's VPN | 09:14 |
| 3 | VPN authentication succeeds (same credentials) | 09:14 |
| 4 | Attacker initiates VPN session from foreign IP | 09:15 |
| 5 | Attacker accesses internal file share briefly | 09:18 |
| 6 | Attacker disconnects VPN | 09:22 |

---

## Detection

### Alert Generated

| Alert Field | Details |
|-------------|---------|
| **Alert Name** | "Impossible Travel — Authentication from Geographically Distant Location" |
| **Source** | SIEM (identity analytics correlation) |
| **Severity** | High |
| **Trigger** | Authentication from IP geolocated to Romania; previous authentication from Sarah's usual US location 12 minutes prior |
| **SIEM Rule** | `authentication from new country within 30 minutes of domestic login` |
| **Time Detected** | 09:20 |
| **Assigned To** | SOC Analyst — Michael Torres (simulated) |

### Supporting Alerts

| Alert | Source | Time |
|-------|--------|------|
| VPN connection from non-standard geographic region | Firewall / VPN appliance | 09:15 |
| Authentication from previously unseen IP address | Identity provider (Azure AD) | 09:14 |
| Access to file share from VPN session | EDR / file server audit log | 09:18 |

---

## Initial Investigation

### SOC Actions (Simulated)

| Step | Action | Time |
|------|--------|------|
| 1 | Analyst receives "Impossible Travel" alert in SIEM | 09:20 |
| 2 | Analyst opens case in ticketing system (IR-2026-0822-001) | 09:21 |
| 3 | Analyst verifies alert — confirms legitimate user (Sarah Chen, Finance) | 09:22 |
| 4 | Analyst checks VPN log — session active from foreign IP | 09:23 |
| 5 | Analyst checks Sarah's login history — no prior foreign logins | 09:24 |
| 6 | Analyst contacts Sarah's manager for corroboration | 09:25 |
| 7 | Sarah confirms she did not initiate VPN login | 09:27 |
| 8 | Sarah reports clicking a link in an email this morning | 09:28 |
| 9 | Incident declared — Phishing with suspected credential compromise | 09:30 |

### Escalation

| Level | Action | Time |
|-------|--------|------|
| L1 SOC | Initial triage, alert validation | 09:20–09:30 |
| L2 SOC / IR Lead | Incident declaration, containment authorization | 09:30 |
| IT Operations | Credential reset, account actions | 09:35 |
| Management | Notification, impact assessment | 10:00 |
| Legal / Compliance | Assessment of notification requirements | 10:30 |

---

## Scope Determination

### Initial Scope Assessment

| Question | Finding |
|----------|---------|
| Is the compromised account still active? | Yes — VPN session still open at detection time |
| Has data been accessed or exfiltrated? | Unknown — under investigation |
| Are other accounts compromised? | Unknown — phishing wave analysis needed |
| Is the attacker still in the environment? | VPN session active at detection; contained at 09:35 |
| What systems did the attacker reach? | VPN → internal file share (Finance department) |

### Phishing Wave Analysis

| Metric | Value |
|--------|-------|
| Total phishing emails sent (estimated) | 3 (same campaign, different recipients) |
| Emails delivered (bypassed spam filter) | 3 |
| Users who clicked link | 1 (Sarah) |
| Users who entered credentials | 1 (Sarah) |
| Other targeted users | James Park (IT), Lisa Rodriguez (HR) — did not click |

---

## Indicators of Compromise (Simulated)

| IOC Type | Value | Context |
|----------|-------|---------|
| Sender address | `support@cloudpro-services.com` | Spoofed phishing sender |
| Phishing domain | `cloudpro-verify.secure-login[.]net` | Fake login page hosting |
| VPN source IP | Fictional (geolocated to Romania) | Unauthorized VPN access |
| User agent | Firefox/115.0 on Windows (unusual for Sarah) | Different browser than Sarah's normal Chrome |
| File share accessed | `\\meridian-fs01\finance\confidential\` | Brief access during VPN session |

---

## Incident Declaration

| Field | Value |
|-------|-------|
| **Incident ID** | IR-2026-0822-001 |
| **Classification** | Phishing — Credential Compromise |
| **Severity** | High |
| **Status** | Active (Simulated) |
| **IR Lead** | Michael Torres (L2 SOC Analyst) |
| **Declared At** | 09:30 |
| **NIST Phase** | Identification → Containment |

---

> **Reminder:** Every element of this scenario is fictional. No real people, organizations, emails, IPs, domains, or systems are involved. The purpose is to create a realistic training scenario for incident response practice.
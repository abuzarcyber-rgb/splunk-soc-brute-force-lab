# SOC Incident Report — SSH Brute Force Detection

## 1. Incident Summary

| Field | Details |
| :--- | :--- |
| **Incident ID** | `INC-SOC-001` |
| **Alert Name** | `Brute Force Attempt - Multiple Failed Logins` |
| **Severity** | **High** |
| **Status** | Closed (Lab Simulation / Documented) |
| **Data Source / Index** | `soc_lab` (`Auth_test.log.txt`) |
| **Detection Platform** | Splunk Enterprise |
| **MITRE ATT&CK Technique** | **T1110 — Brute Force** (Credential Access) |
| **Analyst** | Abuzar Shaikh |

---

## 2. Executive Summary

During security log analysis within the Splunk SOC lab environment, **5 failed SSH login attempts** (`Failed password`) were identified in the `soc_lab` index. Repeated authentication failures are a key indicator of a potential **brute-force or password-guessing attack** targeting remote SSH access.

To ensure continuous visibility, a scheduled high-severity alert rule was configured in Splunk Enterprise to automatically detect future occurrences and route them to the **Triggered Alerts** console for analyst triage.

---

## 3. Detection Logic and Supporting Evidence

### SPL Detection Query
```spl
index="soc_lab" "Failed password" | stats count
```

### Key Findings
- **Total Failed Login Events:** `5`
- **Search Parameters:** Executed across `All time` within the `soc_lab` index with `No Event Sampling`.
- **Automated Alert Configuration:**
  - **Alert Type:** Scheduled (Hourly, at `15` minutes past the hour)
  - **Trigger Condition:** `Number of Results > 0`
  - **Trigger Mode:** `Once`
  - **Action:** `Add to Triggered Alerts` (Severity: `High`)
  - **Permissions:** `Private` (Owned by `abuzar`)

> **[SCREENSHOT PLACEHOLDER 1 — Detection Evidence]**  
> Insert **`screenshots/02_failed_login_count.png`** here to show the SPL query, `All time` range, and `count = 5` output in the Statistics tab.

> **[SCREENSHOT PLACEHOLDER 2 — Alert Rule Evidence]**  
> Insert **`screenshots/03_alert_rule.png`** here to show the saved Alert Details page confirming the scheduled rule, trigger condition, and `Add to Triggered Alerts` action.

---

## 4. Threat Analysis and Potential Impact

If a similar SSH brute-force attack succeeds against a production Linux host lacking adequate hardening controls, it could result in:

- **Unauthorized Access:** A compromised password grants remote shell access to the threat actor.
- **Persistence and Lateral Movement:** Attackers may create backdoor accounts, deploy malicious payloads, or pivot to internal systems.
- **Service Degradation:** High volumes of authentication requests can consume system resources or trigger account lockouts for legitimate users.

---

## 5. Recommended Remediation and Hardening

To mitigate **MITRE ATT&CK T1110 (Brute Force)** risks in a production environment, the following measures are recommended:

1. **Enforce SSH Key-Based Authentication:** Disable password logins (`PasswordAuthentication no` in `/etc/ssh/sshd_config`).
2. **Disable Direct Root Login:** Set `PermitRootLogin no` to prevent direct targeting of privileged accounts.
3. **Implement Rate Limiting / Fail2Ban:** Automatically block source IP addresses following repeated consecutive failed login attempts.
4. **Restrict Network Exposure:** Limit SSH (TCP port `22`) access to trusted management subnets or corporate VPN connections.
5. **Enable Multi-Factor Authentication (MFA):** Require MFA for remote and privileged system access.
6. **Enhance SIEM Telemetry:** Extend the SPL query to parse and group by source IP (`src_ip`) and username (`user`) to accelerate triage and IP blocking.

---

## 6. Conclusion

The SSH brute-force detection query and scheduled high-severity alert rule have been verified, documented, and mapped to **MITRE ATT&CK T1110**. This establishes a repeatable baseline for authentication monitoring and SOC alert triage.
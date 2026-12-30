# SIEM Log Analysis and Security Monitoring Using Splunk

A hands-on **Security Operations Center (SOC) Lab** built with **Splunk Enterprise** to ingest Linux authentication logs, detect potential SSH brute-force attacks using Search Processing Language (SPL), configure automated alerting, and document findings in an industry-standard incident report.

---

## 1. Project Overview and Objective

In an enterprise SOC environment, analysts rely on SIEM (Security Information and Event Management) platforms such as Splunk to centralize logs, detect suspicious activity, and generate actionable alerts for timely triage and response.

**Key Objectives:**
- **Threat Detection:** Identify repeated failed SSH login attempts indicative of a brute-force or password-guessing attack.
- **End-to-End SOC Workflow:** Demonstrate the practical lifecycle of security monitoring—**Log Ingestion → Search & Analysis → Alert Engineering → Incident Documentation**.
- **Framework Alignment:** Map the observed activity to the **MITRE ATT&CK** framework (**T1110 — Brute Force**) and document remediation recommendations.

---

## 2. Lab Environment and Tools

| Component | Details |
| :--- | :--- |
| **SIEM Platform** | Splunk Enterprise (Local Lab Environment) |
| **Custom Index** | `soc_lab` |
| **Log Source** | Simulated Linux SSH Authentication Log (`Auth_test.log.txt`) |
| **Query Language** | Splunk Search Processing Language (SPL) |
| **Framework Mapping** | MITRE ATT&CK — **T1110 (Brute Force)** |

---

## 3. Implementation Walkthrough

### Phase 1: Log Ingestion and Index Verification
1. Created a dedicated custom index named **`soc_lab`** to isolate security lab data from default internal Splunk logs.
2. Ingested **`Auth_test.log.txt`**, containing Linux authentication events including failed SSH login attempts.
3. Verified ingestion using the following SPL query with the time range set to **`All time`**:
   ```spl
   index="soc_lab"
   ```
   ![Data Ingestion Verification](01_data_ingestion.png)

### Phase 2: Detection Query and Analysis
To detect potential SSH brute-force activity, the following SPL query was executed to filter for failed password authentication events and compute the total count:

```spl
index="soc_lab" "Failed password" | stats count
```

**Query Breakdown:**
- `index="soc_lab"` — Restricts the search scope to the dedicated lab index.
- `"Failed password"` — Filters for standard Linux `sshd` failed authentication log entries.
- `| stats count` — Aggregates matching events and returns the total number of failed login attempts.

**Result:**
- **5 matching events** detected (`count = 5`), confirming multiple failed SSH login attempts within the ingested log file.

> **[SCREENSHOT PLACEHOLDER 1]**  
> Add **`02_failed_login_count.png`** here (showing the SPL query `index="soc_lab" "Failed password" | stats count`, time range set to `All time`, and the `Statistics` table displaying `count = 5`).

![Failed Login Count](02_failed_login_count.png)

### Phase 3: Automated Alert Rule Configuration
To automate continuous monitoring, the detection query was saved as a **Scheduled Alert** in Splunk Enterprise.

| Setting | Configured Value | Purpose |
| :--- | :--- | :--- |
| **Alert Title** | `Brute Force Attempt - Multiple Failed Logins` | Clearly identifies the detected activity in the alert queue. |
| **Description** | `Detects 5 or more failed SSH login attempts in soc_lab index.` | Provides immediate triage context for SOC analysts. |
| **Alert Type** | `Scheduled` — Hourly (`At 15 minutes past the hour`) | Automates periodic execution without manual intervention. |
| **Trigger Condition** | `Number of Results is greater than 0` | Triggers whenever matching failed login events are identified. |
| **Trigger Mode** | `Once` | Reduces alert noise by generating a single consolidated alert per run. |
| **Trigger Action** | `Add to Triggered Alerts` (**Severity: High**) | Escalates the alert directly to Splunk's Triggered Alerts console. |

> **[SCREENSHOT PLACEHOLDER 2]**  
> Add **`03_alert_rule.png`** here (showing the saved Alert Details page for `Brute Force Attempt - Multiple Failed Logins` with `Enabled: Yes`, `Scheduled`, `Number of Results > 0`, and `Add to Triggered Alerts`).

![Alert Rule Configuration](03_alert_rule.png)

---

## 4. Troubleshooting and Lessons Learned

During lab implementation, two practical Splunk configuration issues were identified and resolved:

1. **Zero-Count Search Results (`All time (real-time)` vs. `All time`):** Searching with `All time (real-time)` returned `0` events because real-time mode evaluates only *newly incoming* events. Changing the time range to standard **`All time`** correctly retrieved all `5` historical events from the uploaded log file.
2. **Real-Time Per-Result Throttling Constraint:** Splunk displayed the validation error *"windowed real-time per result alerts require field based alert throttling to be enabled"*. Reconfiguring the alert type to **`Scheduled`** and trigger mode to **`Once`** resolved the error and aligned with SOC best practices for reducing alert fatigue.

---

## 5. MITRE ATT&CK Mapping

| Tactic | Technique ID | Technique Name | Relevance |
| :--- | :--- | :--- | :--- |
| **Credential Access** | **T1110** | Brute Force | Repeated `Failed password` SSH events indicate automated or manual password-guessing attempts. |

---

## 6. Repository Structure

```text
Splunk-SOC-Lab/
├── README.md                          # Complete project documentation
├── incident_report.md                 # Formal SOC incident investigation report
└── screenshots/
    ├── 02_failed_login_count.png      # SPL query and count verification (5 events)
    └── 03_alert_rule.png              # Configured Scheduled High-Severity Alert Rule
```

---

## 7. Future Enhancements
- Extract dynamic fields (`src_ip`, `user`) to aggregate failed attempts per source IP (`| stats count by src_ip`).
- Build an interactive **Splunk Dashboard** featuring failed login counts, `timechart` trends, and top source IPs.
- Configure email or webhook trigger actions for automated escalation workflows.

---

## Author
**Abuzar Shaikh**  
Aspiring SOC Analyst | Cybersecurity & SIEM  
[LinkedIn](https://www.linkedin.com/in/abuzar-shaikh-680640417) | Email: ashaikh9150@gmail.com

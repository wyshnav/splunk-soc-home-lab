\# SSH Brute Force Detection



\## 1. Overview



This detection use case identifies potential SSH brute-force activity by monitoring failed SSH authentication attempts on a Kali Linux machine.



The authentication logs are collected using Splunk Universal Forwarder and forwarded to Splunk Enterprise running on a Windows host for centralized monitoring and analysis.



\## 2. Lab Architecture



| Component | Configuration |

|---|---|

| Log Source | Kali Linux |

| SIEM Platform | Splunk Enterprise |

| Log Forwarder | Splunk Universal Forwarder |

| Operating System (SIEM) | Windows |

| Index | `kali\_logs` |

| Sourcetype | `linux\_secure` |

| Log Type | Linux authentication logs |



\## 3. Detection Objective



Detect potential SSH brute-force activity by identifying five or more failed SSH password authentication attempts from the same source IP address against the same username.



\*\*Detection threshold:\*\* 5 failed attempts.



\*\*Time window:\*\* 5 minutes.



\## 4. Data Collection



Splunk Universal Forwarder was configured on Kali Linux to collect system and authentication logs.



The following log sources were successfully forwarded to Splunk Enterprise:



\- `syslog` – General Linux system events.

\- `linux\_secure` – Authentication-related events, including SSH login attempts.



The collected events were indexed under `kali\_logs`.



\## 5. SPL Detection Query



```spl

index=kali\_logs sourcetype=linux\_secure "Failed password"

| rex "Failed password for (invalid user )?(?<username>\\S+) from (?<src\_ip>\\d+\\.\\d+\\.\\d+\\.\\d+)"

| stats count as failed\_attempts by src\_ip username

| where failed\_attempts >= 5

```



\## 6. Detection Logic Explained



| SPL Command | Purpose |

|---|---|

| `index=kali\_logs` | Searches the Kali Linux log index. |

| `sourcetype=linux\_secure` | Searches authentication logs. |

| `"Failed password"` | Filters failed password authentication events. |

| `rex` | Extracts the username and source IP address. |

| `stats count` | Counts failed attempts for each IP and username combination. |

| `where` | Returns combinations with at least five failed attempts. |



\## 7. Alert Configuration



A scheduled alert was created in Splunk Enterprise.



| Configuration | Value |

|---|---|

| Alert Name | SSH Brute Force Detection |

| Alert Type | Scheduled |

| Cron Expression | `\*/5 \* \* \* \*` |

| Search Time Range | Last 5 minutes |

| Trigger Condition | Number of Results greater than 0 |

| Severity | Medium |

| Throttling | Enabled |

| Suppression Period | 5 minutes |



The alert executes every five minutes and checks for repeated failed SSH authentication attempts within the configured search window.



\## 8. Testing and Validation



To validate the detection, controlled failed SSH login attempts were generated locally on the Kali Linux machine.



\*\*Test procedure:\*\*



1\. Started the SSH service on Kali Linux.

2\. Connected to the local SSH service using an intentionally incorrect username or password.

3\. Generated multiple failed authentication attempts.

4\. Verified that the failed authentication events appeared in Splunk.

5\. Executed the detection search and confirmed that six matching events were returned.

6\. Verified that the scheduled alert executed successfully.

7\. Confirmed that the alert appeared under Splunk Triggered Alerts.



\*\*Test result:\*\* Successful.



\## 9. Investigation Considerations



Repeated failed SSH authentication attempts may indicate:



\- SSH brute-force activity.

\- Password guessing.

\- Repeated incorrect credentials.



Further investigation should include:



\- Identifying the source IP address.

\- Identifying the targeted username.

\- Reviewing the number and frequency of failed attempts.

\- Checking for successful authentication after repeated failures.

\- Determining whether the source is authorized or suspicious.



A failed-login threshold alone does not confirm a brute-force attack.



\## 10. Limitations



\- Multiple failed attempts can result from legitimate users entering incorrect passwords.

\- The current detection groups events by source IP and username.

\- The scheduled search checks a five-minute time range, so activity spanning separate search windows may not be combined.

\- The detection does not independently confirm whether an account was compromised.



\## 11. Detection Status



\*\*Status:\*\* Successfully implemented and tested in the Splunk SOC Home Lab.



\*\*Platform:\*\* Splunk Enterprise



\*\*Log Source:\*\* Kali Linux



\*\*Detection Category:\*\* Authentication Monitoring / SSH Brute Force





\## 12. Evidence



\### SSH Failed Login Events



!\[SSH Failed Login Events](evidence/01-ssh-failed-logs.png)



\### Alert Configuration



!\[Alert Configuration](evidence/02-alert-configuration.png)



\### Triggered Alert



!\[Triggered Alert](evidence/03-triggered-alert.png)




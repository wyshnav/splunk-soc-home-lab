

\# Splunk SOC Home Lab



A hands-on Security Operations Center (SOC) home lab built using Splunk Enterprise, Windows 11, and Kali Linux. This project demonstrates centralized log collection, security monitoring, threat intelligence integration, and incident investigation.



\## 1. Project Overview



The objective of this project is to build a practical SOC environment that collects logs from multiple operating systems, monitors security events, identifies suspicious activity, and enriches indicators of compromise (IOCs) using threat intelligence sources.



The lab is designed to demonstrate practical SOC Level 1 skills, including log analysis, SIEM operations, detection engineering, and incident investigation.



\## 2. Lab Architecture



| Component | Description |

|---|---|

| SIEM Platform | Splunk Enterprise |

| Host Operating System | Windows 11 |

| Virtual Machine | Kali Linux |

| Virtualization | Oracle VirtualBox |

| Network Mode | Bridged Adapter |

| Splunk Receiving Port | TCP 9997 |

| Splunk HEC Port | TCP 8088 |



\### Architecture Overview



\- Windows 11 runs Splunk Enterprise.

\- Kali Linux runs as a virtual machine in Oracle VirtualBox.

\- Universal Forwarder will forward Kali Linux logs to Splunk.

\- HTTP Event Collector (HEC) will receive custom application and threat intelligence events.

\- AlienVault OTX and VirusTotal will provide threat intelligence enrichment.



\## 3. Data Sources



\### Windows Logs

\- Windows Security Event Logs

\- Windows System Event Logs

\- Windows Application Event Logs



\### Kali Linux Logs

\- Authentication logs

\- System logs

\- Security-related events



\### Threat Intelligence

\- AlienVault Open Threat Exchange (OTX)

\- VirusTotal



\## 4. Splunk Indexes



| Index | Purpose |

|---|---|

| windows\_logs | Windows Event Logs |

| kali\_logs | Kali Linux logs |

| threat\_intel | Threat intelligence events |



\## 5. Technologies and Tools



\- Splunk Enterprise

\- Splunk Universal Forwarder

\- Splunk HTTP Event Collector (HEC)

\- Windows 11

\- Kali Linux

\- Oracle VirtualBox

\- AlienVault OTX API

\- VirusTotal API

\- Python

\- SPL (Search Processing Language)

\- Git and GitHub



\## 6. Implementation Progress



| Task | Status |

|---|---|

| Install Splunk Enterprise | Completed |

| Configure Windows log collection | Completed |

| Create Splunk indexes | Completed |

| Configure Splunk receiving port | Completed |

| Set up GitHub repository | Completed |

| Configure Kali Linux log forwarding | Planned |

| Configure HTTP Event Collector | Planned |

| Integrate AlienVault OTX | Planned |

| Integrate VirusTotal | Planned |

| Create SOC dashboards | Planned |

| Develop SPL detection rules | Planned |

| Perform incident investigations | Planned |



\## 7. Project Objectives



1\. Centralize logs from Windows and Kali Linux.

2\. Monitor authentication and system activity.

3\. Identify suspicious events through SPL searches.

4\. Integrate threat intelligence feeds.

5\. Enrich suspicious IP addresses, domains, and file hashes.

6\. Develop security dashboards and detection rules.

7\. Practice SOC investigation and incident response workflows.



\## 8. Security Considerations



\- API keys and authentication credentials must never be committed to GitHub.

\- Sensitive configuration files should be excluded using `.gitignore`.

\- Use environment variables for API credentials.

\- Sanitize screenshots before publishing them.

\- Keep the lab isolated and use authorized testing environments.



\## 9. Disclaimer



This project is developed for educational purposes and hands-on cybersecurity learning. All security testing is performed in authorized lab environments.



\## 10. Project Repository



GitHub: https://github.com/wyshnav/splunk-soc-home-lab




\# Splunk SOC Home Lab



\## 1. Project Overview



A hands-on Security Operations Center (SOC) home lab built using Splunk Enterprise, Windows 11 and Kali Linux.



The project focuses on centralized log collection, threat intelligence integration, security monitoring and incident investigation.



\## 2. Lab Architecture



\- \*\*Windows 11:\*\* Host machine running Splunk Enterprise.

\- \*\*Kali Linux:\*\* Virtual machine running in Oracle VirtualBox.

\- \*\*VirtualBox Networking:\*\* Bridged Adapter.

\- \*\*Splunk Receiving Port:\*\* TCP 9997.

\- \*\*Splunk HEC:\*\* HTTP Event Collector on TCP 8088.



\## 3. Data Sources



\- Windows Security, System and Application Event Logs.

\- Kali Linux authentication and system logs.

\- AlienVault OTX threat intelligence.

\- VirusTotal IOC reputation information.



\## 4. Splunk Indexes



| Index | Purpose |

|---|---|

| windows\_logs | Windows Event Logs |

| kali\_logs | Kali Linux logs |

| threat\_intel | AlienVault OTX and VirusTotal data |



\## 5. Technologies Used



\- Splunk Enterprise

\- Splunk Universal Forwarder

\- Splunk HTTP Event Collector (HEC)

\- Windows 11

\- Kali Linux

\- Python

\- REST APIs

\- AlienVault OTX API

\- VirusTotal API

\- SPL (Search Processing Language)

\- Git and GitHub



\## 6. Implementation Progress



\### Completed



\- Installed Splunk Enterprise on Windows 11.

\- Configured Splunk receiving port 9997.

\- Created Windows and Kali indexes.

\- Configured Windows Event Log collection.

\- Successfully verified Windows logs in Splunk.

\- Configured Git local repository.



\### In Progress



\- HEC configuration and testing.

\- GitHub repository setup and documentation.



\### Planned



\- Configure Kali Linux log forwarding using Universal Forwarder.

\- Enable HEC on port 8088.

\- Integrate AlienVault OTX API.

\- Integrate VirusTotal API for IOC enrichment.

\- Develop SPL detection queries.

\- Perform security event simulations and investigations.

\- Build SOC monitoring dashboards.



\## 7. Project Objectives



\- Centralize Windows and Linux security logs.

\- Integrate external threat intelligence sources.

\- Enrich indicators of compromise (IOCs).

\- Investigate security events using SPL.

\- Develop security monitoring dashboards.

\- Document configurations, detections and investigations.



\## 8. Security Considerations



\- Protect API keys and HEC tokens.

\- Never commit credentials or sensitive configuration files to GitHub.

\- Restrict network access to Splunk receiving ports.

\- Perform security testing only in authorized environments.



\## 9. Disclaimer



This project is an educational SOC home lab designed for learning SIEM administration, threat intelligence integration and security monitoring.


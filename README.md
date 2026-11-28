# Yosef Moshe — Systems, Network & Security Engineering Portfolio

**Live Site:** [yms689.github.io/Yosef_Moshe_Portfolio](https://yms689.github.io/Yosef_Moshe_Portfolio/)  
**Personal Portal:** [yosefmoshe.com](https://yosefmoshe.com)

---

## About Me

I am an Infrastructure, Network, and Security Engineer with 7+ years of experience supporting and securing multi-site enterprise environments. My background spans:

- **IT & Systems Engineering:** Administering hybrid Windows, macOS, and Ubuntu fleets, Active Directory, Group Policy, Okta/SSO, and endpoint management across 60 to 6,000-user organizations.
- **Enterprise Networking:** Configuring and troubleshooting FortiGate and Cisco firewalls, switches, VLAN segmentation, and site-to-site routing (**Cisco CCNA**).
- **SOC & Detection Engineering:** Operating as a Tier 2 SOC Analyst in a 24/7 environment across 75 client organizations—investigating alerts and tuning Splunk, QRadar, CrowdStrike Falcon, and Wazuh SIEM.

**Certifications:** Cisco CCNA • CompTIA Linux+ • Google Cloud Cybersecurity Professional • AWS Solutions Architect Associate (in progress)

---

## Home Lab Architecture (`pitaworld.pita`)

To keep my engineering and detection skills sharp outside of production environments, I maintain a virtualized enterprise lab in **VirtualBox** featuring segmented subnets, identity services, vulnerable web applications, and automated SIEM response:

| Host / Node | Role | Stack & Configuration |
| :--- | :--- | :--- |
| **`pitasense`** | Perimeter Firewall & Router | pfSense, segmented VLANs/DMZ, BSD `filterlog` syslog forwarding, `pfctl` dynamic block tables |
| **`dcpita`** | Identity & Directory Services | Linux-based Samba Active Directory Domain Controller (`pitaworld.pita`), DNS, Kerberos |
| **`dbpita`** | Application & Database Server | Domain-joined Ubuntu Server hosting a Dockerized web portal & SQL backend (`itportal-lab`) with intentional SQLi flaws |
| **`pitawazuh`** | SIEM & Log Management | Wazuh Manager & Dashboard, custom `OS_Regex` decoders, custom XML detection rules, CDB hash lists |
| **`pitakli`** | Adversary Simulation | Kali Linux used to validate firewall rules, brute-force detections, and SQL injection telemetry |
| **Host Workstation** | Automation & Local Inference | Python triage daemon (`soc_ai_agent.py`), AbuseIPDB API integration, local Ollama LLM API |

---

## Featured Lab Projects

### 1. Dockerized Web/SQL Server & Custom SQL Injection Detection (`dbpita`)
- Joined an Ubuntu Docker host (`dbpita`) to the `pitaworld.pita` Active Directory domain and deployed a web application backed by a SQL database (`itportal-lab`).
- Forwarded container/web access logs via the Wazuh Agent and wrote custom XML rules (mapped to **MITRE ATT&CK T1190**) to detect `UNION SELECT`, boolean (`OR 1=1`), and time-based (`SLEEP`) SQL injection attempts.
- Routed triggered SQLi alerts into the automated triage script to extract the exact malicious query and source IP.

### 2. pfSense Syslog Parsing & Automated AbuseIPDB Blocking
- Engineered custom parent/child Wazuh decoders to parse pfSense BSD `filterlog` events and resolve RFC-5424 syslog header formatting issues.
- Built stateful 60-second correlation rules and a Python script that queries the **AbuseIPDB API**, compiles confirmed malicious IPs (`>20%` confidence) into binary `.cdb` lists, and blocks repeat scanners at the perimeter.

### 3. On-Premises Alert Triage & Containment Daemon
- Built a Python daemon (`soc_ai_agent.py`) that tails high-severity Wazuh alerts (`alerts.json`) and sends them to a locally hosted **Ollama** instance so sensitive internal telemetry stays off third-party cloud APIs.
- Enforces strict infrastructure whitelists before executing passwordless Ed25519 SSH commands to update pfSense block tables, while feeding structured incident summaries back into Wazuh under custom Rule `100600`.

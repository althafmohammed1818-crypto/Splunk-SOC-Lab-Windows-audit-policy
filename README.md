# Splunk-SOC-Lab-Windows-audit-policy
Hands-on SOC lab integrating Splunk Enterprise with Windows audit policies to detect brute-force attacks, port scans, privilege escalation, and firewall activity.


## 📌 Project Overview
This lab demonstrates how to integrate **Splunk Enterprise (Kali Linux)** with a **Splunk Universal Forwarder (Windows)** to centralize log collection and build SOC detection dashboards.  
It simulates real-world attack scenarios (brute-force, port scans, privilege escalation) and shows how Splunk can detect them.

---

## ⚙️ Steps Followed
1. Installed Splunk Enterprise on Kali Linux (indexer/search head).
2. Installed Splunk Universal Forwarder on Windows VM.
3. Configured `inputs.conf` to collect Security, System, and Application logs.
4. Verified forwarding with `outputs.conf` → Kali Splunk indexer (port 9997).
5. Enabled **Advanced Audit Policy**:
   - Audit Filtering Platform Connection (Failure/Success)
   - Audit Filtering Platform Packet Drop (Failure)
   - Audit Filtering Platform Policy Change
6. Ran SPL queries to detect key events:
   - **4625** → Failed logon attempts
   - **4672** → Privilege escalation
   - **5152/5157** → Firewall packet drops (Nmap scan detection)
   - **7045** → Service installation (persistence attempts)

---

## 🔐 Skills Gained
- SIEM log ingestion & forwarding
- Advanced Audit Policy configuration
- Event analysis & correlation
- SOC detection workflows
- Dashboard design & incident reporting

---

## 🌍 Real-World Relevance
- **Threat Detection:** Identifies brute-force attacks, port scans, and privilege escalation attempts.
- **Incident Response:** Provides dashboards for SOC teams to investigate suspicious activity quickly.
- **Compliance:** Demonstrates log collection and monitoring required by standards like PCI-DSS, HIPAA.
- **Operational Security:** Enhances visibility into Windows firewall events and reconnaissance attempts.

---

## 📊 Dashboards
- **SSH Brute-Force Detection**
- **Firewall Packet Drop (Nmap Scan Detection)**
- **Privilege Escalation Events**
- **Service Installation (Persistence)**

Screenshots are available in the `screenshots/` folder.
![image alt](https://github.com/althafmohammed1818-crypto/Splunk-SOC-Lab-Windows-audit-policy/blob/f86b7ef0fc12f27b6be90a02a59593c4dd437d3c/Screenshot%202026-04-03%20124543.png)
![image alt](https://github.com/althafmohammed1818-crypto/Splunk-SOC-Lab-Windows-audit-policy/blob/f86b7ef0fc12f27b6be90a02a59593c4dd437d3c/Screenshot%202026-04-03%20221319.png)   
  ![image alt](https://github.com/althafmohammed1818-crypto/Splunk-SOC-Lab-Windows-audit-policy/blob/f86b7ef0fc12f27b6be90a02a59593c4dd437d3c/Screenshot%202026-04-03%20221553.png)    
  ![image alt](https://github.com/althafmohammed1818-crypto/Splunk-SOC-Lab-Windows-audit-policy/blob/f86b7ef0fc12f27b6be90a02a59593c4dd437d3c/Screenshot%202026-04-03%20221703.png)
  ![image alt](https://github.com/althafmohammed1818-crypto/Splunk-SOC-Lab-Windows-audit-policy/blob/f86b7ef0fc12f27b6be90a02a59593c4dd437d3c/Screenshot%202026-04-05%20010653%20-%20Copy.png) 
   ![image alt](https://github.com/althafmohammed1818-crypto/Splunk-SOC-Lab-Windows-audit-policy/blob/f86b7ef0fc12f27b6be90a02a59593c4dd437d3c/Screenshot%202026-04-05%20010928%20-%20Copy.png) 
   ![image alt](https://github.com/althafmohammed1818-crypto/Splunk-SOC-Lab-Windows-audit-policy/blob/f86b7ef0fc12f27b6be90a02a59593c4dd437d3c/Screenshot%202026-04-05%20011034.png)
    ![image alt](https://github.com/althafmohammed1818-crypto/Splunk-SOC-Lab-Windows-audit-policy/blob/f86b7ef0fc12f27b6be90a02a59593c4dd437d3c/Screenshot%202026-04-05%20011052.png) 
     ![image alt](https://github.com/althafmohammed1818-crypto/Splunk-SOC-Lab-Windows-audit-policy/blob/f86b7ef0fc12f27b6be90a02a59593c4dd437d3c/Screenshot%202026-04-05%20083823.png)
     ![image alt](https://github.com/althafmohammed1818-crypto/Splunk-SOC-Lab-Windows-audit-policy/blob/f86b7ef0fc12f27b6be90a02a59593c4dd437d3c/Screenshot%202026-04-05%20083940.png)
      ![image alt](https://github.com/althafmohammed1818-crypto/Splunk-SOC-Lab-Windows-audit-policy/blob/f86b7ef0fc12f27b6be90a02a59593c4dd437d3c/Screenshot%202026-04-05%20084011%20-%20Copy%20(2).png) 
      ![image alt](https://github.com/althafmohammed1818-crypto/Splunk-SOC-Lab-Windows-audit-policy/blob/f86b7ef0fc12f27b6be90a02a59593c4dd437d3c/Screenshot%202026-04-05%20084011.png)
   
 
---
## 🌍 Why This Lab Helps in Real Scenarios

This Splunk SOC lab is not just a technical exercise — it mirrors how real Security Operations Centers (SOCs) detect and respond to threats:

- **Reconnaissance Detection:** By enabling Advanced Audit Policy and monitoring Filtering Platform Packet Drop events, the lab detects port scans (e.g., Nmap). In real networks, this helps identify attackers probing for open services before exploitation.

- **Brute-Force Protection:** Failed logon events (4625) highlight brute-force attempts. SOC analysts use these dashboards to spot compromised accounts or credential stuffing attacks.

- **Privilege Escalation Monitoring:** Event ID 4672 shows when elevated privileges are granted. Detecting unusual privilege escalation is critical to stopping insider threats or lateral movement.

- **Persistence Attempts:** Service installation events (7045) reveal when malware or attackers try to establish persistence. In enterprise environments, this is a key indicator of compromise.

- **Firewall Visibility:** Packet drop events (5152/5157) provide insight into blocked traffic. This helps correlate firewall activity with suspicious scans or intrusion attempts.

---

### 📊 Real-World Value
- **Threat Detection:** Simulates how SOC teams identify brute-force, port scans, and privilege escalation in production environments.
- **Incident Response:** Dashboards provide actionable visibility, reducing mean time to respond (MTTR).
- **Compliance & Auditing:** Demonstrates log collection and monitoring required by standards like PCI-DSS, HIPAA, and ISO 27001.
- **Skill Development:** Builds hands-on expertise in SIEM workflows, log forwarding, and detection engineering — directly applicable to SOC Analyst L1 roles.

---

---

## 🏷️ Tags
#Splunk #CyberSecurity #SOC #SIEM #EthicalHacking #IncidentResponse #PortfolioBuilding

# Karmix Tech Cybersecurity Internship

**Intern:** Amina Sheikh  
**Program:** Karmix Tech Cybersecurity Internship  
**Duration:** 2026  

---

## Project 1 — Network Vulnerability Assessment & Penetration Testing

📁 [Project1_NetworkVulnerabilityAssessment](./Project1_NetworkVulnerabilityAssessment/)

**Objective:** Comprehensive security audit on Metasploitable 2 to identify and exploit critical vulnerabilities in legacy network services.

**Environment:**
- Attacker: Kali Linux 2026.1 (192.168.56.102)
- Target: Metasploitable 2 (192.168.56.101)
- Network: Isolated VirtualBox Host-Only

**Tools Used:** Nmap · Metasploit Framework · Wireshark · Kali Linux

**Vulnerabilities Found:**

| Vulnerability | CVE | CVSS | Severity |
|---|---|---|---|
| vsftpd 2.3.4 Backdoor — Root Shell | CVE-2011-2523 | 10.0 | 🔴 Critical |
| Telnet Plaintext Credentials | — | 9.8 | 🔴 Critical |
| NFS Root Export Wildcard | — | 9.1 | 🔴 Critical |
| FTP Anonymous Login | — | 7.5 | 🟠 High |

📄 [View Full VAPT Report](./Project1_NetworkVulnerabilityAssessment/VAPT_Report_Amina_Sheikh.pdf)

---
## Project 2 — Malware Analysis & Sandbox Setup

**Objective:** Build an isolated malware analysis sandbox and perform 
static analysis on a test sample to identify file behavior and indicators.

**Sample Analyzed:** eicar.com (EICAR Standard Antivirus Test File)

**Tools:** file, strings, md5sum, sha256sum, VirusTotal

**Key Result:** Confirmed via VirusTotal — 59/62 antivirus engines detected 
the sample as the known EICAR test standard.

📄 [View Full Report](./Project2_MalwareAnalysis/Malware_Analysis_Report_Amina.pdf)

## Project 3 — Vulnerability Assessment of Legacy Services

📁 [Project3_LegacyServicesAssessment](./Project3_LegacyServicesAssessment/)

**Objective:** Conduct a full vulnerability scan and assessment of legacy protocols — FTP, Telnet, and NFS — on Metasploitable 2.

**Environment:**
- Attacker: Kali Linux 2026.1 (192.168.56.102)
- Target: Metasploitable 2 (192.168.56.101)
- Network: Isolated VirtualBox Host-Only

**Tools Used:** Nmap · FTP Client · Telnet Client · showmount

**Vulnerabilities Found:**

| Vulnerability | CVE | CVSS | Severity |
|---|---|---|---|
| Telnet Plaintext Credential Transmission | — | 9.8 | 🔴 Critical |
| NFS Root Filesystem Exported to All Hosts | — | 9.1 | 🔴 Critical |
| FTP Anonymous Login Allowed | — | 7.5 | 🟠 High |

📄 [View Full Assessment Report](./Project3_LegacyServicesAssessment/Project3_LegacyServices_Report_Amina.pdf)

---

## Tools & Technologies
Kali Linux · Nmap · Metasploit · Wireshark · VirtualBox

## Contact
LinkedIn: [Amina Sheikh](https://www.linkedin.com/in/amina-sheikh-3ab0362b8/)

---

*Karmix Tech Internship Program · #KarmixTech*

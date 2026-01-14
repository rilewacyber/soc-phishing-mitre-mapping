# SOC Project 1  
## Mapping a Real Phishing Attack to the MITRE ATT&CK Framework

**Author:** Moshood Mariam Omoshalewa (Rilewa)

---

## Project Overview

Phishing remains one of the most common initial access techniques used by attackers across organizations. Beyond simply identifying a phishing email, security teams must understand how the attack works, what the attacker’s intent is, and how to communicate this clearly for detection and response.

This project analyzes a phishing email scenario and maps each attacker action to the appropriate MITRE ATT&CK tactics and techniques, using a structured SOC-style approach.

> **This project focuses on analysis, documentation, and MITRE ATT&CK mapping rather than live tool execution.**

---

## Full Report (PDF)

A complete PDF version of this project, including screenshots of the phishing email, email headers, and detailed analysis, is available here:

- [Download the full PDF report](SOC%20PROJECT%201%20-%20MITRE%20Mapping.pdf)

---

## Project Objective

The objective of this project is to analyze a phishing email attack and map each attacker action to the relevant MITRE ATT&CK tactics and techniques.

This project demonstrates how a SOC analyst would:
- Break down a phishing attack step by step  
- Identify attacker intent at each stage  
- Translate the attack flow into standardized MITRE ATT&CK terminology  
- Explain potential organizational impact if the attack succeeds  

No real phishing emails or live infrastructure were used. All artifacts are simulated for educational and portfolio purposes.

---

## Phishing Scenario Summary

In this scenario, an employee at `company.com` receives an email impersonating the Microsoft Security Team. The email uses urgency and fear, warning the recipient that their account will be suspended within 24 hours if immediate action is not taken.

The email contains:
- A spoofed sender domain  
- A malicious verification link  
- A secondary malicious “Help Center” link  
- Generic greeting language  

If the victim clicks the link, they would be redirected to a fake login page designed to harvest credentials. Stolen credentials could then be transmitted to the attacker and potentially used for unauthorized access and data exfiltration.

---

## Phishing Email Analysis

The phishing email was analyzed visually and contextually to identify common red flags, including:

1. Fake sender domain using character substitution  
2. Sense of urgency and fear (24-hour ultimatum, account suspension)  
3. Suspicious verification and help center links  
4. Generic greeting (“Dear User”)  
5. Clear credential harvesting intent  

Screenshots of the email header, body, and footer are included in the PDF report.

---

## Email Header Overview

A mock email header was created to demonstrate how SOC analysts assess email legitimacy using header information.

The header includes:
- Display name and sender address impersonating Microsoft  
- Suspicious return-path domain  
- Unknown sending mail server  
- Failed SPF, DKIM, and DMARC authentication results  

All IP addresses and domains are simulated and do not belong to real systems.

---

## Attack Flow Breakdown

The attack flow follows a common phishing lifecycle:

1. Attacker sends a spoofed Microsoft security email  
2. Victim clicks the malicious verification link  
3. Victim is redirected to a fake login page  
4. Credentials are harvested  
5. Stolen credentials are transmitted to the attacker  
6. Credentials may be used for unauthorized access and data exfiltration  

This breakdown forms the basis for MITRE ATT&CK mapping.

---

## MITRE ATT&CK Mapping

Each stage of the phishing attack is mapped to the appropriate MITRE ATT&CK tactic and technique, including:

- Initial Access via spearphishing link  
- Execution through user interaction  
- Credential Access via credential harvesting  
- Command and Control through data transmission  
- Potential Exfiltration using stolen credentials  

The mapping demonstrates how SOC analysts standardize attack reporting and improve detection and response alignment.

---

## Potential Impact to the Organization

If the attack is successful, potential impacts include:

- Account takeover and employee impersonation  
- Exposure of sensitive organizational data  
- Unauthorized access to internal systems  
- Increased risk of ransomware or further lateral movement  
- Business disruption and possible downtime  
- Reputational damage and loss of customer trust  

These risks highlight why phishing remains a critical threat in enterprise environments.

---

## Detection Opportunities

A SOC analyst could detect or investigate similar phishing attacks through:

- User-reported suspicious emails  
- Email security alerts  
- SIEM correlation of authentication failures and unusual login activity  
- Email header analysis and domain reputation checks  

---

## Mitigation and Prevention

Recommended mitigation strategies include:

- Regular phishing awareness training for employees  
- Simulated phishing exercises to test user readiness  
- Multi-factor authentication to reduce credential abuse  
- Email filtering and anti-phishing protections  
- Domain monitoring to detect spoofed lookalike domains  

---

## Disclaimer

This project is for educational and portfolio purposes only.  
All emails, domains, headers, and attack scenarios are simulated and do not represent real attacks or real organizations.

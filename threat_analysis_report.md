# Threat Analysis Report
**Fictional Bank:** FirstBank Nigeria Plc  
**Date:** 7 June 2026  
**Author:** Davinson Ezejesi  
**Classification:** Practice — Confidential  

---

### Section 1: Threat Actors
Financial institutions in Nigeria, particularly prominent entities like FirstBank Nigeria Plc, are primary targets for a diverse range of threat actors seeking illicit financial gain. Local opportunistic fraudsters frequently deploy low-sophistication social engineering schemes to exploit vulnerabilities in customer-facing portals and staff workflows. Simultaneously, highly organized Business Email Compromise (BEC) groups target accounting and finance personnel with spear-phishing campaigns designed to initiate fraudulent fund transfers. Advanced persistent threat (APT) groups and nation-state actors also pose a sophisticated risk, seeking long-term network access for strategic espionage or wholesale financial disruption.

### Section 2: Attack Chain
The attack chain begins with a targeted spear-phishing email sent to a bank employee, crafted to look like an urgent administrative or financial document. Upon the recipient clicking the malicious link or executing a hidden attachment, an information-stealing malware strain such as AgentTesla is silently installed on the workstation. Once active, the malware functions as a keylogger and credential harvester, harvesting stored credentials from web browsers, email clients, and system memory. These compromised credentials are exfiltrated to the attacker's command-and-control (C2) server over standard web protocols. Armed with these legitimate credentials, the threat actors gain unauthorized access to the bank's internal network, allowing them to laterally move and exfiltrate sensitive customer databases.

### Section 3: CIA Triad Impact
A breach of Confidentiality occurs when unauthorized actors successfully exfiltrate sensitive customer data, including personally identifiable information (PII), bank account details, and transaction histories. The impact on Integrity involves the unauthorized modification of customer data, such as altering account balances, tampering with transaction logs, or fabricating authorization credentials. Lastly, Availability is severely degraded when critical systems must be taken offline or web portals are temporarily shut down to perform incident response, system repair, and forensic investigation.

### Section 4: Three Controls
* **Confidentiality — Separation of Duties (NIST SP 800-53: AC-5 / ISO 27001: A.6.1.2):** Implement strict Segregation of Duties to ensure that no single employee has control over all phases of a financial transaction or system administrative process, preventing a single compromised account from executing unauthorized exfiltrations or fraudulent transactions.
* **Integrity — Security Awareness Training (NIST SP 800-53: AT-2 / ISO 27001: A.7.2.2):** Establish regular, mandatory security awareness training for all staff members to recognize spear-phishing tactics and social engineering indicators, thereby preventing the initial execution of info-stealing malware like AgentTesla.
* **Availability — Flaw Remediation (NIST SP 800-53: SI-2 / ISO 27001: A.12.6.1):** Enforce policy-driven patch management and system updates across all operating systems and web servers to remediate known software vulnerabilities before they can be exploited to disrupt operations or force downtime.
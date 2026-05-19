# Security Risk Assessment – Network Hardening Scenario

## 1. Overview

This repository contains a short, structured security risk assessment for a social media platform that experienced a data breach due to weak network and access controls. The focus is on applying network hardening measures in a way that reflects how GRC and IT risk teams document and treat security issues.  

The scenario is based on a lab from the Google Cybersecurity Certificate, but the analysis is written in a professional, reusable format for real‑world environments. [web:16][web:14]  

---

## 2. Scenario

A social media company stores customers’ personal information (names, addresses, and other identifiers). The organization recently suffered a data breach that exposed this information. A simple post‑incident review identified four key vulnerabilities: [web:16]  

1. Employees share passwords.  
2. The database administrator password is still set to the default value.  
3. Firewalls do not filter inbound and outbound network traffic.  
4. Multifactor authentication (MFA) is not used for user or admin accounts.  

If these weaknesses are not addressed, the organization remains at high risk of another data breach and further unauthorized access to customer data. [web:16]  

---

## 3. Goal of the assessment

This assessment aims to:

- Document the main vulnerabilities affecting confidentiality and access control.  
- Provide a simple inherent risk view for each vulnerability.  
- Recommend a small set of network hardening controls.  
- Explain why these controls are effective and how often they should be applied. [web:16]  

The structure mirrors a lightweight risk assessment used in GRC and IT risk functions: vulnerability → risk → control → residual risk.

---

## 4. Identified vulnerabilities

| ID  | Vulnerability                                                              | Affected asset / system                  | Primary risk type                      |
|-----|----------------------------------------------------------------------------|------------------------------------------|----------------------------------------|
| V1  | Employees share passwords                                                  | Internal user accounts                   | Account compromise / insider misuse    |
| V2  | Database administrator password remains set to the default                 | Customer database                        | Unauthorized access to sensitive data  |
| V3  | Firewalls lack rules to filter inbound and outbound network traffic        | Network perimeter / internal services    | Service exposure / external intrusion  |
| V4  | Multifactor authentication (MFA) is not enabled                            | Administrative and sensitive user accounts | Compromise of privileged accounts   |

---

## 5. Selected network hardening controls

To keep the response focused and realistic, three complementary hardening controls were selected:

1. **Credential management and password policy**  
   - Unique accounts for each employee (no shared credentials).  
   - Strong password complexity and length requirements.  
   - Prohibition of password sharing.  
   - Mandatory periodic password rotation.  
   - Immediate replacement of default passwords on all systems, especially the customer database.  

2. **Firewall configuration and network hardening (port/traffic filtering)**  
   - Define and enforce firewall rules for inbound and outbound traffic.  
   - Close unnecessary ports and services.  
   - Restrict access to the database to authorized application servers and management networks only.  
   - Apply the principle of least privilege to network communication paths.  

3. **Multifactor authentication (MFA)**  
   - Enable MFA for administrative accounts and accounts with access to sensitive data.  
   - Require at least two independent factors (e.g., password plus authenticator app or hardware token).  

These measures are consistent with the network hardening topics covered in the Google Cybersecurity program, such as port filtering, access control, and strong authentication. [web:16][web:14]  

---

## 6. Why these controls are effective (and how often to apply them)

### 6.1 Credential management and password policy

**Effectiveness**  
Removing shared credentials and enforcing a strong password policy makes it harder for attackers to guess or reuse passwords and greatly improves accountability. Actions are tied to individual users through logs, which is critical for incident investigation and compliance. Replacing default passwords closes a very common and trivial path to administrative access.  

**Frequency**  
- Enforcement: continuous.  
- Password rotation: every 60–90 days (or per policy).  
- Account and credential audits: at least quarterly, plus ad‑hoc reviews after incidents or role changes.  

---

### 6.2 Firewall configuration and network hardening

**Effectiveness**  
Proper firewall rules and port/traffic filtering reduce the attack surface by limiting which services are reachable from untrusted networks. Closing unused ports and tightly controlling which systems can reach the database or internal services makes remote exploitation and lateral movement significantly more difficult.  

**Frequency**  
- Enforcement: continuous.  
- Rule/configuration review: at least monthly and after major network or application changes.  
- Log review and monitoring: daily or weekly, depending on the risk profile and available resources.  

---

### 6.3 Multifactor authentication (MFA)

**Effectiveness**  
MFA adds a strong second factor to the login process. Even if a password is compromised (through phishing, credential reuse, or brute force), an attacker still needs the additional factor to access the account. This is particularly important for privileged accounts that can access or modify sensitive customer data or change security settings.  

**Frequency**  
- Rollout: one‑time implementation for administrative and high‑risk accounts.  
- Enforcement: continuous.  
- Coverage review: at least quarterly to ensure all relevant accounts are included.  

---

## 7. Risk reduction summary

Combining these three controls reduces the likelihood of both credential‑based and network‑based attacks:  

- **Credential management + MFA** address the identity and access side of the breach.  
- **Firewall hardening** addresses network exposure and limits which systems can reach critical assets.  

The impact of a potential incident remains high due to the sensitivity of the customer data, but the overall risk level is reduced because the easiest attack paths are removed or significantly strengthened. This reflects common principles such as least privilege and defense‑in‑depth and can be mapped to controls in frameworks like ISO/IEC 27001 and the NIST Cybersecurity Framework.  

---

## 8. Relation to the Google Cybersecurity Certificate

This project takes a course activity on network hardening and turns it into a structured security risk assessment that can fit into a real GRC / IT risk workflow. [web:16][web:14]  

It demonstrates:  

- The ability to read a scenario, identify concrete vulnerabilities, and express them in risk language.  
- The ability to propose practical controls and explain their effectiveness and frequency.  
- How to document this in a format that can be extended to other environments (e.g., fintech, payments, or cloud workloads).

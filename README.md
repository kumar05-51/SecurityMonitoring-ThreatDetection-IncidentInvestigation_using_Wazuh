# Security Monitoring, Threat Detection & Incident Investigation using Wazuh

## 📌 Project Overview

This project is a hands-on **Security Operations Center (SOC) monitoring lab** implemented using **Wazuh**. The objective was to build a centralized security monitoring environment capable of collecting security events, detecting suspicious activity, monitoring endpoint security, identifying vulnerabilities, and supporting alert triage and incident investigation.

The project demonstrates a practical SOC workflow:

**Data Collection → Monitoring → Detection → Alert Triage → Investigation → Response → Reporting**

Wazuh was used as the central security monitoring platform to provide visibility into security events from monitored endpoints.

---

## 🎯 Project Objectives

* Implement centralized security monitoring using Wazuh.
* Monitor Windows and Linux endpoints.
* Collect and analyze security-related logs.
* Detect repeated failed authentication attempts.
* Monitor suspicious system activity.
* Detect unauthorized or unexpected file changes.
* Identify vulnerabilities affecting monitored systems.
* Identify security configuration weaknesses.
* Perform alert triage and prioritize security events.
* Investigate security alerts using available event information.
* Document findings and recommend remediation actions.

---

## 🏗️ Project Architecture

```text
                         ┌──────────────────────┐
                         │     SOC Analyst      │
                         │ Monitoring / Triage  │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │   Wazuh Dashboard   │
                         │ Visualization / SIEM │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │    Wazuh Server      │
                         │ Detection & Analysis │
                         └──────────┬───────────┘
                                    │
                    ┌───────────────┴───────────────┐
                    │                               │
                    ▼                               ▼
          ┌──────────────────┐            ┌──────────────────┐
          │ Windows Endpoint │            │ Linux Endpoint   │
          │ Security Events  │            │ System / Auth    │
          │ System Logs      │            │ Logs             │
          └──────────────────┘            └──────────────────┘
```

### Event Flow

```text
Endpoint
   ↓
Log / Security Event
   ↓
Wazuh Agent
   ↓
Wazuh Server
   ↓
Detection Engine
   ↓
Security Alert
   ↓
SOC Analyst
   ↓
Triage
   ↓
Investigation
   ↓
Response / Remediation
   ↓
Incident Documentation
```

---

## 🛠️ Tools & Technologies

| Category                   | Technology                      |
| -------------------------- | ------------------------------- |
| Security Monitoring / SIEM | Wazuh                           |
| Operating Systems          | Windows, Linux                  |
| Endpoint Monitoring        | Wazuh Agent                     |
| Log Analysis               | Windows/Linux Security Logs     |
| Endpoint Telemetry         | Sysmon                          |
| Virtualization             | VirtualBox                      |
| Security Analysis          | Alert Triage & Log Analysis     |
| Vulnerability Monitoring   | Wazuh Vulnerability Detection   |
| File Monitoring            | Wazuh File Integrity Monitoring |

---

# 🔍 SOC Use Cases

## 1. Brute-Force Detection

### Objective

Identify repeated failed authentication attempts that may indicate password-guessing or brute-force activity.

### Investigation

The generated authentication events were reviewed to identify:

* Affected endpoint
* Username
* Source information
* Timestamp
* Number of failed attempts
* Alert severity
* Related events

### Analyst Outcome

The activity was assessed to determine whether the authentication failures represented normal user behavior or potentially suspicious login activity.

---

## 2. Suspicious Activity Detection

### Objective

Identify unusual or potentially harmful activity occurring on monitored systems.

### Investigation

The generated alerts were reviewed to understand:

* Event type
* Affected endpoint
* Timestamp
* User or process information
* Related security events
* Alert severity

The available evidence was analyzed to determine whether further investigation was required.

---

## 3. File Integrity Monitoring

### Objective

Detect unexpected or unauthorized changes to important files.

### Investigation

File integrity alerts were reviewed to identify:

* Modified file
* Type of change
* Timestamp
* Associated user/process information
* Affected endpoint

### Analyst Conclusion

The investigation demonstrated that Wazuh can provide visibility into file changes and help analysts determine whether modifications are expected or potentially unauthorized.

---

## 4. Account Monitoring

### Objective

Monitor authentication and account-related activity for potentially suspicious behavior.

### Investigation

The analyst reviewed authentication events and account activity to identify unusual login behavior and determine whether the activity required further investigation.

---

## 5. Web Server Monitoring

### Objective

Monitor relevant web server and application security events.

### Investigation

Events were reviewed to identify:

* Affected web service
* Source information
* Timestamp
* Event details
* Potentially suspicious activity

### Analyst Conclusion

The investigation demonstrated how centralized web server monitoring can provide SOC analysts with visibility into unusual application and web-service activity.

---

## 6. Vulnerability Monitoring

### Objective

Identify known vulnerabilities affecting monitored systems and software.

### Investigation

Vulnerability findings were reviewed based on:

* Affected system
* Software/package
* Vulnerability information
* Severity
* Recommended remediation

### Remediation

Recommended actions may include:

* Applying security updates
* Patching vulnerable software
* Updating outdated packages
* Improving security configurations
* Rechecking the system after remediation

---

## 7. Security Configuration Monitoring

### Objective

Identify security configuration weaknesses that may increase the risk of compromise.

### Investigation

Configuration findings were reviewed to understand:

* Affected system
* Configuration issue
* Potential security impact
* Recommended hardening action

### Analyst Conclusion

The findings were assessed and appropriate configuration improvements were recommended to strengthen endpoint security.

---

# 🚨 Alert Triage Process

The project follows a structured SOC alert-triage workflow:

```text
             Alert Generated
                    ↓
             Alert Validation
                    ↓
          Identify Affected Host
                    ↓
             Analyze Event
                    ↓
           Assess Severity
                    ↓
          Check Related Events
                    ↓
        False Positive / Suspicious
             ↙              ↘
       False Positive       Suspicious
             ↓                 ↓
        Close Alert       Investigate
                               ↓
                         Recommend Action
                               ↓
                          Document Case
```

### Triage Checklist

| Investigation Area | Questions                                  |
| ------------------ | ------------------------------------------ |
| Alert              | What triggered the alert?                  |
| Host               | Which endpoint generated it?               |
| User               | Which account was involved?                |
| Source             | Where did the activity originate?          |
| Time               | When did it occur?                         |
| Severity           | How serious is the activity?               |
| Context            | Are there related events?                  |
| Classification     | Legitimate, false positive, or suspicious? |
| Action             | Does the alert require escalation?         |

---

# 🔎 Incident Investigation Methodology

For significant alerts, the following process was followed:

### 1. Identify

Determine the affected endpoint and alert type.

### 2. Validate

Review the Wazuh alert and supporting event information.

### 3. Analyze

Examine timestamps, users, source information, processes, and related events.

### 4. Assess

Determine the potential impact and severity.

### 5. Investigate

Correlate available evidence to understand what happened.

### 6. Respond

Recommend appropriate containment, remediation, or monitoring actions.

### 7. Document

Record the findings, evidence, and recommended actions.

---

# 📊 Results & Outcomes

The project provided practical experience with:

* Centralized security monitoring
* Endpoint monitoring
* Security event analysis
* SIEM-based alert monitoring
* Alert triage
* Incident investigation
* File Integrity Monitoring
* Vulnerability monitoring
* Security configuration monitoring
* Authentication monitoring
* Security documentation

The implementation demonstrates how Wazuh can provide centralized visibility, support faster identification of suspicious activity, and help SOC analysts investigate security events.

### Project Results

| Metric                         | Result |
| ------------------------------ | -----: |
| Endpoints monitored            |  **2** |
| SOC use cases tested           |  **6** |
| Alerts investigated            | **15** |
| Vulnerabilities identified     |  **4** |
| File changes detected          |  **2** |
| Authentication events analyzed |  **4** |

---

# 📸 Project Evidence

The following screenshots demonstrate the implementation and investigation activities:

1. Wazuh Dashboard
2. Wazuh Agent Status
3. Windows Security Events
4. Failed Login Alert
5. Suspicious Activity Alert
6. File Integrity Monitoring Alert
7. Vulnerability Detection
8. Security Configuration Findings
9. Alert Investigation
10. Security Monitoring Dashboard

Screenshots are available in the `screenshots/` directory.

---

# 🧠 Skills Demonstrated

## Cybersecurity

* Security Monitoring
* Threat Detection
* Alert Triage
* Incident Investigation
* Vulnerability Monitoring
* File Integrity Monitoring
* Security Configuration Monitoring
* Authentication Monitoring
* Log Analysis

## SOC Operations

* Alert Validation
* Severity Assessment
* False Positive Identification
* Event Investigation
* Incident Documentation
* Remediation Recommendations

## Tools

* Wazuh
* Windows
* Linux
* Sysmon
* VirtualBox

---

# ⚠️ Lab Environment & Ethical Considerations

This project was performed in an authorized lab environment for educational and cybersecurity training purposes.

All security testing and simulated activities were conducted only against systems under my control or with appropriate authorization.

---

# 📚 Project Documentation

Detailed project documentation is available in:

```text
documentation/Wazuh-SOC-Project.pdf
```

The documentation contains the project methodology, implementation, SOC use cases, alert investigations, findings, remediation recommendations, and supporting evidence.

---

# 🎯 Career Relevance

This project was designed to develop practical skills relevant to entry-level:

* SOC Analyst L1
* Cybersecurity Analyst
* Security Operations Analyst
* Junior Security Analyst

The project follows a practical SOC workflow from security event collection and monitoring through detection, triage, investigation, response, and reporting.

---

# 👤 Author

## PONNAGANTI KUMAR

**Course:** Certified Ethical Hacker

**Institute:** Skillogic

### Career Interest

**Aspiring SOC Analyst | Cybersecurity Analyst | Ethical Hcking**

---

# ⭐ Project Highlights

**Wazuh | SIEM | Security Monitoring | Threat Detection | Alert Triage | Incident Investigation | Vulnerability Monitoring | File Integrity Monitoring**

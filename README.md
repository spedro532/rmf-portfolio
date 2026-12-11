# rmf-portfolio
A self-directed RMF (Risk Management Framework) portfolio demonstrating NIST 800-53 continuous monitoring and assessment.

# RMF Security Assessment Portfolio

## 📌 Project Overview
This repository contains artifacts from a self-directed Risk Management Framework (RMF) assessment. The goal was to simulate a DoD enclave environment, conduct a security assessment against a target web application, and document the findings using NIST SP 800-53 controls.

## 🎯 Target System
**OWASP Juice Shop** (Simulated Cloud-Hosted DoD Web Application)
*   **Categorization:** NIST FIPS 199 Moderate

## 🛡️ Security Monitoring Stack
To test the system's defenses and monitoring capabilities, the following tools were utilized:
*   **Cloudflare (WAF):** Boundary protection and web application firewall.
*   **Security Onion (Network IDS):** Network traffic analysis, Zeek logs, and Suricata alerts.
*   **Wazuh (Host-Based IDS):** Log analysis and file integrity monitoring on the backend server.

## 📂 Repository Structure
Click into the folders to view the specific artifacts:
*   **[01-scan-evidence](./01-scan-evidence):** Screenshots and logs of detected attacks.
*   **[02-poam](./02-poam):** The Plan of Action and Milestones (POA&M) tracking vulnerabilities.
*   **[03-ssp](./03-ssp):** The System Security Plan detailing control implementation.
*   **[04-sia](./04-sia):** A mock Security Impact Analysis for a proposed system change.
*   **[05-screenshots](./05-screenshots):** General visual evidence (e.g., WAF block pages).

## 🧪 Testing Methodology
Simulated attacks (SQL Injection and XSS) were launched against the application to verify that the WAF, Network IDS, and Host IDS were correctly logging and alerting on malicious activity.

*Disclaimer: All testing was conducted in a controlled, sandboxed training environment.*

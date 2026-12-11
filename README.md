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
*   **[GLOSSARY.md](./GLOSSARY.md):** A list of acronyms and technical terms used in this portfolio.

## 🧪 Testing Methodology
Simulated attacks (SQL Injection and XSS) were launched against the application to verify that the WAF, Network IDS, and Host IDS were correctly logging and alerting on malicious activity.

## 🔍 Incident Analysis Summary (Simulated)
A SQL injection attack (`' OR 1=1 --`) was launched against the Juice Shop login form. The following evidence chain demonstrates the detection capabilities and limitations of the environment:

1.  **Boundary Defense:** The Cloudflare WAF successfully intercepted the payload and returned an HTTP 403 Forbidden error (See `01-scan-evidence/cloudflare-waf-block.png`).
2.  **Network Visibility:** Security Onion was unable to capture the traffic due to the Cloudflare CDN and IPv6 routing, revealing a monitoring gap (See `01-scan-evidence/security-onion-visibility-gap.png`).
3.  **Host Detection:** Despite the network blind spot, the Wazuh Host-Based IDS successfully detected the resulting Nginx 500 error on the backend `jump` server (See `01-scan-evidence/wazuh-web-alerts-export.csv`).
4.  **Vulnerability Management:** A Wazuh vulnerability scan of the `jump` server revealed 30 Critical and 874 High severity CVEs, which were logged in the POA&M for remediation (See `01-scan-evidence/wazuh-vulnerability-dashboard-jump.png`).
   
*Disclaimer: All testing was conducted in a controlled, sandboxed training environment.*

# Section 1: System Overview, Scope, and Environment

## 1.1 Purpose and Scope
This portfolio demonstrates the practical application of the Risk Management Framework (RMF) and NIST SP 800-53 controls. The objective was to simulate a real-world DoD enclave to conduct a security assessment, monitor for threats, and document findings in a System Security Plan (SSP) and Plan of Action and Milestones (POA&M). 

## 1.2 Target System (The "What")
*   **System Name:** JuiceShop Simulated Enclave
*   **Description:** OWASP Juice Shop is a deliberately vulnerable web application hosted in a cloud environment. It serves as the target system for this assessment, simulating an externally facing DoD web application. 
*   **FIPS 199 Categorization:** Moderate (Simulated).

## 1.3 Security Stack & Tools (The "How")
To assess and monitor the target system, the following security tools were deployed in the lab environment:

1.  **Cloudflare (WAF/CDN):** Acts as the boundary protection (SC-7). Cloudflare intercepts malformed traffic, provides Web Application Firewall capabilities, and hides the origin server's IP.
2.  **Security Onion (Network IDS):** Deployed to monitor network traffic (SI-4). It utilizes Zeek for network logging and Suricata for intrusion detection signatures.
3.  **Wazuh (Host-Based IDS):** Installed on the backend server (`jump` host) to monitor system and web server logs (AU-2). It provides real-time file integrity monitoring and log analysis.
4.  **GitLab & TheHive:** Available in the environment for version control and incident ticketing (simulating a SOC environment).

## 1.4 Threat Model & Testing Methodology
To test the monitoring capabilities of the enclave, a simulated attacker (the ISSO) executed the following tactics:
*   **SQL Injection (SQLi):** Attempted to bypass the login authentication using the payload `' OR 1=1 --`.
*   **Cross-Site Scripting (XSS):** Attempted to inject malicious JavaScript into the search functionality.

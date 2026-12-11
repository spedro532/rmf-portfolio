# System Security Plan (SSP) - JuiceShop Simulated Enclave

## Section 1: System Overview & Scope

### 1.1 Purpose and Scope
This portfolio demonstrates the practical application of the Risk Management Framework (RMF) and NIST SP 800-53 controls. The objective was to simulate a real-world DoD enclave to conduct a security assessment, monitor for threats, and document findings in a System Security Plan (SSP) and Plan of Action and Milestones (POA&M). 

### 1.2 Target System
*   **System Name:** JuiceShop Simulated Enclave
*   **Description:** OWASP Juice Shop is a deliberately vulnerable web application hosted in a cloud environment. It serves as the target system for this assessment, simulating an externally facing DoD web application. 
*   **FIPS 199 Categorization:** Moderate (Simulated).

### 1.3 Security Stack & Tools
To assess and monitor the target system, the following security tools were deployed in the lab environment:
1.  **Cloudflare (WAF/CDN):** Acts as the boundary protection (SC-7). Cloudflare intercepts malformed traffic, provides Web Application Firewall capabilities, and hides the origin server's IP.
2.  **Security Onion (Network IDS):** Deployed to monitor network traffic (SI-4). It utilizes Zeek for network logging and Suricata for intrusion detection signatures.
3.  **Wazuh (Host-Based IDS):** Installed on the backend server (`jump` host) to monitor system and web server logs (AU-2). It provides real-time log analysis and alerting.

### 1.4 Testing Methodology
To test the monitoring capabilities of the enclave, the ISSO executed the following tactics:
*   **SQL Injection (SQLi):** Attempted to bypass login authentication using the payload `' OR 1=1 --`.
*   **Cross-Site Scripting (XSS):** Attempted to inject malicious JavaScript into the search functionality.

---

## Section 2: Control Implementation Narratives

### SC-7: Boundary Protection
*   **Implementation Status:** Implemented
*   **Narrative:** The system utilizes a Cloudflare Web Application Firewall (WAF) to filter malicious traffic at the boundary. During assessment, a SQL injection attempt was initiated against the application. The WAF successfully intercepted the payload and returned a 403 Forbidden response. This provides audit evidence that boundary defense mechanisms are active and blocking malformed traffic before it reaches the backend server.

### SI-4: Information System Monitoring
*   **Implementation Status:** Implemented
*   **Narrative:** The system utilizes a Host-Based Intrusion Detection System (Wazuh) for continuous monitoring of web server logs. During security testing, a SQL injection attempt was made against the application. The web server (Nginx) generated an HTTP 500 error, which triggered Wazuh Rule 31120. Wazuh's rule engine successfully categorized the event under groups related to 'web' and 'accesslog', and cross-referenced the event to NIST 800-53 compliance controls. 
*   *Note:* A network visibility gap exists due to TLS encryption and the Cloudflare CDN; therefore, reliance is placed on host-based logging for application-layer visibility on this asset.

*   During assessment, the target application resolved to an IPv6 address belonging to Cloudflare. A network hunt using the query destination.ip:"2606:4700:20::681a:df2" returned zero results, confirming a visibility gap in the sensor's ability to monitor external IPv6 traffic. Consequently, the system relies entirely on Host-Based IDS (Wazuh) for application-layer auditing. This gap is tracked in POA&M ID 004.

### AU-2: Audit Events
*   **Implementation Status:** Implemented
*   **Narrative:** The system utilizes Wazuh to collect and analyze operating system and web server logs. The Nginx web server generates access and error logs, which are immediately captured by the Wazuh agent on the `jump` server and escalated as alerts. This confirms that audit events are being generated, centralized, and retained for analysis in accordance with DoD requirements.

---

## Section 3: Appendices
*   **Appendix A:** Wazuh Host-Based Alert Evidence (See repository folder: 01-scan-evidence)
*   **Appendix B:** Cloudflare WAF Block Page (See repository folder: 05-screenshots)

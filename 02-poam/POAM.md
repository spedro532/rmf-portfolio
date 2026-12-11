# Plan of Action and Milestones (POA&M)

This document tracks the vulnerabilities and findings identified during the assessment of the JuiceShop Simulated Enclave.

| ID | Control | Finding / Weakness | Risk | Remediation Plan | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **001** | SC-7 | SQL injection attempt on Juice Shop login form was successfully blocked by Cloudflare WAF (403 Forbidden). However, the underlying application code remains vulnerable if the WAF is bypassed. | Moderate | Patch application code to use parameterized queries to ensure defense-in-depth beyond the WAF. | Open |
| **002** | SI-4 | Network IDS (Security Onion) lacks visibility into Juice Shop traffic due to TLS encryption and the Cloudflare reverse proxy. | Moderate | Rely on WAF logs and Host-based IDS (Wazuh) for application-layer auditing. Implement TLS decryption on the network sensor if authorized. | Accepted Risk |
| **003** | AU-2 | SQL injection attempt against Juice Shop generated an HTTP 500 error, successfully detected by Wazuh (Rule 31120) on the `jump` server. | N/A (Positive) | No remediation needed. This proves host-based auditing is functioning correctly. | Closed |
| **004** | SI-4 | Network IDS (Security Onion) cannot monitor external IPv6 traffic to the Cloudflare CDN (2606:4700:20::681a:df2), resulting in zero network logs for the Juice Shop application. | Moderate | Configure the Security Onion sensor to ingest IPv6 traffic, or route external traffic through an IPv4 proxy to enable deep packet inspection. | Open |

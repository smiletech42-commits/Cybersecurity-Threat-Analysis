# Cybersecurity-Threat-Analysis

## Project Overview
This project analyses **1,500 cybersecurity incidents** recorded by SecurePay Technologies between January and March 2026 using SQL. The analysis explores attack patterns, severity levels, targeted departments and systems, source countries, and incident response performance across five relational tables.

## Key Findings & Aggregate Analysis

| Category | Aggregate Breakdown | Insight & Recommendation |
|---|---|---|
| **Total Incidents** | 1,500 incidents; 7 attack types; 10 systems; 80 users; 120 source IPs. | Monitor all systems continuously and conduct regular security assessments. |
| **Attack Types** | Brute Force: 337 (22.5%); Phishing: 282 (18.8%); Malware: 236 (15.7%); Unauthorized Access: 204 (13.6%); SQL Injection: 198 (13.2%); DDoS: 162 (10.8%); Ransomware: 81 (5.4%). | Prioritise authentication security, phishing awareness and application protection. |
| **Severity** | High: 543 (36.2%); Critical: 207 (13.8%); Medium: 530 (35.3%); Low: 220 (14.7%). | 50% of incidents were High or Critical. Prioritise rapid investigation and containment. |
| **Attack Status** | Blocked: 617 (41.1%); Detected: 443 (29.5%); Successful: 232 (15.5%); Under Investigation: 208 (13.9%). | Strengthen prevention mechanisms and investigate successful attacks immediately. |
| **Departments** | Finance: 652 (43.5%); IT: 409 (27.3%); Customer Support: 184 (12.3%); HR: 105 (7.0%); Marketing: 79 (5.3%); Operations: 71 (4.7%). | Finance and IT accounted for 70.7% of incidents. Strengthen security in these departments. |
| **Targeted Systems** | Payment Gateway: 268 (17.9%); Mobile Banking API: 259 (17.3%); Email Server: 185 (12.3%); Customer Portal: 184 (12.3%); Admin Dashboard: 156 (10.4%). | Prioritise API security, access controls and monitoring of financial systems. |
| **Attack Timing** | Thursday: 229 (15.3%). Peak hour: 03:00 (111 incidents; 7.4%). Overnight attacks (00:00–04:59): 518 (34.5%). | Implement continuous monitoring and strengthen overnight security coverage. |
| **Source Countries** | Brazil: 166; UK: 162; USA: 160; India: 158; Netherlands: 154; Germany: 153; China: 151; Nigeria: 147; South Africa: 130; Russia: 119. | Brazil recorded the highest incident volume. Monitor IP reputation and suspicious activity. |
| **Incident Response** | Resolved: 1,052 (70.1%); Pending: 270 (18.0%); Escalated: 178 (11.9%). Average response time: 36.4 minutes. | Improve response efficiency and reduce unresolved incidents through timely escalation. |

## Key Recommendations
- Implement multi-factor authentication and stronger access controls.
- Prioritise protection of Finance and IT infrastructure.
- Strengthen security monitoring for critical systems and overnight periods.
- Improve incident escalation and resolution procedures.
- Conduct regular employee cybersecurity awareness training.

## Conclusion
The analysis demonstrates how SQL can transform cybersecurity records into actionable insights. Findings highlight significant exposure within financial and IT systems, the prevalence of Brute Force attacks, and opportunities to improve incident prevention and response.

**Tools:** MySQL, SQL, Relational Database Analysis.

**Dataset Note:** All records are synthetic and intended for educational purposes, not real-world threat intelligence.

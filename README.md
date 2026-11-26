# Mediroza — Web Application Penetration Testing

**NetworkWalks | Week 4 | Batch B0840**

## Project Overview

A practical web application security assessment conducted in a simulated training environment.

This project demonstrates hands-on experience in reconnaissance, HTTP traffic analysis, authentication testing, vulnerability identification, evidence collection and technical security reporting.

## Objectives

- Conduct DNS and web reconnaissance.
- Analyse HTTP headers and TLS configuration.
- Identify exposed directories and resources.
- Assess authentication behaviour.
- Investigate potential access-control weaknesses.
- Document security findings and remediation recommendations.

## Tools Used

- Kali Linux
- Burp Suite
- cURL
- DIG
- OpenSSL
- Python 3
- Linux command-line utilities

## Key Findings

| ID | Vulnerability | Proposed Severity |
|---|---|---|
| F-01 | Public Database Backup Exposure | High — provisional |
| F-02 | Public Patient Directory Listing | Medium — provisional |
| F-03 | Public Staff Directory Listing | Low — provisional |
| F-04 | Patient Portal Authentication Bypass | High — provisional |
| F-05 | Patient PDF Report Delivery | Not assigned |

## Practical Work

- DNS, HTTP and TLS reconnaissance.
- Directory listing investigation.
- Burp Suite request and response analysis.
- Authentication behaviour assessment.
- PDF delivery and access-control observations.
- Database schema and aggregate analysis.
- Vulnerability documentation and remediation planning.

## Repository Structure

- `evidence/` — Screenshots, web evidence and database analysis.
- `notes/` — Assessment notes and observations.
- `recon/` — Reconnaissance materials.
- `report/` — Technical report, executive summary and findings.

## Important Limitations

- The underlying SQL injection mechanism in F-04 was not independently verified.
- F-05 confirms PDF delivery but does not independently prove unauthenticated or cross-patient access.
- Severity ratings are provisional where indicated.
- Additional security observations require further validation.

## Training and Authorisation

This project documents an educational assessment in a simulated environment. Testing and publication were represented as authorised within the training programme.

## Author

**Abdulmajid Bello**

Cybersecurity | Web Application Security | Penetration Testing

- GitHub: https://github.com/cYBerLson
- LinkedIn: https://www.linkedin.com/in/cyberlsonsc

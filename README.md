# Networkwalks Internship Final Exam

Capstone assessment documentation, vulnerability summary, remediation priorities, and final examination review notes for the **Networkwalks Cybersecurity Internship**.

> **Assessment scope:** The target was identified as `medirozahospital.com` within an authorised internship lab environment. This repository documents the assessment for educational and portfolio purposes. It does not represent a claim of testing or compromising a live hospital system.

## Capstone Target & Scope

- **Target:** `medirozahospital.com` (authorised internship lab environment)
- **Focus:** Web application security testing, exposure and data-leak assessment, risk rating, remediation guidance, and review of the 20-question internship examination.

## Summary of Assessed Findings

The following classifications reproduce the vulnerability summary prepared for the capstone assessment.

| # | Finding | Risk level | Security impact |
|---:|---|:---:|---|
| 1 | SQL Injection & Verbose Error Disclosure (`/patient/login.php`) | **Critical** | Potential authentication bypass, query manipulation, and internal error/schema leakage. |
| 2 | Exposed Backup / Directory Listing & Sensitive Notes | **Critical** | Unintended access to backup files, directory indexes, or internal operational notes. |
| 3 | Weak PDF Passwords / Encryption & Sensitive Metadata | **High** | Potential unauthorised recovery of protected files and exposure of embedded metadata details. |
| 4 | Confidential Patient / Staff / Shareholder Data Exposure | **Critical** | High-impact exposure of sensitive personal, employee, or organisational records. |
| 5 | Username Enumeration & Unhardened Endpoints | **Medium** | Enables valid account discovery and lowers friction for targeted follow-on attacks. |

**Overall assessed risk: Critical**

Risk levels above are the classifications recorded in the capstone vulnerability summary. Actual severity in a production assessment should be supported by reproducible evidence, exploitability, exposure, and demonstrated impact. No confidential patient, staff, or shareholder records are reproduced in this repository.

## Core Remediation Priorities

### 1. Input and query hardening
- Use parameterised queries and prepared statements.
- Disable verbose database error output in production and return generic, safe error messages.

### 2. Access and exposure controls
- Restrict access to sensitive directories and backup files.
- Disable directory listing where it is not required.
- Apply least-privilege authentication and authorisation controls.

### 3. Document and account protection
- Strengthen encryption and access controls for sensitive documents.
- Standardise authentication responses to reduce username enumeration.
- Review sensitive document metadata before publication or distribution.

## Final Examination Review

The final examination review covered the following core areas across 20 questions:

- Log and HTTP traffic analysis.
- Web reconnaissance and file/directory exposure.
- Packet and network analysis.
- Vulnerability severity and risk rating.
- Penetration testing report structure, including the distinction between **Evidence** and **Risk Analysis**.

**Examination status:** The final examination was successfully submitted and was awaiting official review/result at the time this documentation was prepared. No pass result or score is claimed here.

## Learning Focus

This capstone brought together practical work in web application security testing, exposure assessment, risk classification, remediation planning, and technical reporting. It reinforced the importance of documenting observations clearly, separating evidence from impact analysis, and communicating findings responsibly.

## Responsible Testing

All testing described here was conducted within the authorised educational internship lab scope. Only test systems for which explicit permission has been granted should be assessed. Do not access, download, publish, or reproduce real patient, employee, shareholder, or other confidential information.

---

**Programme:** Networkwalks Cybersecurity Internship  
**Repository purpose:** Capstone documentation and examination review  

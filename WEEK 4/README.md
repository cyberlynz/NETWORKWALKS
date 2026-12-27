<div align="center">

# 🏥 Mediroza General Hospital — Penetration Testing Assessment

**NetworkWalks Cybersecurity & Ethical Hacking · Batch B083 · Week 04**

![Cybersecurity](https://img.shields.io/badge/Cybersecurity-Penetration%20Testing-blue)
![Assessment](https://img.shields.io/badge/Assessment-Black--Box-557C94)
![Training](https://img.shields.io/badge/Data-Fictional%20Training%20Scenario-238F89)

</div>

> **Training-data notice:** Mediroza General Hospital, the domain and IP address, patient records, employee details, salaries, shareholder information, and credentials described in this write-up are fictional training data supplied for this exercise. They do not represent real people, records, or an actual healthcare organisation.

---

## 1. Project overview

For my Week 04 NetworkWalks project, I completed a black-box penetration-testing exercise against the fictional Mediroza General Hospital web environment. I worked through four milestones: initial access testing, password recovery on protected PDF files, investigation of an exposed database backup, and preparation of a final penetration-testing report.

My objective was to identify weaknesses in the training application, demonstrate their potential impact using the supplied lab data, and document practical remediation measures.

| Assessment detail | Value |
|---|---|
| Training target | `https://medirozahospital.com/` |
| Target IP recorded in the lab | `199.188.201.16` |
| Assessment type | Black-box penetration test |
| Duration | 5 days |
| Programme | NetworkWalks Cybersecurity & Ethical Hacking |
| Batch | B083 |
| Project | W4-PM |
| Date recorded in the exercise | 30 September 2026 |
| Author | Collins Okike |
| Data classification | Fictional training data |

### Rules of engagement

I kept the exercise within the supplied training scope. The project brief excluded social engineering, denial-of-service testing, and testing outside the target scope.

## 2. Assessment objectives

I worked through four milestones:

1. **M1 — Initial access:** Investigate the web application and access the three sample patient-report PDFs in the lab.
2. **M2 — Password recovery:** Extract hashes from the protected PDFs and attempt password recovery.
3. **M3 — Data exposure:** Investigate the exposed database backup and identify the sample employee salary and shareholder records requested by the exercise.
4. **M4 — Reporting:** Document the process, evidence, security impact, and remediation recommendations.

---

## 3. M1 — Initial access and application testing

### 3.1 Reconnaissance

I began with Nikto reconnaissance against the training target. The scan identified the following environment details:

- **Web server:** LiteSpeed
- **Port observed:** 443
- **Directories of interest:** `/staff/`, `/patient/`, and `/old/`
- **Additional observation:** These paths were also referenced in the site's `robots.txt`.

I treated the discovered paths as leads for further manual review rather than proof of a vulnerability on their own.

![Nikto reconnaissance and directory enumeration](./01-nikto-reconnaissance.png)

### 3.2 Staff login testing

I reviewed the staff login page and tested the authentication form using the input-testing approach covered in the exercise. The application returned an “Invalid username or password” response to my attempts.

My tests against the staff login did not produce a successful authentication bypass.

![Staff login, authentication and SQL injection testing](./02-staff-login-authentication-sqli-testing.png)

### 3.3 Patient portal testing

I then assessed the patient login form. During the exercise, I identified an input-handling weakness that allowed me to reach the patient portal without valid patient credentials.

The portal exposed a page listing three password-protected sample laboratory reports. This demonstrated that the application did not adequately protect access to the patient-report area.

![Patient portal testing and access](./03-patient-portal-sqli-access.png)

### 3.4 Sample reports identified

The portal listed three fictional reports:

| Sample report | Lab reference | Date | File protection |
|---|---|---|---|
| Pathology Report — S. Dlamini | LR-2024-1187 | 4 November 2024 | Password-protected PDF |
| Pathology Report — P. Reddy | LR-2024-1192 | 5 November 2024 | Password-protected PDF |
| Pathology Report — E. Thompson | LR-2024-1205 | 6 November 2024 | Password-protected PDF |

I used these files for the password-recovery milestone. All names and report references above are fictional exercise data.

---

## 4. M2 — PDF hash extraction and password recovery

### 4.1 Hash extraction

After retrieving the three sample PDFs through the training portal, I first attempted password recovery with John the Ripper. That attempt did not recover the passwords.

I then used the NetworkWalks Hash Calculator to process the sample PDF files and generate hashes in a format suitable for password-cracking tools.

Files processed:

- `patient_report_1.pdf`
- `patient_report_2.pdf`
- `patient_report_3.pdf`

![PDF hash extraction evidence](./04-patient-pdf-hash-extraction.png)

### 4.2 Password-cracking exercise

I submitted the extracted hashes to the NetworkWalks Password Cracker and tested them against multiple wordlists.

The exercise recovered passwords for all three sample files. I was then able to open the protected PDFs and confirm the result.

For portfolio purposes, I have not reproduced the recovered password strings here. The important result is that weak PDF passwords allowed the sample documents to be recovered through offline password testing.

![PDF password-cracking evidence](./05-patient-pdf-password-cracking.png)

### 4.3 What this demonstrated

This stage showed me that password-protecting a document does not automatically make it secure. Weak passwords can be vulnerable to offline guessing, particularly when an attacker can obtain a copy of the protected file and test guesses without interacting with the original application.

---

## 5. M3 — Exposed database backup

### 5.1 Revisiting reconnaissance findings

I reviewed the directories I had identified during reconnaissance and returned to the `/old/` directory. In the training environment, I found a database backup file named:

`mediroza_db_backup_2019.sql`

The backup was accessible through the web directory without an appropriate access restriction.

![Exposed database backup evidence](./06-exposed-database-backup.png)

### 5.2 Data identified

I examined the fictional database backup and located the sample employee salary and shareholder information required by the exercise.

The records below are included to demonstrate the type of information exposed by an accessible database backup. **Every name, role, salary, shareholding, and organisation in these tables is fictional training data.**

#### Sample monthly employee salary records

All salary values are in South African Rand (ZAR).

| ID | Fictional name | Job title | Department | Monthly salary |
|---:|---|---|---|---:|
| 1 | Dr. Rajesh Naidoo | Chief Pathologist | Diagnostics Lab | R 138,000 |
| 2 | Sarah Botha | Chief Financial Officer | Finance | R 152,000 |
| 3 | Dr. Johan van der Merwe | Medical Director | Management | R 160,000 |
| 4 | Dr. Anita Naicker | Consultant Cardiologist | Cardiology | R 132,000 |
| 5 | Dr. Ahmed Kara | Consultant Physician | Internal Medicine | R 128,000 |
| 6 | Dr. Yusuf Cassim | Senior Registrar | Emergency & Trauma | R 74,000 |
| 7 | Michael Roberts | HR Director | Human Resources | R 96,000 |
| 8 | Susan Pretorius | HR Officer | Human Resources | R 32,000 |
| 9 | Jameel Malik | IT Systems Administrator | IT | R 58,000 |
| 10 | Thabo Molefe | Network Engineer | IT | R 46,000 |
| 11 | Nomvula Khumalo | Registered Nurse | Emergency & Trauma | R 34,000 |
| 12 | Lerato Mokoena | Registered Nurse | Pediatrics | R 33,000 |
| 13 | Bongani Ndlovu | Registered Nurse | Cardiology | R 35,000 |
| 14 | Zanele Mahlangu | Nursing Sister | Theatre | R 42,000 |
| 15 | Kagiso Sithole | Pharmacist | Pharmacy | R 61,000 |
| 16 | Naledi Zulu | Pharmacy Assistant | Pharmacy | R 26,000 |
| 17 | Themba Nkosi | Radiographer | Radiology | R 44,000 |
| 18 | Palesa Radebe | Radiographer | Radiology | R 43,000 |
| 19 | Deepak Pillay | Lab Technologist | Diagnostics Lab | R 41,000 |
| 20 | Kavitha Govender | Lab Technician | Diagnostics Lab | R 35,000 |
| 21 | Dr. Suresh Moodley | Consultant Radiologist | Radiology | R 130,000 |
| 22 | Dr. Fatima Patel | Pediatrician | Pediatrics | R 118,000 |
| 23 | Nisha Singh | Physiotherapist | Rehabilitation | R 48,000 |
| 24 | Dr. Vikram Chetty | Anaesthetist | Theatre | R 135,000 |
| 25 | David Smith | Facilities Manager | Operations | R 52,000 |
| 26 | Karen O'Connor | Billing Administrator | Finance | R 29,000 |
| 27 | James Wilson | Security Supervisor | Operations | R 27,000 |
| 28 | Linda Fourie | Receptionist | Front Office | R 19,000 |
| 29 | Peter van Wyk | Procurement Officer | Supply Chain | R 38,000 |
| 30 | Andile Mbeki | Ward Clerk | Administration | R 21,000 |

#### Sample shareholder records

| ID | Fictional shareholder | Shareholding | Shares held | Share class |
|---:|---|---:|---:|---|
| 1 | Dr. Rajesh Naidoo | 18.0% | 180,000 | Ordinary |
| 2 | Cedar Health Holdings (Pty) Ltd | 15.0% | 150,000 | Ordinary |
| 3 | Dr. Johan van der Merwe | 12.0% | 120,000 | Ordinary |
| 4 | Reddy Family Trust | 11.0% | 110,000 | Ordinary |
| 5 | Thabo Molefe | 10.0% | 100,000 | Ordinary |
| 6 | Sarah Botha | 9.0% | 90,000 | Ordinary |
| 7 | Dr. Ahmed Kara | 8.0% | 80,000 | Preferential |
| 8 | Naledi Zulu | 7.0% | 70,000 | Ordinary |
| 9 | Michael Roberts | 6.0% | 60,000 | Ordinary |
| 10 | Dr. Vikram Chetty | 4.0% | 40,000 | Preferential |

### 5.3 Security impact

The exposed backup demonstrated how a single incorrectly accessible file can disclose information beyond the intended public content of a website. In a real environment, a database backup could expose personal information, internal business records, salary details, and ownership information.

I considered the following risks relevant to this finding:

- Unauthorised access to internal database records.
- Exposure of personal or confidential information.
- Disclosure of employee compensation and organisational ownership details.
- Increased risk of targeted social engineering or fraud.
- Loss of confidentiality and trust.

---

## 6. M4 — Final penetration-testing report

I consolidated the assessment findings, evidence, impact, and remediation recommendations in my final report.

**[📄 View my final Mediroza penetration-testing report](./Mediroza_Pentest_Report.pdf)**

---

## 7. Key findings and remediation

| Finding | Security impact | Recommended remediation |
|---|---|---|
| Weakness in patient portal access control | Unauthorised access to sample patient reports | Enforce server-side authentication and authorisation checks on every protected page and file request. |
| Weak input handling in the patient login | Authentication bypass in the training application | Use parameterised queries, validate input server-side, and apply secure error handling. |
| Weak PDF passwords | Offline password guessing could expose protected documents | Use strong unique passwords where PDF encryption is required, and protect the files with appropriate access controls. |
| Exposed database backup in a web-accessible directory | Unauthorised retrieval of internal records | Remove backups from the web root, restrict access, and prevent directory listing. |
| Sensitive information stored in an exposed backup | Disclosure of employee and shareholder information | Apply least-privilege access, encrypt backups, and establish secure retention and deletion procedures. |

## 8. What I learned

Through this assessment, I improved my understanding of how to approach a black-box web application assessment from reconnaissance through to reporting.

The main lessons I took from the exercise were:

- I learned to treat reconnaissance findings as leads that require validation.
- I practised testing authentication and input-handling behaviour in a controlled environment.
- I learned how weak document passwords can be tested offline when a protected file is exposed.
- I saw how an overlooked backup directory can expose much more information than the public website is intended to reveal.
- I learned to connect technical weaknesses to their wider confidentiality and business impact.
- I improved my ability to organise evidence and present findings with practical remediation advice.

## 9. Scope and responsible use

I completed this work as a fictional, authorised training exercise. The organisation, domain, IP address, records, names, salaries, shareholder information, and credentials are fictional and are included only to document the exercise.

The techniques described here must only be used in intentionally vulnerable training environments or against systems for which explicit permission has been granted.

---

## Project information

| Item | Details |
|---|---|
| Programme | NetworkWalks Cybersecurity & Ethical Hacking |
| Batch | B083 |
| Week | 04 |
| Project | W4-PM |
| Project title | Mediroza General Hospital — Penetration Testing Assessment |
| Author | Collins Okike |
| Exercise date | 30 September 2026 |
| Data | Fictional training scenario |

[← Back to my NetworkWalks portfolio](../README.md)

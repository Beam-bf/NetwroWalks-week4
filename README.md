# Mediroza General Hospital | Week 4 Penetration Testing Report

| Project detail | Description |
| --- | --- |
| Prepared by | Beamlak Fiseha Wagaw |
| Training provider | NetworkWalks |
| Batch | B083 |
| Project | Week 4 — Mediroza General Hospital |
| Assessment type | Simulated black-box web application assessment |
| Overall risk | Critical |

## 1. Executive Summary

The Mediroza training scenario documented two critical exposures. A SQL injection vulnerability allowed the patient portal login to be bypassed, exposing three fictional patient lab reports. A publicly accessible database backup also contained plaintext employee salary and shareholder information.

Weak passwords allowed all three PDFs to be opened in the simulation. The third PDF contained internal metadata about a legacy database backup. The immediate priorities are to remove the backup from public access and fix the patient portal’s login.

## 2. Scope and Methodology

The assignment defined a five-day black-box assessment covering the simulated patient portal, three protected PDF reports, and a legacy backup. The scope excluded social engineering, denial-of-service testing, and activity outside the designated training target.

The supplied solution documented a review of login responses, PDF password protection, document metadata, and the contents of a plaintext SQL backup. The tools listed in the solution included a browser, the NetworkWalks PDF password utilities, qpdf, ExifTool, and a text editor.

**Evidence basis:** This report summarizes the fictional scenario using the assignment brief and supplied solution. The milestones below use written evidence. The source materials did not include the three underlying PDFs or the raw database export, so individual record values could not be verified.

## 3. Findings and Written Evidence

### Milestone 1 — Patient Portal Access

The login page returned different messages for an unknown username and an incorrect password. This difference revealed whether an account existed. The solution also documented a database error from the login form and a SQL injection bypass that opened the portal without a valid password.

| File | Documented outcome |
| --- | --- |
| `patient_report_1.pdf` | Available through the compromised portal session |
| `patient_report_2.pdf` | Available through the compromised portal session |
| `patient_report_3.pdf` | Available through the compromised portal session |

### Milestone 2 — PDF Password Protection

The supplied solution recorded successful password recovery for all three files.

| File | Written evidence |
| --- | --- |
| `patient_report_1.pdf` | The initial password check recovered a common numeric password. |
| `patient_report_2.pdf` | The initial password check recovered a common word. |
| `patient_report_3.pdf` | The initial check found no match. A broader check recovered the password and the solution recorded an unlocked copy. |

### Milestone 3 — Staff and Shareholder Data Exposure

The third PDF contained an internal comment about a database backup retained during a site migration. Its author identifier matched the account of the IT Systems Administrator named in the solution. The solution documented that a legacy web directory exposed a database backup without authentication.

| Dataset | Fields documented in the solution |
| --- | --- |
| Staff | Employee name, job title, department, and monthly salary |
| Shareholders | Shareholder name, ownership percentage, and share class |

The source materials did not include the raw database rows. Individual salaries, shareholder names, ownership percentages, and record totals remain unverified.

## 4. Risk Ratings

| ID | Finding | Severity | Justification |
| --- | --- | --- | --- |
| F-01 | Username enumeration | Medium | Different login responses revealed whether an account existed. |
| F-02 | SQL injection in patient login | Critical | The documented bypass opened the portal without a valid password. |
| F-03 | Patient reports exposed through a compromised session | High | The session exposed three confidential lab reports. |
| F-04 | Weak PDF passwords | High | The scenario documented successful password recovery for all three reports. |
| F-05 | Sensitive PDF metadata | Medium | An internal document comment disclosed where a legacy backup was retained. |
| F-06 | Public listing of a legacy backup directory | Critical | The listing exposed a sensitive backup to unauthenticated visitors. |
| F-07 | Plaintext staff and shareholder records | Critical | The exposed backup disclosed confidential compensation and ownership data. |

F-06 describes how the backup became publicly accessible. F-07 describes the impact of that exposure.

## 5. Recommendations and Remediation

| Priority | Findings | Action |
| --- | --- | --- |
| Immediate | F-06, F-07 | Remove the backup from public access, disable directory listing, and move backups to private, encrypted storage. Review available access logs for prior downloads. |
| Immediate | F-02 | Use parameterized queries for authentication. Log database errors on the server and return generic error messages to users. |
| High | F-03 | Store patient reports in private storage and enforce server-side authorization on every download. |
| High | F-04 | Use strong, unique passwords where PDF password protection is required. Share passwords through a separate channel. |
| Medium | F-01 | Return the same error message and HTTP status for unknown accounts and incorrect passwords. |
| Medium | F-05 | Remove internal comments and infrastructure details from PDF metadata. Inspect the exported PDFs before distribution. |

After remediation, verify that invalid credentials cannot establish a session, restricted reports require authorization, and the backup is inaccessible through a direct request.

## References

- NetworkWalks. *Week 4 Penetration Testing Project — Mediroza General Hospital.* Assignment brief, Batch B083.
- NetworkWalks. *Mediroza General Hospital — Pentest Project Solution.* Supplied training solution.
- OWASP. [SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html).
- OWASP. [Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html).

# Week-4-Final-task-
Web Application Penetration Testing and Security Assessment Report

Client: Mediroza General Hospital  
Target Website: https://medirozahospital.com  
Assessment Category: Black-Box Penetration Testing and Vulnerability Assessment  
Assessment Date: November 24, 2026  
Engagement Duration: Five Days  
Prepared By: Independent Security Assessor  
Report Classification: Confidential Security Assessment Report


1. Executive Summary

An independent black-box security assessment was conducted against the web application operated by Mediroza General Hospital. The main objective was to identify potential security weaknesses, verify their exploitability within the authorized scope, and evaluate the risks they could pose to the organization's information assets.

The assessment uncovered several serious security deficiencies, particularly in the application's authentication functionality and the protection of confidential information.

The most significant findings involved an SQL injection vulnerability that enabled authentication bypass and an improperly secured database backup that was publicly accessible.

During the investigation, the patient login interface was found to be vulnerable to SQL injection. Further testing established that the weakness could be exploited to gain access without providing a valid password. This unauthorized access exposed three patient-related PDF documents, which were subsequently unlocked through dictionary-based password-recovery techniques.

Additional directory and resource enumeration revealed an accessible location containing a database backup. The file was downloaded and examined within the controlled testing environment. Analysis of its contents identified database tables containing confidential organizational information, including employee salary records and shareholder details.

These findings indicate weaknesses in input validation, authentication enforcement, access restrictions, and the secure management of database backups.

Based on the vulnerabilities successfully demonstrated during the engagement, the overall security condition of the assessed application is classified as CRITICAL.

Immediate corrective measures are necessary to address the authentication weakness, secure sensitive documents, remove publicly accessible backup files, and improve the application's overall security configuration.



2. Assessment Scope and Methodology

2.1 Engagement Overview and Scope

The engagement involved conducting a black-box penetration test and vulnerability assessment against the specified hospital web application.

The assessment focused on discovering security weaknesses, validating identified issues through controlled testing, determining their potential consequences, and preparing technical documentation of the results.

Engagement Details:

- Organization: Mediroza General Hospital
- **Target: https://medirozahospital.com
- **Assessment Category: Black-Box Penetration Testing
- Authorization: Written permission obtained from the client
- Duration: Five days
- Assessment Approach: Independent security evaluation
- Authorized Scope: Specified target domain only

All testing activities were restricted to the domain approved by the client. No intentional testing of unrelated systems or infrastructure was conducted.

The following activities were excluded from the engagement:

- Social engineering exercises.
- Denial-of-service testing.
- Security testing of systems outside the authorized scope.

The assessment was performed independently, with the findings intended to be presented during the agreed disclosure session.

2.2 Tools and Technologies Used

Several security utilities and testing resources were employed to support reconnaissance, vulnerability discovery, exploitation validation, and password-recovery activities.

The tools used during the assessment included:

- Kali Linux: Served as the primary operating environment for penetration testing activities.
- WHOIS: Used to collect publicly available domain registration information.
- FFUF (Fuzz Faster U Fool): Utilized to identify accessible directories, files, and web resources.
- NetworkWalks Password Cracker: Used to perform password-recovery attempts against extracted PDF hashes.
- NetworkWalks Hash Calculator: Assisted with hash inspection and analysis.
- Online Hash Crack PDF Hash Extractor:** Used to extract password hashes from protected PDF documents.
- John the Ripper (JTR): Employed to support password-recovery testing.
- rockyou.txt: Used as a dictionary source during password-guessing activities.

In addition to these utilities, manually constructed SQL injection inputs were submitted through the login interface to evaluate how the application processed user input and communicated with its database.

2.3 Assessment Methodology

The testing process followed a systematic approach consisting of reconnaissance, vulnerability discovery, exploitation verification, impact evaluation, and reporting.

A. Initial Reconnaissance

The engagement began with WHOIS analysis to collect publicly accessible information associated with the target domain.

The collected information provided an initial understanding of the target and served as a reference point for subsequent assessment activities.

B. Vulnerability Discovery

The patient authentication interface was examined through manual testing to identify possible weaknesses in its handling of user-supplied information.

Particular attention was given to SQL injection conditions and the application's responses to manipulated login inputs.

Following the initial investigation, FFUF was used with a custom wordlist to discover additional directories, files, and potentially exposed resources.

C. Exploitation Verification

Potential vulnerabilities were subjected to controlled exploitation attempts within the authorized environment.

The objective was to determine whether the identified weaknesses could result in unauthorized access or expose information that should otherwise remain restricted.

D. Impact Evaluation

Successfully reproduced vulnerabilities were examined to determine their potential consequences.

This included evaluating authentication bypass, access to patient PDF documents, recovery of PDF passwords, and the discovery and examination of a publicly accessible database backup.

E. Documentation and Reporting

The final stage involved organizing technical observations, supporting evidence, severity classifications, potential consequences, and recommended corrective actions into this report.

2.4 Assessment Limitations

The engagement was restricted to the approved target domain and the agreed five-day testing schedule.

No social engineering, denial-of-service activities, or testing of external systems outside the authorized scope was undertaken.

This report reflects the security weaknesses identified and successfully validated during the assessment period. It should not be interpreted as proof that every possible vulnerability within the application or its supporting infrastructure has been discovered.



3. Technical Findings and Exploitation Evidence

Screenshots and supporting materials illustrating the testing activities and the results of the identified vulnerabilities have been uploaded to the associated GitHub repository.

The evidence is intended to demonstrate the observed security weaknesses and their practical consequences. Confidential records and sensitive information have deliberately been omitted from this document.

3.1 Domain Information Gathering Through WHOIS

Finding Category: Reconnaissance / Information Gathering  
Severity: Informational

Description

WHOIS analysis was conducted as part of the preliminary investigation of the Mediroza General Hospital website.

This activity was intended to collect publicly available registration details associated with the domain and establish an initial understanding of the target before performing further security tests.

Testing Procedure

The WHOIS utility was executed from the Kali Linux environment against the specified website domain.

Security Implications

Information obtained through WHOIS may assist an assessor in understanding the publicly visible characteristics of a domain and supporting infrastructure.

However, the information-gathering activity did not independently reveal an exploitable security weakness.

Supporting Evidence

The WHOIS execution and the information returned during reconnaissance are included in the accompanying GitHub evidence repository.

---

3.2 Identification of a Potential SQL Injection Vulnerability

Finding Category: Injection  
Severity: Critical

Description

An examination of the patient login interface revealed suspicious behavior when specially crafted input was submitted through the authentication form.

During the initial investigation, manipulated input caused the application to display an error associated with its database operations.

The response suggested that user-controlled values might be incorporated into database queries without adequate protection.

Technical Observation

A database-related error was generated after submitting modified input through the login functionality.

This response indicated potentially insecure query construction and provided a basis for conducting additional SQL injection testing.

Potential Security Impact

An SQL injection weakness can allow an attacker to interfere with the application's database queries.

Depending on the implementation and database permissions, successful exploitation may result in authentication manipulation, unauthorized information retrieval, or access to data outside the intended application permissions.

Subsequent testing confirmed that the weakness was exploitable and could be used to circumvent the application's login mechanism.

Supporting Evidence

The initial database error and the additional testing performed to investigate the suspected injection point are documented in the GitHub repository.



3.3 Unauthorized Login Through SQL Injection

Finding Category: Authentication and Access Control Failure  
Severity: Critical

Description

Additional investigation confirmed that the SQL injection weakness within the patient login functionality could be used to gain access without providing legitimate authentication credentials.

A specially constructed input was entered into the username field, while the password field was submitted without any value.

Despite the absence of a valid password, the application processed the request as a successful login and granted access.

Exploitation Results

The successful test demonstrated that the application's authentication process could be manipulated through improperly handled input.

After entering the application, three patient-related PDF documents became accessible.

This confirmed that the vulnerability was not limited to generating database errors but could directly affect the application's access-control mechanisms.

Security Impact

The ability to enter a protected application without valid credentials represents a major compromise of its authentication controls.

An unauthorized individual could potentially obtain access to patient information that should only be available to properly authenticated and authorized users.

Such access creates substantial confidentiality risks, particularly because the application handles sensitive medical records.

Supporting Evidence

The GitHub repository contains screenshots illustrating the manipulated login request, the resulting successful authentication, and the patient documents made accessible afterward.


3.4 Retrieval and Password Recovery of Patient PDF Files

Finding Category: Exposure of Sensitive Information  
Severity: Critical

Description

As a consequence of the successful login bypass, three PDF documents associated with patient records were made available through the application.

Although the files required passwords to open, they could still be retrieved and subjected to password-recovery analysis within the assessment environment.

The testing demonstrated that the password protection applied to these documents was insufficient to prevent access through dictionary-based recovery.

Testing and Recovery Procedure

The following activities were performed during the investigation:

1. All three PDF documents were obtained after successfully bypassing the login mechanism.
2. An online PDF hash extraction utility was used to retrieve the password hashes associated with the documents.
3. The extracted hash information was examined using NetworkWalks Hash Calculator.
4. Initial password-recovery attempts were conducted using NetworkWalks Password Cracker and John the Ripper.
5. These initial attempts did not produce successful results.
6. A subsequent recovery attempt used the rockyou.txt password dictionary with NetworkWalks Password Cracker.
7. The dictionary-based process successfully recovered the passwords, making it possible to open all three PDF documents.

Security Impact

The successful recovery of all three document passwords demonstrated that the applied password protection could be overcome through dictionary-based guessing.

When considered alongside the authentication bypass, this weakness increased the extent of the information accessible during the assessment.

It is important to clarify that the results do not demonstrate a cryptographic break of the PDF encryption algorithm. Rather, access was achieved by recovering the passwords protecting the documents.

Supporting Evidence

Screenshots showing document retrieval, hash extraction, hash examination, unsuccessful recovery attempts, and the successful unlocking of all three PDF files are available in the accompanying GitHub repository.

---

3.5 Discovery of Accessible Directories and Web Resources

Finding Category: Information Disclosure / Reconnaissance  
Severity: Informational

Description

Directory and file discovery activities were performed after completing the PDF password-recovery investigation.

FFUF was used together with a custom-developed wordlist to identify potentially accessible resources within the target website.

Identified Resources

The enumeration process returned several resources of interest:

- `robots.txt`
- `sitemap.xml`
- `/old`

The `/old` resource responded with an HTTP 301 redirection.

Additional examination of the redirected location revealed a directory listing in which a database backup file was present.

Security Implications

The presence of publicly accessible website resources does not automatically indicate a security vulnerability.

However, the investigation of the redirected directory resulted in the discovery of a sensitive database backup that was accessible without appropriate restrictions.

This exposure is examined separately in the following finding.

Supporting Evidence

The FFUF output, HTTP redirection response, and discovered directory listing are documented in the accompanying GitHub repository.

---

3.6 Unauthorized Public Access to a Database Backup

Finding Category: Confidential Information Exposure  
Severity: Critical

Description

Further examination of the directory discovered during enumeration identified a database backup file that could be accessed directly through the website.

The exposed file was named:

`mediroza_db_backup_2019.sql`

The backup was available for download without requiring authentication through the application's normal login functionality.

The file was retrieved and examined in the controlled Kali Linux testing environment.

Exploitation Results

Analysis of the downloaded backup confirmed that it contained multiple database tables and stored records.

Among the information identified during examination were:

- Employee salary and compensation information.
- Details relating to hospital shareholders.
- Additional database records and table contents.

For analysis purposes, the extracted database information was also organized into an Excel workbook.

To protect confidentiality, the actual personal and business information contained in the backup has not been reproduced in this report.

Security Impact

The unrestricted availability of a database backup creates a serious risk to the confidentiality of organizational information.

An unauthorized party could potentially download the file and inspect its contents without having to authenticate through the hospital's web application.

The discovery of employee compensation information and shareholder records confirms that the exposed backup contained confidential business data.

This issue also indicates deficiencies in the organization's backup-handling procedures, web directory permissions, and server-side access restrictions.

Supporting Evidence

The accompanying GitHub repository contains screenshots demonstrating the accessible directory, the database backup file, its successful download, and the subsequent examination of its contents.



4. Vulnerability Severity Classification

The severity levels assigned to the findings were determined by considering their demonstrated consequences, the sensitivity of the information involved, and the access conditions required to reproduce each issue.

4.1 SQL Injection and Authentication Bypass

Severity: Critical

The vulnerability allowed the application's login mechanism to be bypassed without providing a legitimate password. Successful exploitation resulted in unauthorized access to patient records.

4.2 Patient PDF Exposure and Password Recovery

Severity: Critical

Three patient-related PDF documents were retrieved and successfully unlocked after authentication was bypassed. This demonstrated the possibility of accessing protected medical information.

4.3 Publicly Accessible Database Backup

Severity: Critical

A database backup was available for direct public download. Its contents included confidential employee compensation information and shareholder details.

4.4 Directory and Resource Enumeration

Severity: Informational

Directory enumeration identified several accessible web resources. Although the discovery activity alone was not independently exploitable, it led to the identification of the exposed database backup.

4.5 WHOIS Domain Reconnaissance

Severity: Informational

WHOIS was used to collect publicly available domain registration information. The activity did not independently establish a security vulnerability.

4.6 Overall Security Risk

Overall Risk Classification: CRITICAL

The overall security rating assigned to the assessed web application is Critical.

The investigation successfully demonstrated that weaknesses in the application's authentication and resource-protection mechanisms could result in unauthorized access to patient documents and confidential organizational information.

Two findings require particular attention:

1. The SQL injection vulnerability, which enabled authentication bypass and access to patient records.
2. The exposed database backup, which allowed confidential business information to be retrieved directly from the website.

Both findings represent significant confidentiality risks and should be addressed without delay.

The severity classifications are qualitative assessments based on the activities successfully demonstrated during the engagement. Formal CVSS numerical scores were not assigned.



5. Recommended Security Improvements

The following corrective measures are proposed to address the identified weaknesses and strengthen the security of the Mediroza General Hospital web application.

Recommendations are arranged according to the seriousness of each finding and the potential consequences of leaving it unresolved.

5.1 Remediation of SQL Injection and Authentication Weaknesses

Remediation Priority: Critical

The application's database interaction and login-processing mechanisms should be reviewed to eliminate the possibility of manipulating SQL statements through user-controlled input.

Recommended Actions

- Introduce parameterized SQL queries or prepared statements throughout the application.
- Eliminate unsafe construction of database queries through direct concatenation of user input.
- Strengthen server-side authentication checks to ensure that access decisions cannot be influenced by manipulated input.
- Apply appropriate validation and safe processing to all externally supplied data.
- Configure the application's database account with only the privileges necessary for its intended operations.
- Prevent detailed database errors from being displayed to ordinary users in the production environment.
- Perform additional penetration testing after implementing the changes to verify that SQL injection and authentication bypass are no longer possible.

5.2 Protection of Patient Records and PDF Documents

Remediation Priority: Critical

The unauthorized retrieval of patient documents demonstrates the need for stronger controls governing access to medical records and downloadable files.

Recommended Actions

- Implement authorization verification for every request involving patient information.
- Restrict access to medical records according to the user's assigned permissions and responsibilities.
- Keep confidential documents in secure storage locations outside publicly accessible web directories.
- Require successful authentication and authorization before permitting document downloads.
- Improve document encryption and password-management procedures to reduce the likelihood of password recovery through dictionary attacks.
- Examine application access logs to identify potentially unauthorized access to patient documents.

5.3 Removal and Protection of the Exposed Database Backup

Remediation Priority: Critical

The discovery of a downloadable database backup demonstrates that sensitive backup files were not adequately protected from public access.

Recommended Actions

- Immediately remove the exposed backup from the public web directory.
- Review the web server's configuration to prevent directory browsing and unauthorized retrieval of backup files.
- Relocate database backups to protected storage environments that cannot be accessed directly through the public website.
- Apply encryption to backup files while stored and manage the corresponding encryption keys separately.
- Restrict backup access to authorized administrators and approved backup processes.
- Examine the exposed backup to determine the exact categories of information contained within it and establish whether additional copies are present.
- Inspect relevant server and access logs to determine whether unauthorized individuals may have accessed or downloaded the file.
- Where a confirmed data exposure is identified, follow the organization's incident-response procedures and applicable data-protection obligations.

5.4 Reduction of Unnecessary Directory and Resource Exposure

Remediation Priority: Low / Informational

Although the discovery of website resources was not independently classified as an exploitable vulnerability, the enumeration process revealed a directory that exposed sensitive information.

 Recommended Actions

- Conduct a review of publicly accessible directories and remove unnecessary, obsolete, or sensitive files.
- Disable directory indexing unless it is explicitly required for legitimate application functionality.
- Apply suitable access restrictions to internal resources and sensitive directories.
- Review deployment procedures to ensure that temporary files, database backups, development resources, and other internal materials are not accidentally published.

5.5 General Security Configuration and Follow-Up Testing

Remediation Priority: Recommended

In addition to correcting the specific vulnerabilities, the organization should review its broader application-security practices.

Recommended Actions

- Evaluate the application's HTTP security headers and configure suitable protections based on its architecture.
- Keep application components, server software, and supporting configurations updated.
- Perform a follow-up security assessment to confirm that all reported vulnerabilities have been successfully resolved.
- Establish a continuous security-review and patch-management process to identify and address weaknesses before they can be exploited.



6. Final Conclusion

The black-box penetration testing and vulnerability assessment of the Mediroza General Hospital website identified multiple security deficiencies that could negatively affect the confidentiality and protection of sensitive information.

The most significant issues were an SQL injection vulnerability that allowed the application's authentication process to be bypassed and a publicly accessible database backup containing confidential organizational records.

The investigation also demonstrated that unauthorized application access could provide a pathway to retrieving patient-related PDF documents and recovering their passwords through dictionary-based testing.

Collectively, these findings reveal weaknesses in the application's input-processing mechanisms, authentication controls, document-access restrictions, and backup-storage configuration.

The organization should treat the identified Critical findings as an immediate remediation priority. In particular, the vulnerable login functionality should be corrected, exposed backup files should be secured, and access to patient documents should be strictly controlled.

A review of the potentially exposed information and relevant access logs is also recommended to establish whether any unauthorized access occurred beyond the controlled assessment activities.

Finally, a follow-up penetration test should be conducted after remediation to verify that the identified security weaknesses have been eliminated and that the implemented controls provide an appropriate level of protection.

Addressing these issues will strengthen the hospital's application-security posture and reduce the likelihood of unauthorized access to confidential medical and organizational information.



7. Supporting Evidence and Documentation

Technical screenshots and supporting proof-of-exploitation materials for the assessment findings are maintained in the associated GitHub repository.

The evidence covers the following activities:

- Initial domain reconnaissance using WHOIS.
- Identification and investigation of the SQL injection vulnerability.
- Successful authentication bypass.
- Retrieval of the three patient PDF documents.
- PDF hash extraction and examination.
- Password-recovery attempts using the available tools.
- Successful unlocking of all three PDF documents.
- Directory and resource enumeration using FFUF.
- Discovery of the publicly accessible database backup.
- Download and examination of the database file.
- Analysis of the information contained within the backup.

For confidentiality and responsible disclosure purposes, this report does not contain actual patient documents, database backup files, recovered passwords, extracted personal records, or confidential organizational information.

These materials are maintained separately from the written report to minimize unnecessary exposure of sensitive data.

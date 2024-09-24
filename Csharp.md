1. Exposure of Sensitive Information

Description: This occurs when sensitive information (e.g., passwords, API keys, personal data) is improperly exposed to unauthorized parties.

Impact: Data breaches, unauthorized access, and identity theft can occur.

Example: Exposing user credentials in URL parameters or logs that are accessible without sufficient security.

2. Insertion of Sensitive Information Into Sent Data

Description: Sensitive data, such as passwords or personal information, is included in HTTP requests or responses without proper protection.

Impact: This can allow attackers to intercept and misuse sensitive data.

Example: Sending a user’s password in a plaintext query string.

3. Cross-Site Request Forgery (CSRF)

Description: An attacker tricks a user into performing actions on a web application without their knowledge by exploiting session tokens.

Impact: Unintended actions like unauthorized fund transfers, data modification.

Example: A CSRF attack might change the victim's account email by tricking them into clicking a malicious link.

4. Use of Hard-coded Password

Description: Developers hard-code sensitive credentials such as passwords in source code.

Impact: Hard-coded passwords make systems highly vulnerable, especially if the source code is accessible.

Example: A database connection password hard-coded into a C# application's source code.

5. Broken or Risky Cryptographic Algorithm

Description: The use of weak or deprecated encryption algorithms that attackers can easily crack.

Impact: Leads to data leaks or breaches as encryption becomes ineffective.

Example: Using MD5 or SHA1 for hashing sensitive data like passwords.

6. Insufficient Entropy

Description: Insufficient randomness in cryptographic functions, making it easier for attackers to guess values.

Impact: Makes keys or tokens easier to predict, increasing the chances of unauthorized access.

Example: Generating predictable session tokens based on timestamps.

7. Cross-Site Scripting (XSS)

Description: An attacker injects malicious scripts into web pages viewed by other users.

Impact: This can lead to data theft, session hijacking, or defacement of the website.

Example: A comment section that allows JavaScript injection without proper sanitization.

8. SQL Injection

Description: An attacker manipulates input to execute arbitrary SQL queries on the database.

Impact: Leads to unauthorized access to database records, including sensitive information.

Example: Injecting SQL into a login form like username'; DROP TABLE users; --.

9. External Control of File Name or Path

Description: An attacker can control file paths, allowing them to read or overwrite sensitive files.

Impact: This can lead to data theft, unauthorized modification, or even system compromise.

Example: A file upload feature that allows an attacker to choose the file path, potentially overwriting critical files.

10. Generation of Error Message Containing Sensitive Information

Description: Error messages expose sensitive information such as stack traces or system details.

Impact: Attackers gain valuable insights into the system that can be exploited.

Example: Displaying a full SQL query and database details in an error message.

11. Unprotected Storage of Credentials

Description: Storing passwords or other sensitive information in plaintext or without encryption.

Impact: Easy access for attackers, leading to compromised accounts.

Example: Storing API keys in a plaintext configuration file.

12. Trust Boundary Violation

Description: Failing to properly enforce security boundaries between trusted and untrusted domains.

Impact: Leads to unauthorized access, privilege escalation, or data tampering.

Example: A system failing to validate user input from external sources properly, allowing injection attacks.

13. Insufficiently Protected Credentials

Description: Credentials are not stored or transmitted securely.

Impact: Unauthorized users can steal credentials leading to security breaches.

Example: Sending login credentials over HTTP instead of HTTPS.

14. Restriction of XML External Entity Reference

Description: XML parsers allow external entities to be resolved, which can lead to XXE attacks.

Impact: Sensitive data can be exposed or services disrupted through denial-of-service attacks.

Example: An XML parser allowing external entities that request internal files like /etc/passwd.

15. Vulnerable and Outdated Components

Description: Using third-party components with known vulnerabilities that are not updated.

Impact: Leads to compromise via known exploits.

Example: Using a vulnerable version of a library like Log4j, which can be exploited for RCE.

16. Improper Validation of Certificate with Host Mismatch

Description: Failing to validate that SSL/TLS certificates match the expected host.

Impact: Leads to man-in-the-middle attacks where an attacker can intercept communications.

Example: Accepting an SSL certificate for "fakebank.com" when connecting to "mybank.com".

17. Improper Authentication

Description: Weak or flawed authentication mechanisms that can be bypassed.

Impact: Attackers can gain unauthorized access to accounts or systems.

Example: Implementing weak password policies or not enforcing multi-factor authentication.

18. Session Fixation

Description: An attacker fixes a user's session ID before login, allowing them to hijack the session afterward.

Impact: Allows attackers to gain unauthorized access to user sessions.

Example: A session ID is fixed in a URL, which the attacker later uses to access the victim's account.

19. Inclusion of Functionality from Untrusted Control

Description: Code includes functionality or libraries from untrusted sources, leading to potential compromise.

Impact: May introduce vulnerabilities such as backdoors or malicious code execution.

Example: Including a third-party JavaScript library without verifying its integrity.

20. Download of Code Without Integrity Check

Description: Downloading and executing code or files without verifying their integrity.

Impact: Malicious code or software can be introduced, compromising the system.

Example: Downloading dependencies via insecure channels without checking digital signatures.

21. Deserialization of Untrusted Data

Description: Deserializing data from untrusted sources can lead to arbitrary code execution.

Impact: Attackers can exploit this to run malicious code on the server.

Example: Using deserialization in a .NET or Java application without validating input first.

22. Insufficient Logging

Description: Failure to log critical security events.

Impact: Leads to difficulties in detecting and responding to security incidents.

Example: Not logging failed login attempts, making it harder to identify brute-force attacks.

23. Improper Output Neutralization for Logs

Description: Failing to sanitize log output, which can lead to injection attacks via log files.

Impact: Logs can be exploited for log injection, which can mislead admins or execute malicious commands.

Example: Inserting special characters like \n or SQL queries in log messages.

24. Omission of Security-Relevant Information

Description: Critical security-related events or information are not included in logs or alerts.

Impact: This can lead to undetected security incidents and delayed responses.


Example: Failing to log admin access to sensitive data.

25. Sensitive Information into Log File

Description: Logging sensitive information, such as passwords or personal data, in plaintext.

Impact: An attacker with access to logs can obtain sensitive data.

Example: Logging user passwords or API tokens in plaintext.

26. Server-Side Request Forgery (SSRF)

Description: An attacker tricks the server into making unauthorized requests to internal or external systems.

Impact: This can expose internal services or cause the server to fetch malicious data.

Example: An application that fetches URLs based on user input without validating the input source, allowing attackers to access internal resources.


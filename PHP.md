1. Exposure of Sensitive Information

Description: Sensitive information, such as passwords, credit card numbers, or personal data, is inadvertently revealed through misconfigurations or 
improper coding practices.

Impact: Attackers can exploit this information for identity theft, unauthorized access, or other malicious activities.

Example: A web application returns detailed error messages that include database connection strings or file paths.

2. Insertion of Sensitive Information Into Sent Data

Description: Sensitive information is included in data sent to the client, such as API responses or form submissions.

Impact: Attackers can intercept this data and misuse it.

Example: Sending user credentials or API keys in JSON responses or HTML forms.

3. Cross-Site Request Forgery (CSRF)

Description: An attacker tricks a user into performing actions on a web application where they are authenticated, without their consent.

Impact: Unauthorized transactions or changes can occur, compromising user accounts.

Example: A user logged into their bank account clicks a malicious link that transfers money without their knowledge.

4. Use of Hard-coded Password

Description: Storing passwords or secret keys directly in the source code instead of using secure storage methods.

Impact: If the source code is exposed, the credentials can be easily accessed, leading to unauthorized access.

Example: A PHP script contains a hard-coded database password in plaintext.

5. Broken or Risky Crypto Algorithm

Description: Using outdated or insecure cryptographic algorithms for data encryption or hashing.

Impact: Attackers can decrypt sensitive data or forge signatures, compromising data integrity and confidentiality.

Example: Using MD5 or SHA-1 for password hashing, which are vulnerable to collision attacks.

6. Insufficient Entropy

Description: Cryptographic keys or tokens are generated with inadequate randomness.

Impact: Weak keys can be predicted by attackers, leading to unauthorized access.

Example: Using predictable algorithms for generating session tokens.

7. Cross-Site Scripting (XSS)

Description: Injecting malicious scripts into webpages that are viewed by other users.

Impact: Attackers can steal session cookies, redirect users, or manipulate webpage content.

Example: A comment section that allows users to input HTML/JavaScript, allowing an attacker to execute scripts in the browsers of other users.

8. SQL Injection

Description: An attacker can manipulate SQL queries through unsanitized user input.

Impact: Attackers can retrieve, modify, or delete data from the database.

Example: Using an input field to submit '; DROP TABLE users;-- to delete the entire user table.

9. External Control of File Name or Path

Description: An application uses untrusted input to specify files for reading or writing.

Impact: Attackers can read sensitive files or upload malicious files.

Example: Allowing users to specify the file path to be included in a script, leading to arbitrary file inclusion.

10. Generation of Error Message Containing Sensitive Information

Description: Detailed error messages are displayed to users that include sensitive application details.

Impact: Attackers can gather information about the application structure, aiding further attacks.

Example: An error message revealing database names, table names, or configuration details.

11. Unprotected Storage of Credentials

Description: Storing user credentials or tokens without encryption or other protective measures.

Impact: If the storage is compromised, attackers can easily access user accounts.

Example: Storing plaintext passwords in a database without hashing.

12. Trust Boundary Violation

Description: Failing to properly validate input data when crossing trust boundaries (e.g., user input to the backend).

Impact: Attackers can exploit this to manipulate or attack internal systems.

Example: Accepting user input that directly modifies a server-side variable without validation.

13. Insufficiently Protected Credentials

Description: Storing credentials without adequate protection measures.

Impact: Credentials may be easily exposed or intercepted.

Example: Transmitting credentials over unencrypted HTTP instead of HTTPS.

14. Restriction of XML External Entity Reference (XXE)

Description: Failure to properly configure XML parsers to prevent external entity references.

Impact: Attackers can exploit this to read sensitive files or initiate internal requests.

Example: An XML parser that allows loading external DTDs, leading to file disclosure.

15. display_errors = 1

Description: PHP configuration that shows detailed error messages on the web application.

Impact: This can expose sensitive information and application structure to potential attackers.

Example: An error message on a production site revealing file paths and database errors.

16. Vulnerable and Outdated Components

Description: Using outdated libraries or frameworks that have known vulnerabilities.

Impact: Attackers can exploit these vulnerabilities to compromise the application.

Example: A web application using an outdated version of PHPMailer with known security flaws.

17. PHPMailer Library

Description: While PHPMailer is a widely used library for sending emails in PHP, it can be susceptible to vulnerabilities if not properly configured.

Impact: Misconfigurations can lead to email injection or data leaks.

Example: Using PHPMailer without validating input data, allowing attackers to send spam emails.


18. Improper Validation of Certificate with Host Mismatch

Description: Failing to validate SSL/TLS certificates correctly, leading to man-in-the-middle (MITM) attacks.

Impact: Attackers can intercept and manipulate communications.

Example: Accepting any SSL certificate, even if the hostname does not match.


19. Improper Authentication

Description: Flaws in the authentication mechanism, allowing unauthorized access.

Impact: Attackers can gain unauthorized access to user accounts or administrative functions.

Example: Not implementing account lockout mechanisms after several failed login attempts.

20. Session Fixation

Description: An attacker can force a user to use a known session ID.

Impact: Attackers can hijack user sessions after login.

Example: An attacker sends a link with a predefined session ID, and the victim unknowingly uses it.

21. Inclusion of Functionality from Untrusted Control

Description: Including or relying on code from untrusted sources.

Impact: This can lead to vulnerabilities being introduced into the application.

Example: Using third-party libraries that are not properly vetted.

22. Download of Code Without Integrity Check

Description: Downloading and executing code or libraries without verifying their integrity.

Impact: This can lead to malicious code being executed in the application.

Example: Fetching a library from an untrusted source without checking its hash.

23. Deserialization of Untrusted Data

Description: Deserializing data from untrusted sources without validation.

Impact: Attackers can inject malicious data that can execute arbitrary code.

Example: A PHP application unserializing user input without validation, allowing object injection attacks.

24. Insufficient Logging

Description: Not logging enough information for audit trails or incident investigation.

Impact: This can hinder incident response and forensic analysis.

Example: Logging only successful login attempts while ignoring failed attempts.


25. Improper Output Neutralization for Logs

Description: Failing to properly escape or sanitize data written to logs.

Impact: Attackers can inject malicious content into log files, complicating analysis.

Example: Logging user input directly, leading to log injection vulnerabilities.

26. Omission of Security-relevant Information

Description: Not logging or monitoring critical security events.

Impact: This can lead to missed incidents or attacks.

Example: Not tracking failed login attempts, allowing brute-force attacks to go unnoticed.

27. Sensitive Information into Log File

Description: Writing sensitive information, such as passwords or personal data, to log files.

Impact: If log files are accessed by unauthorized individuals, sensitive information can be compromised.

Example: A log entry containing a user’s password after a failed login attempt.

28. Server-Side Request Forgery (SSRF)

Description: An attacker can trick the server into making requests to internal resources.

Impact: This can lead to data exfiltration or accessing internal services.

Example: Submitting a request that forces the server to access a local metadata service.
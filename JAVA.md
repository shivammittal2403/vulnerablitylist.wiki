1. Exposure of Sensitive Information

Description: Unintentional exposure of confidential data, such as passwords, personal information, or business secrets.

Impact: Attackers can misuse sensitive information, leading to data breaches, identity theft, and reputational damage.

Example: A web application displays sensitive user data in error messages.

2. Insertion of Sensitive Information Into Sent Data

Description: Inadvertently including sensitive data (like passwords) in data sent over the network.

Impact: Attackers can intercept sensitive information during transmission, compromising user accounts.

Example: Sending passwords in HTTP GET requests, which can be logged in server logs.

3. Cross-Site Request Forgery (CSRF)

Description: An attack that tricks the user into executing unwanted actions on a web application where they are authenticated.

Impact: Unauthorized transactions, data changes, or account compromises without the user’s knowledge.

Example: A user is tricked into clicking a link that transfers funds from their bank account.

4. Use of Hard-coded Password

Description: Storing passwords directly in source code, making them easily accessible.

Impact: If the code is leaked or decompiled, attackers can gain access to sensitive systems.

Example: A database connection string in the source code containing the database password.

5. Broken or Risky Crypto Algorithm

Description: Using outdated or insecure cryptographic algorithms that can be easily broken.

Impact: Data encrypted with weak algorithms can be decrypted by attackers, exposing sensitive information.

Example: Using MD5 for password hashing, which is vulnerable to collision attacks.

6. Insufficient Entropy

Description: Predictability in cryptographic keys or random number generators, leading to weak security.

Impact: Attackers can guess or brute-force keys, compromising data confidentiality.

Example: Using simple or short passwords as cryptographic keys.

7. Cross-Site Scripting (XSS)

Description: An attack that injects malicious scripts into web pages viewed by other users.

Impact: Stealing cookies, session tokens, or redirecting users to malicious sites.

Example: An attacker posts a comment with a script that captures keystrokes from other users.

8. SQL Injection


Description: An attack that allows an attacker to execute arbitrary SQL queries against a database.


Impact: Unauthorized data access, data manipulation, or complete database compromise.

Example: An attacker inputs ' OR '1'='1 into a login form to bypass authentication.

9. External Control of File Name or Path

Description: Allowing user-controlled input to dictate file paths or names, leading to unauthorized file access.


Impact: Exposure of sensitive files or arbitrary file execution.


Example: An attacker can access system files by manipulating file upload paths.

10. Generation of Error Message Containing Sensitive Information

Description: Error messages that reveal system details or sensitive information.

Impact: Provides attackers with insights into system vulnerabilities or configurations.

Example: An error message displaying database credentials after a failed login attempt.

11. Unprotected Storage of Credentials

Description: Storing passwords or tokens without adequate protection.

Impact: Compromised credentials can lead to unauthorized access.

Example: Storing user passwords in plain text in a database.

12. Trust Boundary Violation

Description: Failing to adequately enforce trust boundaries, allowing unauthorized access to sensitive operations.

Impact: Compromised systems and data integrity.

Example: A web service that processes requests without proper authentication checks.


13. Insufficiently Protected Credentials

Description: Inadequate measures to protect sensitive credentials such as tokens and API keys.

Impact: Unauthorized access to APIs and sensitive data.

Example: Hardcoding API keys in client-side JavaScript.

14. Restriction of XML External Entity Reference (XXE)

Description: XML parsers that allow external entity references can be exploited to access local files or external systems.

Impact: Data exposure or Denial of Service (DoS) through resource exhaustion.

Example: An XML file that accesses the server’s file system to read sensitive data.

15. Vulnerable and Outdated Components

Description: Using libraries or components that have known vulnerabilities and are not updated.

Impact: Increased risk of exploitation and attacks against the application.

Example: An outdated web framework with known security flaws.

16. Improper Validation of Certificate with Host Mismatch

Description: Failing to validate that a certificate matches the expected host.

Impact: Man-in-the-middle attacks, leading to data interception.

Example: Accepting a certificate for example.com when connecting to evil.com.

17. Improper Authentication

Description: Weak or insufficient authentication mechanisms allowing unauthorized access.

Impact: Account takeovers and unauthorized actions.

Example: Allowing login without CAPTCHA or rate limiting.

18. Session Fixation

Description: An attack where a user is tricked into using a session identifier chosen by the attacker.

Impact: Account takeover as the attacker can hijack the user’s session.

Example: A link that sets a specific session ID when the user clicks it.

19. Inclusion of Functionality from Untrusted Control

Description: Incorporating untrusted or user-controlled input into application functions.

Impact: Remote code execution or data compromise.

Example: Using eval() in JavaScript with user input, allowing script injection.

20. Download of Code Without Integrity Check

Description: Downloading external code or libraries without verifying their integrity.

Impact: Execution of malicious code or trojanized libraries.

Example: Installing a software package without checking its checksum.

21. Deserialization of Untrusted Data

Description: Insecure deserialization of data from untrusted sources, allowing arbitrary code execution.

Impact: Compromised application integrity and data leakage.

Example: Deserializing user input without validation, leading to remote code execution.

22. Insufficient Logging

Description: Failing to log sufficient events or security-relevant information.

Impact: Inability to detect or respond to security incidents.

Example: Not logging failed login attempts, making it harder to detect brute force attacks.

23. Improper Output Neutralization for Logs

Description: Not sanitizing output meant for logs, leading to potential log injection attacks.

Impact: False information in logs or execution of unintended commands.

Example: An attacker inputs a malicious command that is logged, potentially affecting log analysis.

24. Omission of Security-relevant Information

Description: Not providing important security context or details in logging or documentation.

Impact: Hinders incident response and forensic analysis.

Example: Missing user IDs in logs during a security breach.

25. Sensitive Information into Log File

Description: Logging sensitive information such as passwords or personal data.

Impact: Data exposure and compliance violations.

Example: Writing user credentials to a log file during authentication processes.

26. Server-Side Request Forgery (SSRF)

Description: An attack that tricks the server into making requests to internal or external resources.

Impact: Access to sensitive internal services or data, potentially leading to further exploitation.

Example: An attacker submits a request to the server to access internal API endpoints.
1. Exposure of Sensitive Information

Description: Unintended disclosure of sensitive data such as personal information, passwords, or financial details to unauthorized parties.

Impact: Leads to identity theft, financial loss, or reputational damage.

Example: A website inadvertently exposes user data through an unprotected API endpoint.

2. Insertion of Sensitive Information Into Sent Data

Description: Sensitive information, such as passwords or tokens, is included in data sent to third parties, like APIs or logs.

Impact: Increases the risk of data interception and unauthorized access.

Example: A web application includes a user's password in a query string when redirecting to a payment gateway.

3. Cross-Site Request Forgery (CSRF)

Description: An attacker tricks a user into submitting a request that performs an action without their consent.

Impact: Unauthorized actions can be performed on behalf of the user, potentially leading to data manipulation or theft.

Example: An attacker sends a malicious link to a user that, when clicked, transfers funds from the user’s bank account.

4. Use of Hard-coded Password

Description: Sensitive information like passwords or keys is embedded directly into the source code.

Impact: If the source code is exposed, attackers can easily access the credentials.

Example: A developer includes database connection strings with hard-coded passwords in the codebase.

5. Broken or Risky Crypto Algorithm

Description: Use of weak or outdated cryptographic algorithms that can be easily compromised.

Impact: Confidential data may be exposed, leading to unauthorized access or data breaches.

Example: Using MD5 for hashing passwords, which is known to be vulnerable to collision attacks.

6. Insufficient Entropy

Description: Insufficient randomness in cryptographic processes, such as key generation or session identifiers.

Impact: Predictable values can be exploited by attackers, leading to unauthorized access.

Example: A web application uses sequential IDs for session tokens instead of random values.

7. Cross-Site Scripting (XSS)

Description: An attacker injects malicious scripts into webpages viewed by users.

Impact: Can lead to session hijacking, data theft, or spreading malware.

Example: An attacker embeds a script in a comment section that steals cookies from users visiting the page.

8. SQL Injection

Description: An attacker injects malicious SQL queries through input fields to manipulate the database.

Impact: Can lead to unauthorized data access, data loss, or even full system compromise.

Example: A user inputs 1 OR 1=1 into a login form, bypassing authentication and gaining access to sensitive data.

9. External Control of File Name or Path

Description: An application allows user input to dictate file paths or names without proper validation.


Impact: This can lead to unauthorized file access, including reading or writing sensitive files.

Example: An application allows users to specify file paths to download, enabling access to sensitive server files.

10. Generation of Error Message Containing Sensitive Information

Description: Error messages provide too much detail, revealing sensitive system information.

Impact: Attackers can gain insights into the system that may assist in crafting further attacks.

Example: An error message reveals the stack trace, database queries, or sensitive data when an error occurs.

11. Unprotected Storage of Credentials

Description: Credentials are stored insecurely, such as in plaintext or without proper encryption.

Impact: Compromised credentials can lead to unauthorized access and data breaches.

Example: An application saves user passwords in a text file without encryption.

12. Trust Boundary Violation

Description: Failing to adequately enforce trust boundaries, allowing unauthorized access or data leakage.

Impact: Attackers can manipulate data or actions across boundaries that should be protected.

Example: A web application trusts data from a client-side source without validation.

13. Insufficiently Protected Credentials

Description: Credentials are not adequately secured, making them vulnerable to theft.

Impact: Compromised credentials can lead to unauthorized system access.

Example: Storing API keys in publicly accessible source code repositories.

14. Restriction of XML External Entity Reference

Description: Failure to properly restrict XML external entity (XXE) references in XML parsers.

Impact: Can lead to sensitive data exposure, denial of service, or server-side request forgery (SSRF).

Example: An XML parser allows external entities, allowing an attacker to access files on the server.

15. PHPMailer Library Vulnerability

Description: Vulnerabilities in the PHPMailer library can be exploited if not configured securely.

Impact: Attackers can send malicious emails or execute code on the server.

Example: An outdated version of PHPMailer allows remote code execution due to improper input validation.

16. Improper Validation of Certificate with Host Mismatch

Description: Failing to properly validate SSL/TLS certificates against the hostnames they are issued for.

Impact: Allows man-in-the-middle (MitM) attacks, leading to data interception.

Example: A client application accepts a self-signed certificate for a domain it does not belong to.

17. Improper Authentication

Description: Flaws in the authentication mechanism that allow unauthorized access to resources.

Impact: Attackers can impersonate users and gain access to sensitive information.

Example: An application does not lock accounts after multiple failed login attempts.

18. Session Fixation

Description: An attacker sets a user's session ID to a known value, allowing them to hijack the session.

Impact: Can lead to unauthorized actions being performed under the victim's session.

Example: An attacker sends a link that sets the session ID before the victim logs in, gaining access to their session.

19. Inclusion of Functionality from Untrusted Control

Description: Trusting inputs or functionality from untrusted sources without proper validation.

Impact: Can lead to remote code execution or unauthorized actions.

Example: An application executes commands from user input without validation, allowing an attacker to run arbitrary code.

20. Download of Code Without Integrity Check

Description: Downloading code or scripts without verifying their integrity or source.

Impact: Leads to the execution of malicious code that can compromise the system.

Example: An application downloads and executes scripts from an unverified URL.

21. Deserialization of Untrusted Data

Description: Untrusted data is deserialized without proper validation, potentially leading to code execution.

Impact: Attackers can manipulate serialized data to execute arbitrary code.

Example: An application accepts user-submitted serialized objects and deserializes them, leading to remote code execution.

22. Insufficient Logging

Description: Lack of adequate logging of security-related events, hindering incident response.

Impact: Difficulty in detecting, analyzing, and responding to security incidents.

Example: An application does not log failed login attempts, making it hard to identify brute-force attacks.

23. Improper Output Neutralization for Logs

Description: Failing to sanitize data that is written to logs, allowing for potential log injection attacks.

Impact: Can lead to log manipulation or the injection of malicious content.

Example: An attacker inserts control characters into log messages, which could be interpreted incorrectly by log viewers.

24. Omission of Security-relevant Information

Description: Failure to capture important security-related information in logs or reports.

Impact: Results in incomplete incident analysis and reduced situational awareness.

Example: Logging does not include user IDs or IP addresses during authentication attempts.

25. Sensitive Information into Log File

Description: Logging sensitive data such as passwords, tokens, or personal information.

Impact: Increases the risk of data breaches if logs are accessed by unauthorized individuals.

Example: An application logs user passwords during authentication processes.

26. Server-Side Request Forgery (SSRF)

Description: An attacker sends requests from a vulnerable server to another internal or external server.

Impact: Can lead to data exposure, internal system access, or unauthorized actions.

Example: An application accepts a URL from the user and fetches data from that URL, allowing an attacker to access internal services.
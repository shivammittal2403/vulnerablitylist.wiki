1. Exposure of Sensitive Information

Description: Occurs when an application unintentionally discloses sensitive data such as passwords, personal identification information, or API keys.

Impact: Attackers can exploit this information for unauthorized access, identity theft, or further attacks.

Example: An API response accidentally includes a user's password due to a misconfigured logging mechanism.

2. Insertion of Sensitive Information Into Sent Data

Description: Refers to the inclusion of sensitive information in data sent to the client, which may be intercepted or exposed.

Impact: Exposure can lead to data breaches and compromise user security.

Example: Sending JWTs or sensitive session data in query strings instead of using secure headers.

3. Cross-Site Request Forgery (CSRF)

Description: A type of attack where unauthorized commands are transmitted from a user that the web application trusts.

Impact: Can lead to unauthorized actions on behalf of the user, like changing account details or making transactions.

Example: A user is tricked into clicking a link that transfers funds from their account while they are logged in.

4. Use of Hard-coded Password

Description: Involves embedding passwords or sensitive information directly in the source code.

Impact: If the source code is exposed, attackers can easily access sensitive systems.

Example: A developer includes a database password in the code, which is then pushed to a public repository.

5. Broken or Risky Crypto Algorithm

Description: Refers to the use of weak cryptographic algorithms that can be easily broken.

Impact: Data encrypted with weak algorithms can be decrypted, leading to unauthorized data access.

Example: Using MD5 for hashing passwords instead of stronger algorithms like bcrypt or Argon2.

6. Insufficient Entropy

Description: Occurs when random number generation processes do not provide enough randomness.

Impact: Predictable values can be exploited, such as weak session tokens or cryptographic keys.

Example: Using predictable values like timestamps for generating session IDs.

7. Cross-Site Scripting (XSS)

Description: A vulnerability allowing attackers to inject malicious scripts into web pages viewed by other users.

Impact: Can lead to session hijacking, defacement, or distribution of malware.

Example: An attacker submits a script in a comment section that executes in the browsers of users who view the comment.

8. SQL Injection

Description: Occurs when an application allows untrusted input to be included in SQL queries.

Impact: Attackers can manipulate queries, leading to unauthorized data access or destruction.

Example: An application that does not properly sanitize user inputs allows an attacker to extract all user records.

9. External Control of File Name or Path

Description: Refers to user input being used to control file names or paths without proper validation.

Impact: Can lead to file exposure or unauthorized file access.

Example: An attacker modifies a filename in a URL to access sensitive files on the server.

10. Generation of Error Message Containing Sensitive Information

Description: Occurs when error messages reveal sensitive information about the system or its configuration.

Impact: Attackers can use this information to exploit vulnerabilities in the application.

Example: An error message that discloses the database schema or internal API structure.

11. Unprotected Storage of Credentials

Description: Storing credentials (like passwords or tokens) without encryption or protection.

Impact: Compromised credentials can lead to unauthorized access to accounts or systems.

Example: Storing user passwords in plaintext in a database.

12. Trust Boundary Violation

Description: Occurs when the application does not properly verify the integrity and authenticity of inputs crossing trust boundaries.

Impact: Attackers can manipulate data or actions between the client and server.

Example: An application trusts data from an external source without validation, leading to data manipulation.

13. Insufficiently Protected Credentials

Description: Refers to credentials that are not adequately protected by strong security measures.

Impact: Can lead to unauthorized access and exploitation of sensitive data.

Example: Storing API keys in client-side JavaScript, making them accessible to anyone.

14. Restriction of XML External Entity Reference

Description: Occurs when XML parsers allow external entity references, which can be exploited for data exfiltration or denial of service.

Impact: Attackers can read files on the server or perform other malicious actions.

Example: An attacker sends a specially crafted XML that reads sensitive files on the server.

15. Vulnerable and Outdated Components

Description: Using libraries or components that are outdated or have known vulnerabilities.

Impact: Can lead to exploitation of known vulnerabilities in those components.

Example: An application using an outdated version of Express.js with a known security flaw.

16. Improper Validation of Certificate with Host Mismatch

Description: Occurs when an application fails to validate SSL/TLS certificates correctly.

Impact: Can lead to man-in-the-middle attacks, where attackers intercept and modify communications.

Example: An application accepts any SSL certificate without verifying the host.

17. Improper Authentication

Description: Refers to flaws in authentication mechanisms that allow unauthorized access.

Impact: Attackers can impersonate legitimate users, gaining unauthorized access to sensitive data.

Example: An application allows users to access resources without proper session validation.

18. Session Fixation

Description: An attack where an attacker sets a user’s session identifier before the user logs in.

Impact: The attacker can hijack the user’s session after they log in.

Example: An attacker sends a link with a predetermined session ID and tricks the user into using it.

19. Inclusion of Functionality from Untrusted Control

Description: Using libraries or code from untrusted sources without validation.

Impact: Can lead to the introduction of malicious code or vulnerabilities.

Example: Importing a third-party library from an unverified source that contains a backdoor.

20. Download of Code Without Integrity Check

Description: Downloading and executing code or dependencies without verifying their integrity.

Impact: Can lead to executing malicious or compromised code.

Example: Installing a package from npm without checking the source or version integrity.

21. Deserialization of Untrusted Data

Description: The process of deserializing data from untrusted sources without validation.

Impact: Attackers can send crafted data to execute arbitrary code or manipulate application behavior.

Example: An application deserializes user-supplied JSON without validating its structure, leading to code execution.

22. Insufficient Logging

Description: Lack of adequate logging mechanisms that can help trace malicious activities.

Impact: Makes it difficult to detect and respond to security incidents.

Example: An application logs only errors without tracking user actions or authentication attempts.

23. Improper Output Neutralization for Logs

Description: Failing to properly escape or sanitize output data that is logged.

Impact: Can lead to log injection attacks, where attackers insert malicious content into logs.

Example: Logging user input directly without sanitization, allowing an attacker to manipulate log file content.

24. Omission of Security-relevant Information

Description: Not providing necessary security information in logs or alerts.

Impact: Makes it difficult to assess the security posture or incident responses.

Example: Failing to log failed login attempts, leading to undetected brute-force attacks.

25. Sensitive Information into Log File

Description: Logging sensitive data (like passwords or personal information) in log files.

Impact: Compromised logs can lead to data breaches and exploitation of sensitive information.

Example: An application logs user passwords on failed login attempts.

26. Server-Side Request Forgery (SSRF)

Description: An attack where an attacker can make requests from the server, potentially accessing internal services.

Impact: Can lead to unauthorized access to internal services, data leaks, or exploitation of services.

Example: An attacker crafts a request that makes the server request sensitive internal resources.
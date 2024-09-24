1. Exposure of Sensitive Information

Description: Sensitive data like passwords, API keys, or personal information is exposed unintentionally via logs, error messages, or API responses.

Impact: Attackers can gain access to confidential information, which can lead to identity theft, unauthorized access, or data breaches.

Example: Logging a user's password in plain text during the authentication process.

2. Insertion of Sensitive Information Into Sent Data

Description: Sensitive information is inserted into HTTP headers or URL parameters unintentionally.

Impact: Attackers intercept this information during transmission, leading to unauthorized data access or attacks like session hijacking.

Example: Including an API key as a URL parameter instead of a secure header.

3. Cross-Site Request Forgery (CSRF)

Description: A malicious website tricks a user's browser into sending unintended requests to a vulnerable site where the user is authenticated.

Impact: Attackers can perform unauthorized actions on behalf of the victim.

Example: A banking website without CSRF protection allows a malicious actor to perform a fund transfer by tricking the victim into clicking a link.

4. Use of Hard-coded Password

Description: A password is embedded directly in the source code, making it accessible to anyone who reads the code.

Impact: Attackers can retrieve the hard-coded password and use it to gain unauthorized access to systems.

Example: Storing a database admin password directly in a Go code file that is later pushed to a public GitHub repository.

5. Broken or Risky Crypto Algorithm

Description: Using outdated or weak cryptographic algorithms that are vulnerable to attacks.

Impact: Sensitive information such as passwords or secure communications can be decrypted or tampered with by attackers.

Example: Using MD5 hashing to store user passwords, which can be easily cracked.

6. Insufficient Entropy

Description: The use of weak random number generation that can be predictable.

Impact: Predictable values can lead to easy exploitation, especially in cryptographic contexts like session tokens or encryption keys.

Example: Using Go's math/rand package to generate cryptographic keys instead of crypto/rand.

7. Cross-Site Scripting (XSS)

Description: Injecting malicious scripts into web pages viewed by other users.

Impact: Attackers can steal cookies, impersonate users, or deface websites.

Example: A comment section that does not sanitize user input allows a malicious actor to insert <script> tags that execute JavaScript on another user's 
browser.

8. SQL Injection

Description: Unsanitized user input is used directly in SQL queries, allowing attackers to manipulate the database.

Impact: Attackers can view, delete, or modify database data, potentially gaining control over the application.

Example: In Go, using string concatenation in SQL queries without parameterized queries:
go
Copy code
db.Query(fmt.Sprintf("SELECT * FROM users WHERE username='%s'", username))

9. External Control of File Name or Path

Description: An attacker controls file paths, leading to file disclosure or manipulation.

Impact: Attackers can access sensitive files or modify system files.

Example: A web app that accepts user input for file paths, which allows an attacker to access ../../../etc/passwd (path traversal).

10. Generation of Error Message Containing Sensitive Information

Description: Detailed error messages reveal sensitive information like stack traces, server configurations, or database structure.

Impact: Attackers use this information to craft more effective attacks.

Example: Displaying a detailed error message containing SQL query structure when a query fails.

11. Unprotected Storage of Credentials

Description: Storing credentials in insecure locations such as plain-text files or weakly encrypted databases.

Impact: Attackers can access these credentials and use them to gain unauthorized access to the system.

Example: Storing user passwords in a plain-text file on the server instead of hashing them.

12. Trust Boundary Violation

Description: Data crossing trust boundaries (e.g., user input sent to a database) without proper validation or sanitization.

Impact: Leads to injection attacks, data leaks, or unauthorized actions.

Example: Directly passing unsanitized user input to an internal API expecting trusted data.

13. Insufficiently Protected Credentials

Description: Weak encryption or improper protection of credentials.

Impact: Attackers can recover credentials, leading to unauthorized access to systems or accounts.

Example: Storing password hashes with weak algorithms like SHA-1 instead of bcrypt or Argon2.

14. Restriction of XML External Entity Reference

Description: When an XML parser processes external entities, attackers can exploit it to read files or perform SSRF attacks.

Impact: Attackers can read sensitive files or access internal systems via SSRF.

Example: Using an unprotected XML parser in Go’s encoding/xml package.

15. Vulnerable and Outdated Components

Description: Using libraries or components with known vulnerabilities.

Impact: Attackers can exploit these vulnerabilities to compromise the application.

Example: Relying on an old version of a Go library that has an RCE vulnerability.

16. Improper Validation of Certificate with Host Mismatch

Description: Failing to validate that the server certificate matches the intended hostname.

Impact: Attackers can intercept secure communications using a man-in-the-middle attack.

Example: Skipping hostname verification in TLS connections.

17. Improper Authentication

Description: Authentication mechanisms are weak or improperly implemented.

Impact: Attackers can impersonate users, leading to unauthorized actions.

Example: Using predictable session tokens or weak password reset mechanisms.

18. Session Fixation

Description: Attackers can fixate a user's session ID before the user logs in, leading to session hijacking.

Impact: Attackers can take control of a valid user session after login.

Example: Reusing the same session ID before and after login, without generating a new session on authentication.

19. Inclusion of Functionality from Untrusted Control

Description: Using code from untrusted sources, which could include malicious or vulnerable components.

Impact: Malicious code can execute with application permissions.

Example: Downloading a Go package from an untrusted repository without validating its integrity.

20. Download of Code Without Integrity Check

Description: Downloading third-party code without verifying its integrity (e.g., no checksum or signature validation).

Impact: Attackers could inject malicious code during the download process.

Example: Fetching a Go dependency without checking its cryptographic hash.

21. Deserialization of Untrusted Data

Description: Deserializing data from untrusted sources, potentially allowing attackers to execute arbitrary code.

Impact: Remote code execution or data tampering.

Example: Unmarshalling untrusted JSON or XML data in Go applications using json.Unmarshal or xml.Unmarshal.

22. Insufficient Logging

Description: Failing to log significant events like failed login attempts, unauthorized access, or suspicious activity.

Impact: Makes it difficult to detect security breaches or investigate incidents.

Example: No logs generated when an invalid login attempt is made.

23. Improper Output Neutralization for Logs

Description: Failing to sanitize log entries, which could lead to log injection or tampering.

Impact: Attackers can inject misleading or malicious data into logs.

Example: Logging unsanitized user input that includes special characters or control sequences.

24. Omission of Security-Relevant Information

Description: Critical security-relevant events are not logged, such as access to sensitive data or configuration changes.

Impact: Attackers can exploit this lack of visibility to hide their activities.

Example: No log entries generated when sensitive user data is accessed.

25. Sensitive Information into Log File

Description: Sensitive information, like passwords or tokens, is written to log files.

Impact: Attackers or unauthorized users accessing logs can extract confidential information.

Example: Logging full API request bodies, including sensitive tokens or passwords.

26. Server-Side Request Forgery (SSRF)

Description: An attacker tricks the server into making unintended HTTP requests to internal or external systems.

Impact: Attackers can access internal services, databases, or private networks.

Example: Exploiting an API that fetches URLs based on user input to request internal services like http://localhost/admin

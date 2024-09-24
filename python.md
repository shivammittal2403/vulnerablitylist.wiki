1. Exposure of Sensitive Information

Description: This occurs when sensitive data (like passwords, credit card numbers, or personal information) is accessible to unauthorized users.

Impact: Leads to data breaches, identity theft, and loss of trust in the system.

Example: A web application exposing user profile data through an unsecured API endpoint.

2. Insertion of Sensitive Information Into Sent Data

Description: Occurs when sensitive information is inadvertently included in messages sent over the network, such as headers or cookies.

Impact: Risk of interception by attackers, leading to data breaches.

Example: An application includes a user's password in a URL query string during an API call.

3. Cross-Site Request Forgery (CSRF)

Description: An attack that tricks the user’s browser into executing unwanted actions on a web application in which the user is authenticated.

Impact: Can lead to unauthorized transactions or data changes.

Example: A user unknowingly clicks on a link that changes their account email while logged into a banking site.

4. Use of Hard-coded Password

Description: When applications contain passwords embedded in their source code, making them easily discoverable.

Impact: If the code is exposed, attackers can gain access to systems and data.

Example: An application with a default admin password hard-coded in its configuration file.

5. Broken or Risky Crypto Algorithm

Description: Utilizing outdated or weak encryption algorithms that are susceptible to attacks.

Impact: Data confidentiality and integrity are compromised.

Example: Using MD5 for hashing passwords, which can be cracked easily.

6. Insufficient Entropy

Description: The randomness used in cryptographic functions is too low, making them predictable.

Impact: Weakens cryptographic operations, allowing attackers to guess keys or tokens.

Example: Generating session tokens using predictable values such as timestamps.

7. Cross-Site Scripting (XSS)

Description: A vulnerability that allows attackers to inject malicious scripts into webpages viewed by users.

Impact: Can lead to data theft, session hijacking, and spreading of malware.

Example: An attacker injects a script that captures user keystrokes on a forum.

8. SQL Injection

Description: An attack that allows an attacker to execute arbitrary SQL code on a database by injecting malicious SQL statements.

Impact: Can lead to data leakage, loss, and corruption.

Example: Inputting '; DROP TABLE users; -- into a login form to delete a user database.

9. External Control of File Name or Path

Description: When an application allows users to control file paths or names that are processed or accessed.

Impact: May allow attackers to access sensitive files or execute arbitrary code.

Example: A web application allowing users to download files based on user input without proper validation.

10. Generation of Error Message Containing Sensitive Information

Description: Applications that reveal sensitive information in error messages.

Impact: Provides attackers with valuable information about the application structure and data.

Example: An error message revealing the database schema or stack traces.

11. Unprotected Storage of Credentials

Description: Storing credentials in an unprotected manner, such as in plain text.

Impact: Leads to unauthorized access if the storage is compromised.

Example: A mobile app saving user passwords in plain text files.

12. Trust Boundary Violation

Description: Occurs when applications fail to enforce security boundaries, allowing unauthorized actions.

Impact: May lead to unauthorized data access and manipulation.

Example: An internal API can be accessed directly from the public internet without authentication.


13. Insufficiently Protected Credentials

Description: When credentials are stored or transmitted in an insecure manner.

Impact: Easy for attackers to capture or misuse credentials.

Example: Transmitting login credentials over HTTP instead of HTTPS.

14. Restriction of XML External Entity Reference

Description: Failing to properly configure XML parsers, leading to attacks that exploit external entities.

Impact: Can lead to data leakage and DoS attacks.

Example: An attacker exploiting XXE vulnerabilities to read sensitive files on the server.

15. Vulnerable and Outdated Components

Description: Using outdated software components with known vulnerabilities.

Impact: Increases the risk of exploitation by attackers.

Example: A web application running an outdated version of a content management system with known vulnerabilities.


16. Improper Validation of Certificate with Host Mismatch

Description: Failing to correctly validate SSL/TLS certificates against the intended hostname.

Impact: Can lead to Man-in-the-Middle (MitM) attacks.

Example: A browser accepting a certificate for example.com while visiting malicious.com.

17. Improper Authentication

Description: Inadequate mechanisms for verifying user identity.

Impact: Can allow unauthorized access to systems and data.

Example: An application that allows login with just a username without a password.

18. Session Fixation

Description: An attack that allows an attacker to hijack a user's session by forcing the user to use a specific session ID.

Impact: Can lead to unauthorized actions being performed on behalf of the user.

Example: An attacker sends a link with a predefined session ID, and the user unknowingly uses it.

19. Inclusion of Functionality from Untrusted Control


Description: When applications include code or data from untrusted sources.

Impact: May introduce vulnerabilities or malicious code.

Example: A web application pulling in user-generated content without sanitization.

20. Download of Code Without Integrity Check

Description: Not verifying the integrity of downloaded code or libraries.

Impact: Increases the risk of executing compromised or malicious code.

Example: Automatically downloading third-party libraries without checking signatures.

21. Deserialization of Untrusted Data

Description: Accepting serialized data from untrusted sources and deserializing it without validation.

Impact: Can lead to remote code execution and data tampering.

Example: An attacker modifies a serialized object to execute arbitrary code when deserialized.

22. Insufficient Logging

Description: Failing to log important security events and actions.

Impact: Makes it difficult to detect and respond to incidents.

Example: An application does not log failed login attempts.

23. Improper Output Neutralization for Logs

Description: Failing to properly encode output sent to logs, which can lead to log injection attacks.

Impact: Can compromise log integrity and readability.

Example: An attacker inserts control characters in log entries to manipulate log parsing.

24. Omission of Security-relevant Information

Description: Not including critical security information in documentation or communication.

Impact: Hinders effective security measures and response planning.

Example: Not documenting known vulnerabilities and their mitigations in a software release.

25. Sensitive Information into Log File

Description: Logging sensitive data, such as passwords or credit card numbers, in log files.

Impact: Risks exposure of sensitive information if logs are accessed by unauthorized users.

Example: An application logging user passwords on failed login attempts.

26. Server-Side Request Forgery (SSRF)

Description: An attack that tricks the server into making unauthorized requests to internal or external resources.

Impact: Can lead to unauthorized data access and internal network attacks.

Example: An attacker sends a request that makes the server fetch sensitive data from a private network.

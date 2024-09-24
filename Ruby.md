1. Exposure of Sensitive Information

Description: Occurs when sensitive data is unintentionally disclosed, leading to unauthorized access.

Impact: Can lead to identity theft, financial loss, or unauthorized access to systems.

Example: A web application discloses user passwords in a debug log that is accessible by unauthorized users.

2. Insertion of Sensitive Information Into Sent Data

Description: Involves including sensitive information in data sent over a network.

Impact: Can lead to interception and misuse of sensitive data.

Example: Sending credit card numbers in plain text in an HTTP request instead of using HTTPS.

3. Cross-Site Request Forgery (CSRF)

Description: An attacker tricks a user into executing unwanted actions on a web application in which they are authenticated.

Impact: Can lead to unauthorized transactions, changes in user settings, or data manipulation.

Example: An attacker sends a link that causes a logged-in user to transfer funds from their account to the attacker's account.


4. Use of Hard-coded Password

Description: Hard-coding sensitive information like passwords in the source code.

Impact: If the source code is exposed, attackers can easily access the system.

Example: A web application has a hard-coded admin password in the code, which is published on a public repository.

5. Broken or Risky Crypto Algorithm

Description: Use of weak or outdated encryption algorithms that can be easily broken.

Impact: Compromised data confidentiality and integrity.

Example: Using DES (Data Encryption Standard) for encrypting sensitive data, which is no longer considered secure.

6. Insufficient Entropy

Description: Low randomness in cryptographic keys or tokens.

Impact: Increases the risk of brute-force attacks.

Example: Using predictable values like the current timestamp as a cryptographic seed.

7. Cross-Site Scripting (XSS)

Description: An attacker injects malicious scripts into webpages viewed by users.

Impact: Can lead to data theft, session hijacking, and defacement of web applications.

Example: A comment section that allows users to input HTML tags without sanitization, enabling the execution of JavaScript code.

8. SQL Injection

Description: An attacker manipulates SQL queries by injecting malicious SQL code.

Impact: Can lead to unauthorized access, data manipulation, or deletion.

Example: A web form that accepts user input without proper sanitization, allowing an attacker to execute arbitrary SQL commands.

9. External Control of File Name or Path

Description: An attacker can control file paths in a program, leading to unauthorized file access.

Impact: Can lead to unauthorized reading, writing, or execution of files.

Example: A web application allows users to upload files without validating the filename, which could allow overwriting critical system files.

10. Generation of Error Message Containing Sensitive Information

Description: Error messages reveal sensitive information about the application or its environment.

Impact: Attackers can use this information to exploit vulnerabilities.

Example: An error message discloses database structure or API keys when an exception occurs.

11. Unprotected Storage of Credentials

Description: Storing passwords and sensitive information in an insecure manner.

Impact: Can lead to data breaches and unauthorized access to user accounts.

Example: Storing user passwords in plain text in a database.

12. Trust Boundary Violation

Description: Failure to maintain clear boundaries between different trust levels in a system.

Impact: Can lead to unauthorized access or actions by untrusted users.

Example: Allowing untrusted input to affect system configuration or sensitive operations.

13. Insufficiently Protected Credentials

Description: Inadequate protection of user credentials, such as weak hashing or no hashing.

Impact: Compromised user accounts and increased risk of data breaches.

Example: Storing passwords using weak algorithms like MD5 without salting.

14. Restriction of XML External Entity Reference

Description: Improperly configured XML parsers that allow for external entities to be referenced.

Impact: Can lead to exposure of internal files or services.

Example: An attacker crafts XML data that references internal resources, leading to information disclosure.

15. Vulnerable and Outdated Components

Description: Using outdated libraries or components that have known vulnerabilities.

Impact: Increases the risk of exploitation through known vulnerabilities.

Example: A web application using an outdated version of a popular framework with known security flaws.

16. Improper Validation of Certificate with Host Mismatch

Description: Failing to verify that a certificate matches the intended hostname.

Impact: Increases the risk of man-in-the-middle (MitM) attacks.

Example: Accepting a certificate for example.com when the user is visiting test.example.com.

17. Improper Authentication

Description: Failing to implement proper authentication measures.

Impact: Allows unauthorized access to systems and sensitive data.

Example: An application allowing access based on weak passwords or no password at all.

18. Session Fixation

Description: An attacker sets a user's session identifier before the user logs in.

Impact: Can lead to unauthorized access if the attacker can predict or set a session ID.

Example: An attacker tricks a user into logging in with a pre-set session ID, allowing the attacker to hijack the session.

19. Inclusion of Functionality from Untrusted Control

Description: Incorporating code or components from untrusted sources.

Impact: Increases the risk of injecting malicious functionality into the application.

Example: Including third-party libraries without proper vetting or validation.

20. Download of Code Without Integrity Check

Description: Failing to verify the integrity of downloaded code.

Impact: Increases the risk of executing malicious code.

Example: Downloading and executing a script without verifying its checksum.

21. Deserialization of Untrusted Data

Description: Accepting serialized data from untrusted sources without validation.

Impact: Can lead to remote code execution or data manipulation.

Example: A web application unserializes user input directly, allowing an attacker to execute arbitrary code.

22. Insufficient Logging

Description: Failing to log important security-related events.

Impact: Hinders the ability to detect and respond to incidents.

Example: Not logging failed login attempts, making it difficult to detect brute-force attacks.

23. Improper Output Neutralization for Logs

Description: Logging unfiltered user input that could contain harmful data.

Impact: Could lead to log injection attacks, making logs unreliable.

Example: An attacker inputs malicious data into a logging system that can manipulate log files.

24. Omission of Security-relevant Information

Description: Not providing essential security-related information to users or admins.

Impact: Reduces awareness and ability to respond to security incidents.

Example: Not informing users about potential security vulnerabilities in the application.

25. Sensitive Information into Log File

Description: Logging sensitive information such as passwords or credit card numbers.

Impact: Can lead to data leaks if logs are accessed by unauthorized individuals.

Example: Logging full credit card numbers in transaction logs.

26. Server-Side Request Forgery (SSRF)

Description: An attacker sends crafted requests from a server to internal resources.

Impact: Can lead to unauthorized access to internal services and data.

Example: A web application that fetches data from URLs provided by users could be tricked into accessing internal APIs.
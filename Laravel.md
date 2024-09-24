1. Cross-Site Scripting (XSS)

Description: XSS vulnerabilities occur when an application allows users to inject malicious scripts into web pages viewed by other users. This can happen if the application does not properly sanitize user inputs.

Impact: Attackers can steal cookies, session tokens, or other sensitive information, potentially leading to account takeover and data breaches.

Example: An attacker submits a script in a comment section that, when executed, sends the user’s session cookie to the attacker’s server.

2. SQL Injection

Description: SQL injection occurs when an application allows untrusted data to be sent to a SQL query, allowing attackers to manipulate the database.

Impact: Attackers can view, modify, or delete database data, which can lead to unauthorized access and data loss.

Example: An attacker inputs '; DROP TABLE users;-- into a login form, which could delete the entire users table if the input is not properly sanitized.

3. Broken Access Control

Description: This vulnerability arises when an application does not properly enforce access controls, allowing unauthorized users to access restricted 
resources.

Impact: Users may gain unauthorized access to sensitive data or functions, potentially leading to data breaches or system misuse.

Example: A user is able to access admin functionalities simply by modifying a URL parameter (e.g., changing /user/123 to /admin).

4. Cryptographic Failures

Description: Cryptographic failures occur when algorithms or implementations of cryptographic protocols are weak or improperly used.

Impact: Sensitive data may be exposed or compromised, leading to unauthorized access and data breaches.

Example: Storing passwords using a weak hashing algorithm (like MD5) instead of a strong one (like bcrypt) makes it easier for attackers to crack the passwords.

5. Insecure Design

Description: Insecure design refers to flaws in an application's architecture that expose it to security risks.

Impact: This may allow attackers to exploit design weaknesses to bypass security controls.

Example: A web application that does not have a secure authentication process (e.g., lacking multi-factor authentication) can be more easily compromised.

6. Security Misconfiguration

Description: This vulnerability occurs when security settings are not defined, implemented, or maintained correctly.

Impact: Attackers can exploit misconfigurations to gain unauthorized access or launch attacks.

Example: A web server configured with default credentials or an exposed admin interface may allow attackers to gain full control over the system.

7. Vulnerable and Outdated Components

Description: Using outdated software or components can introduce known vulnerabilities into applications.

Impact: Attackers can exploit these vulnerabilities to gain unauthorized access or execute code on the system.

Example: An application using an outdated version of a framework (like Laravel) that has known security vulnerabilities could be targeted by attackers.

8. Identification and Authentication Failures

Description: This vulnerability involves failures in user identification and authentication processes, such as weak passwords or ineffective session management.

Impact: Attackers can impersonate users or gain unauthorized access to sensitive data.

Example: An application that allows users to guess passwords indefinitely without locking accounts is susceptible to brute-force attacks.

9. Software and Data Integrity Failures

Description: This vulnerability arises when applications do not adequately ensure that software and data have not been tampered with.

Impact: Attackers may introduce malicious software or corrupt data, leading to data loss or compromised functionality.

Example: An application that downloads updates without verifying their integrity may install malicious software if the update has been tampered with.

10. Security Logging and Monitoring Failures

Description: Inadequate logging and monitoring can prevent organizations from detecting and responding to security incidents effectively.

Impact: Without proper logs, it becomes difficult to investigate incidents, potentially leading to prolonged exposure to vulnerabilities.

Example: If an application fails to log failed login attempts, it may miss signs of a brute-force attack.

11. Server-Side Request Forgery (SSRF)

Description: SSRF vulnerabilities occur when an application allows an attacker to send unauthorized requests from the server to internal or external 
resources.

Impact: Attackers can exploit SSRF to access internal services, retrieve sensitive data, or interact with resources behind a firewall.

Example: An attacker submits a URL to an internal API in a parameter that the application processes, allowing the attacker to retrieve sensitive data from an internal server.
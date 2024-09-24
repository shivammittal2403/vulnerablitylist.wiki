Welcome to the vulnerablitylist wiki!

Android

  Java

1. Improper Platform Usage
This refers to the incorrect use of Android's APIs, platform features, or components. Developers may misuse the Android SDK, for instance, by not following best practices in using permissions or data handling mechanisms. Examples include failing to declare permissions in the manifest or not correctly handling lifecycle events.

2. Insecure Data Storage
Storing sensitive data on the device without adequate encryption or security measures can expose the data to attackers. This includes storing passwords, tokens, or personal information in easily accessible places like SharedPreferences, SQLite databases, or the file system without encryption. An attacker with access to the device or a malicious app can retrieve this data.

3. Insecure Communication
This vulnerability arises when sensitive data is transmitted over the network without proper encryption or secure protocols (e.g., HTTPS). Insecure communication can allow attackers to intercept data, leading to man-in-the-middle (MITM) attacks, where sensitive information such as login credentials or payment information could be stolen.

4. Insecure Authentication
Weak or flawed authentication mechanisms can allow unauthorized users to gain access to the app or data. This includes improper session management, storing authentication tokens insecurely, or using easily guessable credentials. Poor implementation of multi-factor authentication (MFA) or token-based authentication can also lead to security risks.

5. Insufficient Cryptography
Weak or improperly implemented cryptography can fail to protect sensitive data. This includes using outdated or insecure algorithms, poorly managing encryption keys, or failing to encrypt sensitive data altogether. If cryptographic functions are implemented incorrectly, attackers may easily break the encryption to gain access to confidential information.

6. Insecure Authorization
This occurs when an app does not properly enforce access control, allowing users to access functions or data they are not authorized for. For instance, an app might allow regular users to access administrative features or data by manipulating the request or URL, leading to privilege escalation.

7. Client Code Quality
Poorly written client-side code can introduce vulnerabilities. This includes writing insecure code, hardcoding sensitive information (such as API keys or credentials) directly in the app, or leaving debugging information that attackers can exploit. Additionally, unhandled exceptions, lack of proper input validation, and poorly structured code can be exploited by attackers.

8. Code Tampering
Android applications are often subject to reverse engineering, and attackers may modify (or "tamper with") the app's code to introduce malicious functionality. This could include bypassing security mechanisms, injecting malware, or altering the app’s behavior to steal data or escalate privileges. Common countermeasures involve code obfuscation and tamper detection mechanisms.

9. Reverse Engineering
Attackers can use tools to decompile an Android app's APK file and analyze the code, often leading to the discovery of sensitive data like cryptographic keys, algorithms, or server endpoints. Reverse engineering makes it easier for attackers to understand how the app works, find vulnerabilities, or create unauthorized copies of the app.

10. Extraneous Functionality
This refers to hidden or unnecessary features left in the code, which developers may have added for testing or debugging but forgot to remove. Such functionality might include backdoor access, development endpoints, or test user credentials. If discovered by attackers, these features can be exploited to gain unauthorized access to the app or its data.

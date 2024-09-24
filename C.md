1. Buffer Overflow

Description: A buffer overflow occurs when a program writes more data to a block of memory, or buffer, than it was allocated for. This can overwrite 
adjacent memory.

Impact: Attackers can execute arbitrary code, crash the program, or gain unauthorized access to system resources.

Example: An attacker sends a string longer than the buffer size in a C program, leading to control of the execution flow, often redirecting it to 
malicious code.

2. Null Pointer Dereference

Description: This vulnerability arises when a program dereferences a pointer that is null, leading to unintended behavior.

Impact: Can cause application crashes or unexpected behavior, potentially leading to Denial of Service (DoS).

Example: A web application tries to access user details using a pointer without checking if the pointer is null, leading to a crash.

3. Integer Overflow/Underflow

Description: Integer overflow occurs when a calculation exceeds the maximum limit of the integer type, while underflow happens when it goes below its 
minimum limit.

Impact: Attackers can exploit these to manipulate data and bypass security checks, potentially leading to arbitrary code execution.

Example: A banking application using an 8-bit integer for transaction counts may wrap around from 255 to 0, allowing attackers to exploit this to reset balances.

4. Denial-of-Service (DoS)

Description: A DoS attack aims to make a service unavailable to its intended users by overwhelming it with traffic or exploiting vulnerabilities.

Impact: Disruption of service, potential financial loss, and damage to reputation.

Example: An attacker sends massive amounts of requests to a web server, exhausting its resources and causing it to crash.

5. Format String Vulnerability

Description: This occurs when user input is improperly handled as a format string in functions like printf(), leading to unexpected behavior.

Impact: Can lead to information disclosure, memory corruption, or arbitrary code execution.

Example: A program that uses user input directly in a printf() call can allow an attacker to read memory contents or execute arbitrary code.

6. Insecure Cryptography

Description: Refers to the use of weak or outdated cryptographic algorithms or improper implementation of cryptography.

Impact: Data can be easily compromised, leading to unauthorized access or data breaches.

Example: Using outdated algorithms like MD5 or SHA1 for hashing passwords makes them vulnerable to collision attacks.

7. Memory Corruption

Description: Occurs when a program incorrectly modifies the memory structure, leading to unpredictable behavior.

Impact: Can lead to crashes, data corruption, or arbitrary code execution.

Example: A flaw in memory management allows a program to overwrite critical memory areas, leading to a crash or exploit.

8. Code Injection

Description: This vulnerability occurs when an attacker is able to insert malicious code into a program, which is then executed by the system.

Impact: Can lead to unauthorized access, data theft, or complete system compromise.

Example: An SQL injection allows an attacker to run arbitrary SQL commands on the database through unsanitized user inputs.

9. DLL Hijacking

Description: Occurs when an attacker places a malicious DLL file in a directory where a legitimate application is looking for its DLL files.

Impact: Allows attackers to execute arbitrary code within the context of the application.

Example: An application designed to load a DLL from its installation directory is tricked into loading a malicious version of the DLL.

10. Use After Free

Description: This vulnerability happens when a program continues to use a pointer after the memory it points to has been freed.

Impact: Can lead to arbitrary code execution or crashes.

Example: A web server that improperly manages memory might still reference a pointer after the memory has been released, leading to undefined behavior.

11. Uninitialized Variables

Description: Occurs when a program uses variables that have not been initialized, leading to unpredictable behavior.

Impact: Can result in data corruption, crashes, or security vulnerabilities due to unintended data being used.

Example: A function that relies on user input without initializing its internal variables may produce erratic output.

12. Race Conditions

Description: This vulnerability occurs when multiple threads or processes access shared resources concurrently, leading to unpredictable results.

Impact: Can result in data inconsistency, security breaches, or application crashes.

Example: A banking application that allows concurrent access to account balances without proper locking mechanisms can lead to incorrect balances.

13. Insecure File Operations

Description: Refers to the improper handling of file operations, including inadequate permissions and checks.

Impact: Can allow unauthorized access to files, leading to data leaks or loss.

Example: A web application allows users to upload files but does not check for file types or size limits, leading to potential exploits.

14. API Hooking

Description: Involves intercepting API calls made by an application to alter its behavior.

Impact: Can be used for malicious purposes, such as stealing sensitive data or altering application functionality.

Example: A malware program hooks API calls to capture user input without detection, potentially stealing passwords.

15. TOCTOU (Time of Check to Time of Use)

Description: This vulnerability occurs when a resource is checked for validity before use but can be altered by an attacker in the interim.

Impact: Can lead to unauthorized access or data corruption.

Example: A program checks if a file exists before accessing it; if an attacker replaces the file in between the check and access, it could lead to 
unintended consequences.
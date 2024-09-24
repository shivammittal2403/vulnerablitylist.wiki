CPP

1. Buffer Overflow
Description: Buffer overflow occurs when data is written beyond the bounds of allocated memory. In C++, this typically happens when arrays or buffers are not properly sized or validated.

Impact: It can lead to crashes, data corruption, or even allow attackers to execute arbitrary code by overwriting the control flow of the application (e.g., return addresses).
Example:

char buffer[10];
strcpy(buffer, "This string is too long for the buffer!");
The string exceeds the buffer's capacity, causing a buffer overflow.

2. Null Pointer Dereference
Description: Occurs when a program attempts to read or write to memory at address 0x0, which is reserved for null pointers.

Impact: Dereferencing null pointers typically causes a crash, leading to denial-of-service or unintended behavior.
Example:

int *ptr = nullptr;
*ptr = 42;  // Dereferencing a null pointer, causing a crash

3. Integer Overflow/Underflow
Description: Happens when an arithmetic operation results in a value that exceeds the range of the data type. Overflow occurs with values larger than the maximum; underflow occurs with values smaller than the minimum.

Impact: It can lead to incorrect calculations, crashes, or vulnerabilities in security-critical code.
Example:

unsigned int x = 4294967295;  // Max value of unsigned int
x += 1;  // Overflow, wraps around to 0

4. Denial-of-Service (DoS)
Description: A DoS attack targets system resources (CPU, memory, disk, etc.) to make the service unavailable to legitimate users.

Impact: DoS attacks can crash applications or slow them down significantly, making them unresponsive.
Example:

while(true) {
  malloc(1000000);  // Unbounded memory allocation leading to DoS
}

5. Format String
Description: Happens when user-controlled input is passed directly to functions that take format strings (printf, sprintf, etc.) without validation. This can lead to unexpected behavior or even code execution.

Impact: It can leak sensitive information or allow arbitrary code execution.
Example:

char userInput[100];
scanf("%s", userInput);
printf(userInput);  // Dangerous! User can craft malicious format strings

6. Insecure Cryptography
Description: Using weak or outdated cryptographic algorithms (e.g., MD5, DES), or improper implementation of cryptographic procedures.

Impact: It can lead to data breaches, allowing attackers to decrypt sensitive information or forge cryptographic signatures.
Example:

// Using MD5, a broken hash function
std::string hash = MD5("password");

7. Memory Corruption
Description: Occurs when a program modifies areas of memory it shouldn’t, often due to bugs like buffer overflows, use-after-free, or race conditions.

Impact: It can cause crashes, unpredictable behavior, or give attackers control over the program's execution flow.
Example:

char *buffer = (char*) malloc(10);
free(buffer);
strcpy(buffer, "after free");  // Writing after freeing memory

8. Code Injection
Description: Code injection occurs when untrusted input is executed as code by the program, often by exploiting input validation flaws.

Impact: Can allow attackers to execute arbitrary commands on the system, leading to a complete compromise.
Example:

system("ls " + userInput);  // Malicious input can inject system commands

9. DLL Hijacking
Description: Occurs when an attacker places a malicious DLL in the directory where an application expects a trusted one, causing the application to load the malicious DLL.

Impact: The attacker can gain full control over the application, leading to code execution, privilege escalation, or data theft.
Example:

LoadLibrary("trusted.dll");  // Attacker places a fake trusted.dll in path

10. Use After Free
Description: Happens when memory is freed but later accessed, leading to undefined behavior. This can happen due to mistakes in memory management.

Impact: Can cause crashes, memory corruption, or security vulnerabilities like remote code execution.
Example:

char* ptr = (char*)malloc(100);
free(ptr);
strcpy(ptr, "Use after free!");  // Dangerous!

11. Uninitialized Variables
Description: Occurs when variables are used without being initialized, leading to unpredictable behavior or security issues.

Impact: It may cause the application to behave erratically or expose sensitive information.
Example:

int x;
if (x == 10) {  // Uninitialized variable
  // Behavior is undefined
}

12. Race Conditions
Description: Happens when two or more threads or processes attempt to modify shared resources concurrently without proper synchronization.

Impact: It can lead to unpredictable results, data corruption, or security flaws.
Example:

void increment(int &x) { x++; }
std::thread t1(increment, std::ref(x));
std::thread t2(increment, std::ref(x));  // Race condition on x

13. Insecure File Operations
Description: Insecure handling of file operations, such as improper permission settings or lack of validation on file paths.

Impact: Attackers can gain unauthorized access, modify files, or inject malicious files into the system.
Example:

std::ofstream file("userInput.txt");  // Malicious path traversal can occur

14. API Hooking
Description: Hooking involves intercepting calls to an API to modify or monitor its behavior. Malicious hooking can allow attackers to tamper with the normal flow of an application.

Impact: It can be used to monitor sensitive operations or alter program behavior maliciously.
Example:

// Example of API hooking (this is abstract, usually done with tools)
originalFunction = hookFunction(targetAPI);

15. TOCTOU (Time of Check to Time of Use)
Description: A race condition vulnerability where the state of a resource changes between its check (e.g., access validation) and its use, allowing attackers to manipulate the resource between those actions.

Impact: It can allow unauthorized access, privilege escalation, or data tampering.
Example:

struct stat fileStat;
stat("file.txt", &fileStat);  // Check if file is safe
fopen("file.txt", "r");  // Attacker swaps file before use

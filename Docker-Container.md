Description
By default, Docker containers run with root privileges. This means that the processes inside the container have the same root privileges as the host system's root user. While Docker isolates containers from the host using namespaces, running containers as root still poses significant risks, especially if there is a vulnerability or misconfiguration in the container or Docker daemon. Attackers who manage to escape the container may gain full root access to the host system.

Impact
Host Compromise: If a container is compromised, an attacker can potentially gain full control of the host. This is because the container has root privileges on the host, making privilege escalation easier if proper isolation is not enforced.
Privilege Escalation: If a malicious actor manages to exploit a vulnerability in a containerized application, they can escalate their privileges to the root level and potentially affect other containers or the host system.
Security Risks in Shared Environments: In environments like Kubernetes, where multiple containers share the same node, running containers as root can increase the attack surface, allowing lateral movement between containers or compromising the entire node.
Sensitive File Exposure: Running containers as root may allow access to sensitive files on the host, like /etc/passwd or other important system configuration files.


Example
Consider a scenario where a Docker container runs an application as root, and the application has a known vulnerability (e.g., a remote code execution flaw).
Attack Scenario:

The attacker exploits the vulnerability in the containerized application and gains access to the shell within the container.
Since the container is running as root, the attacker can access sensitive directories and potentially exploit Docker daemon misconfigurations to gain access to the host filesystem.
Command Execution:

bash
Copy code
docker run -it --rm --privileged ubuntu:latest /bin/bash
In this example, the --privileged flag gives root-level access to the container, and the user inside the container can directly interact with the host system's devices, filesystems, and network interfaces.
Exploiting a vulnerability:

An attacker finds an escape vulnerability within the container, uses it to break out of the container isolation, and escalates their privileges to access and control the host machine. For example, using techniques like mounting the host filesystem from within the container:
bash
Copy code
mount /dev/sda1 /mnt/host
This allows access to the host filesystem, making it possible to modify or access sensitive host files.



Mitigation
Avoid running containers as the root user by specifying a non-root user in your Dockerfile:
Dockerfile
Copy code
FROM ubuntu:latest
USER nobody
Use Docker's --user option to specify a non-root user when running the container:
bash
Copy code
docker run -u 1001 ubuntu
Implement proper isolation and use Docker's built-in security features like seccomp, AppArmor, or SELinux policies.
Avoid using the --privileged flag unless absolutely necessary.
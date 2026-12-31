# 1. Computer, Linux and Networking Foundations

Cloud engineering becomes much easier when the underlying computer and network concepts are clear. A cloud virtual machine is still a computer; a virtual network still follows networking principles.

## 1.1 What happens when a program runs?

A program is stored as files and instructions. When executed, the operating system creates a process and allocates resources such as memory and CPU time. The process may read files, communicate over a network and create child processes.

- CPU: executes instructions.
- RAM: temporary working memory; contents are normally lost when power is removed.
- Storage: persistent data, such as SSD or object storage.
- Operating system: manages processes, memory, files, devices and permissions.
- Process: a running instance of a program.
- Thread: an execution path within a process.

A service is a program intended to run continuously or in the background, often starting automatically.

## 1.2 Linux essentials

Linux is widely used on servers and in cloud infrastructure. Learn the shell before relying on graphical interfaces.

Useful commands:

- pwd — show current directory.
- ls -lah — list files, including hidden files, with details.
- cd — change directory.
- mkdir and touch — create directories and files.
- cp, mv and rm — copy, move and remove files. Be careful with recursive deletion.
- cat, less, head and tail — inspect text files.
- grep — search text.
- find — locate files.
- ps, top and free — inspect processes and memory.
- df -h and du -sh — inspect disk capacity and usage.
- chmod and chown — change permissions and ownership.
- systemctl status — inspect a system service on systemd-based systems.
- journalctl — inspect systemd logs.
- ssh — connect securely to a remote host.

### Linux permissions

Permissions are commonly represented for owner, group and others. Read, write and execute are separate permissions. For a directory, execute permission allows traversal. Avoid granting broad permissions such as 777 as a routine fix.

### Processes and logs

When a service fails, inspect its status, recent logs, configuration, dependencies, ports and resource usage. Logs should be useful, timestamped and free of secrets.

## 1.3 Networking fundamentals

A network allows devices to exchange data. The TCP/IP model is a practical way to reason about communication.

- IP address: identifies a network interface for routing.
- Subnet: a range of IP addresses.
- Router: forwards packets between networks.
- Switch: connects devices within a local network.
- DNS: translates names such as example.com into records including IP addresses.
- Port: identifies an application endpoint on a host.
- TCP: reliable, ordered byte stream.
- UDP: datagram transport without TCP's delivery guarantees.
- HTTP: application protocol used by web services.
- HTTPS: HTTP protected by TLS.
- TLS: provides encryption, integrity and server authentication, and optionally client authentication.

### Private and public addresses

A public IP can be routed on the public internet. Private address ranges are used inside networks and generally require routing or address translation for internet access. A private subnet is not automatically secure; access rules and route design still matter.

### CIDR and subnetting

CIDR notation expresses a network prefix, for example 10.0.0.0/24. The prefix length indicates how many leading bits identify the network. A /24 IPv4 network contains 256 total addresses before provider-specific reservations and network design constraints. Practise converting prefixes to address ranges rather than memorizing isolated examples.

### DNS lookup and HTTP request flow

1. A client resolves the hostname using DNS.
2. It establishes a network connection to the destination.
3. For HTTPS, TLS negotiation authenticates the server and establishes encryption.
4. The client sends an HTTP request.
5. A load balancer or web server routes the request to an application.
6. The application may query a database or another service.
7. The response returns to the client.

## 1.4 Troubleshooting checklist

When a service is unreachable, check in this order:

1. Is the process running?
2. Is it listening on the expected port?
3. Is the host firewall allowing the connection?
4. Are cloud security rules and network ACLs correct?
5. Are routes and DNS records correct?
6. Is the load balancer health check passing?
7. Is the application returning an error?
8. Is a downstream dependency unavailable?

Useful commands include ping (where permitted), traceroute/tracert, nslookup or dig, curl, ss and ip. ICMP may be blocked, so a failed ping does not prove that a service is down.

## 1.5 Practical lab

Create a small Linux VM in a local hypervisor or cloud free tier. Create a non-root user, configure SSH key authentication, apply updates, enable a firewall, run a simple web server and inspect its logs. Record which ports must be reachable and why.

## 1.6 Check your understanding

1. What is the difference between RAM and persistent storage?
2. What is the difference between a process and a service?
3. Why does DNS exist?
4. How do TCP and UDP differ?
5. What additional protection does HTTPS provide over HTTP?
6. Why is opening every inbound port dangerous?
7. Why can ping fail even when an HTTPS service works?

## Official references

- [Linux kernel documentation](https://www.kernel.org/doc/html/latest/)
- [Ubuntu server documentation](https://ubuntu.com/server/docs)
- [MDN HTTP documentation](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [Cloudflare learning centre: DNS](https://www.cloudflare.com/learning/dns/what-is-dns/)

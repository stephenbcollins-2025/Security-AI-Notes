---
title: "Networking"
description: "Addressing, protocols, ports, the OSI model, topologies and network attacks."
---

# Networking

Addressing, protocols, ports, the OSI model, topologies and network attacks.

## IP addressing and NAT

In computer networking, IP addresses are used to identify devices on a network. The IP address is a unique identifier assigned to each device connected to the network. There are different classes of IP addresses that are used for different purposes.

Class A, Class B, and Class C addresses are used for public internet, while the loopback address is reserved for internal use by by default and is not used on the public internet. The loopback address is commonly used for testing and troubleshooting network applications on a single machine.

Private LANs use IP addresses from Class A, B, and C ranges that are reserved for private use. These IP addresses are not used on the public internet, but only within the local network. Private IP addresses allow devices to communicate with each other on a LAN without being directly connected to the public internet.

The network numbers for private IP addresses are 10.0.0.0, 172.16.0.0 to 172.31.0.0, and 192.168.0.0 to 192.168.255.0. These IP addresses are used for internal networks and are not accessible from the public internet.

The network mask is used to determine the network portion and the host portion of an IP address. The number of usable hosts per network is 2^(host bits) − 2, because the all-zeros (network) and all-ones (broadcast) addresses can't be assigned. Under the original classful scheme, a 255.0.0.0 (/8) mask gives Class A 126 usable networks with up to 16,777,214 hosts each; 255.255.0.0 (/16) gives Class B 16,384 networks with up to 65,534 hosts each; and 255.255.255.0 (/24) gives Class C 2,097,152 networks with up to 254 hosts each. Modern networks use CIDR, so any prefix length is allowed: a /26, for example, has 62 usable hosts.

There are two versions of IP address in use: IPv4 and IPv6. IPv4 addresses are 32 bits (4 bytes) long and are written as four decimal numbers from 0 to 255, such as `192.168.1.10`. IPv6 addresses are 128 bits long and are written as eight groups of four hexadecimal digits, such as `2001:0db8:85a3:0000:0000:8a2e:0370:7334`. Leading zeros can be dropped and one run of all-zero groups can be replaced with `::`, giving `2001:db8:85a3::8a2e:370:7334`. Addresses starting with `fe80::` are link-local and only work on the local network segment.

NAT, or Network Address Translation, is a technique used to allow devices on a private network to access the internet using a single public IP address. Private IP address space refers to a range of IP addresses that are reserved for private LANs and not used on the public internet. An example of a private IP address space is the range 192.168.0.0 - 192.168.255.255.

## Common protocols

These points refer to common ports and protocols used in computer networking.

TCP (Transmission Control Protocol) is a widely used protocol that provides reliable, ordered, and error-checked delivery of data between applications running on hosts communicating over an IP network.

FTP (File Transfer Protocol) is a standard network protocol used to transfer files from one host to another over a TCP-based network.

SSH (Secure Shell) is a protocol used to securely connect to a remote server or device over an unsecured network.

Telnet is a protocol that provides access to a command-line interface on a remote host.

SMTP (Simple Mail Transfer Protocol) is a protocol used to send email messages between servers.

DNS (Domain Name System) is a protocol used to translate domain names into IP addresses.

HTTP (Hypertext Transfer Protocol) is a protocol used for transmitting data over the internet, often used for accessing websites.

HTTPS is a secure version of HTTP that uses encryption to protect data.

POP3 (Post Office Protocol version 3) is a protocol used for retrieving email from a remote server.

SMB (Server Message Block) is a protocol used for file sharing and remote access to resources on a network.

IMAP (Internet Message Access Protocol) is a protocol used for accessing email on a remote server.

UDP (User Datagram Protocol) is a protocol used for sending data over the internet with reduced reliability and without guaranteed delivery.

DHCP (Dynamic Host Configuration Protocol) is a protocol used to assign IP addresses and other network configuration information to devices on a network.

TFTP (Trivial File Transfer Protocol) is a simple protocol used for transferring files.

SNMP (Simple Network Management Protocol) is a protocol used for monitoring and managing network devices.

## MAC addresses, handshakes and ports

MAC ADDRESS is a unique identifier assigned to every device with connection ability. It is used by switches to direct traffic to the appropriate device.

HTTP/SSH also use TCP and they establish a connection using a 3-way handshake. This involves the SYN, SYN ACK, and ACK commands.

Port protocol is used to identify a specific process to which data should be sent.

UDP (User Datagram Protocol) is a connection-less protocol that is commonly used for streaming, voice over IP, and DNS. In a real-world scenario, a game developer might use UDP to enable real-time gameplay between players.

## Firewalls and the OSI model

A firewall is like a security guard for your computer network. It's a program or device that sits between your internal network and the outside world, checking all incoming and outgoing traffic to make sure it's safe.

The OSI (Open Systems Interconnection) model is a conceptual model that helps to understand how data communication works between different systems or devices. The model is divided into seven layers, each with its own set of protocols and functions:

1. Physical layer: This layer is responsible for the transmission of raw data bits over a communication channel. It defines the physical characteristics of the transmission medium, such as cables and connectors.

2. Data Link layer: This layer is responsible for the error-free transfer of data between two nodes on the same network. It provides a means for data integrity and error control.

3. Network layer: This layer is responsible for the routing of data from one network to another. It provides logical addressing and routing functions to enable data transfer between different networks.

4. Transport layer: This layer provides end-to-end data transport services to the upper layers of the OSI model. It ensures reliable data transfer and flow control between different applications running on different devices.

5. Session layer: This layer manages the establishment, maintenance, and termination of sessions between applications. It provides services like session checkpointing and recovery.

6. Presentation layer: This layer is responsible for data translation and representation, converting data from one format to another. It also handles data encryption and decryption.

7. Application layer: This layer provides application-level services, such as file transfer, email, and remote login. It is the layer that interacts directly with the user or the application.

## Network attacks and sniffing

Intrusion Prevention System (IPS): An IPS is a software or hardware system that monitors network traffic for suspicious activity and takes immediate action to prevent attacks. IPSs use various techniques like deep packet inspection and anomaly detection to detect and prevent cyber threats.

TCP session hijacking is a type of cyber attack where a hacker takes control of a valid computer session between two machines in a network, in order to steal data, compromise security or launch other attacks.

IP spoofing, where a hacker impersonates a trusted IP address, is a common method used for session hijacking. Some of the other methods used for session hijacking include packet sniffers, cross-site scripting (XSS) attacks and blind attacks.

SQL Injection is a type of cyber attack that involves injecting malicious code into a user's digital device to gain unauthorized access to their confidential information. The attack exploits flaws in the design of SQL statements to execute malicious code, allowing hackers to escalate the attack and perform other cyber attacks.

Cipher algorithm is a method of encrypting data to keep it safe from unauthorized access. There are two types of Cipher algorithms: Stream Cipher and Block Cipher. Stream Cipher operates on small plaintext units and requires less code. The key is used only once, which makes it more secure. Secure Socket Layer (SSL) is an example of Stream Cipher that is used to implement hardware. On the other hand, Block Cipher operates on large data blocks and requires more code. The reuse of the key is possible in Block Cipher, which makes it less secure. File encryption and database are examples of Block Cipher that are used to implement software.

Network sniffing is a method used to capture and analyze network traffic to gain insights into the network's communication patterns and potential vulnerabilities. This technique involves intercepting and examining data packets that are being transmitted over a network. It is commonly used by network administrators to troubleshoot network issues, monitor network performance, and identify any potential security breaches.

These are different types of sniffing techniques used by hackers to steal sensitive information:

1. Protocol sniffing: It involves capturing and analyzing network traffic to obtain sensitive information such as passwords, usernames, and credit card numbers.

2. Web password sniffing: This type of sniffing targets web traffic to capture login credentials and passwords.

3. Application-level sniffing: It involves capturing traffic data at the application level to obtain sensitive information.

4. TCP session stealing: In this type of attack, an attacker intercepts the connection between two devices and hijacks the session.

5. LAN sniffing: This technique involves monitoring network traffic in a local area network to obtain sensitive information.

6. ARP sniffing: ARP stands for Address Resolution Protocol, and this technique involves manipulating ARP messages to intercept network traffic.

## Wireless (WEP) cracking

WEP cracking is a technique used by hackers to break into wireless networks that use WEP encryption. There are two types of WEP cracking: active and passive. In active cracking, an attacker sends a large number of packets to the wireless access point to discover the encryption key. In passive cracking, the attacker captures enough data packets transmitted over the wireless network to discover the encryption key.

There are several tools that can be used for WEP cracking, such as Aircrack, WebDecrypt, Kismet, and WEPCrack. These tools can exploit the vulnerabilities of WEP encryption and gain unauthorized access to the wireless network.

## Troubleshooting connectivity

If there is a breakdown in network communication, it may not always be clear what is causing the issue. In this situation, you can use a tool called Tracert or Traceroute, depending on your operating system, to help identify the locations of routers that the network packets pass through as they travel from the source to the destination.

Tracert or Traceroute sends out a series of packets, each with an increasing time-to-live (TTL) value, to the destination. Each router that the packets pass through decrements the TTL value, and if the TTL reaches zero, the router sends back an error message indicating that the packet has expired. By recording the IP addresses of the routers that the packets pass through, Tracert or Traceroute can build a map of the path that the packets take from the source to the destination.

## Remote Desktop Protocol (RDP)

RDP stands for Remote Desktop Protocol. It is a proprietary protocol developed by Microsoft that allows a user to connect to and remotely control a computer or virtual machine over a network. RDP enables users to access a remote desktop or application running on a remote server or computer, providing a graphical interface and full control over the remote system.

Here are some key points about RDP:

1. Remote Access: RDP enables users to access a remote computer or virtual machine from a different location, as long as they have network connectivity.

2. Graphical User Interface (GUI): RDP provides a graphical interface that allows users to interact with the remote system as if they were sitting in front of it. It transmits graphical information, keyboard input, and mouse movements between the local and remote machines.

3. Secure Communication: RDP uses encryption and authentication mechanisms to ensure secure communication between the local and remote systems. It protects sensitive data and prevents unauthorized access.

4. Remote Administration: RDP is commonly used for remote administration tasks, allowing system administrators to manage and troubleshoot servers and workstations remotely.

5. Collaborative Work: RDP enables multiple users to connect to a remote system simultaneously, facilitating collaborative work and remote team collaboration.

6. Virtual Desktop Infrastructure (VDI): RDP is a fundamental technology in VDI environments, where multiple virtual desktops are hosted on a central server and accessed by users remotely.

7. Portability: RDP clients are available for various operating systems, including Windows, macOS, Linux, iOS, and Android. This allows users to connect to remote systems from different devices and platforms.

RDP is widely used in business environments, IT support services, remote work scenarios, and situations where remote access and control of computers are required. It provides flexibility, convenience, and productivity by enabling users to access their workstations or applications from anywhere, facilitating remote collaboration, and simplifying system administration tasks.

## Common ports reference

Well-known ports, checked against the IANA Service Name and Transport Protocol Port Number Registry.

| Port | Transport | Service |
|---|---|---|
| 20, 21 | TCP | FTP data (20) and control (21) |
| 22 | TCP | SSH, SCP and SFTP |
| 23 | TCP | Telnet (unencrypted, avoid) |
| 25 | TCP | SMTP (server-to-server email) |
| 53 | UDP, TCP | DNS |
| 67, 68 | UDP | DHCP server (67) and client (68) |
| 69 | UDP | TFTP |
| 80 | TCP | HTTP |
| 88 | TCP, UDP | Kerberos |
| 110 | TCP | POP3 |
| 123 | UDP | NTP |
| 135 | TCP | Microsoft RPC endpoint mapper |
| 137–139 | UDP, TCP | NetBIOS name (137), datagram (138) and session (139) services |
| 143 | TCP | IMAP |
| 161, 162 | UDP | SNMP and SNMP traps |
| 389 | TCP, UDP | LDAP |
| 427 | TCP, UDP | Service Location Protocol (SLP) |
| 443 | TCP | HTTPS |
| 445 | TCP | SMB (Windows file sharing) |
| 465 | TCP | SMTP over implicit TLS (submission) |
| 514 | UDP | Syslog |
| 515 | TCP | Line Printer Daemon (LPD) |
| 587 | TCP | SMTP submission with STARTTLS |
| 636 | TCP | LDAP over TLS (LDAPS) |
| 993 | TCP | IMAP over TLS |
| 995 | TCP | POP3 over TLS |
| 1719 | UDP | H.323 gatekeeper (RAS) |
| 1900 | UDP | SSDP (UPnP discovery) |
| 3389 | TCP | Remote Desktop Protocol (RDP) |
| 3702 | UDP | WS-Discovery |
| 5060, 5061 | TCP, UDP | SIP (5060) and SIP over TLS (5061) |
| 5353 | UDP | Multicast DNS (mDNS) |
| 6000–6063 | TCP | X11 |
| 49152–65535 | TCP, UDP | Dynamic or private (ephemeral) ports |

The legacy BSD remote services on 512 (rexec), 513 (rlogin) and 514/TCP (rsh) send credentials in clear text and should be disabled.

## Ports explained

A port in computing can be compared to a door in a house. Just like a door allows people to enter and exit a house, a port allows data to enter and exit a computer.

There are many different types of ports, just like there are many different types of doors. Some common types of ports include:

- Ethernet ports are used to connect computers to a local area network (LAN).
- USB ports are used to connect a variety of devices to a computer, such as printers, cameras, and storage devices.
- HDMI ports are used to connect a computer to a television or monitor.
- Audio ports are used to connect speakers or headphones to a computer.

When you connect a device to a port, the computer and the device are able to communicate with each other. This allows you to do things like transfer files, print documents, or watch videos.

Here is another analogy: Ports can also be compared to phone lines. Just like a phone line allows you to make and receive phone calls, a port allows you to send and receive data.

When you connect to a website, your computer opens a port and sends a request to the website's server. The server then opens a port and sends a response back to your computer. This allows you to view the website's content.

Ports are an important part of computer networking. They allow computers to communicate with each other and access the internet.

## Remembering the OSI model

There are many ways to memorize the OSI model. Here are a few tips:

- Use mnemonic devices. A mnemonic device is a memory aid that uses a pattern of letters or words to help you remember something. For example, you could use the acronym "Please Do Not Throw Sausage Pizza Away" to remember the OSI model layers in order: Physical, Data Link, Network, Transport, Session, Presentation, Application.

## Network topologies

Network topology is the physical or logical arrangement of the components of a computer network. The physical topology refers to the way the network devices are physically connected, while the logical topology refers to the way the data flows through the network.

There are many different network topologies, each with its own advantages and disadvantages. Some of the most common network topologies include:

- Star topology: In a star topology, all the devices are connected to a central hub or switch. This topology is easy to install and manage, and it provides good performance. However, it can be a single point of failure, meaning that if the hub or switch fails, the entire network will go down.
- Bus topology: In a bus topology, all the devices are connected to a single cable. This topology is easy to install, and it is relatively inexpensive. However, it can be a bottleneck, meaning that the performance of the network can be limited by the speed of the cable.
- Ring topology: In a ring topology, the devices are connected in a circular fashion. Data flows around the ring in a single direction. This topology is reliable, and it is easy to troubleshoot. However, it can be difficult to expand.
- Mesh topology: In a mesh topology, each device is connected to every other device. This topology provides good performance and reliability. However, it can be expensive to install and manage.
- Hybrid topology: A hybrid topology is a combination of two or more of the above topologies. This type of topology is often used to achieve the best of both worlds, such as good performance and reliability.

The best network topology for a particular network will depend on a number of factors, including the size of the network, the number of devices, the budget, and the needs of the users.

Here are some of the factors to consider when choosing a network topology:

- Size of the network: The size of the network will determine the number of devices that need to be connected. A larger network will require a more complex topology than a smaller network.
- Number of devices: The number of devices on the network will also affect the complexity of the topology. A network with a large number of devices will require a more complex topology than a network with a small number of devices.
- Budget: The budget will also affect the choice of topology. A more complex topology may be more expensive to install and maintain than a simpler topology.
- Needs of the users: The needs of the users will also affect the choice of topology. A network that needs to be highly reliable will require a different topology than a network that does not need to be as reliable.

By considering all of these factors, you can choose the network topology that is best for your needs.

A fully connected topology is a network topology in which there is a direct link between all pairs of nodes. This means that any two nodes on the network can communicate directly with each other without going through any other nodes.

Fully connected topologies are often used in small, high-performance networks where reliability is critical. For example, they are often used in high-frequency trading networks and in telecommunications networks.

Here are some of the advantages of fully connected topologies:

- High performance: Fully connected topologies provide the highest possible performance for networks with a small number of nodes. This is because there is no need to route data through intermediate nodes, which can add latency.
- High reliability: Fully connected topologies are very reliable because any node can communicate directly with any other node. This means that if one node fails, the rest of the network can continue to function.

Here are some of the disadvantages of fully connected topologies:

- Expensive: Fully connected topologies are more expensive to install and maintain than other topologies, such as star or bus topologies. This is because each node needs to be connected to every other node.
- Complex: Fully connected topologies can be complex to manage. This is because there are many more links to manage than in other topologies.

Overall, fully connected topologies are a good choice for small, high-performance networks where reliability is critical. However, they are not a good choice for large networks or networks where cost or complexity are important factors.

Here are some examples of fully connected topologies:

- A small, high-frequency trading network
- A telecommunications network
- A local area network (LAN) in a small office
- A peer-to-peer network

If you are considering using a fully connected topology, you should carefully weigh the advantages and disadvantages to determine if it is the right choice for your network.

## Routers, switches and hubs

**Routers, switches, and hubs:**

- Routers: Routers are devices that connect two or more networks together. They are responsible for routing data packets between networks, which is how devices on different networks can communicate with each other. Routers use a routing table to determine the best path for data to travel between networks.
- Switches: Switches are devices that connect devices on the same network together. They are responsible for forwarding data frames between devices, which is how devices on the same network can communicate with each other. Switches use a switching table to determine which port to send a data frame to.
- Hubs: Hubs are devices that connect multiple devices together on a single network. They are responsible for repeating data frames to all connected devices. Hubs are not as efficient as switches, and they can cause collisions when multiple devices try to send data at the same time.

Routers, switches, and hubs are all important devices in a network. They work together to connect devices, route data, and manage traffic.

Here is a table that summarizes the key differences between routers, switches, and hubs:

| Feature | Router | Switch | Hub |
|---|---|---|---|
| Purpose | Connects two or more networks together | Connects devices on the same network together | Connects multiple devices together on a single network |
| Function | Routes data packets between networks | Forwards data frames between devices | Repeats data frames to all connected devices |
| Efficiency | Efficient | Efficient | Inefficient |
| Collisions | Can cause collisions | Does not cause collisions | Can cause collisions |

## Wireless Application Protocol (WAP)

In Security+ and most network diagrams, WAP means **wireless access point**: the device that connects Wi-Fi clients to the wired network. This section is about the other meaning. WAP also stands for Wireless Application Protocol. It is a set of standards that allows mobile devices to access the Internet and other information services. WAP was developed by the Wireless Application Protocol Forum (WAP Forum), which was founded in 1998.

WAP uses a different set of protocols than the Internet, which is why it is sometimes referred to as the "Wireless Internet." WAP uses a simpler subset of the HTTP protocol, called Wireless Hypertext Transfer Protocol (WHTTP), and a markup language called Wireless Markup Language (WML). WML is similar to HTML, but it is designed for small screens and limited bandwidth.

WAP devices typically use a microbrowser to access WAP content. A microbrowser is a small, simplified web browser that is designed for mobile devices. Microbrowsers do not have all of the features of full-size web browsers, but they are sufficient for many tasks, such as browsing the web, checking email, and reading news.

WAP has been criticized for being slow and unreliable. However, it has also been praised for its simplicity and ease of use. WAP is a popular way for mobile users to access the Internet and other information services.

Here are some of the key features of WAP:

- Simple: WAP is designed to be simple and easy to use, even on small screens and with limited bandwidth.
- Secure: WAP supports security features such as encryption and authentication, which helps to protect user data.
- Scalable: WAP can be used on a variety of devices, from simple phones to high-end smartphones.
- Interoperable: WAP is designed to be interoperable with other standards, such as HTML and HTTP. This means that WAP devices can access content that is not specifically designed for WAP.

WAP has been superseded by newer technologies, such as HTML5 and 4G LTE. However, it is still used by some mobile devices, especially in developing countries.

## DMZ

A DMZ (demilitarized zone) is a network segment that is isolated from the internal network by a firewall. This allows servers that are exposed to the internet to be placed in the DMZ without compromising the security of the internal network.

TCP (Transmission Control Protocol) and UDP (User Datagram Protocol) are two different types of network protocols that are used to send data over the internet. TCP is a connection-oriented protocol, which means that a connection is established between the sender and receiver before any data is sent. UDP is a connectionless protocol, which means that data is sent without any prior connection being established.

In a DMZ, TCP and UDP ports are typically opened for specific services, such as web servers, mail servers, and file sharing services. This allows users on the internet to access these services, while preventing them from accessing the internal network.

The following are some of the most common TCP and UDP ports that are used in a DMZ:

- TCP port 80: This port is used for HTTP, the protocol that is used to transfer web pages.
- TCP port 443: This port is used for HTTPS, the secure version of HTTP.
- TCP port 25: This port is used for SMTP, the protocol that is used to send email.
- TCP port 143: This port is used for IMAP, the protocol that is used to receive email.
- TCP port 21: This port is used for FTP, the protocol that is used to transfer files.

It is important to note that these are just a few of the many TCP and UDP ports that can be used in a DMZ. The specific ports that are opened will depend on the services that are being hosted in the DMZ.

When configuring a DMZ, it is important to follow best practices to minimize security risks. These best practices include:

- Using a firewall to isolate the DMZ from the internal network.
- Only opening the ports that are required for the services that are being hosted in the DMZ.
- Using strong passwords and security measures for all services that are hosted in the DMZ.
- Keeping all software up to date.

By following these best practices, you can help to protect your network from attacks.

## Sources

Primary references for this page. When a note here disagrees with one of these, the source wins.

- [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/service-names-port-numbers/)
- [RFC 791, Internet Protocol (IPv4)](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 1918, Address Allocation for Private Internets](https://www.rfc-editor.org/rfc/rfc1918)
- [RFC 4632, Classless Inter-domain Routing (CIDR)](https://www.rfc-editor.org/rfc/rfc4632)
- [RFC 4291, IPv6 Addressing Architecture](https://www.rfc-editor.org/rfc/rfc4291)
- [RFC 5952, Recommendation for IPv6 Address Text Representation](https://www.rfc-editor.org/rfc/rfc5952)
- [RFC 9293, Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293)
- [RFC 2131, Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131)

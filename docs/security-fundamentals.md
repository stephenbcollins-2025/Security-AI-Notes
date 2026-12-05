---
title: "Security fundamentals"
description: "Core ideas every analyst uses: threats, risk, common attacks, Zero Trust and the SOC."
---

# Security fundamentals

Core ideas every analyst uses: threats, risk, common attacks, Zero Trust and the SOC.

## Threats, risk and attack basics

Threat assessment is the process of identifying risks to a group or system. The National Institute of Standards and Technology outlines structured processes and frameworks for identifying, estimating, and prioritizing risks to individual, organizational, and operational assets. This can help organizations to prioritize which threats they need to address first.

Risk mitigation involves reducing the impact of a negative event and/or the likelihood that it will occur. For example, an organization may reduce the risks associated with wireless access points that transmit beyond their controlled boundaries by reducing the power of wireless transmissions, making it less likely that signals will extend beyond their physical perimeters.

Social engineering is the act of deceiving an individual into revealing sensitive information or committing fraud by gaining their trust. For example, an attacker may call and claim to be from a person's internet provider, asking for login credentials and account information to gain unauthorized access.

Phishing attacks are a technique for attempting to acquire sensitive data, such as credit card numbers or passwords, through fraudulent solicitation.

Malware is unauthorized hardware, software, or firmware that compromises the confidentiality, integrity, or availability of a system. The WannaCry worm is an example of malware that spread rapidly across computer networks, infecting Windows computers and encrypting files on the machine's hard drive, demanding a ransom payment in Bitcoin in exchange for decryption.

A man-in-middle (MitM) attack is where the adversary positions themselves between the user and the system to intercept and alter data traveling between them.

Data communication systems face various threats, including the destruction, corruption, theft, disclosure, and interruption of information and resources. Security mechanisms such as cryptography, digital signatures, access controls, data integrity, authentication exchange, traffic padding, routing control, and notarization can help mitigate these threats. Pervasive security mechanisms like trusted functionality, security labels, event detection, security audit trails, and security recovery also play a role in ensuring system security.

Threats can be accidental or intentional, with intentional threats requiring human intent to violate security. If an intentional threat results in action, it becomes an attack. Threats can also be passive, involving no significant change to the system, or active, which results in a significant change to the system.

## Hackers, access control and threat hunting

A hacker is someone who tries to gain unauthorized access to information or computer systems. There are three types of hackers: Grey Hat, White Hat, and Black Hat. Grey Hat hackers detect vulnerabilities in computer systems and report them to the owner for a fee. White Hat hackers are also known as ethical hackers who help organizations detect system flaws and improve their security. Black Hat hackers are cybercriminals who use their expertise to hack systems with malicious intent, such as stealing sensitive data or causing damage to the system.

As an IT student, it is important to understand the reasons for security vulnerabilities in computer systems. Here are the top 5 reasons and how they relate to real world work:

1. Complexity: With the increasing complexity of computer systems, the chances of vulnerabilities are also increasing. This is because complex systems are more difficult to secure and can have more areas where security can be compromised. For example, a complex software program may have many different features, each of which can introduce potential security risks.

2. Design Flaws: When a system is designed, there may be flaws in the design that can lead to security vulnerabilities. These flaws can be intentional or unintentional. For example, a web application may be designed without proper input validation, allowing attackers to inject malicious code.

3. User Data Input: Users may unintentionally introduce security vulnerabilities by inputting data that is not properly validated. For example, a user may enter a SQL query into a web form, which can lead to a SQL injection vulnerability.

4. Poor System Configuration: A poorly configured system can introduce security vulnerabilities. For example, if a server is configured with weak passwords, it can be easily compromised by an attacker.

5. Unsecured Connectivity: Networks that are not properly secured can also lead to security vulnerabilities. For example, an unsecured Wi-Fi network can be easily intercepted by an attacker, allowing them to capture sensitive data.

Access control is another important concept, which involves ensuring that only authorized users are able to access certain data or systems. This might involve using multi-factor authentication, federated identity management, and other techniques to control access to sensitive resources.

Threat hunting and incident response are important for identifying and responding to cybersecurity threats. This might involve using security information and event management (SIEM) tools to monitor network activity and detect potential threats, as well as developing incident response plans to quickly respond to any security incidents.

## Core security skill areas

Intrusion Detection is a security measure that helps identify and mitigate malicious activity in computer systems. There are two types of Intrusion Detection: network-based and host-based. Network-based Intrusion Detection involves monitoring network traffic to identify potential attacks, while host-based Intrusion Detection involves monitoring individual computer systems for signs of malicious activity. Examples of Intrusion Detection tools include Snort, Suricata, and Bro.

Cryptography involves developing and implementing algorithms, ciphers, and security systems to protect sensitive information from unauthorized access. Encryption, digital signatures, and hash functions are some examples of cryptographic techniques used to secure data.

Reverse Engineering is a process used to understand and analyze software and hardware to determine how it works, and how it can be manipulated. Some examples of Reverse Engineering tools include IDA Pro (Disassembler), WinHex (Hexeditor), and OllyDbg (Debugger).

Networking involves understanding networking protocols, packet sniffing, firewalls, routers, and other related technologies. TCP, IP, ICMP, and Wireshark are some examples of networking protocols and tools used in networking.

Operating Systems: Understanding of operating systems is necessary for security roles such as system administration, network security, and incident response. This includes knowledge of system architecture, application execution, logging details, configurations, and settings.

Virtualization technology is used extensively in IT organizations for research lab development, malware analysis, and reverse engineering. Tools such as VMware and VirtualBox allow security professionals to create virtual environments for testing and experimentation without affecting the production environment.

Database Modeling: Knowledge of database modeling is useful for threat modeling and incident investigation. Tools such as Maltego allow security professionals to visualize and analyze complex relationships between entities and identify potential security risks. For example, a security analyst might use Maltego to investigate a data breach by mapping out the relationships between the compromised systems and the stolen data.

## Reconnaissance and social engineering

One of the types of attacks that we learn about is physical vs virtual attacks. Physical attacks involve someone physically accessing a computer or system, while virtual attacks are done through the internet. There are different types of phishing attacks like spear phishing, whaling, vishing, and smishing, which all have specific targets and methods. The best defense against these types of attacks is awareness and training.

Passive reconnaissance is a type of information gathering that doesn't send packets to the target, but instead relies on public sources such as Google searches, phone calls, and WHOIS lookups.

- Social engineering involves manipulating people into divulging sensitive information. Examples of social engineering include phishing, which uses deceptive emails to trick users into clicking on links or entering login credentials; and pretexting, which involves inventing a scenario to gain the target's trust and obtain information.
- Watering hole attacks are a type of cyber attack where the attacker infects a legitimate website that is likely to be visited by members of the target organization.
- Active discovery is a more aggressive approach to information gathering, often involving techniques such as port scanning with tools like Nmap and Metasploit.
- Typosquatting, also known as URL hijacking, is a type of attack where attackers register domain names that are very similar to legitimate sites with the intention of tricking users into visiting their malicious site instead.
- Influence campaigns are a type of hybrid warfare where attackers leverage media platforms to spread disinformation or manipulate public opinion.

These are various tactics that can be used in social engineering attacks to manipulate individuals into providing sensitive information or performing certain actions:

- Authority: An attacker may claim to have a position of authority or responsibility to convince someone to comply with their request.
- Intimidation: Threatening someone with negative consequences if they don't comply with the attacker's request.
- Consensus: Claiming that others have done the same thing in the past to make the target feel like it's a common practice.
- Scarcity: Creating a sense of urgency by making the target believe that there's a limited chance of opportunity or access.
- Familiarity: Appealing to the target's liking or personal connection to establish a rapport and gain their trust.
- Trust: Building a relationship with the target based on trust to increase the chances of getting them to comply with the attacker's request.
- Urgency: Creating a sense of time pressure to get the target to act quickly without thinking too much.

## Vulnerability, threat, exploit and risk

In cybersecurity, vulnerability refers to any weakness or flaw in a system that can be exploited by attackers to violate the system's security policy.

A threat, on the other hand, is an event or circumstance that has the potential to cause harm to an organization.

An exploit is a specific technique or tool that attackers can use to take advantage of a vulnerability in a system.

Finally, risk is the probability or likelihood of an event occurring and the potential impact it would have if it did occur.

## Threat sources and attack types

Human factors refer to the actions of people that may unintentionally or intentionally cause security breaches, such as sharing passwords or falling for phishing scams.

Internal factors refer to security breaches that originate within the organization, such as disgruntled employees or inadequate security policies.

External threats are caused by outside entities that aim to breach the security of the IT system, such as hackers or natural disasters.

Malicious events refer to intentional actions taken by external entities to cause harm to the system, such as installing viruses, Trojans, or worms.

One type of attack is a dictionary attack, which uses a program to try every word in a dictionary to guess passwords.

Another type of attack is a bot or botnet, which is a group of computers used to launch attacks.

The text also discusses physical attacks, such as dropping a Trojan virus on a USB drive, card cloning, and skimming. cloud-based vs on-premise systems. Cloud-based systems offer more security against DDoS attacks and limit the spectrum of attacks to worry about, but on-premise systems offer more control over the full stack for legacy systems.

USB drives can also be used to drop Trojan viruses onto a system, and card cloning can occur through RFID and skimming.

Adversarial AI attacks can involve data poisoning, where the attacker feeds the machine bad data to achieve a specific outcome.

Supply chain attacks involve compromising hardware prior to installation island hopping is a tactic where attackers target a less secure third-party company to gain access to a primary target's network.

- mobile device management (MDM) software: Alice wants to access company data from her personal smartphone. The MDM software installed on her phone ensures that her device is compliant with the company's security policies and encrypts any data transmitted between the phone and the company's servers.
- Cloud storage service: Bob wants to store sensitive data in the cloud. He uses a cloud storage service that encrypts his data at rest and in transit, and only allows access to authorized users with proper authentication and authorization.

## Integrity and availability

Message Integrity ensures that a message is not altered in transit or afterwards without detection. This can be achieved by using techniques such as checksums and digital signatures.

Access and Availability ensure that services are accessible and available to users when needed. This can be achieved through techniques such as redundancy and load balancing.

## Enumeration

Enumeration is a technique used in cybersecurity to gather information about a get system or network. It involves systematically extracting information about user accounts, shares, services, and other system resources that can be used to gain unauthorized access.

Enumeration can be performed manually or using automated tools, such as port scanners, network mappers, and vulnerability scanners. The goal of enumeration is to identify weaknesses and vulnerabilities in the target system or network that can be exploited to gain unauthorized access.

## SQL injection

SQL injection is a type of attack on a web application where an attacker injects malicious SQL statements into a vulnerable web form or URL parameter in order to access or modify sensitive data in the application's database.

The objective of a SQL injection attack to dump a web app database is to retrieve the contents of the entire database, which may include sensitive information such as usernames, passwords, credit card numbers, and other confidential data. The attacker can then use this information for further attacks, such as identity theft, financial fraud, or unauthorized access to other systems or applications.

To perform a SQL injection attack, the attacker typically starts by identifying a vulnerable web application that does not properly sanitize user input. This vulnerability allows the attacker to inject malicious SQL commands into the database query, bypassing any authentication or access control measures.

Once the attacker has identified a vulnerable application, they can use various techniques to inject malicious SQL commands, such as modifying URL parameters, submitting malicious form data, or exploiting vulnerabilities in the application's code.

To dump the database, the attacker would typically use SQL commands that allow them to retrieve all of the data from the database. This could include commands like SELECT * FROM table_name, which would retrieve all of the data from a specific table in the database.

To protect against SQL injection attacks, developers should implement proper input validation and parameterized queries to ensure that user input is properly sanitized before being used in a database query. Additionally, web application firewalls and other security measures can be used to detect and block SQL injection attacks.

## Zero-days, Shodan and script kiddies

A zero-day (or zero-hour) vulnerability is a type of software vulnerability that is unknown to the software vendor or developers, and can be exploited by attackers to gain unauthorized access or control over a system or network. The term "zero-day" refers to the fact that the vulnerability is exploited before the software vendor or developers have had the chance to develop and release a patch or fix for the vulnerability.

To protect against zero-day attacks, organizations can take several steps, such as keeping software and systems up-to-date with the latest security patches, implementing network segmentation to limit the spread of malware, and using advanced threat detection and response tools to monitor for unusual activity on the network.

Shodan is a search engine designed to find and index devices that are connected to the internet, including servers, routers, webcams, and other Internet of Things (IoT) devices. Unlike traditional search engines that index content based on keywords, Shodan indexes devices based on open ports, services running on those ports, and other network characteristics.

Shodan can be used to identify vulnerable devices that may be susceptible to attacks, as well as to discover information about a particular organization's network infrastructure. For example, an attacker could use Shodan to find all the devices connected to a specific IP address range, or to search for devices with known vulnerabilities that can be exploited.

Script kiddies (also known as skiddies or skript kiddies) are individuals who use existing hacking tools and scripts to launch attacks on computer systems, networks, and websites, without fully understanding the underlying technology or techniques involved.

Script kiddies typically use pre-written scripts or software programs that are readily available on the internet, such as port scanners, denial-of-service (DoS) tools, and automated password crackers. They may also use social engineering techniques, such as phishing emails or fake websites, to trick users into divulging sensitive information.

## Session hijacking and cross-site scripting

Session hijacking is a type of attack in which an attacker takes control of a user's active session on a website or other online service. The attacker can then perform actions on the user's behalf, such as making unauthorized purchases, accessing sensitive information, or modifying the user's profile.

Session hijacking typically occurs when an attacker is able to obtain the user's session ID, which is a unique identifier that is assigned to a user's session when they first log in to a website or online service. This can be done through various means, such as stealing the session ID from the user's cookies, intercepting the session ID in transit, or guessing the session ID using brute force methods.

Once the attacker has obtained the session ID, they can use it to impersonate the user and gain access to the user's account. The attacker may also be able to modify the user's session data, such as changing the user's preferences or settings.

To prevent session hijacking, web developers can implement various security measures, such as using HTTPS to encrypt session data in transit, using secure cookies that cannot be easily intercepted or stolen, and implementing session timeouts to limit the duration of active sessions. It is also important for web users to be vigilant and cautious when accessing websites, and to avoid accessing sensitive information over unsecured or public networks.

Cross-site scripting (XSS) is a type of security vulnerability that allows an attacker to inject malicious code into a web page viewed by other users. The vulnerability arises when a web application does not properly validate user input, such as data entered into a web form, and then displays that input back to other users without proper filtering or sanitization.

When a user visits a page that contains an XSS vulnerability, the malicious code injected by the attacker can execute in the user's browser, potentially allowing the attacker to steal sensitive information, such as login credentials, or to perform actions on behalf of the user, such as making unauthorized purchases or posting content on social media.

There are several types of XSS attacks, including:

1. Stored XSS: In this type of attack, the malicious code is stored on the web server and executed whenever the vulnerable page is viewed by a user.

2. Reflected XSS: In this type of attack, the malicious code is reflected back to the user as part of the response from the web server, typically in response to a search or other user input.

3. DOM-based XSS: In this type of attack, the malicious code is injected into the Document Object Model (DOM) of the vulnerable web page, rather than being stored on the server or reflected back to the user.

To prevent XSS attacks, web developers can implement various measures, such as input validation, output encoding, and content security policies.

## Zero Trust

Zero Trust is a security concept and framework that assumes that all devices, users, and applications are untrusted by default, and must be verified and authenticated before they are given access to an organization's network or resources.

Under the Zero Trust model, access controls are implemented and enforced at every level of an organization's infrastructure, from the network perimeter to individual applications and data. This means that users and devices must be verified and authenticated before they are allowed to access any network resources, and that access is continuously monitored and restricted based on policies and risk assessments.

Zero Trust is based on the principle of least privilege, which means that users and devices are given only the access they need to perform their specific tasks and no more. This helps to limit the potential impact of a security breach and reduces the risk of unauthorized access to sensitive data or resources.

Some key elements of a Zero Trust architecture include:

- Continuous verification and authentication of users, devices, and applications.
- Network segmentation and micro-segmentation to limit the scope of potential attacks.
- The use of encryption and other security controls to protect data and resources.
- Ongoing monitoring and analysis of network activity to detect and respond to potential threats.

Overall, the Zero Trust model represents a shift away from traditional perimeter-based security models and towards a more holistic approach to security that focuses on protecting individual devices, applications, and data.

## Security Operations Center (SOC)

SOC stands for Security Operations Center. It is a centralized facility that houses a team of cybersecurity professionals responsible for monitoring and managing an organization's security posture.

The main function of a SOC is to monitor, detect, and respond to cybersecurity incidents in real-time. This includes monitoring network and system logs, analyzing security events, and investigating potential security incidents.

SOC teams use a variety of tools and technologies to perform their duties, such as intrusion detection and prevention systems, security information and event management (SIEM) systems, and threat intelligence platforms.

In addition to monitoring and incident response, SOC teams are also responsible for proactive security measures such as vulnerability assessments and penetration testing. They work closely with other cybersecurity teams, such as threat intelligence and incident response teams, to ensure that the organization's security posture remains strong.

## Malware and file basics

The technology that provides secure access to websites is called SSL (Secure Sockets Layer) or TLS (Transport Layer Security). It is a protocol that encrypts the communication between the user's web browser and the website server to protect sensitive information, such as login credentials and personal data, from being intercepted by attackers indicated by the "https" prefix in the website URL and a padlock symbol in the browser's address bar. This encryption ensures that the data transmitted between the browser and server remains private and protected from eavesdropping and tampering.

The subsection of the Internet that requires a specialized browser to access and is frequently used by cyber criminals and underground subcultures is called the "Dark Web". The Dark Web is a hidden part of the internet that is not indexed by conventional search engines and can only be accessed using specialized browsers like Tor.

An encrypted file is a file that has been encoded using encryption algorithms so that only authorized individuals can access the contents of the file. The following statement is true of an encrypted file:

- The contents of the encrypted file are unreadable without the proper encryption key.

A worm is a type of malicious software that spreads itself from one computer to another over a network, without requiring any action from the user. Unlike viruses, which require a host program to replicate, worms are standalone software programs that can replicate and spread themselves automatically. Worms can cause significant harm to a network by consuming bandwidth, overloading servers, or stealing sensitive information. It is important to have updated antivirus software and a firewall in place to help prevent and detect the spread of worms and other types of malware.

Adware is a type of software that displays unwanted advertisements on a user's computer. Adware can slow down a computer, interfere with normal computer use, and expose the user to potential security risks, such as unwanted or malicious software installations.

A Trojan is a type of malicious software that is disguised as legitimate software. Trojans are designed to perform unauthorized actions on a computer, such as stealing sensitive information, downloading other malware, or providing remote access to the attacker. Unlike viruses, Trojans do not replicate themselves, but they can still cause significant harm to an infected system. It is important to be cautious when downloading software and to use reputable sources to reduce the risk of infection from Trojans and other types of malware.

Formatting a hard drive prepares it for use by an operating system. This process sets up a file system, checks the drive for errors, and creates a new directory structure.

## What cybersecurity covers

Cybersecurity, also known as computer security or IT security, refers to the practice of protecting computers, servers, networks, and data from unauthorized access, use, disclosure, disruption, modification, or destruction. It involves implementing measures to prevent and detect threats, vulnerabilities, and attacks that can compromise the confidentiality, integrity, and availability of digital information.

The field of cybersecurity encompasses a wide range of technologies, processes, and practices designed to safeguard digital systems and data. Some common aspects of cybersecurity include:

1. Information Security: This involves protecting information from unauthorized access, ensuring its confidentiality, integrity, and availability. It includes practices such as encryption, access control, and secure data storage.

2. Network Security: Network security focuses on securing computer networks from unauthorized access, misuse, or disruption. It involves measures like firewalls, intrusion detection systems (IDS), virtual private networks (VPNs), and network segmentation.

3. Application Security: Application security involves securing software applications and systems from vulnerabilities that can be exploited by attackers. It includes practices like secure coding, regular software updates, and vulnerability assessments.

4. Endpoint Security: Endpoint security focuses on securing individual devices (endpoints) such as computers, laptops, smartphones, and IoT devices. It includes measures like antivirus software, host-based firewalls, and device encryption.

5. Cloud Security: Cloud security pertains to protecting data and applications stored in cloud computing environments. It involves ensuring secure access, data privacy, and protection against cloud-specific threats.

6. Incident Response: Incident response involves the processes and procedures for responding to and managing cybersecurity incidents. It includes activities such as incident detection, containment, investigation, and recovery.

7. Security Auditing and Compliance: Security auditing involves evaluating systems and processes to ensure compliance with security policies, standards, and regulations. It helps identify vulnerabilities and weaknesses in security controls.

8. Security Awareness and Training: Educating users and employees about cybersecurity best practices is crucial for preventing social engineering attacks and improving overall security posture. Training programs promote secure behaviors and awareness of potential risks.

## Packet sniffers and code injection

A packet sniffer is a tool that monitors and captures network traffic, which can be used for legitimate purposes by network managers to analyze traffic patterns and diagnose issues. However, hackers can also use packet sniffers to intercept sensitive data, such as login credentials, and use them for malicious purposes.

Code injection is another type of attack that involves inserting malicious code into an application, which is then executed when the application is run. This can be used to steal information, modify data, or even take control of the targeted system.

## Sources

Primary references for this page. When a note here disagrees with one of these, the source wins.

- [NIST CSRC Glossary](https://csrc.nist.gov/glossary)
- [NIST SP 800-30 Rev. 1, Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final)
- [NIST SP 800-207, Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [NIST SP 800-61 Rev. 3, Incident Response Recommendations](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Cheat Sheet Series (SQL injection, XSS, session management)](https://cheatsheetseries.owasp.org/)

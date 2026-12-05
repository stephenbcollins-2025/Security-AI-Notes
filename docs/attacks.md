---
title: "Attack types"
description: "Common attacks, how they work, and what defenders do about them at work."
---

# Attack types

Common attacks, how they work, and what defenders do about them at work.


## Phishing

Phishing is a type of social engineering attack where the attacker tricks the user into revealing sensitive information like login credentials, credit card information, etc. A common way of doing this is by sending an email or a message with a link that takes the user to a fake website that looks like a legitimate one. The attacker then captures the user's credentials when they enter them on the fake website.

## Brute force

A brute force attack is an automated method of trying every possible combination of usernames and passwords until the correct one is found. This attack can be successful if the attacker has a large enough list of username and password combinations to try.

> **At work:** As a security analyst, you may be responsible for monitoring for and detecting brute force attacks on your organization's systems. This may involve implementing account lockout policies or using tools like intrusion detection systems (IDS) to detect repeated failed login attempts.

## Code injection

Code injection is a type of attack where an attacker injects malicious code into a website or application. In this attack, the attacker may try to inject code directly into a username or password field in an attempt to capture sensitive information.

> **At work:** As a web developer or security analyst, it's important to be aware of the risks of code injection attacks and how to prevent them. This may involve implementing input validation and sanitization techniques, using secure coding practices, and using tools like web application firewalls (WAF) to detect and prevent attacks.

## Faulty session management

Session management refers to the process of managing user sessions on a website or application. In this attack, the attacker exploits a flaw in the session management code to gain access to a user's session and bypass the login process. As a web developer or security analyst, it's important to be aware of the potential risks of faulty session management and how to prevent it. This may involve implementing secure session management practices like using session tokens, expiring sessions after a certain period of inactivity, and using secure cookies.

## Unpatched database management systems

This attack involves exploiting unpatched database management systems (DBMS) that have publicly known vulnerabilities. This means that attackers can take advantage of security flaws in the DBMS to gain unauthorized access to sensitive information

## Default database credentials

This attack involves exploiting default credentials in database management systems. Default credentials are often provided by the manufacturer or developer of the system and are used to gain initial access to the system. However, if these default credentials are not changed, they can be easily exploited by attackers to gain access to the system. For example, if a database management system comes with a default username of "postgres" and password that is well-known, attackers can easily use this information to gain access to the system and potentially steal or modify sensitive data.

## Operating system exploits

An OS exploit is a type of attack that targets the operating system of a server, such as Windows or Linux. Attackers can exploit vulnerabilities in the OS that have not been properly patched, allowing them to gain unauthorized access to the system and potentially steal sensitive data.

## Cybersecurity domains

Here are some explanations of the different cybersecurity domains:

1. Security architecture: This involves designing and implementing a security framework that addresses potential risks in a given scenario or environment. It specifies the application of security controls in the right places and at the right times.
2. Security operation: This involves identifying, containing, and remediating security threats on behalf of a company or organization.
3. Governance: This involves managing performance and risk, ensuring compliance with regulations and controls, and mapping the structure and processes of a cybersecurity program.
4. Physical security: This involves protecting hardware, software, networks, and data from physical damage or loss due to natural disasters, theft, vandalism, or terrorism.
5. Threat intelligence: This involves research and analysis of existing or emerging cyber threats to identify and mitigate potential risks.

> **At work:** A cybersecurity analyst monitors online forums and dark web marketplaces to gather intelligence on the latest malware and hacking tools.
6. Risk assessment: This involves analyzing potential risks, their likelihood, potential consequences, and the tolerance level of identified risks.
7. User education: This involves educating and training users to protect themselves from cyber attacks, including informing them of risks, exploits, and external threats.

## Web-based and system-based attacks

Web-based attacks refer to methods used by hackers to exploit weaknesses and vulnerabilities in the code of a system, to gain unauthorized access to a database or server. These attacks are launched over the internet and can result in significant data breaches, such as stealing personal information or infecting systems with malware. Common types of web-based attacks include dictionary attacks, denial of service, DNS spoofing, brute force, phishing, and SQL injection attacks.

On the other hand, system-based attacks are launched by hackers to take unauthorized control over a computer or network. These attacks can be carried out through malicious software like viruses, backdoors, bots, and worms.

In the real world, web-based attacks are prevalent, and companies need to take steps to protect themselves against these types of attacks. For example, implementing security measures like firewalls, intrusion detection systems, and regular vulnerability assessments can help mitigate the risk of web-based attacks. Similarly, system-based attacks can be prevented through measures such as regular system updates, the use of antivirus software, and user education on safe browsing habits.

## Malware: viruses, worms, Trojans and backdoors

In the world of cybersecurity, virus and worm are two common types of malware that can infect a computer system. A virus is a type of malware that infects a specific file or program by inserting its malicious code into it. It usually spreads through sharing of infected files, emails or downloads. For example, if a user downloads an infected file from the internet, the virus can spread to other files on the computer and cause damage.

On the other hand, a worm is a type of malware that can generate its duplicate copies and spread through a network or email client without needing any host program. Worms can infect any type of file on the network and spread quickly, causing damage to a large number of devices in a short amount of time.

## Honeypots

A Honeypot is a computer system that is designed to act as a decoy and attract attackers. It records all user transactions, interactions, and actions performed by the attacker. There are two types of Honeypots - research honeypots and production honeypots. Research honeypots are used by educational organizations or researchers to gather real-time information for understanding the motives of hackers. Production honeypots are used by system administrators to access security weaknesses and vulnerabilities in their production environment.

## Trojans and backdoors

A Trojan horse is a type of malicious software that appears to be harmless or useful, but actually contains harmful code that can harm a computer system or steal sensitive information. For example, a Trojan horse can be disguised as an antivirus software, but once installed, it can steal the user's personal and financial information.

A backdoor is a type of malware that allows hackers to bypass security systems and gain unauthorized access to a computer system. The purpose of a backdoor is to steal confidential information and user credentials. For example, a hacker might use a backdoor to gain access to a company's network and steal sensitive customer data.

## The 80/20 rule

The 80/20 rule is a classic network design guideline, not a VPN rule. It says that about 80% of traffic on a LAN segment should stay local, between devices on the same segment, and only about 20% should cross a router to other segments or the backbone. Designers used it to decide where to place servers and how to size links.

Today the ratio is often reversed, sometimes called the 20/80 rule, because most traffic goes to central data centers, the internet and cloud services rather than staying on the local segment.

A separate 80/20 rule applies to DHCP. Two DHCP servers can share a scope so that one hands out about 80% of the addresses and the other about 20%. If the main server fails, clients can still get addresses.

> **At work:** When traffic patterns change, for example after moving apps to the cloud, revisit firewall placement, link capacity and where you collect network logs.

## Cross-site scripting (XSS)

Cross-site scripting (XSS) is a type of cyber attack where malicious code is injected into a website, which can then be executed by unsuspecting users who visit the site. This can result in a network security vulnerability, as the malicious code can be used to steal sensitive information or cause other types of damage.

## Wi-Fi attacks

Wi-Fi attacks are a common form of cyber attack that can be used to exploit vulnerabilities in public Wi-Fi networks. These attacks can include sniffing, where a hacker intercepts and reads data that is being transmitted over the network, brute force attacks, where a hacker tries to guess a user's login credentials by trying a large number of combinations, war-driving, where a hacker drives around looking for vulnerable Wi-Fi networks, and karma attacks, where a hacker impersonates a trusted Wi-Fi network to intercept data.

Overall, public Wi-Fi networks can pose significant cybersecurity risks, and it is important for IT professionals to understand how to protect against these risks. By implementing appropriate security measures and educating users on best practices for using public Wi-Fi, organizations can help minimize the risk of cyber attacks and protect their data and systems.

## Sources

Primary references for this page. When a note here disagrees with one of these, the source wins.

- [MITRE ATT&CK](https://attack.mitre.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP Cheat Sheet Series (SQL injection, XSS, session management)](https://cheatsheetseries.owasp.org/)
- [NIST SP 800-63B, Digital Identity Guidelines: Authentication](https://pages.nist.gov/800-63-4/sp800-63b.html)
- [RFC 2131, Dynamic Host Configuration Protocol](https://www.rfc-editor.org/rfc/rfc2131)

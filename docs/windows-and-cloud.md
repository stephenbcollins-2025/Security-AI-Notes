---
title: "Windows, Active Directory and cloud"
description: "BIOS/UEFI, Windows hardening, Group Policy, PowerShell, AD and Azure."
---

# Windows, Active Directory and cloud

BIOS/UEFI, Windows hardening, Group Policy, PowerShell, AD and Azure.

## BIOS and UEFI

BIOS (Basic Input/Output System) is a type of firmware that is responsible for starting up a computer and initializing the hardware components. However, it has been largely superseded by UEFI (Unified Extensible Firmware Interface), which is a more modern and advanced system.

UEFI is used to configure various system settings, including how the storage is set up and how the operating system is loaded. It is now the standard for most modern systems.

BIOS has its own set of settings and preferences, which can be accessed by entering a specific key combination during boot-up. These settings are stored in non-volatile memory, which means that they are retained even when the system is powered off.

However, if the settings need to be reset for any reason, there are several methods that can be used. The first method is to remove the CMOS battery, which will cause the system to lose its memory storage and reset the settings to their default values.

The second method is to use a jumper switch or physical switch on the motherboard to reset the settings. This is a more advanced method and should only be attempted by experienced technicians.

Finally, if the BIOS has a default password enabled from the factory, it can be reset by entering the password "password". This is not recommended, as it can be a security risk.

## Root logins and Windows hardening

A root-level login, also known as a superuser login or administrator login, is a login account with the highest level of privileges on a computer system or network. This account has the ability to perform any action on the system and can make changes to system configurations and files that are not typically available to regular user accounts.

Windows hardening is the process of configuring and securing the Windows operating system to reduce the risk of unauthorized access, data breaches, malware infections, and other security threats. The goal of Windows hardening is to make the system more resilient to attacks and ensure that it meets the organization's security requirements.

Some common techniques for Windows hardening include:

1. Disable unnecessary services and features: By disabling unused or unnecessary services and features, you can reduce the attack surface of the system and minimize the risk of vulnerabilities.

2. Implement access controls: Use Windows built-in tools like Group Policy, Access Control Lists (ACLs), and user account control (UAC) to limit user access to sensitive data and system resources.

3. Patch management: Regularly applying security patches and updates is essential to keep the system up-to-date and protect it from known vulnerabilities.

4. Use security software: Implement security software such as antivirus, firewall, and intrusion detection systems to provide an additional layer of protection.

5. Configure logging and auditing: Configure logging and auditing settings to monitor system activity and detect potential security incidents.

6. Harden network settings: Configure network settings, such as firewall rules, to limit incoming and outgoing traffic to and from the system.

By implementing these and other best practices for Windows hardening, organizations can better protect their systems from cyber threats and ensure the security of their sensitive data.

## Microsoft Azure

Azure is a cloud computing platform and service offered by Microsoft. It provides a wide range of cloud-based services, including infrastructure as a service (IaaS), platform as a service (PaaS), and software as a service (SaaS). Azure allows individuals and organizations to build, deploy, and manage applications and services through Microsoft-managed data centers.

Some key features and components of Azure include:

1. Virtual Machines: Azure provides virtual machines that allow you to run applications and services on Windows or Linux.

2. App Services: It offers a platform for hosting web applications, mobile app backends, and RESTful APIs without managing the underlying infrastructure.

3. Storage: Azure provides various storage options such as Blob storage, File storage, and Queue storage for storing and accessing data.

4. Databases: Azure offers managed database services like Azure SQL Database, Azure Cosmos DB, and Azure Database for MySQL and PostgreSQL.

5. Networking: Azure allows you to create virtual networks, configure network settings, and connect to on-premises networks securely.

6. Identity and Access Management: Azure Active Directory (Azure AD) provides identity and access management services for authenticating and authorizing users.

7. Security and Compliance: Azure has built-in security measures and compliance certifications to ensure data protection and regulatory compliance.

8. AI and Machine Learning: Azure provides services for building and deploying AI models, including Azure Machine Learning and Cognitive Services.

9. Analytics: Azure offers data analytics services like Azure Data Lake Analytics, Azure Synapse Analytics, and Azure HDInsight for processing and analyzing big data.

10. DevOps Integration: Azure integrates with popular DevOps tools and services, enabling continuous integration and deployment (CI/CD) pipelines.

Azure provides a scalable and flexible platform for businesses to leverage cloud computing resources, reduce infrastructure costs, and increase productivity. It supports a wide range of programming languages, frameworks, and tools, allowing developers to build applications using their preferred technologies. Azure is widely used by organizations of all sizes across various industries for various purposes, including application hosting, data storage and analysis, machine learning, and IoT solutions.

## Windows command line

The command line, also known as the command prompt or CMD, is a text-based interface that allows you to interact with your computer. It is a powerful tool that can be used to perform a variety of tasks, such as:

- Managing files and folders
- Running programs
- Troubleshooting problems
- Automating tasks

The command line is accessed by opening the Command Prompt application. You can do this by pressing Windows+R and typing "cmd".

Once the Command Prompt is open, you can type in commands and press Enter to execute them. For example, to list the contents of the current directory, you would type "dir" and press Enter.

The most common inputs in the command line are:

- Commands: These are the instructions that you give to the computer. For example, the "dir" command lists the contents of the current directory.
- Parameters: These are additional information that you can provide to a command. For example, the "dir /s" command lists the contents of all subdirectories in the current directory.
- Wildcards: These are characters that can be used to match multiple files or folders. For example, the "*" wildcard matches any file or folder.

The command line can be a powerful tool, but it can also be difficult to learn. If you are new to the command line, I recommend starting with some basic commands and tutorials. There are many resources available online that can help you learn more about the command line.

Here are some of the most common commands in the command line:

- cd: Change directory
- dir: List directory contents
- mkdir: Create directory
- rmdir: Remove directory
- copy: Copy file
- move: Move file
- del: Delete file
- ren: Rename file
- type: Display file contents
- ipconfig: Display network configuration
- ping: Send ICMP echo requests
- tracert: Trace route to a destination
- netstat: Display network connections
- shutdown: Shut down or restart the computer

These are just a few of the many commands that are available in the command line. For a complete list of commands, please refer to the Windows documentation.

## Group Policy Editor (gpedit)

Group Policy Editor (gpedit) is a Windows administration tool that allows users to configure many important settings on their computers or networks. Administrators can configure password requirements, startup programs, and define what applications or settings users can change. These settings are called Group Policy Objects(GPOs).

Gpedit is available in Windows Professional, Enterprise, and Education editions. To open gpedit, press Windows+R and type "gpedit.msc".

The gpedit console is divided into two main sections: the console tree and the details pane. The console tree displays the different GPOs that are available. The details pane displays the settings that are associated with the selected GPO.

To configure a setting, double-click on it in the details pane. The setting will be displayed in a dialog box. You can then change the setting as needed.

Once you have made changes to a setting, click on the "OK" button to save the changes. The changes will be applied to all computers that are associated with the GPO.

Gpedit is a powerful tool that can be used to manage a wide range of settings on Windows computers. However, it is important to use gpedit with caution. Changes to settings can have a significant impact on the operation of computers.

Here are some of the things you can do with gpedit:

- Configure password requirements
- Define startup programs
- Control what applications or settings users can change
- Configure security settings
- Deploy software
- Manage user profiles
- Monitor computer activity
- Troubleshoot problems

Gpedit is a valuable tool for system administrators. It can be used to improve the security and manageability of Windows computers.

Here are some of the benefits of using gpedit:

- Can help you improve the security of your computers
- Can help you manage your computers more effectively
- Can help you troubleshoot problems more quickly
- Can help you deploy software more easily
- Here are some of the drawbacks of using gpedit:
- Can be complex to use
- Can make changes to your computers that you may not want
- Can be used by malicious actors to gain access to your computers

Overall, gpedit is a powerful tool that can be used to improve the security and manageability of Windows computers. However, it is important to use gpedit with caution.

## PowerShell

PowerShell is a powerful command-line shell and scripting language developed by Microsoft. It is designed primarily for system administrators and power users to automate tasks and manage computer systems running Windows operating systems. PowerShell provides a rich set of tools and features that allow users to control and manipulate the Windows environment efficiently.

Here are some key aspects of PowerShell:

1. Command-line Shell: PowerShell provides an interactive command-line interface where users can execute commands, similar to the traditional Command Prompt (cmd.exe). However, PowerShell offers a more advanced and versatile environment with enhanced scripting capabilities.

2. Object-Oriented Shell: Unlike traditional command-line interfaces that primarily handle text-based output, PowerShell treats data as objects. It uses the .NET framework, allowing users to manipulate and interact with objects directly, providing more flexibility and functionality.

3. Scripting Language: PowerShell is a full-fledged scripting language with a syntax similar to other programming languages. It supports variables, loops, conditionals, functions, and error handling, enabling users to create complex scripts to automate tasks or perform system administration tasks.

4. Integration with .NET: PowerShell is built on top of the .NET framework, giving users access to a vast library of .NET classes and methods. This integration allows PowerShell to interact with various system components, such as the file system, registry, Active Directory, and more.

5. Cmdlet-Based Architecture: PowerShell's core functionality is based on cmdlets (pronounced "command-lets"), which are small, single-purpose commands that perform specific operations. Cmdlets are designed to work together, allowing users to chain them together in a pipeline, where the output of one cmdlet becomes the input for another, enabling powerful data manipulation.

6. Extensibility: PowerShell is highly extensible, allowing users to create their own cmdlets, functions, and modules. This extensibility enables administrators and developers to tailor PowerShell to their specific needs and automate tasks specific to their environment.

7. Remote Management: PowerShell includes features for remote administration, allowing users to execute commands or scripts on remote machines. This capability is useful for managing multiple systems or performing tasks across a network.

PowerShell is widely used in Windows system administration, automation, and scripting tasks. It provides a robust and efficient toolset for managing and controlling Windows environments, making it a valuable resource for IT professionals and power users.

## Securing Active Directory

Active Directory (AD) is a critical part of any organization's cybersecurity posture. It is a centralized directory service that stores information about users, computers, and other devices on a network. AD is used to manage user access to resources, such as files, printers, and applications. It also provides a single point of authentication for users, which makes it easier to manage security.

AD is a prime target for attackers because it contains a wealth of information about an organization's network. If an attacker can gain access to AD, they can potentially gain access to all of the resources on the network. This could include sensitive data, such as financial information or customer data.

There are a number of things that organizations can do to protect their AD from attack. These include:

- Implementing strong passwords and multi-factor authentication
- Keeping AD software up to date
- Using a firewall to protect AD from unauthorized access
- Monitoring AD for suspicious activity

By taking these steps, organizations can help to protect their AD from attack and improve their overall cybersecurity posture.

Here are some additional tips for securing Active Directory:

- Use strong passwords and enforce password complexity requirements.
- Implement multi-factor authentication (MFA) for all users who have access to Active Directory.
- Keep Active Directory software up to date with the latest security patches.
- Use a firewall to restrict access to Active Directory.
- Monitor Active Directory for suspicious activity, such as unauthorized login attempts or changes to user accounts.
- Back up Active Directory regularly.

By following these tips, organizations can help to protect their Active Directory from attack and improve their overall cybersecurity posture.

## Group Policy and gpupdate

Group Policy is a feature of Microsoft Active Directory that allows system administrators to centrally manage the configuration of computers and users in an organization. Group Policy Objects (GPOs) are the building blocks of Group Policy, and they contain a collection of settings that can be applied to computers and users.

- Software installation and removal
- Security settings
- User interface settings
- Registry settings
- Folder redirection

GPOs can be linked to Active Directory containers, such as sites, domains, and organizational units (OUs). When a GPO is linked to a container, the settings in the GPO will be applied to all computers and users that are members of that container.

GPOs can also be filtered, which means that you can specify which computers and users will be affected by the settings in the GPO. This can be useful if you want to apply different settings to different groups of users or computers.

Group Policy is a powerful tool that can be used to manage the configuration of computers and users in an organization. By using GPOs, system administrators can save time and effort by centralizing the management of their IT environment.

Here are some of the benefits of using Group Policy:

- Centralized management: Group Policy allows administrators to centrally manage the configuration of computers and users from a single location. This can save time and effort, and it can help to ensure that all computers and users are configured consistently.
- Increased security: Group Policy can be used to configure security settings for computers and users. This can help to protect your organization from security threats.
- Improved compliance: Group Policy can be used to configure settings that help your organization to comply with regulations. This can help to protect your organization from fines and penalties.

GPUpdate is a command-line tool that is used to update the Group Policy settings on a computer. It can be used to update both local and Active Directory-based Group Policy settings.

The syntax for GPUpdate is as follows:

```bash
gpupdate [options]
```

The following options are available:

- /force: Forces the Group Policy update to occur immediately. By default, Group Policy updates are scheduled to occur every 90 minutes.
- /boot: Updates the Group Policy settings that are applied during the boot process. This option is useful if you have made changes to Group Policy settings that you want to take effect immediately after the computer boots.
- /wait: Specifies the number of seconds to wait for Group Policy processing to finish. The default is 600 seconds (10 minutes).
- /quiet: Runs GPUpdate without displaying any output.

For example, to update the Group Policy settings on a computer and wait for the update to complete, you would use the following command:

```bash
gpupdate /wait:600
```

To update the Group Policy settings on a computer and force the update to occur immediately, you would use the following command:

```bash
gpupdate /force
```

To update the Group Policy settings that are applied during the boot process, you would use the following command:

```bash
gpupdate /boot
```

## Sources

Primary references for this page. When a note here disagrees with one of these, the source wins.

- [UEFI Forum specifications](https://uefi.org/specifications)
- [Microsoft Learn: Windows commands reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands)
- [Microsoft Learn: PowerShell documentation](https://learn.microsoft.com/en-us/powershell/)
- [Microsoft Learn: Group Policy overview](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-overview)
- [Microsoft Learn: Best practices for securing Active Directory](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/plan/security-best-practices/best-practices-for-securing-active-directory)
- [Microsoft Learn: Azure documentation](https://learn.microsoft.com/en-us/azure/)

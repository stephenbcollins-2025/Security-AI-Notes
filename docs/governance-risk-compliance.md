---
title: "Governance, risk and compliance"
description: "Frameworks, regulations and risk metrics: NIST, ISO/IEC, COBIT, SOX, PII, RTO and more."
---

# Governance, risk and compliance

Frameworks, regulations and risk metrics: NIST, ISO/IEC, COBIT, SOX, PII, RTO and more.

## Frameworks, standards and programs

Data Leakage Prevention: This refers to the measures taken to prevent sensitive data from being leaked or stolen, whether intentionally or unintentionally. This can include endpoint security, data protection, cloud security, access control, and identity management, among others.

Network Design: This refers to the design and configuration of the network to ensure that it is secure and protected from external threats. This can include secure system builds, patch management, and encryption standards.

CIS Critical Security Controls: A prioritized set of safeguards from the Center for Internet Security (CIS), widely considered industry best practice. Older versions listed 20 controls (the "CIS Top 20"); version 8 consolidated them into 18.

ISO 27001: This is an international standard for information security management systems (ISMS), which provides a framework for managing and protecting sensitive information.

Incident Response: This refers to the process of responding to a security incident, which can include detecting and investigating the incident, containing the damage, and mitigating the risks.

Cybersecurity Frameworks and Standards: These are frameworks and standards that provide guidelines for cybersecurity best practices, such as the NIST Cybersecurity Framework, the ISO/IEC 27000 series, and the PCI DSS.

OWASP Top 10: This is a list of the top 10 security risks for web applications and APIs, as identified by the Open Web Application Security Project (OWASP).

Threat Intelligence: This refers to the gathering and analysis of information on potential threats and vulnerabilities, in order to anticipate and prevent attacks.

GDPR: The General Data Protection Regulation is a regulation in the EU that governs the protection of personal data.

## Threat modeling: PASTA, STRIDE and OWASP

PASTA, STRIDE, and OWASP are all frameworks used in cybersecurity for identifying and analyzing possible threats and risks to computer systems and applications.

PASTA, which stands for "Process for Attack Simulation and Threat Analysis," aims to align business objectives with technical requirements in order to develop effective security strategies.

STRIDE, on the other hand, focuses on identifying potential failures in the system being modeled. STRIDE is an acronym that stands for Spoofing, Tampering, Repudiation, Information disclosure, DoS (Denial of Service), and Elevation of Privilege, which are the categories of potential system failures that it considers.

OWASP, or the Open Web Application Security Project, is primarily used for analyzing and addressing security issues in web and desktop applications. It identifies possible threats, prioritizes risks, and helps plan mitigation strategies.

- There are three common types of alternate sites: hot sites, cold sites, and warm sites.
    - A hot site is one that is ready to go and running at all times, and can immediately continue operations. It will have equipment set up with current available data. While costly, hot sites are important to have for mission-critical data.
    - A cold site is a space with very little setup. These are typically not set up until a disaster occurs, and there should be a strategy in place for rapid setup. While the costs of maintaining a cold site are less expensive, these are not ideal for mission-critical data.
    - A warm site is in between. For example, servers, hardware, software, and other equipment might be set up but not be loaded with the latest data. There should be a plan for getting this data in place.

## Recovery and detection metrics (RTO, MTD, MTTD)

RTO stands for Recovery Time Objective. It is a metric used in business continuity planning and disaster recovery to determine the maximum amount of time it should take to restore critical systems and services after an outage or disruption.

The RTO is typically determined during the business impact analysis (BIA) phase of the business continuity planning process. It is based on the criticality of the systems and services, as well as the organization's tolerance for downtime.

To meet the RTO, organizations need to have a well-defined disaster recovery plan that includes backup and recovery procedures, redundancy, and failover mechanisms. Regular testing and maintenance of the disaster recovery plan are also necessary to ensure that the organization can meet its RTO in the event of a disruption.

MTD stands for Maximum Tolerable Downtime: the longest a business process can be unavailable before the damage becomes unacceptable. It's set during the business impact analysis, and the RTO must always be shorter than the MTD.

Detection speed is measured separately as MTTD, mean time to detect: the average time between a compromise and its discovery.

MTTD can also be broken down into different phases, such as time to detect initial compromise, time to detect lateral movement, and time to detect data exfiltration.

Organizations can improve their MTTD by implementing strong security controls, such as intrusion detection and prevention systems, log monitoring and analysis, and threat intelligence feeds. Regular security assessments and penetration testing can also help to identify vulnerabilities and weaknesses in the organization's security posture.

## Risk Management Framework (RMF)

The Risk Management Framework (RMF) is a process used by organizations to identify, assess, and mitigate risks to their information systems. The RMF process involves six steps:

1. Identify the information systems that need to be protected.
2. Assess the risks to those information systems.
3. Select and implement appropriate security controls to mitigate the risks.
4. Assess the effectiveness of the security controls.
5. Authorize the operation of the information systems.
6. Monitor and improve the security posture of the information systems.

## ISO/IEC, COBIT and NIST

ISO/IEC stands for International Organization for Standardization (ISO) and the International Electrotechnical Commission (IEC). These two organizations work together to develop international standards for a wide range of industries, including information technology.

ISO/IEC has developed a number of standards related to information technology, including ISO/IEC 27001, which provides a framework for information security management, and ISO/IEC 20000, which provides a framework for IT service management.

Adopting ISO/IEC standards can help organizations to improve their operations, increase their efficiency, and reduce their costs. The standards can also help organizations to demonstrate their commitment to quality and to comply with regulatory requirements.

COBIT (Control Objectives for Information and Related Technology) is a framework for governance and management of enterprise IT that provides a set of best practices for IT management, IT governance, and IT risk management. COBIT was developed by the Information Systems Audit and Control Association (ISACA) and the IT Governance Institute (ITGI) in the mid-1990s and has since become widely used by organizations around the world.

COBIT is based on five key principles:

1. Meeting Stakeholder Needs: Ensure that IT services meet the needs of stakeholders (including customers, suppliers, and employees).

2. Covering the Enterprise End-to-End: Provide a comprehensive view of the entire IT environment, from the business processes and information systems to the technology infrastructure and people.

3. Applying a Single Integrated Framework: Use a single framework to address multiple IT-related issues (such as governance, risk management, and compliance).

4. Enabling a Holistic Approach: Take a holistic approach to IT governance and management, by aligning IT with the overall business strategy and goals.

5. Separating Governance From Management: Distinguish between the roles and responsibilities of IT governance and management, with governance focusing on the overall direction and oversight, and management focusing on the day-to-day operations.

COBIT provides a set of processes, controls, and metrics that organizations can use to manage their IT systems and services effectively, and to ensure that they are aligned with business goals and objectives. The framework covers four main domains:

1. Plan and Organize: Define a strategic IT plan and establish the policies, procedures, and structures needed to manage IT effectively.

2. Acquire and Implement: Acquire and implement IT solutions that meet the business requirements and ensure that they are properly integrated and maintained.

3. Deliver and Support: Deliver IT services that meet the business needs and ensure that they are properly supported and maintained.

4. Monitor and Evaluate: Monitor and evaluate the performance of IT systems and services, and ensure that they are compliant with relevant laws, regulations, and industry standards.

Overall, COBIT provides a comprehensive framework for IT governance and management that can help organizations to achieve their goals and objectives, while ensuring the effective and efficient use of IT resources.

NIST stands for the National Institute of Standards and Technology, which is a physical sciences laboratory and non-regulatory agency of the United States Department of Commerce. NIST's mission is to promote innovation and competitiveness by advancing measurement science, standards, and technology in ways that enhance economic security and improve quality of life.

NIST is involved in a wide range of activities, including developing and promoting standards for technology and cybersecurity, conducting research in areas such as nanotechnology and biotechnology, and providing technical support to industry, government, and academia. One of NIST's most widely known contributions is the development of the NIST Cybersecurity Framework, which is a voluntary framework that organizations can use to manage and reduce cybersecurity risk.

NIST is also responsible for developing and maintaining a wide range of other standards and guidelines related to measurement, testing, and technology, including the NIST Handbook series, the NIST Standard Reference Data program, and the NIST Cloud Computing Program. Additionally, NIST operates a number of research facilities, including the NIST Center for Neutron Research and the NIST Information Technology Laboratory.

The NIST Cybersecurity Framework (CSF) is a set of guidelines and best practices for managing and reducing cybersecurity risk in organizations of all sizes and types. The framework was developed by the National Institute of Standards and Technology (NIST) in response to a Presidential Executive Order in 2013, and it has since become widely adopted by businesses, government agencies, and other organizations as a way to improve their cybersecurity posture.

The NIST CSF consists of three components: the Framework Core, the Framework Implementation Tiers, and the Framework Profiles.

The Framework Core consists of five functions that organizations should use to manage cybersecurity risk:

1. Identify: Develop an understanding of the systems, assets, data, and capabilities that need to be protected.

2. Protect: Implement safeguards to prevent or mitigate cybersecurity incidents.

3. Detect: Develop and implement processes to identify cybersecurity incidents when they occur.

4. Respond: Develop and implement procedures to respond to cybersecurity incidents.

5. Recover: Develop and implement procedures to restore systems, assets, data, and capabilities that were affected by cybersecurity incidents.

The Framework Implementation Tiers provide a way for organizations to assess and communicate their approach to managing cybersecurity risk, ranging from "Partial" (ad hoc, reactive, and unorganized) to "Adaptive" (continuous improvement and innovation).

The Framework Profiles allow organizations to create a customized roadmap for improving their cybersecurity posture by identifying which cybersecurity activities and subcategories are most important to their mission and business objectives.

Overall, the NIST CSF provides a flexible and adaptable framework that organizations can use to manage their cybersecurity risk in a way that aligns with their business needs and goals.

## Sarbanes-Oxley (SOX)

The Sarbanes-Oxley Act (SOX), also known as the Public Company Accounting Reform and Investor Protection Act of 2002, is a federal law in the United States that was enacted in response to several high-profile corporate accounting scandals, such as the Enron scandal. The Act was named after its two main sponsors, Senator Paul Sarbanes and Representative Michael Oxley.

SOX aims to improve the accuracy and reliability of corporate financial reporting and to protect investors from fraudulent financial practices. It requires public companies and accounting firms to adhere to stricter standards and procedures for financial reporting, internal controls, and auditing. Key provisions of SOX include:

- Establishment of the Public Company Accounting Oversight Board (PCAOB) to oversee the auditing of public companies
- Requirement for CEOs and CFOs to certify the accuracy of financial reports and to establish and maintain effective internal controls over financial reporting
- Prohibition on certain types of non-audit services provided by auditors to their audit clients
- Protection for whistleblowers who report corporate fraud and other violations
- Stiff penalties for corporate fraud, including fines and imprisonment

## Mobile Device Management (MDM)

MDM stands for Mobile Device Management, which refers to the process of managing and securing mobile devices, such as smartphones and tablets, within an organization. MDM software is used to remotely manage and monitor mobile devices and to enforce security policies to protect the devices and the data they contain.

MDM software typically provides a centralized console that allows administrators to perform tasks such as:

- Enforcing passcode policies
- Configuring device settings, such as Wi-Fi and VPN configurations
- Installing or removing apps
- Tracking device location
- Wiping devices remotely in case of loss or theft

MDM is particularly important in environments where employees use their personal devices to access corporate resources, such as email, calendar, and company data. By implementing MDM, organizations can ensure that these devices are secure and comply with company policies, without requiring employees to give up control of their personal devices.

In recent years, MDM has evolved into a more comprehensive approach called Enterprise Mobility Management (EMM), which includes not only device management but also application management, content management, and identity and access management for mobile devices.

## Personally Identifiable Information (PII)

PII stands for Personally Identifiable Information, which refers to any data that can be used to identify an individual. Customer PII, therefore, is any PII that belongs to or is related to a customer of a business or organization.

Examples of customer PII may include:

- Name
- Address
- Phone number
- Email address
- Social Security number
- Driver's license number
- Passport number
- Date of birth
- Financial information (such as credit card or bank account numbers)

## Loss expectancy and risk scoring

Loss expectancy is a measure of the potential loss that an organization could incur as a result of a specific threat or risk. It is typically calculated by multiplying the probability of a threat occurring by the estimated cost of the damage that could result from the threat.

There are several categories of loss expectancy, which include:

1. Financial Loss: This refers to the potential loss of revenue, profits, or assets that could occur as a result of a security breach or other incident.

2. Reputation Loss: This refers to the potential damage to an organization's reputation or brand that could result from a security incident. This can include negative publicity, loss of customer trust, or damage to the organization's image.

3. Legal Loss: This refers to the potential legal consequences of a security incident, such as fines, legal settlements, or legal fees.

4. Operational Loss: This refers to the potential disruption of business operations that could result from a security incident, such as downtime, loss of productivity, or damage to equipment or facilities.

5. Personal Loss: This refers to the potential harm or injury that could result to individuals, such as customers or employees, as a result of a security incident.

Risk factor scoring is a process of assessing the potential risks associated with a particular event, action, or situation by assigning scores or ratings to various risk factors. The purpose of risk factor scoring is to help organizations identify and prioritize the most significant risks, so that they can develop appropriate risk management strategies and allocate resources effectively.

## Heatmaps

A heatmap is a graphical representation of data that uses color-coding to indicate the relative intensity or frequency of certain values within a dataset. Heatmaps are often used in data visualization to make it easier to identify patterns and trends within large amounts of data.

Heatmaps can be used to visualize a variety of data types, including geographical data, website traffic, sales data, and social media engagement.

## CGEIT and regulatory analysts

CGEIT stands for Certified in the Governance of Enterprise IT. It is a certification program offered by ISACA (Information Systems Audit and Control Association) for IT professionals who are responsible for managing and overseeing the governance of enterprise IT.

The CGEIT certification is designed to validate an individual's knowledge and expertise in IT governance, risk management, and compliance. It covers a range of topics related to enterprise IT governance, including the development of IT strategy, the implementation of IT governance frameworks and best practices, and the management of IT risks and compliance.

To earn the CGEIT certification, an individual must meet certain eligibility requirements, including a minimum of five years of relevant work experience in IT governance, as well as passing a comprehensive exam. The exam covers five domains of IT governance:

1. Framework for the Governance of Enterprise IT
2. Strategic Management
3. Benefits Realization
4. Risk Optimization
5. Resource Optimization

A regulatory analyst is a professional who specializes in analyzing and interpreting regulations and laws that apply to a particular industry, sector, or jurisdiction. The main role involves monitoring regulatory changes, interpreting regulations and laws, and providing guidance to internal stakeholders on how to comply with these requirements.

Some specific tasks that a regulatory analyst might perform include:

- Conducting research to identify regulatory requirements and changes that impact the organization.
- Analyzing and interpreting complex regulations and laws, and determining how they apply to the organization's operations and activities.
- Communicating regulatory requirements and changes to internal stakeholders, and providing guidance on how to comply with these requirements.
- Developing and implementing compliance policies and procedures to ensure that the organization meets regulatory requirements.
- Collaborating with regulatory agencies and other external stakeholders to ensure that the organization is complying with applicable regulations and laws.

## Defense in depth and compensating controls

Defense in depth is a security strategy that involves implementing multiple layers of security controls to protect an organization's assets. The idea behind defense in depth is that by using multiple layers of defense, even if one layer is breached or fails, there are still additional layers of security in place to protect against the threat.

The layers of security in a defense in depth strategy can include physical security controls, network security controls, access controls, encryption, monitoring and alerting mechanisms, and more. By combining these different layers of security, organizations can create a more robust and resilient security posture.

One example of a defense in depth approach might involve the following layers of security:

1. Perimeter security: This could include physical barriers such as fences, gates, and security guards, as well as network security controls such as firewalls and intrusion detection systems.

2. Access controls: Once past the perimeter, access controls such as biometric authentication, ID badges, and security checkpoints can help to limit access to sensitive areas.

3. Data encryption: Encryption can be used to protect data both in transit and at rest, reducing the risk of data breaches or theft.

4. Monitoring and alerting: Monitoring systems can be used to detect and respond to security incidents, while alerting mechanisms can notify security teams of potential threats or breaches.

5. Incident response: Even with multiple layers of security, breaches may still occur. An effective incident response plan can help organizations to quickly identify and contain security incidents, minimize the impact, and restore normal operations as quickly as possible.

Compensating controls are security measures that are implemented to offset or compensate for the deficiencies or weaknesses in an organization's primary controls.

Primary controls are the security measures that an organization implements to protect against a particular threat or risk. However, there may be situations where the primary controls are not effective enough to adequately protect the organization's assets, either due to limitations in the technology, budget constraints, or other factors. In such cases, compensating controls are put in place to help mitigate the risk and provide additional protection.

Some common examples of compensating controls include:

- Additional monitoring and alerting mechanisms to detect and respond to security incidents.
- Enhanced access controls, such as multifactor authentication or more frequent password changes.
- Backup and recovery procedures to protect against data loss or corruption.
- Network segmentation to isolate critical systems from less secure areas of the network.
- Physical security controls, such as locks, alarms, and surveillance cameras.

## RMF and FISMA

The RMF process is used by federal agencies to comply with the Federal Information Security Management Act (FISMA) and is also used by some non-federal organizations as a best practice for managing and securing their information systems.

## Sources

Primary references for this page. When a note here disagrees with one of these, the source wins.

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework)
- [NIST SP 800-37 Rev. 2, Risk Management Framework](https://csrc.nist.gov/pubs/sp/800/37/r2/final)
- [NIST SP 800-30 Rev. 1, Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final)
- [NIST SP 800-34 Rev. 1, Contingency Planning Guide (BIA, MTD, RTO)](https://csrc.nist.gov/pubs/sp/800/34/r1/upd1/final)
- [NIST SP 800-122, Guide to Protecting the Confidentiality of PII](https://csrc.nist.gov/pubs/sp/800/122/final)
- [ISO/IEC 27001:2022](https://www.iso.org/standard/27001)
- [ISACA COBIT](https://www.isaca.org/resources/cobit)
- [CIS Critical Security Controls v8.1](https://www.cisecurity.org/controls)
- [Sarbanes-Oxley Act of 2002 (Public Law 107-204)](https://www.congress.gov/bill/107th-congress/house-bill/3763)
- [GDPR, Regulation (EU) 2016/679](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- [CVE Program](https://www.cve.org/)
- [FIRST: Common Vulnerability Scoring System](https://www.first.org/cvss/)

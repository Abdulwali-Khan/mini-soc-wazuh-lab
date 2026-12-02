# Mini SOC Lab Using Wazuh

**Project Status: Complete — 5 of 5 Milestones**

## Project Overview

I designed, deployed, and tested a small Security Operations Center (SOC) lab using VMware Workstation, Kali Linux, Ubuntu Linux, and Wazuh.

The goal of this project was to gain hands-on experience with security monitoring, log analysis, alert investigation, and detecting suspicious activity in an isolated lab environment.

The Wazuh server and Ubuntu endpoint communicate over an isolated VMware host-only network. The Ubuntu endpoint runs a Wazuh agent that sends security events to the server for monitoring and analysis.

Throughout the project, I performed controlled network scans and failed SSH login attempts, investigated security alerts using Wazuh Threat Hunting, analyzed detection rules, correlated related events, and reviewed MITRE ATT&CK classifications.

During final testing, I confirmed consistent SSH authentication failure detection, successfully validated brute-force correlation using Wazuh Logtest, and identified limitations in the network visibility of my current monitoring configuration.

This project was completed as part of IS-4543: Cyber Attack and Defend at the University of Texas at San Antonio (UTSA).

## Lab Environment

| System | IP Address | Purpose | Status |
|---|---|---|---|
| Kali Linux | 192.168.159.10 | Generate controlled security events | Configured |
| Ubuntu Linux | 192.168.159.20 | Monitored endpoint running the Wazuh agent | Configured |
| Wazuh Server | 192.168.159.30 | Collect and analyze security logs | Configured |
| VMware Workstation Pro | N/A | Host the virtual machines | Configured |

**Network:** VMware VMnet1 (Host-Only), `192.168.159.0/24`

**Wazuh Version:** 4.14.9

All security testing was conducted against systems within my own isolated virtual lab.

## Lab Architecture

The lab consists of three virtual machines connected through a VMware host-only network.

- Kali Linux generates controlled security events against the Ubuntu endpoint.
- The Ubuntu endpoint records system and authentication activity.
- The Wazuh agent forwards security events to the Wazuh server.
- The Wazuh manager processes events using its detection rules.
- The Wazuh dashboard provides security monitoring and alert investigation capabilities.

The original network diagram and resource planning documentation are available in [Milestone 1](milestone-1-planning/).

## Tools and Technologies

| Category | Tools and Technologies |
|---|---|
| SIEM | Wazuh Manager, Indexer, Dashboard, Agent, Filebeat |
| Virtualization | VMware Workstation Pro |
| Operating Systems | Ubuntu Server, Ubuntu Desktop, Kali Linux |
| Network Testing | Nmap, Netcat, Ping |
| Authentication Testing | OpenSSH |
| Log Analysis | journalctl, Wazuh Threat Hunting |
| Detection Rule Testing | Wazuh Logtest |
| Query Language | Dashboards Query Language (DQL) |
| Security Framework | MITRE ATT&CK |
| Networking | TCP/IP, Static IP Addressing, Netplan, Host-Only Networking |
| Scripting | Bash |
| Documentation | GitHub, Markdown, draw.io |

## Project Milestones

- [x] **Milestone 1 – Planning and Network Design**

  Reviewed hardware requirements, allocated VM resources, and created the network diagram.

  [View Milestone 1](milestone-1-planning/)

- [x] **Milestone 2 – Wazuh Server and Endpoint Setup**

  Installed Wazuh, configured the Ubuntu endpoint, connected the Wazuh agent, and verified security event collection.

  [View Milestone 2](milestone-2-setup/)

- [x] **Milestone 3 – Generate Security Events**

  Configured Kali Linux, ran Nmap scans against the Ubuntu endpoint, and generated controlled failed SSH login attempts.

  [View Milestone 3](milestone-3-attacks/)

- [x] **Milestone 4 – Review and Investigate Wazuh Alerts**

  Investigated historical security alerts, analyzed SSH and PAM authentication failures, correlated related events, reviewed MITRE ATT&CK classifications, and identified potential detection limitations.

  [View Milestone 4](milestone-4-alert-analysis/)

- [x] **Milestone 5 – Final Testing and Results**

  Repeated security tests, verified consistent authentication failure detection, validated brute-force correlation using Wazuh Logtest, evaluated network monitoring limitations, and documented the final project results.

  [View Milestone 5](milestone-5-final-testing/)

## Project Completion

**Project Completion: 100% (5 of 5 milestones)**

### Infrastructure and Configuration

- Planned the Mini SOC architecture and created a network diagram.
- Configured the Wazuh server and Ubuntu endpoint virtual machines.
- Assigned static IP addresses on the isolated host-only network.
- Installed Wazuh and enrolled the Ubuntu endpoint using the Wazuh agent.
- Verified endpoint connectivity and security event collection.
- Confirmed collection of login activity, sudo commands, and system configuration checks.
- Troubleshot Netplan configuration errors and an Ubuntu package manager lock during installation.
- Configured Kali Linux with a static IP address of `192.168.159.10`.
- Installed OpenSSH Server on the Ubuntu endpoint for authentication testing.
- Resolved a VMware host-only network subnet mismatch and restored dashboard connectivity.
- Restored disconnected Wazuh agent connectivity through troubleshooting and a manager restart.

### Security Testing and Investigation

- Ran controlled Nmap SYN and service version detection scans.
- Generated failed SSH login attempts from Kali Linux.
- Verified authentication failures in the Ubuntu endpoint's system logs.
- Investigated historical security events using Wazuh Threat Hunting.
- Used DQL queries to isolate alerts associated with Kali's source IP address.
- Identified 12 authentication failure alerts associated with six failed SSH login attempts.
- Analyzed Wazuh detection rules, severity levels, decoders, and original system logs.
- Correlated SSH and PAM alerts using source IP addresses, usernames, process IDs, and timestamps.
- Reviewed MITRE ATT&CK classifications for Password Guessing and SSH.

### Final Testing and Validation

- Verified all four required Wazuh services and active endpoint agent connectivity.
- Recorded a security monitoring baseline before final testing.
- Repeated a controlled failed SSH login and confirmed consistent alert detection.
- Investigated built-in SSH authentication and brute-force correlation rules.
- Validated rule 5760 using Wazuh Logtest.
- Successfully validated brute-force correlation rule 5763 using eight synthetic authentication failure logs.
- Recorded UTC timestamps to correlate activity across systems using different time zones.
- Repeated network reconnaissance testing and reviewed endpoint alerts.
- Documented detection limitations and potential future improvements.

## Final Security Detection Results

| Security Activity | Rule ID | Severity | Detection Result |
|---|---|---|---|
| Failed SSH login | 5760 | Level 5 | Detected |
| PAM authentication failure | 5503 | Level 5 | Detected |
| SSH brute-force correlation | 5763 | Level 10 | Validated using Logtest |
| Nmap SYN scan | N/A | N/A | No matching alert observed |
| Nmap service version detection | N/A | N/A | No matching alert observed |

The brute-force correlation rule was validated using synthetic logs in Wazuh Logtest. A live brute-force attack was not performed during final testing, and live brute-force alert generation was not verified.

Network scan-related alerts were not observed within the reviewed testing windows.

## Wazuh Authentication Alert Summary

### Historical Testing – Milestones 3 and 4

Six controlled failed SSH login attempts generated 12 authentication failure alerts.

| Rule ID | Description | Severity Level | Alert Count |
|---|---|---:|---:|
| 5760 | SSH authentication failed | 5 | 6 |
| 5503 | PAM user login failed | 5 | 6 |
| **Total** | | | **12** |

### Final Testing – Milestone 5

One additional controlled failed SSH login generated two authentication failure alerts.

| Rule ID | Description | Severity Level | Alert Count |
|---|---|---:|---:|
| 5760 | SSH authentication failed | 5 | 1 |
| 5503 | PAM user login failed | 5 | 1 |
| **Total** | | | **2** |

The final testing results were consistent with the earlier authentication tests.

Across these documented live authentication tests, seven failed SSH login attempts produced 14 related Wazuh alerts.

The synthetic Logtest results are not included in these live alert counts.

## MITRE ATT&CK Techniques Identified

| Technique ID | Technique | Tactic | Validation Method |
|---|---|---|---|
| T1110.001 | Password Guessing | Credential Access | Live authentication alerts |
| T1021.004 | SSH | Lateral Movement | Live authentication alerts |
| T1110 | Brute Force | Credential Access | Synthetic Logtest validation |

These classifications represent potential attacker behavior and do not indicate successful unauthorized access.

## Selected Project Screenshots

### Wazuh Dashboard and Active Endpoint

![Wazuh Dashboard](milestone-5-final-testing/images/02-wazuh-dashboard-baseline.png)

The dashboard confirmed one active endpoint agent, zero disconnected agents, and a baseline of 21 alerts within the previous 24 hours.

### SSH Authentication Failure Detection

![SSH Authentication Alerts](milestone-5-final-testing/images/07-single-login-wazuh-alert.png)

Wazuh detected a single failed SSH login through both SSH and PAM authentication rules.

### Brute-Force Correlation Validation

![Brute Force Correlation](milestone-5-final-testing/images/10-wazuh-logtest-brute-force-correlation.png)

Rule 5763 successfully matched on the eighth synthetic authentication failure log at severity level 10.

This demonstrates simulated rule correlation rather than live brute-force attack detection.

### Network Monitoring Evaluation

![Network Scan Detection Results](milestone-5-final-testing/images/12-wazuh-network-scan-detection-results.png)

No matching network scan-related alerts were observed following the final controlled Nmap scan.

Additional screenshots, testing procedures, and technical findings are available in the individual milestone folders.

## Key Findings

- Wazuh consistently detected controlled failed SSH authentication attempts.
- A single failed SSH login generated both SSH and PAM authentication alerts.
- Reviewing the installed ruleset helped identify the appropriate brute-force correlation rule.
- Rule 5763 successfully matched repeated synthetic authentication failures in Logtest.
- Correct log formatting is important for successful decoding and rule matching.
- UTC timestamps helped correlate security activity across systems.
- Endpoint-based log monitoring has limitations when investigating network reconnaissance activity.
- Troubleshooting connectivity requires checking network configuration, services, communication ports, and system logs before making changes.

## Skills Demonstrated

### Security Operations

- SIEM monitoring
- Security alert investigation
- Authentication log analysis
- Security event correlation
- Detection rule analysis
- Detection capability evaluation
- MITRE ATT&CK mapping
- Threat hunting using DQL

### Technical Skills

- Linux system administration
- Virtual machine configuration
- Network configuration and troubleshooting
- TCP/IP networking
- SSH authentication testing
- Network reconnaissance
- Bash scripting
- Log decoding and rule validation

### Professional Skills

- Technical documentation
- Analytical thinking
- Troubleshooting and problem-solving
- Evaluating security monitoring limitations
- Communicating technical findings
- Documenting evidence and testing results

## Limitations

Although the Mini SOC successfully demonstrated endpoint monitoring and authentication failure detection, several limitations were identified:

- Brute-force correlation was validated using synthetic logs rather than a live brute-force attack.
- Network scan-related alerts were not observed within the reviewed testing windows.
- The current setup primarily relies on endpoint-based log collection.
- A dedicated network intrusion detection system was not deployed.
- Automated incident response was not configured.
- The exact cause of the initial agent disconnection during final testing was not conclusively identified.

These limitations helped me understand the importance of combining multiple sources of security data to improve detection coverage.

## Future Improvements

Although all five academic project milestones are complete, I would like to continue developing the lab in the future.

Potential improvements include:

- Integrating Suricata with Wazuh to improve network visibility.
- Conducting controlled live brute-force testing within the isolated lab.
- Developing custom Wazuh detection rules.
- Configuring and evaluating Wazuh active response.
- Exploring automated incident response.
- Expanding the lab to include additional monitored endpoints.
- Evaluating detection coverage against additional MITRE ATT&CK techniques.

These improvements would help expand the lab beyond its current endpoint monitoring capabilities.

## Project Conclusion

Throughout this project, I designed, deployed, tested, and evaluated a functional Mini SOC using Wazuh.

Starting with network planning and virtual machine configuration, I progressed to SIEM deployment, security event generation, alert investigation, and detection rule validation.

The project successfully demonstrated authentication failure detection, endpoint monitoring, security event correlation, and simulated brute-force detection. It also helped me identify limitations in the current monitoring configuration and understand where additional security tools could improve detection coverage.

Completing this project gave me practical experience with SIEM technology and a better understanding of how security monitoring, threat hunting, and alert investigation work in a SOC environment.

## References

- [Wazuh Documentation](https://documentation.wazuh.com/)
- [Wazuh Ruleset Documentation](https://documentation.wazuh.com/current/user-manual/ruleset/index.html)
- [Wazuh – Testing Your Rules](https://documentation.wazuh.com/current/user-manual/ruleset/testing.html)
- [MITRE ATT&CK](https://attack.mitre.org/)
- [MITRE ATT&CK – Brute Force (T1110)](https://attack.mitre.org/techniques/T1110/)
- [Nmap Documentation](https://nmap.org/docs.html)

## Author

**Abdulwali Khan**

University of Texas at San Antonio (UT San Antonio)

BBA – Cybersecurity and Information Systems

September 2026 – December 2026

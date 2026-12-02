# Milestone 5 – Final Testing and Results

## Overview

This milestone focused on the final round of testing for my Mini SOC using Wazuh. I repeated earlier security tests to verify consistent authentication failure detection, investigated the built-in SSH brute-force correlation rules, and evaluated the network monitoring limitations of my current setup.

All testing was conducted within my isolated VMware lab environment.

## Objectives

- Verify Wazuh services and endpoint agent connectivity.
- Establish a security monitoring baseline before testing.
- Repeat a controlled failed SSH login.
- Investigate SSH authentication and brute-force detection rules.
- Validate rule correlation using Wazuh Logtest.
- Repeat network reconnaissance testing.
- Identify detection limitations and future improvements.

## Lab Environment

| Virtual Machine | IP Address | Purpose |
|---|---|---|
| Wazuh Server | 192.168.159.30 | SIEM, alert collection, and analysis |
| Ubuntu Endpoint | 192.168.159.20 | Monitored target system |
| Kali Linux | 192.168.159.10 | Controlled security testing |

- Hypervisor: VMware Workstation Pro
- Network: VMnet1 (Host-Only)
- Subnet: 192.168.159.0/24
- Wazuh Version: 4.14.9

## 1. Wazuh Services and Agent Verification

Before testing, I verified that the Wazuh manager, indexer, dashboard, and Filebeat services were running.

The Ubuntu endpoint agent initially appeared disconnected. I checked network connectivity, verified the agent service, tested TCP port 1514, and reviewed the agent and manager logs.

Restarting the Wazuh manager restored agent connectivity without changing the agent's keys or registration. The exact cause of the disconnection was not conclusively identified.

![Wazuh Services and Agent Verification](images/01-wazuh-services-and-agent-verification.png)

*Figure 1: Active Wazuh services and restored Ubuntu endpoint agent connectivity.*

## 2. Security Monitoring Baseline

I recorded the dashboard's alert counts before beginning the final security tests.

| Severity | Alert Count |
|---|---:|
| Critical | 0 |
| High | 0 |
| Medium | 2 |
| Low | 19 |
| Total | 21 |

The dashboard also confirmed one active agent and zero disconnected agents.

![Wazuh Dashboard Baseline](images/02-wazuh-dashboard-baseline.png)

*Figure 2: Wazuh dashboard baseline before final testing.*

## 3. Ubuntu SSH and Network Verification

I verified that the Ubuntu endpoint was listening on TCP port 22 through OpenSSH socket activation.

I also confirmed that the endpoint retained its static IP address of 192.168.159.20.

![Ubuntu SSH Socket and Network Verification](images/03-ubuntu-ssh-socket-and-network-verification.png)

*Figure 3: OpenSSH socket activation and endpoint network verification.*

## 4. Kali Linux Network Verification

I restored Kali Linux's static IP address to 192.168.159.10 and disconnected its NAT adapter.

The routing table confirmed that Kali only had an IPv4 route for the host-only network. Connectivity to the Ubuntu endpoint was verified with zero packet loss.

![Kali Network Connectivity Verification](images/04-kali-network-connectivity-verification.png)

*Figure 4: Kali Linux static IP address, isolated network configuration, and endpoint connectivity.*

## 5. Controlled SSH Authentication Failure

I performed a single failed SSH authentication attempt against the Ubuntu endpoint using an incorrect password.

UTC timestamps were recorded before and after the test to help correlate the activity with endpoint logs and Wazuh alerts.

![Kali SSH Authentication Failure Test](images/05-kali-ssh-authentication-failure-test.png)

*Figure 5: Controlled failed SSH authentication attempt from Kali Linux.*

## 6. Ubuntu Authentication Log Analysis

I reviewed the Ubuntu system journal to verify that the failed authentication attempt was recorded locally.

The PAM and SSH authentication failures shared the same process ID and source IP address.

| Field | Value |
|---|---|
| Source IP | 192.168.159.10 |
| Destination IP | 192.168.159.20 |
| Destination Port | 22 |
| Process ID | 7037 |
| Authentication Result | Failed |

![Ubuntu SSH Authentication Log Verification](images/06-ubuntu-ssh-authentication-log-verification.png)

*Figure 6: Ubuntu system journal showing related PAM and SSH authentication failures.*

## 7. Wazuh Authentication Alert Verification

I searched Wazuh Threat Hunting for alerts associated with the Kali Linux source IP address.

The single failed SSH login produced two alerts.

| Rule ID | Description | Severity |
|---|---|---|
| 5760 | sshd: authentication failed | Level 5 |
| 5503 | PAM: User login failed | Level 5 |

These results were consistent with the authentication alerts reviewed during Milestone 4.

![Single Login Wazuh Alert](images/07-single-login-wazuh-alert.png)

*Figure 7: Wazuh detection of SSH and PAM authentication failures.*

## 8. SSH Correlation Rule Analysis

I reviewed the installed Wazuh SSH ruleset to understand why a separate brute-force correlation alert had not appeared during earlier testing.

| Rule ID | Purpose |
|---|---|
| 5760 | Individual SSH authentication failures |
| 5763 | Correlation of repeated SSH authentication failures |
| 5712 | Correlation of authentication failures involving nonexistent users |

Rule 5763 was the appropriate correlation rule to investigate because my earlier authentication tests involved an existing user account.

The installed rule specifies a frequency of eight events within a 120-second window from the same source IP address.

No rules were modified during this investigation.

![Wazuh SSH Correlation Rule Analysis](images/08-wazuh-ssh-correlation-rule-analysis.png)

*Figure 8: Analysis of the installed Wazuh SSH authentication and correlation rules.*

## 9. SSH Rule Validation Using Logtest

I used Wazuh's built-in Logtest utility to examine how an SSH authentication failure log was processed.

The utility displayed three stages:

- Pre-decoding
- Decoding
- Rule matching

The synthetic authentication failure successfully matched rule 5760 at severity level 5.

This also demonstrated the importance of correct log formatting, since an incorrectly formatted timestamp initially prevented the expected rule from matching.

![Wazuh Logtest SSH Rule Validation](images/09-wazuh-logtest-ssh-rule-validation.png)

*Figure 9: Successful validation of SSH authentication rule 5760 using Wazuh Logtest.*

## 10. Brute-Force Correlation Validation

I submitted eight synthetic SSH authentication failure logs into a single Wazuh Logtest session.

Rule 5760 matched the individual failures, and rule 5763 triggered on the eighth entry.

| Field | Result |
|---|---|
| Rule ID | 5763 |
| Severity | Level 10 (Medium) |
| Frequency | 8 |
| MITRE ATT&CK ID | T1110 |
| Tactic | Credential Access |
| Technique | Brute Force |
| Validation Method | Wazuh Logtest |
| Result | Successful |

This confirmed that the installed correlation rule worked as configured under simulated conditions.

**Testing limitation:** This was a synthetic log validation, not a live brute-force attack. Live brute-force alert generation in the Wazuh dashboard was not verified.

![Wazuh Logtest Brute Force Correlation](images/10-wazuh-logtest-brute-force-correlation.png)

*Figure 10: Successful validation of brute-force correlation rule 5763.*

## 11. Final Network Reconnaissance Test

I repeated the Nmap TCP SYN and service version scan against the Ubuntu endpoint.

The results were consistent with the earlier network reconnaissance test performed during Milestone 3.

| Field | Result |
|---|---|
| Target | 192.168.159.20 |
| Host Status | Up |
| Open Port | 22/tcp |
| Service | SSH |
| Service Version | OpenSSH 9.6p1 |
| Closed TCP Ports | 999 |
| Scan Duration | 0.53 seconds |

UTC timestamps were recorded for alert correlation.

![Kali Final Network Scan](images/11-kali-final-network-scan.png)

*Figure 11: Final Nmap scan identifying the Ubuntu endpoint's SSH service.*

## 12. Network Scan Detection Results

I searched Wazuh Threat Hunting for network scan and Nmap-related alerts associated with the Ubuntu endpoint.

The search returned no matching results within the reviewed 15-minute window.

This was consistent with the findings from Milestone 4 and highlighted a potential limitation in the network visibility of the current SOC configuration.

![Wazuh Network Scan Detection Results](images/12-wazuh-network-scan-detection-results.png)

*Figure 12: No matching scan-related alerts following the final Nmap test.*

## 13. Final Endpoint Alert Verification

To avoid relying only on scan-related rule descriptions, I performed a broader search of all Ubuntu endpoint alerts within the same testing window.

The search returned one alert.

| Field | Result |
|---|---|
| Rule ID | 40704 |
| Severity | Level 5 |
| Description | Systemd: Service exited due to a failure |
| Alert Time (CST) | 10:20:51 PM |
| Nmap Testing Window (CST) | 10:27:29–10:27:39 PM |

The systemd alert occurred before the network scan and was unrelated to the test. Its underlying cause was not investigated.

No additional alerts associated with the scan were observed within the reviewed window.

![Wazuh Final Endpoint Alert Verification](images/13-wazuh-final-endpoint-alert-verification.png)

*Figure 13: Final review of Ubuntu endpoint alerts during the testing window.*

## Final Testing Results

| Security Test | Expected Result | Actual Result | Status |
|---|---|---|---|
| Wazuh Services | Required services running | All four services active | Successful |
| Agent Connectivity | Endpoint connected | Agent 001 active | Successful |
| Failed SSH Login | Authentication failure alert | Rule 5760 detected | Successful |
| PAM Authentication | Authentication failure alert | Rule 5503 detected | Successful |
| Brute-Force Correlation | Rule 5763 match | Validated using synthetic logs | Successful (Simulation) |
| Network Reconnaissance | Scan-related alert | No matching alerts observed | Not Observed |

## Comparison with Previous Milestones

| Milestone | Key Result |
|---|---|
| Milestone 1 | Designed the lab architecture and isolated network. |
| Milestone 2 | Deployed Wazuh and enrolled the Ubuntu endpoint agent. |
| Milestone 3 | Generated controlled authentication failures and network reconnaissance activity. |
| Milestone 4 | Investigated authentication alerts and identified monitoring limitations. |
| Milestone 5 | Repeated security tests, validated rule correlation, and evaluated detection capabilities. |

## Key Findings

- Wazuh consistently detected failed SSH authentication attempts.
- A single failed SSH login produced both SSH and PAM authentication alerts.
- Reviewing the installed ruleset helped identify the appropriate brute-force correlation rule.
- Rule 5763 successfully matched repeated synthetic authentication failures in Logtest.
- Accurate log formatting is important for successful decoding and rule matching.
- UTC timestamps helped correlate activity across systems using different time zones.
- Network scan-related alerts were not observed during the reviewed testing window.

## What I Learned

This milestone helped me understand that security monitoring involves more than generating alerts. It also requires understanding how detection rules work, investigating the information contained in logs, and recognizing the limitations of the monitoring environment.

Using Wazuh Logtest gave me hands-on experience with log decoding, rule matching, and frequency-based correlation. I also learned the importance of distinguishing simulated rule validation from live attack detection.

Troubleshooting the disconnected endpoint agent reinforced the importance of checking connectivity, services, ports, and logs before making configuration changes.

The repeated network scan results helped me understand why a SOC benefits from multiple sources of security data instead of relying entirely on endpoint logs.

## Limitations

- Brute-force correlation was validated through synthetic logs rather than a live brute-force test.
- No network scan-related alerts were observed within the reviewed testing window.
- The current lab primarily relies on endpoint-based log collection.
- A dedicated network intrusion detection system was not deployed.
- Automated incident response was not configured.
- The exact cause of the initial agent disconnection was not conclusively identified.

## Future Improvements

If I continue developing this lab, I would like to:

- Integrate Suricata with Wazuh to improve network visibility.
- Conduct controlled live brute-force testing within the isolated lab.
- Develop custom Wazuh detection rules.
- Configure and evaluate Wazuh active response.
- Explore automated incident response while minimizing false positives and unintended blocking.

## Skills Demonstrated

- SIEM monitoring and alert investigation
- Linux system administration
- Network troubleshooting
- Security event correlation
- SSH authentication log analysis
- Detection rule analysis
- Wazuh Logtest
- MITRE ATT&CK mapping
- Network reconnaissance
- Technical documentation
- Security monitoring evaluation

## Project Conclusion

Throughout this project, I designed, deployed, tested, and evaluated a functional Mini SOC using Wazuh.

The lab successfully demonstrated endpoint monitoring, authentication failure detection, security alert investigation, and simulated brute-force correlation.

The project also helped me identify limitations in endpoint-based monitoring and understand how additional security tools could improve detection coverage.

Completing all five milestones gave me practical experience with SIEM technology and a better understanding of how security monitoring and investigation work in a SOC environment.

## References

- [Wazuh Documentation](https://documentation.wazuh.com/)
- [Wazuh Ruleset Documentation](https://documentation.wazuh.com/current/user-manual/ruleset/index.html)
- [Wazuh – Testing Your Rules](https://documentation.wazuh.com/current/user-manual/ruleset/testing.html)
- [MITRE ATT&CK – Brute Force (T1110)](https://attack.mitre.org/techniques/T1110/)

---

[Back to Main Project README](../README.md)

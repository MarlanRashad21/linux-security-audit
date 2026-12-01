# Linux Security Auditing & Host Assessment

## Project Overview

This project demonstrates a Linux host security assessment within a controlled virtual lab environment. The objective was to identify exposed network services, evaluate firewall configurations, enumerate running services, and analyze authentication activity to identify potential security risks.

## Lab Environment

- **Hypervisor:** Oracle VirtualBox
- **Target Machine:** Ubuntu Linux (192.168.56.103)
- **Testing Machine:** Kali Linux (192.168.56.101)
- **Network Configuration:** Host-only adapter
- **Tools:** Linux CLI, ss, UFW, systemctl, journalctl, grep

## 1. Listening Port Enumeration

Enumerated listening TCP and UDP ports and identified their associated processes using the following command:

![Listening Ports](09-linux-listening-ports.png)

`sudo ss -tulnp`

**Findings:**

- SSH was listening on TCP port 22 across IPv4 and IPv6 interfaces.
- Local DNS services were listening on port 53.
- CUPS printing services were listening on local port 631.
- Avahi was using UDP port 5353 for multicast DNS.

This assessment provided visibility into the host's network attack surface and associated processes.

## 2. Firewall Configuration Assessment

Reviewed the host firewall configuration using:

![UFW Firewall Status](10-ufw-firewall-status.png)

`sudo ufw status verbose`

**Findings:**

- UFW was inactive.
- Host-based firewall protection through UFW was not enabled.
- Unnecessary network exposure could present additional security risks.

**Recommendation:** Enable UFW with appropriate inbound access rules while maintaining authorized SSH connectivity.

## 3. Running Service Enumeration

Enumerated active system services using systemctl to identify background processes and potentially unnecessary services.

![Running Linux Services](11-linux-running-services.png)

**Services identified:**

- OpenSSH Server
- Avahi mDNS/DNS-SD
- CUPS Printing Service
- GNOME Remote Desktop
- System Logging Service
- Network Manager

Reviewed the running services to identify potential attack surface reduction opportunities.

**Recommendation:** Evaluate service requirements and disable unnecessary services where appropriate.

## 4. Authentication Log Correlation

Analyzed successful and failed SSH authentication events using:

![SSH Authentication Log Analysis](12-ssh-authentication-log-analysis.png)

`sudo journalctl -u ssh | grep -Ei "accepted|failed password"`

**Findings:**

- Two successful SSH authentications were identified.
- Three failed authentication attempts were identified.
- All five events originated from 192.168.56.101.
- Failed authentication attempts occurred within a 15-second window.

Correlated source IP addresses, timestamps, usernames, and authentication outcomes to identify simulated suspicious login activity.

## 5. Security Recommendations

- Enable and properly configure the host-based firewall.
- Restrict SSH access to authorized systems.
- Review and disable unnecessary running services.
- Implement SSH key-based authentication.
- Monitor repeated authentication failures.
- Maintain current operating system and security updates.

## Skills Demonstrated

- Linux Security Auditing
- Host-Based Security Assessment
- Network Attack Surface Analysis
- Firewall Configuration Review
- Service and Process Enumeration
- Authentication Log Correlation
- Security Risk Identification
- Remediation Recommendations

## Conclusion

This project demonstrated a systematic approach to Linux host security auditing. By examining listening ports, firewall configurations, running services, and authentication logs, potential security risks were identified and remediation recommendations were documented.

All testing was performed within an authorized, controlled virtual lab environment.

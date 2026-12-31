
# SSH Attack Detection and Prevention Lab

## Project Overview

This guided cybersecurity home lab demonstrates the detection, analysis, and prevention of repeated SSH authentication failures using Linux authentication logs, Fail2Ban, and the Uncomplicated Firewall (UFW).

The project simulates unauthorized login attempts within a controlled virtual environment, identifies suspicious authentication activity, implements automated IP banning, and verifies that legitimate SSH access is restored after the ban expires.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization Platform | VMware Workstation Pro |
| Testing Machine | Kali Linux |
| Target Machine | Ubuntu 26.04.1 LTS |
| Kali Host-Only IP | 192.168.161.130 |
| Ubuntu Host-Only IP | 192.168.161.129 |
| Network | VMware Host-Only Network |
| Remote Access Protocol | SSH |
| SSH Port | TCP 22 |
| Firewall | UFW |
| Intrusion Prevention | Fail2Ban |
| Log Management | systemd Journal |

## Tools and Technologies

- Kali Linux
- Ubuntu Linux
- VMware Workstation Pro
- OpenSSH
- Fail2Ban
- UFW
- journalctl
- systemctl
- nftables
- Linux command-line utilities

## Project Objectives

- Verify connectivity between virtual machines.
- Establish a legitimate SSH authentication baseline.
- Simulate repeated failed SSH authentication attempts.
- Identify successful and failed authentication events.
- Install and configure Fail2Ban.
- Implement an automated IP banning policy.
- Verify that suspicious connections are blocked.
- Confirm automatic unbanning and restored legitimate access.
- Verify that existing firewall protections remain active.

## Lab Architecture

    Kali Linux
    192.168.161.130
            |
            | VMware Host-Only Network
            | SSH / TCP 22
            |
    Ubuntu Linux
    192.168.161.129
            |
            +-- OpenSSH
            +-- UFW Firewall
            +-- Authentication Logs
            +-- Fail2Ban
            +-- Automated IP Blocking

---

## Phase 1 — Lab Environment Verification

### Screenshot 01 — Kali Linux Network Configuration

Verified Kali Linux network interfaces and identified the host-only IP address.

Command:

    ip a

<img width="1645" height="872" alt="01-Kali-Network-Configuration" src="https://github.com/user-attachments/assets/fd9041c5-bce5-44eb-9593-10ae310ce523" />


### Screenshot 02 — Ubuntu Network Configuration

Verified Ubuntu network interfaces and confirmed that both virtual machines were connected to the same host-only subnet.

Command:

    ip a

<img width="1643" height="875" alt="02-Ubuntu-Network-Configuration" src="https://github.com/user-attachments/assets/d6590eff-1757-4f31-a5bd-f64a26e4d639" />


### Screenshot 03 — Network Connectivity Test

Verified communication between Kali Linux and Ubuntu.

Command:

    ping -c 4 192.168.161.129

Results confirmed four successful responses with zero packet loss.

<img width="1641" height="873" alt="03-Network-Connectivity-Test" src="https://github.com/user-attachments/assets/8fb20dc9-07bd-42d1-a7a6-c7b9a41cdf1d" />


### Screenshot 04 — SSH and Firewall Baseline

Verified that OpenSSH was listening on TCP port 22 and that UFW restricted incoming SSH connections to the Kali host-only IP address.

Commands:

    sudo systemctl status ssh.socket --no-pager
    sudo ss -tuln | grep ':22'
    sudo ufw status verbose

<img width="1643" height="873" alt="04-SSH-and-Firewall-Baseline" src="https://github.com/user-attachments/assets/51aa37c3-79db-472d-85b0-888f6e39bf2e" />


---

## Phase 2 — SSH Authentication Baseline

### Screenshot 05 — Successful SSH Authentication

Established a legitimate SSH connection from Kali Linux to Ubuntu.

Commands:

    ssh mazin@192.168.161.129
    hostname
    whoami

The successful connection established a baseline for normal authentication behavior.

<img width="1642" height="875" alt="05-Successful-SSH-Authentication" src="https://github.com/user-attachments/assets/9e78c6b3-aaa2-45d2-8281-9377f14933c0" />


### Screenshot 06 — Successful Authentication Log Analysis

Examined Ubuntu's SSH service logs to identify the successful authentication event.

Command:

    sudo journalctl -u ssh.service --since "15 minutes ago" --no-pager

The logs recorded the accepted password, username, source IP address, and session establishment.

<img width="1643" height="872" alt="06-Successful-SSH-Authentication-Logs" src="https://github.com/user-attachments/assets/f1adaaab-3f8c-47d3-89d8-9389f3055b7f" />


---

## Phase 3 — Failed Authentication Simulation and Detection

### Screenshot 07 — Failed SSH Authentication Attempts

Simulated suspicious authentication activity by intentionally entering an incorrect password three times against the authorized Ubuntu virtual machine.

Command:

    ssh mazin@192.168.161.129

The SSH server rejected the incorrect credentials.

<img width="1643" height="875" alt="07-Failed-SSH-Authentication-Attempts" src="https://github.com/user-attachments/assets/ad6b316e-6d81-490b-9b26-25456f9ad752" />


### Screenshot 08 — Failed Authentication Log Analysis

Filtered SSH authentication logs to identify failed password attempts.

Command:

    sudo journalctl -u ssh.service --since "15 minutes ago" --no-pager | grep "Failed password"

Three failed authentication events were identified from the Kali host-only IP address.

<img width="1643" height="873" alt="08-Failed-SSH-Authentication-Logs" src="https://github.com/user-attachments/assets/61e62445-fba5-4c5d-b20f-edae20bc8073" />


### Screenshot 09 — Authentication Event Correlation

Compared successful and failed authentication events within the same log output.

Command:

    sudo journalctl -u ssh.service --since today --no-pager | grep -E "Accepted password|Failed password"

This demonstrated how authentication events can be correlated using timestamps, usernames, and source IP addresses.

<img width="1642" height="873" alt="09-SSH-Authentication-Log-Comparison" src="https://github.com/user-attachments/assets/b22ac370-84d9-4be7-bfb2-1544383a7b1e" />


---

## Phase 4 — Fail2Ban Installation and Configuration

### Screenshot 10 — Fail2Ban Installation

Updated Ubuntu's package repository information and installed Fail2Ban.

Commands:

    sudo apt update
    sudo apt install fail2ban -y

Fail2Ban monitors authentication failures and can automatically block offending IP addresses.

<img width="1641" height="876" alt="10-Fail2Ban-Installation" src="https://github.com/user-attachments/assets/2febf784-a727-4b79-a725-52867f16a5f7" />


### Screenshot 11 — Fail2Ban Service Verification

Enabled Fail2Ban and verified that its service and SSH monitoring jail were operational.

Commands:

    sudo systemctl enable --now fail2ban
    sudo systemctl status fail2ban --no-pager
    sudo fail2ban-client status

<img width="1642" height="873" alt="11-Fail2Ban-Service-and-Jail-Status" src="https://github.com/user-attachments/assets/eaf5555d-cc5b-40af-be26-f0c63808e115" />


### Screenshot 12 — Default SSH Protection Settings

Examined the default Fail2Ban SSH jail configuration.

Commands:

    sudo fail2ban-client status sshd
    sudo fail2ban-client get sshd maxretry
    sudo fail2ban-client get sshd findtime
    sudo fail2ban-client get sshd bantime

| Setting | Default Value |
|---|---|
| Maximum Retries | 5 |
| Detection Window | 600 seconds |
| Ban Duration | 600 seconds |

<img width="1645" height="872" alt="12-Fail2Ban-Default-SSH-Jail-Configuration" src="https://github.com/user-attachments/assets/ac1d0abe-41d9-4d55-8433-0ecbfef4a969" />


### Screenshot 13 — Custom SSH Protection Policy

Created a custom Fail2Ban SSH jail configuration.

Command:

    sudo nano /etc/fail2ban/jail.d/sshd.local

Configuration:

    [sshd]
    enabled = true
    port = ssh
    backend = systemd
    maxretry = 3
    findtime = 300
    bantime = 120

| Setting | Custom Value |
|---|---|
| Maximum Retries | 3 |
| Detection Window | 5 minutes |
| Ban Duration | 2 minutes |
| Log Backend | systemd |

The shorter ban duration was selected specifically for controlled laboratory testing.

<img width="1642" height="872" alt="13-Fail2Ban-Custom-SSH-Jail-Configuration" src="https://github.com/user-attachments/assets/e340bdd2-ea03-4957-b236-9feef4a8d10c" />


### Screenshot 14 — Custom Configuration Validation

Validated the configuration, restarted Fail2Ban, and verified that the custom SSH protection settings were applied.

Commands:

    sudo fail2ban-client -t
    sudo systemctl restart fail2ban
    sudo fail2ban-client status sshd
    sudo fail2ban-client get sshd maxretry
    sudo fail2ban-client get sshd findtime
    sudo fail2ban-client get sshd bantime

The configuration test completed successfully.

<img width="1642" height="871" alt="14-Fail2Ban-Configuration-Validation" src="https://github.com/user-attachments/assets/7249360e-e368-4361-913a-7da713c05c71" />


---

## Phase 5 — Automated Detection and Prevention

### Screenshot 15 — Automatic IP Ban Verification

Generated three additional failed SSH authentication attempts from Kali Linux to trigger the custom Fail2Ban policy.

Verified the resulting ban using:

    sudo fail2ban-client status sshd

Results:

- Total failed attempts: 3
- Currently banned IPs: 1
- Banned IP address: 192.168.161.130

<img width="1643" height="873" alt="15-Fail2Ban-Automatic-IP-Ban" src="https://github.com/user-attachments/assets/ca42ea5d-6cc8-4190-8e63-42cb8872e158" />


### Screenshot 16 — Blocked SSH Connection Verification

Attempted another SSH connection while the Kali IP address was banned.

Command:

    ssh -o ConnectTimeout=10 mazin@192.168.161.129

The connection was refused, demonstrating that the temporary IP ban prevented additional SSH connections.

<img width="1645" height="875" alt="16-SSH-Connection-Blocked-by-Fail2Ban" src="https://github.com/user-attachments/assets/93ddd79c-1394-4f14-83e0-1be01529a9bb" />


### Screenshot 17 — Fail2Ban Security Event Log Analysis

Examined Fail2Ban's security logs.

Command:

    sudo tail -n 30 /var/log/fail2ban.log

The logs recorded:

- Detection of repeated authentication failures.
- Identification of the source IP address.
- Automatic IP banning.
- Automatic IP unbanning.

Observed ban timeline:

| Event | Time |
|---|---|
| Automatic Ban | 00:39:15 |
| Automatic Unban | 00:41:15 |
| Ban Duration | 120 seconds |

<img width="1645" height="872" alt="17-Fail2Ban-Detection-Ban-and-Unban-Logs" src="https://github.com/user-attachments/assets/81ba8f30-1964-4dc5-9a21-74436ceefa55" />


---

## Phase 6 — Recovery and Final Security Verification

### Screenshot 18 — Automatic Unban Verification

Verified that Fail2Ban automatically removed the Kali IP address after the configured ban duration expired.

Command:

    sudo fail2ban-client status sshd

Results:

- Currently banned IPs: 0
- Total historical bans: 1
- Banned IP list: Empty

<img width="1642" height="875" alt="18-Fail2Ban-Automatic-Unban-Verification" src="https://github.com/user-attachments/assets/aba7ac5d-a583-4894-8009-86510e9ef1ea" />


### Screenshot 19 — SSH Access Restored After Unban

Verified that legitimate SSH access was restored after the temporary ban expired.

Commands:

    ssh -o ConnectTimeout=10 mazin@192.168.161.129
    hostname
    whoami

Authentication succeeded without disabling Fail2Ban or modifying the existing firewall policy.

<img width="1645" height="872" alt="19-SSH-Access-Restored-After-Unban" src="https://github.com/user-attachments/assets/0930613d-e012-498b-8e9c-f33850e30c26" />


### Screenshot 20 — Final Security and Authentication Verification

Performed final verification of the intrusion prevention service, firewall configuration, and SSH authentication logs.

Commands:

    sudo systemctl is-active fail2ban
    sudo fail2ban-client status sshd
    sudo ufw status verbose
    sudo journalctl -u ssh.service --since today --no-pager | grep -E "Accepted password|Failed password"

<img width="1645" height="873" alt="20-Final-Security-and-Authentication-Verification" src="https://github.com/user-attachments/assets/10b9d73e-7016-4374-a2bb-7db25d4dd962" />


---

## Final Project Results

| Security Verification | Result |
|---|---|
| Network Connectivity | Successful |
| Legitimate SSH Authentication | Successful |
| Failed Authentication Detection | Successful |
| Authentication Log Analysis | Successful |
| Fail2Ban Installation | Successful |
| Custom Security Policy | Applied |
| Automatic IP Banning | Successful |
| Blocked SSH Connection | Verified |
| Automatic IP Unbanning | Successful |
| Legitimate Access Recovery | Successful |
| UFW Firewall | Active |
| Fail2Ban Service | Active |

## Authentication and Prevention Statistics

| Metric | Observed Result |
|---|---|
| Successful SSH Logins During Testing | 2 |
| Failed SSH Attempts During Testing | 6 |
| Fail2Ban Failures Since Restart | 3 |
| Automatic IP Bans | 1 |
| Currently Banned IPs | 0 |
| Configured Ban Duration | 120 seconds |

The authentication logs recorded six failed password attempts across both testing phases. Fail2Ban recorded three failures following its configuration restart.

## Security Concepts Practiced

- SSH authentication
- Authentication failure detection
- Brute-force attack mitigation
- Linux system log analysis
- Security event correlation
- Host-based intrusion prevention
- Automated IP blocking
- Firewall access control
- Defense in depth
- Security policy configuration
- Incident detection and response
- Security control validation

## MITRE ATT&CK Mapping

| Technique | Description |
|---|---|
| T1110 | Brute Force |
| T1110.001 | Password Guessing |

The controlled authentication failure simulation illustrates behavior associated with password guessing. No real credentials were compromised.

## Defense-in-Depth Approach

The lab combined multiple security controls:

1. Network isolation through VMware host-only networking.
2. Restricted incoming SSH access through UFW.
3. Password authentication through OpenSSH.
4. Authentication monitoring through systemd logs.
5. Automated detection and temporary IP blocking through Fail2Ban.

These controls demonstrate how multiple defensive mechanisms can work together to reduce unauthorized access attempts.

## Limitations

- Testing was performed against a single authorized virtual machine.
- Failed authentication attempts were generated manually.
- The temporary ban duration was designed for laboratory testing.
- No distributed brute-force attacks were simulated.
- Fail2Ban does not replace strong passwords, SSH key authentication, or additional security controls.
- This project was completed as a guided learning exercise.

## Future Improvements

- Implement SSH public-key authentication.
- Disable password-based SSH authentication.
- Implement additional SSH hardening measures.
- Forward authentication logs to a centralized SIEM.
- Develop security alerts for suspicious authentication activity.
- Practice incident investigation and reporting.

## Conclusion

This guided laboratory project demonstrated how repeated SSH authentication failures can be identified through Linux logs and mitigated using Fail2Ban.

The configured security policy successfully detected repeated failed authentication attempts, temporarily blocked the source IP address, automatically removed the ban, and restored legitimate SSH access while maintaining the existing firewall configuration.

The project provides practical exposure to foundational defensive cybersecurity, authentication monitoring, automated intrusion prevention, and security control validation.

## Ethical Disclaimer

All testing was conducted exclusively within personally controlled virtual machines in an isolated laboratory environment for educational purposes.

## Author

Mazin Hassan

Cybersecurity Student  
University of South Florida

Part of the Cybersecurity HomeLab Portfolio.

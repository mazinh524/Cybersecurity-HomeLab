
# Nmap, Firewall, and Log Analysis Lab

## Project Overview

This hands-on cybersecurity home lab demonstrates network reconnaissance, port scanning, firewall configuration, restricted SSH access, and security log analysis using Kali Linux and Ubuntu in VMware Workstation.

The objective was to understand how network services can be discovered, how firewall rules reduce network exposure, and how authentication and firewall logs can be used to investigate security events.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | VMware Workstation Pro |
| Scanning Machine | Kali Linux |
| Target Machine | Ubuntu Linux |
| Network | NAT and Host-only |
| Kali Host-only IP | 192.168.161.130 |
| Ubuntu Host-only IP | 192.168.161.129 |
| Kali NAT IP | 192.168.186.128 |
| Ubuntu NAT IP | 192.168.186.129 |

All testing was conducted within my own controlled virtual lab environment.

## Tools Used

- Nmap
- Uncomplicated Firewall (UFW)
- OpenSSH
- Linux Terminal
- systemctl
- journalctl
- grep
- ss
- VMware Workstation Pro

## Project Objectives

- Perform network reconnaissance and host discovery.
- Identify TCP and UDP port states.
- Perform service detection and OS fingerprinting.
- Configure and enable a Linux firewall.
- Compare network exposure before and after firewall implementation.
- Restrict SSH access by source IP address and network interface.
- Verify permitted and blocked connections.
- Investigate successful and failed authentication events.
- Analyze firewall logs.

---

## 1. Kali Linux Network Configuration

Verified the network interfaces and IP addresses assigned to Kali Linux.

```bash
ip a
```

<img width="1643" height="872" alt="01-Kali-Network-Configuration" src="https://github.com/user-attachments/assets/31cb5555-3809-4310-a353-ba31d48a68eb" />

## 2. Ubuntu Network Configuration

Verified the Ubuntu network interfaces and IP addresses.

```bash
ip a
```

<img width="1642" height="872" alt="02-Ubuntu-Network-Configuration" src="https://github.com/user-attachments/assets/cb605401-d2e2-4d8a-a47f-b0e2d2d9a0b7" />

## 3. Network Connectivity Testing

Verified connectivity between Kali Linux and Ubuntu over the host-only network.

```bash
ping -c 4 192.168.161.129
```

<img width="1643" height="872" alt="03-Kali-to-Ubuntu-Connectivity-Test" src="https://github.com/user-attachments/assets/5bd46536-b677-4ee3-bddd-83d9d4b3f7a0" />

## 4. Nmap Host Discovery

Performed host discovery to identify reachable systems within the lab network.

<img width="1643" height="873" alt="04-Nmap-Host-Discovery" src="https://github.com/user-attachments/assets/5225c380-941c-463a-8e1b-2cc5dea11e15" />

## 5. TCP SYN Scanning

Performed a TCP SYN scan to identify exposed TCP ports.

```bash
sudo nmap -sS 192.168.161.129
```

The SYN scan identifies port states by analyzing responses to TCP SYN packets.

<img width="1635" height="872" alt="05-Nmap-TCP-SYN-Scan" src="https://github.com/user-attachments/assets/db255eb1-df80-4460-8ce0-ddf4cc3b37d8" />

## 6. UDP Port Scanning

Performed UDP scanning to investigate UDP port states.

UDP scanning differs from TCP scanning because UDP does not establish connections through a three-way handshake.

<img width="1642" height="873" alt="06-Nmap-UDP-Port-Scan" src="https://github.com/user-attachments/assets/a607323d-36c9-4f16-b154-504b07540917" />

## 7. Service and Version Detection

Used Nmap service detection to investigate services running on discovered ports.

The -sV option attempts to identify service names and software versions.

<img width="1642" height="873" alt="07-Nmap-Service-and-Version-Detection" src="https://github.com/user-attachments/assets/ab56c541-05de-4592-ab66-af8b4e8ac983" />

## 8. Operating System Fingerprinting

Used Nmap operating system detection to investigate characteristics of the target system.

The -O option attempts to identify an operating system based on network responses. Results are estimates and may not always be accurate.

<img width="1642" height="872" alt="08-Nmap-OS-Fingerprinting" src="https://github.com/user-attachments/assets/7fae066d-aa9e-41c1-b0d9-fd9ae13cb776" />

---

## 9. Initial Firewall Status

Checked the initial UFW configuration on Ubuntu.

```bash
sudo ufw status verbose
```

The firewall was initially inactive.

<img width="1643" height="873" alt="09-UFW-Initial-Firewall-Status" src="https://github.com/user-attachments/assets/06b8971d-4513-4183-911d-484776412dc6" />

## 10. Configuring Default Firewall Policies

Configured the firewall to deny incoming connections by default while allowing outgoing connections.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

This configuration reduces unnecessary inbound network exposure.

<img width="1643" height="872" alt="10-UFW-Default-Firewall-Policies" src="https://github.com/user-attachments/assets/501a4938-1ea6-4539-a7cb-bcc23b3d8ac7" />

## 11. Enabling the Firewall

Enabled UFW and verified its configuration.

```bash
sudo ufw enable
sudo ufw status verbose
```

The firewall became active and was enabled at system startup.

<img width="1642" height="873" alt="11-UFW-Firewall-Enabled" src="https://github.com/user-attachments/assets/5e5e5cb5-6ace-4175-802a-3a7bc968bd02" />

## 12. TCP Scanning After Firewall Implementation

Repeated the TCP SYN scan from Kali Linux.

```bash
sudo nmap -sS 192.168.161.129
```

Results showed that all 1,000 scanned TCP ports were filtered.

This demonstrated the effect of the default inbound firewall policy on network visibility.

<img width="1643" height="873" alt="12-Nmap-TCP-Scan-After-Firewall" src="https://github.com/user-attachments/assets/31347fa1-73ba-43d5-a684-52af663d3b00" />

## 13. SSH Socket and Listening Port Verification

Investigated the SSH service and its listening socket.

```bash
sudo systemctl status ssh.service --no-pager
sudo systemctl status ssh.socket --no-pager
sudo ss -tulnp | grep ':22'
```

Although the SSH service was inactive at the time of inspection, the SSH socket remained active and listening on TCP port 22.

This demonstrated the difference between a running service and socket-based service activation.

<img width="1642" height="872" alt="13-SSH-Socket-and-Listening-Port-Verification" src="https://github.com/user-attachments/assets/3d231608-6df5-48a0-a45e-826bae03f050" />

## 14. Restricted SSH Firewall Rule

Created a firewall rule permitting SSH connections only from the Kali host-only IP address through the Ubuntu host-only interface.

```bash
sudo ufw allow in on ens37 from 192.168.161.130 to any port 22 proto tcp
sudo ufw status numbered
```

The rule restricts SSH access based on the source IP address, destination port, protocol, and incoming network interface.

<img width="1642" height="872" alt="14-UFW-Restricted-SSH-Allow-Rule" src="https://github.com/user-attachments/assets/69f4223e-5141-4e1c-b6af-6cbb9198c525" />

## 15. Nmap Scan After Restricted SSH Rule

Repeated the TCP SYN scan to verify the effect of the new firewall rule.

```bash
sudo nmap -sS 192.168.161.129
```

Results:

- TCP port 22: Open
- Remaining 999 scanned TCP ports: Filtered

<img width="1642" height="873" alt="15-Nmap-Scan-After-Restricted-SSH-Rule" src="https://github.com/user-attachments/assets/b67516ed-dd92-4e09-9ba1-da849efc33bf" />

## 16. Successful Authorized SSH Connection

Tested SSH connectivity from the permitted Kali host-only IP address.

```bash
ssh mazin@192.168.161.129
hostname
whoami
```

Successfully authenticated and verified the remote hostname and username.

<img width="1643" height="872" alt="16-Successful-SSH-Connection-After-Firewall" src="https://github.com/user-attachments/assets/c8fc0ec8-f8d1-48d3-9024-e31acbc34b38" />

## 17. Blocked SSH Connection

Attempted an SSH connection through the NAT network, which was not permitted by the restricted firewall rule.

```bash
ssh -b 192.168.186.128 -o ConnectTimeout=10 mazin@192.168.186.129
```

The connection timed out because the firewall blocked the incoming SSH traffic.

<img width="1643" height="876" alt="17-Unauthorized-SSH-Connection-Blocked" src="https://github.com/user-attachments/assets/fe77e9a9-796d-4a94-8aa6-f151c09ba72e" />

---

## 18. Firewall Log Analysis

Investigated blocked SSH traffic using Linux kernel logs.

```bash
sudo journalctl -k --since "15 minutes ago" | grep "UFW BLOCK" | grep "DPT=22" | tail -n 10
```

The logs confirmed that the firewall blocked TCP connection attempts arriving through the NAT interface.

Key log fields:

| Field | Meaning |
|---|---|
| UFW BLOCK | Firewall blocked the packet |
| IN | Incoming network interface |
| SRC | Source IP address |
| DST | Destination IP address |
| PROTO | Network protocol |
| SPT | Source port |
| DPT | Destination port |
| SYN | TCP connection initiation flag |

<img width="1643" height="872" alt="18-UFW-Blocked-SSH-Log-Analysis" src="https://github.com/user-attachments/assets/43b27926-9adf-480d-b52a-2998f78c4c7d" />

## 19. Successful SSH Authentication Log

Investigated successful SSH authentication events.

```bash
sudo journalctl -u ssh.service --since "30 minutes ago" --no-pager | grep "Accepted"
```

The logs confirmed successful password authentication from the permitted host-only IP address.

<img width="1643" height="872" alt="19-Successful-SSH-Authentication-Log" src="https://github.com/user-attachments/assets/fe074c21-9285-4e21-a784-0b6e57a1be58" />

## 20. Failed SSH Authentication

Intentionally entered an incorrect password during an SSH connection attempt.

```bash
ssh -o NumberOfPasswordPrompts=1 mazin@192.168.161.129
```

The SSH server rejected the authentication attempt and returned a permission denied message.

<img width="1645" height="875" alt="20-Failed-SSH-Authentication" src="https://github.com/user-attachments/assets/0192043e-e51b-43a3-9bd4-f3171c811545" />

## 21. Failed SSH Authentication Log

Investigated the failed authentication attempt on Ubuntu.

```bash
sudo journalctl -u ssh.service --since "15 minutes ago" --no-pager | grep "Failed password"
```

The log identified the attempted username, source IP address, source port, and timestamp.

<img width="1642" height="872" alt="21-Failed-SSH-Authentication-Log" src="https://github.com/user-attachments/assets/8349a235-132e-4070-aa45-fd84cdfb2274" />

## 22. Comparing Successful and Failed Authentication Events

Reviewed both successful and failed authentication events.

```bash
sudo journalctl -u ssh.service --since today --no-pager | grep -E "Accepted password|Failed password"
```

The results contained four successful authentication events and one intentionally generated failed authentication event.

This demonstrated how authentication logs can distinguish successful logins from unsuccessful attempts.

<img width="1646" height="872" alt="22-SSH-Authentication-Event-Correlation" src="https://github.com/user-attachments/assets/ddf014e4-441b-4ce2-8ac6-f6d5679cf550" />

## 23. Final Firewall Configuration

Verified the final firewall configuration.

```bash
sudo ufw status verbose
```
<img width="1643" height="873" alt="23-Final-UFW-Firewall-Configuration" src="https://github.com/user-attachments/assets/8c0c3ea2-6b7e-481f-8c2e-6f7be1982bcd" />

Final configuration:

- Firewall active
- Incoming connections denied by default
- Outgoing connections allowed by default
- Firewall logging enabled
- SSH permitted from 192.168.161.130 through ens37

---

## Results

| Security Test | Observed Result |
|---|---|
| Initial firewall status | Inactive |
| TCP scan after enabling UFW | 1,000 filtered ports |
| TCP scan after restricted SSH rule | Port 22 open, 999 filtered |
| Authorized SSH connection | Successful |
| SSH connection through NAT | Blocked |
| Correct SSH password | Authentication accepted |
| Incorrect SSH password | Authentication rejected |
| Firewall log investigation | Blocked packets identified |
| Authentication log investigation | Successful and failed events identified |

## Security Concepts Practiced

- Network reconnaissance
- TCP and UDP scanning
- Service enumeration
- Operating system fingerprinting
- Network attack surface reduction
- Host-based firewalls
- Network access control
- Least privilege
- SSH authentication
- Linux security monitoring
- Log filtering and analysis
- Security control validation

## Key Takeaways

This project helped me understand how network reconnaissance and defensive security controls work together.

By comparing Nmap results before and after firewall configuration, I observed how firewall policies affect network exposure. I also learned how to restrict access to a specific service while preserving authorized connectivity.

Analyzing firewall and SSH authentication logs provided practical experience identifying source IP addresses, destination ports, timestamps, blocked network traffic, and authentication outcomes.

## Author

Mazin Hassan

Cybersecurity Student | University of South Florida![Uploading 01-Kali-Network-Configuration.png…]()

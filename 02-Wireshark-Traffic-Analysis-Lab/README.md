
# Wireshark Network Traffic Analysis Lab

## Project Overview

This project builds upon my existing cybersecurity home lab using Kali Linux and Ubuntu in VMware Workstation. The objective was to develop practical network traffic analysis skills by capturing, filtering, and inspecting network packets using Wireshark.

The project also demonstrates the differences between encrypted and unencrypted network communications.

## Tools and Technologies

- Wireshark
- Kali Linux
- Ubuntu Linux
- VMware Workstation
- Linux Terminal
- Ping
- SSH
- nslookup
- cURL

## Lab Environment

| System | Host-Only IP | NAT IP |
|---|---|---|
| Kali Linux | 192.168.161.130 | 192.168.186.128 |
| Ubuntu | 192.168.161.129 | 192.168.186.129 |

The host-only network was used for internal communication between virtual machines, while the NAT network provided external internet connectivity.

## 1. Network Configuration and Connectivity

Identified the network interfaces and IP addresses of both virtual machines using the `ip addr` command.

Verified connectivity between Kali Linux and Ubuntu using ICMP ping requests, achieving 0% packet loss.

Screenshots: 01-03

## 2. ICMP Traffic Analysis

Captured and analyzed ICMP traffic generated between Kali Linux and Ubuntu.

- Identified ICMP Echo Requests (Type 8).
- Identified ICMP Echo Replies (Type 0).
- Examined source and destination IP addresses.
- Inspected sequence numbers and response times.

Wireshark display filter:

`icmp`

Screenshots: 04-06

## 3. ARP Traffic Analysis

Captured and examined Address Resolution Protocol traffic between the virtual machines.

- Identified ARP requests and replies.
- Examined source and destination MAC addresses.
- Observed how IPv4 addresses are associated with MAC addresses on a local network.

Wireshark display filter:

`arp`

Screenshots: 07-09

## 4. TCP Three-Way Handshake

Analyzed the TCP connection establishment process during an SSH connection from Kali Linux to Ubuntu.

Identified the three stages:

1. SYN
2. SYN-ACK
3. ACK

Examined TCP flags, sequence numbers, acknowledgment numbers, and destination port 22.

Wireshark display filter:

`tcp.port == 22`

Screenshot: 10

## 5. SSH Encrypted Traffic Analysis

Captured SSH communications between Kali Linux and Ubuntu.

- Identified SSH protocol version exchanges.
- Observed the key exchange process.
- Examined encrypted SSH packets.
- Observed that encrypted session contents were not readable directly from the captured packets.

Wireshark display filter:

`ssh`

Screenshot: 11

## 6. DNS Traffic Analysis

Generated DNS traffic using the `nslookup google.com` command.

- Identified DNS queries and responses.
- Examined IPv4 (A) and IPv6 (AAAA) records.
- Identified UDP port 53.
- Examined DNS transaction IDs and response details.

Wireshark display filter:

`dns`

Screenshots: 12-13

## 7. HTTP Traffic Analysis

Generated HTTP traffic using cURL to access example.com.

- Identified an HTTP GET request.
- Observed an HTTP 200 OK response.
- Examined HTTP headers and webpage content.
- Used Follow TCP Stream to reconstruct the plaintext conversation.

Wireshark display filter:

`http`

Screenshots: 14-15

## 8. HTTPS and TLS Traffic Analysis

Generated HTTPS traffic to examine encrypted web communications.

- Identified TLS 1.3 traffic.
- Observed Client Hello and Server Hello messages.
- Identified destination port 443.
- Examined encrypted application data.
- Used Follow TCP Stream to compare HTTPS traffic with plaintext HTTP traffic.

Wireshark display filter:

`tls`

Screenshots: 16-17

## 9. HTTP vs. HTTPS Comparison

| Feature | HTTP | HTTPS |
|---|---|---|
| Default Port | 80 | 443 |
| Encryption | No | Yes |
| Application Data | Readable plaintext | Encrypted |
| Confidentiality | Not provided | Provided through TLS |
| Wireshark Filter | http | tls |

This comparison demonstrates why encryption is important for protecting sensitive information transmitted over networks.

## Skills Developed

- Network traffic analysis
- Packet capture and inspection
- Wireshark display filtering
- Network protocol identification
- TCP/IP fundamentals
- DNS analysis
- Network troubleshooting
- Encrypted traffic analysis
- Linux command-line operations
- Technical documentation

## Project Evidence

This project includes 17 numbered screenshots documenting the lab configuration, packet captures, protocol analysis, and security observations.

## Conclusion

Through this project, I gained hands-on experience capturing and analyzing network traffic across multiple protocols. I strengthened my understanding of network communications, packet structures, connection establishment, DNS resolution, and the importance of encryption in cybersecurity.

## Author

Mazin Hassan

Cybersecurity Student | University of South Florida

## Disclaimer

This project was conducted for educational purposes using my personal virtual lab environment and standard public websites. Raw packet capture files are not publicly included to avoid exposing unnecessary network information.

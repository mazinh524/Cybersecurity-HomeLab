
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

<img width="1647" height="872" alt="03-Network-Connectivity-Test" src="https://github.com/user-attachments/assets/ae411821-8fb4-4126-bb94-e515286d429d" />
<img width="1614" height="842" alt="02-Ubuntu-Network-Configuration" src="https://github.com/user-attachments/assets/f25316c6-2e0b-4e2c-b8de-4703a147977b" />
<img width="1280" height="683" alt="01-Kali-Network-Configuration" src="https://github.com/user-attachments/assets/7ff989d3-f95f-413a-b164-c396de597d54" />

## 2. ICMP Traffic Analysis

Captured and analyzed ICMP traffic generated between Kali Linux and Ubuntu.

- Identified ICMP Echo Requests (Type 8).
- Identified ICMP Echo Replies (Type 0).
- Examined source and destination IP addresses.
- Inspected sequence numbers and response times.

Wireshark display filter:

`icmp`

<img width="1643" height="872" alt="06-ICMP-Echo-Reply" src="https://github.com/user-attachments/assets/414d4411-5cd2-4931-80e5-475caa1de463" />
<img width="1646" height="874" alt="05-ICMP-Echo-Request" src="https://github.com/user-attachments/assets/cda5f387-0a31-4ccf-8cd6-82c95a1ebc10" />
<img width="1644" height="878" alt="04-ICMP-Traffic-Capture" src="https://github.com/user-attachments/assets/b3241fed-d12b-4c31-9d3b-cb5a5b4119b0" />

## 3. ARP Traffic Analysis

Captured and examined Address Resolution Protocol traffic between the virtual machines.

- Identified ARP requests and replies.
- Examined source and destination MAC addresses.
- Observed how IPv4 addresses are associated with MAC addresses on a local network.

Wireshark display filter:

`arp`

<img width="1645" height="874" alt="09-ARP-Reply" src="https://github.com/user-attachments/assets/37475479-d38b-4066-a0b6-0845d7160837" />
<img width="1645" height="876" alt="08-ARP-Request" src="https://github.com/user-attachments/assets/42d30ac9-173d-49ca-ba15-4d48e7c77094" />
<img width="1646" height="876" alt="07-ARP-Traffic-Capture" src="https://github.com/user-attachments/assets/0fe68067-4f81-4799-ba1e-ec8bc2da65b8" />

## 4. TCP Three-Way Handshake

Analyzed the TCP connection establishment process during an SSH connection from Kali Linux to Ubuntu.

Identified the three stages:

1. SYN
2. SYN-ACK
3. ACK

Examined TCP flags, sequence numbers, acknowledgment numbers, and destination port 22.

Wireshark display filter:

`tcp.port == 22`

<img width="1643" height="877" alt="10-TCP-Three-Way-Handshake" src="https://github.com/user-attachments/assets/ebffc4a7-1da9-4a27-8ea4-8359228f64f8" />

## 5. SSH Encrypted Traffic Analysis

Captured SSH communications between Kali Linux and Ubuntu.

- Identified SSH protocol version exchanges.
- Observed the key exchange process.
- Examined encrypted SSH packets.
- Observed that encrypted session contents were not readable directly from the captured packets.

Wireshark display filter:

`ssh`

<img width="1644" height="871" alt="11-SSH-Encrypted-Traffic" src="https://github.com/user-attachments/assets/ebfe5ec2-3d9d-4712-9039-91cd78afd36b" />

## 6. DNS Traffic Analysis

Generated DNS traffic using the `nslookup google.com` command.

- Identified DNS queries and responses.
- Examined IPv4 (A) and IPv6 (AAAA) records.
- Identified UDP port 53.
- Examined DNS transaction IDs and response details.

Wireshark display filter:

`dns`

<img width="1644" height="875" alt="13-DNS-Response-Analysis" src="https://github.com/user-attachments/assets/c8d07f51-7e6a-4691-97ad-2dc4cd985915" />
<img width="1646" height="873" alt="12-DNS-Query-and-Resolution" src="https://github.com/user-attachments/assets/a141265c-6edf-42a0-8247-ccdd0c8ad737" />

## 7. HTTP Traffic Analysis

Generated HTTP traffic using cURL to access example.com.

- Identified an HTTP GET request.
- Observed an HTTP 200 OK response.
- Examined HTTP headers and webpage content.
- Used Follow TCP Stream to reconstruct the plaintext conversation.

Wireshark display filter:

`http`

<img width="1644" height="876" alt="15-HTTP-Plaintext-TCP-Stream" src="https://github.com/user-attachments/assets/451082a4-33bc-42fb-850e-9568a8127f01" />
<img width="1647" height="875" alt="14-HTTP-Request-and-Response" src="https://github.com/user-attachments/assets/1eb82863-b35d-499a-88ad-6e7bc3bc53aa" />

## 8. HTTPS and TLS Traffic Analysis

Generated HTTPS traffic to examine encrypted web communications.

- Identified TLS 1.3 traffic.
- Observed Client Hello and Server Hello messages.
- Identified destination port 443.
- Examined encrypted application data.
- Used Follow TCP Stream to compare HTTPS traffic with plaintext HTTP traffic.

Wireshark display filter:

`tls`

<img width="1642" height="875" alt="17-HTTPS-Encrypted-TCP-Stream" src="https://github.com/user-attachments/assets/cb947162-0cf2-4e42-b985-36412843a1f6" />
<img width="1644" height="877" alt="16-HTTPS-TLS-Handshake" src="https://github.com/user-attachments/assets/36f6129f-8751-4333-9c9a-64cb5b80ccd7" />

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

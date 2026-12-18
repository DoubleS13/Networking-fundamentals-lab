# Networking-fundamentals-lab
Start of my networking knowledge, recording all improvements and techniques learned. 
Week 1 Lab: How Networks Talk (IPv4, DHCP, DNS & Packet Analysis)

Date: December 18, 2026
Environment: Windows 11, Command Prompt, Wireshark (Npcap)

Summary of Concepts Covered

• Local Addressing & Layer 2/3: Verified how IPv4 addresses (192.168.1.246/24) identify devices logically while MAC addresses handle local hop-by-hop delivery via ARP (arp -a).
• Subnetting: Practiced identifying Network IDs, usable host ranges, and Broadcast addresses across /24 and /25 (255.255.255.128) subnets.
• Dynamic Onboarding (DHCP): Captured the live 4-step DORA handshake (Discover, Offer, Request, ACK) in Wireshark using ipconfig /release and ipconfig /renew.
• Transport & Ports: Isolated a live TCP 3-way handshake ([SYN], [SYN, ACK], [ACK]) over HTTPS (port 443) and compared connection-oriented TCP against connectionless UDP (DNS on port 53).

Break & Fix Case Study: Simulated DNS Resolution Outage


1. The Symptom

Web browsers failed to load any websites by domain name (e.g., bbc.co.uk), displaying connection/name-resolution errors despite the device remaining connected to the local Wi-Fi router (192.168.1.1).

2. Diagnostic Steps

To isolate whether the failure was caused by local network disconnection, internet routing, or DNS name resolution, I ran targeted command-line checks and packet captures:
1. Tested Raw IP Connectivity (ping 8.8.8.8):
	• Result: 4/4 packets succeeded with 0% loss.
	• Conclusion: Layer 2/3 local connectivity, Default Gateway routing, and ISP internet access were all working normally.
2. Tested Domain Name Resolution (nslookup bbc.co.uk):
	• Result: Request timed out (DNS request timed out).
	• Conclusion: The machine could reach external IP addresses directly, proving the issue was strictly isolated to translating domain names into IPs.
3. Inspected Interface Configuration (ipconfig /all) & Wireshark (dns filter):
	• Confirmed the active Wi-Fi adapter was statically pointed to an unreachable DNS server IP (192.0.2.1) and observed repeated unanswered outbound DNS queries on UDP port 53 in Wireshark.

3. Root Cause

The active network adapter's IPv4 DNS server assignment had been manually overridden to a non-routable documentation IP (192.0.2.1) instead of receiving a valid resolver from the router via DHCP.

4. Resolution & Verification

1. Reverted DNS server assignment in Windows 11 Network Properties back to Automatic (DHCP).
2. Cleared stale local resolver entries using ipconfig /flushdns.
3. Verified recovery by running nslookup bbc.co.uk (successfully returned authoritative IPv4/IPv6 records) and confirming normal browser page loads.

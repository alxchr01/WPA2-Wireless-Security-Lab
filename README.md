# WPA2 Wireless Security Lab

A practical wireless security lab demonstrating WPA2 network reconnaissance, four-way handshake capture, packet analysis, and offline password auditing in an authorized home network environment.

> **Scope:** All testing was performed against my own wireless network and devices. No third-party networks or devices were targeted.

## Objectives

- Understand the WPA2 authentication process
- Perform wireless network reconnaissance
- Capture and inspect a WPA2 four-way handshake
- Analyze 802.11 traffic using Wireshark
- Perform offline password auditing
- Evaluate the effect of password strength on WPA2 security
- Understand common wireless security risks and mitigations

## Lab Environment

- Kali Linux
- WPA2 wireless access point
- Wireless adapter supporting monitor mode
- Test client connected to the access point

## Tools

- Aircrack-ng
- Airmon-ng
- Airodump-ng
- Aireplay-ng
- Wireshark
- Crunch
- RockYou wordlist

## Methodology

The assessment followed the following process:

1. **Wireless Reconnaissance**
   - Enabled monitor mode on the wireless interface
   - Identified nearby wireless networks
   - Identified the target AP's BSSID, channel and ESSID

2. **Traffic Capture**
   - Monitored traffic associated with the test access point
   - Captured wireless authentication traffic

3. **Controlled Client Reconnection**
   - Performed a controlled deauthentication test against my own client device
   - Captured the WPA2 four-way handshake when the client reconnected

4. **Packet Analysis**
   - Inspected the captured traffic using Wireshark
   - Verified that the four-way handshake had been successfully captured

5. **Offline Password Auditing**
   - Tested the captured handshake against a dictionary wordlist
   - Experimented with generated password candidates
   - Evaluated how password complexity affects resistance to offline guessing

## Attack Flow

```text
Wireless Reconnaissance
        ↓
Target AP Identified
        ↓
Monitor Target Traffic
        ↓
Controlled Client Reconnection
        ↓
WPA2 4-Way Handshake Captured
        ↓
Handshake Verification
        ↓
Offline Password Audit
        ↓
Security Analysis

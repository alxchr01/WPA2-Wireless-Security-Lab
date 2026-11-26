# 01 - Lab Setup

## Objective

The objective of this lab was to create an authorized environment for testing the security of a WPA2-Personal wireless network.

All testing was performed against my own wireless network and devices. No third-party networks or devices were targeted.

## Environment

The lab consisted of:

- Kali Linux
- WPA2-Personal wireless access point
- Wireless network adapter supporting monitor mode
- Client device connected to the test network

## Tools

The following tools were used during the assessment:

- **Airmon-ng** - Manage wireless interfaces and enable monitor mode
- **Airodump-ng** - Wireless network discovery and packet capture
- **Aireplay-ng** - Controlled deauthentication testing
- **Aircrack-ng** - Offline WPA2 password auditing
- **Wireshark** - Packet inspection and handshake verification
- **Crunch** - Generate password candidates
- **RockYou** - Dictionary wordlist used for password auditing

## Wireless Interface Preparation

Before beginning wireless reconnaissance, processes that could interfere with monitor mode were stopped:

```bash
sudo airmon-ng check kill

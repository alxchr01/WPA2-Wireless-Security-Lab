# 05 - Findings and Mitigations

## Overview

The assessment examined the security of a WPA2-Personal wireless network by performing network reconnaissance, capturing a four-way handshake, analysing the captured traffic, and conducting offline password auditing.

The test demonstrated that an attacker within wireless range can capture the authentication exchange without obtaining the pre-shared key directly. Once captured, the handshake can be used for offline password testing.

## Findings

### 1. Wireless Network Information is Observable

Passive reconnaissance with Airodump-ng exposed information about nearby wireless networks, including:

- ESSID
- BSSID
- Operating channel
- Encryption protocol
- Authentication method
- Connected wireless clients

This information was sufficient to isolate the target access point for further testing.

### 2. WPA2 Handshakes Can Be Captured

The WPA2 four-way handshake was captured when a client authenticated with the access point.

The handshake does not transmit the Wi-Fi password. However, it provides sufficient cryptographic information to verify candidate passwords offline.

The captured exchange was inspected in Wireshark using EAPOL traffic.

### 3. Client Reconnection Can Be Triggered

A controlled deauthentication test demonstrated that a connected client could be temporarily disconnected, causing it to reconnect to the access point.

This allowed the authentication handshake to be captured without waiting for a client to reconnect naturally.

### 4. Password Testing Can Be Performed Offline

Once the handshake was captured, password candidates could be tested without further communication with the wireless network.

Two methods were evaluated:

- Dictionary-based password auditing using `rockyou.txt`
- Brute-force candidate generation using Crunch

The effectiveness of these attacks depends primarily on the strength of the pre-shared key.

### 5. Password Complexity Significantly Affects Attack Feasibility

Dictionary attacks are effective when passwords are based on common words, previously exposed passwords, or predictable patterns.

Brute-force attacks remove the dependency on a predefined wordlist but introduce a rapidly increasing computational cost.

For a character set containing `n` characters and a password of length `L`, the keyspace is:

```text
n^L
```

Increasing both password length and randomness therefore significantly increases the resources required for exhaustive password testing.

## Mitigations

### Strong Pre-Shared Keys

WPA2-Personal networks should use long, randomly generated passwords rather than dictionary words or predictable combinations.

A strong PSK significantly reduces the practicality of offline password attacks even if an attacker successfully captures a handshake.

### WPA3

Where supported by both the access point and client devices, WPA3 provides stronger protection against password-guessing attacks.

WPA3-Personal replaces the WPA2 PSK authentication mechanism with Simultaneous Authentication of Equals (SAE), which provides greater resistance to offline password attacks.

### Protected Management Frames

Protected Management Frames (PMF / IEEE 802.11w) provide protection for certain wireless management frames.

Where supported, PMF should be enabled to reduce exposure to attacks involving forged management frames such as deauthentication and disassociation frames.

### Router Security

The wireless access point should also be maintained by:

- Keeping firmware updated
- Disabling obsolete wireless security protocols
- Disabling WPS when it is not required
- Using WPA2-AES or WPA3 rather than legacy protocols
- Changing default administrative credentials

## Conclusion

The lab demonstrated the complete path from wireless reconnaissance to WPA2 handshake capture and offline password auditing.

The main security observation is that capturing a WPA2 handshake does not constitute immediate compromise of the network. The handshake provides a mechanism for verifying password guesses, meaning the feasibility of recovering the PSK depends heavily on password strength.

The assessment also demonstrated the importance of viewing wireless security as a combination of protocol configuration and credential strength. A correctly configured WPA2 network with a strong, unpredictable PSK provides substantially greater resistance to the password attacks tested in this lab.

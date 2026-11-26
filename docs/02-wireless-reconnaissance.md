# 02 - Wireless Reconnaissance

## Objective

The objective of this phase was to identify the test wireless network and collect the information required for targeted WPA2 traffic capture.

All reconnaissance was performed against my own wireless environment as part of the authorized security lab.

## Network Discovery

With the wireless adapter operating in monitor mode, nearby wireless networks were discovered using Airodump-ng:

```bash
sudo airodump-ng --band abg <wifi-interface-name>
```

Airodump-ng displays nearby access points and information about their configuration.

Relevant fields include:

- **BSSID** - MAC address of the wireless access point
- **CH** - Wireless channel used by the access point
- **PWR** - Observed signal strength
- **ENC** - Encryption protocol
- **CIPHER** - Encryption cipher
- **AUTH** - Authentication method
- **ESSID** - Wireless network name

## Target Identification

The access point belonging to my test network was identified from the scan.

The following information was recorded:

| Property | Description |
|---|---|
| ESSID | Name of the test wireless network |
| BSSID | MAC address of the test access point |
| Channel | Channel used by the access point |
| Security | WPA2 |
| Authentication | Pre-Shared Key (PSK) |

Actual network identifiers have been omitted from the public repository.

## Why the BSSID and Channel Matter

The **BSSID** uniquely identifies the access point being tested.

The **channel** identifies the radio channel on which the access point is operating.

These values allow the next stage of the assessment to focus packet capture specifically on the authorized test access point rather than monitoring all nearby wireless traffic.

## Targeted Monitoring

After identifying the test network, Airodump-ng can be restricted to the target BSSID and channel:

```bash
sudo airodump-ng -w <capture-name> -c <CH> --bssid <BSSID> <wifi-interface-name>
```

Where:

- `<capture-name>` specifies the output capture filename
- `<CH>` is the target access point's channel
- `<BSSID>` is the target access point's MAC address
- `<wifi-interface-name>` is the interface operating in monitor mode

This creates a capture file containing observed IEEE 802.11 traffic associated with the selected access point.

## Client Discovery

While monitoring the access point, Airodump-ng can also display client stations communicating with it.

This makes it possible to distinguish between:

- The wireless access point
- Connected client devices
- Traffic exchanged between them

Only client devices owned by me were used during subsequent testing.

## Information Collected

At the end of reconnaissance, the following information required for the next phase had been identified:

```text
Test Access Point
       │
       ├── ESSID
       ├── BSSID
       ├── Channel
       ├── WPA2 / PSK
       │
       └── Authorized Test Client
```

## Security Considerations

Wireless reconnaissance is passive at this stage: the adapter observes wireless frames that are transmitted within range.

No authentication attempts or password attacks were performed during network discovery.

The BSSID, ESSID and MAC addresses used in the real assessment should be sanitized from screenshots before being published publicly.

## Result

The authorized WPA2 access point was successfully identified and isolated for targeted monitoring.

Its BSSID and operating channel provided the information necessary to capture authentication traffic during the next phase.

## Next Step

The next stage attempts to capture and verify the WPA2 four-way handshake generated when an authorized client connects to the test access point.

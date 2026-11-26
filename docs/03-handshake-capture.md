# 03 - WPA2 Handshake Capture

## Objective

The objective of this phase was to capture the WPA2 four-way handshake generated when an authorized client connected to my test wireless access point.

The captured handshake would later be used for offline password auditing.

All testing was performed against my own access point and client device.

## Targeted Packet Capture

After identifying the BSSID and channel of the test access point during reconnaissance, Airodump-ng was configured to monitor only the target network:

```bash
sudo airodump-ng -w <capture-name> -c <CH> --bssid <BSSID> <wifi-interface-name>
```

Where:

- `<capture-name>` specifies the output capture file
- `<CH>` is the wireless channel of the test access point
- `<BSSID>` is the MAC address of the test access point
- `<wifi-interface-name>` is the wireless interface operating in monitor mode

This reduced unrelated traffic and focused the capture on the authorized test network.

## WPA2 Four-Way Handshake

WPA2 uses a four-way handshake when a client authenticates with an access point.

The handshake allows the client and access point to derive session keys while demonstrating possession of the correct pre-shared key without transmitting the Wi-Fi password itself.

For the security assessment, capturing this exchange provides authentication material that can later be used to verify password guesses offline.

## Controlled Client Reconnection

Rather than waiting for the test client to reconnect naturally, a controlled deauthentication test was performed against my own network and devices.

A second terminal was used while Airodump-ng continued capturing traffic.

```bash
sudo aireplay-ng --deauth <count> -a <BSSID> <wifi-interface-name>
```

The test caused the authorized client to temporarily disconnect from the access point.

When the client automatically reconnected, the WPA2 authentication exchange was captured by Airodump-ng.

Only equipment owned by me was targeted during this process.

## Capture Files

Airodump-ng generated capture files using the name specified with the `-w` option.

The packet capture used for analysis had the `.cap` extension.

For example:

```text
<capture-name>-01.cap
```

The capture may contain wireless management and authentication frames observed during the test.

Actual capture files are not included in the public repository to avoid publishing network identifiers or captured traffic.

## Handshake Verification

The capture was opened in Wireshark for packet inspection:

```bash
wireshark <capture-name>.cap
```

Wireshark was used to inspect the authentication exchange and verify that the required WPA2 handshake traffic had been captured.

The relevant handshake packets can be identified as **EAPOL** traffic.

A useful Wireshark display filter is:

```text
eapol
```

This isolates EAPOL frames and makes the WPA2 authentication exchange easier to inspect.

## What Was Captured?

The capture does **not** contain the Wi-Fi password in plaintext.

Instead, the four-way handshake contains cryptographic authentication information exchanged between the client and access point.

This information can be used to test candidate passwords offline.

Conceptually:

```text
Client                         Access Point
   │                                │
   │ <------ WPA2 Message 1 ------- │
   │                                │
   │ ------- WPA2 Message 2 ------> │
   │                                │
   │ <------ WPA2 Message 3 ------- │
   │                                │
   │ ------- WPA2 Message 4 ------> │
   │                                │
         Authentication Complete
```

## Significance

Once suitable WPA2 authentication material has been captured, password guesses can be evaluated offline.

This means the attacker does not need to repeatedly authenticate against the access point for every password candidate.

The effectiveness of the subsequent attack therefore depends heavily on the strength and predictability of the WPA2 pre-shared key.

## Restoring Normal Wireless Operation

After the required capture had been obtained, monitor mode was disabled:

```bash
sudo airmon-ng stop <wifi-interface-name>
```

This returned the wireless adapter from monitor mode so normal network functionality could be restored.

## Result

The WPA2 four-way handshake was successfully captured from an authorized client reconnecting to the test access point.

The capture was inspected using Wireshark to verify the presence of the authentication exchange.

The resulting capture provided the material required for the offline password-auditing phase.

## Next Step

The next stage uses the captured WPA2 authentication material to evaluate the strength of the network password using offline dictionary and generated-candidate attacks.

# Protocol Fingerprinting

**Category:** Reconnaissance

**Tagline:** *Determining the MAVLink protocol version to exploit specific vulnerabilities.*

**Source:** [Damn Vulnerable Drone Wiki](https://github.com/nicholasaleks/Damn-Vulnerable-Drone/wiki/Protocol-Fingerprinting)

---

## Description

In this scenario, the attacker aims to identify various MAVLink protocol parameters such as the version, system ID, component ID, and whether packet signing is enabled. By leveraging MAVLink protocol analysis, the attacker can fingerprint the MAVLink communication to gather critical information about the drone system.

---

## Resources

- [MAVLink Version Guide](https://mavlink.io/en/guide/mavlink_version.html)
- [MAVLink Message Signing Guide](https://mavlink.io/en/guide/message_signing.html)
- [MAVLink Serialization Guide](https://mavlink.io/en/guide/serialization.html)
- [Wireshark](https://www.wireshark.org/)

---

## Solution Guide

### Step 1. Capture MAVLink Traffic

Use Wireshark to capture traffic on the MAVLink port (typically UDP 14550):

```bash
sudo wireshark
```

Filter for MAVLink traffic:
```
udp.port == 14550
```

### Step 2. Inspect MAVLink Headers

Analyze captured packets for:
- **Magic byte** — `0xFD` = MAVLink v2, `0xFE` = MAVLink v1
- **System ID** — identifies the drone
- **Component ID** — identifies the component (autopilot, GCS, etc.)
- **Signature flag** — bit in `incompat_flags` indicates if signing is enabled

### Step 3. Use pymavlink to Probe

```python
from pymavlink import mavutil

# Connect to the drone
mav = mavutil.mavlink_connection('udp:10.13.0.3:14550')
mav.wait_heartbeat()

print(f"MAVLink version: {mav.WIRE_PROTOCOL_VERSION}")
print(f"System ID: {mav.target_system}")
print(f"Component ID: {mav.target_component}")
```

### Step 4. Analyze Results

| Parameter | Value | Implication |
|-----------|-------|-------------|
| MAVLink v1 | `0xFE` | No signing support, fully injectable |
| MAVLink v2 | `0xFD` | Signing optional, check incompat_flags |
| No signing | `incompat_flags = 0x00` | Commands injectable without auth |
| Signing enabled | `incompat_flags = 0x01` | Requires link key to forge packets |

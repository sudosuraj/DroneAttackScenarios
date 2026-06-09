# Ground Control Station Discovery

**Category:** Reconnaissance

**Tagline:** *Locating ground control stations by detecting communication signals or network presence.*

**Source:** [Damn Vulnerable Drone Wiki](https://github.com/nicholasaleks/Damn-Vulnerable-Drone/wiki/Ground-Control-Station-Discovery)

---

## Description

The whole goal here is to witness both the source and destination for MAVLink telemetry and commands to determine the IP address for the ground control stations. You should be able to see commands and telemetry flowing between the companion computer and GCS IPs while the drone is flying around.

---

## Resources

- [Wireshark](https://www.wireshark.org/)

---

## Solution Guide (Non-WiFi Mode)

### Step 1. Ensure Docker Bridge Connection

Verify you are connected to the Docker bridge network:

```bash
ip addr show
```

You should have a bridge interface with an IP in the `10.13.0.0/24` range.

### Step 2. Host Discovery

Use Nmap to scan the Docker network range, excluding known IPs:

```bash
nmap -sn 10.13.0.0/24
```

### Step 3. Identify GCS with Wireshark

Capture packets and filter for MAVLink UDP traffic:

```
udp.port == 14550 || udp.port == 14551
```

Observe the source and destination IP addresses:
- **Drone/Companion computer:** e.g., `10.13.0.3`
- **GCS:** the other IP communicating on port `14550`

### Step 4. Confirm with pymavlink

```python
from pymavlink import mavutil

# Sniff on the network to find who's talking
connection = mavutil.mavlink_connection('udp:0.0.0.0:14550')
msg = connection.recv_match(blocking=True)
print(f"Source system: {connection.target_system}")
print(f"Source IP: {connection.address}")
```

### Expected Outcome

You should identify:
- The companion computer IP (usually `10.13.0.3`)
- The GCS IP (the system receiving telemetry and sending commands)
- The telemetry port (typically `14550`)

# Packet Sniffing

**Category:** Reconnaissance

**Tagline:** *Capturing MAVLink packets transmitted over the air to analyze drone communications.*

**Source:** [Damn Vulnerable Drone Wiki](https://github.com/nicholasaleks/Damn-Vulnerable-Drone/wiki/Packet-Sniffing)

---

## Description

MAVLink packet sniffing involves intercepting the MAVLink messages exchanged between UAVs (Unmanned Aerial Vehicles) and ground control stations or between UAVs in a network.

By analyzing the captured packets, you can gain insights into the drone's operational status, commands being sent or received, and how the system handles various data types.

---

## Resources

- [Wireshark](https://www.wireshark.org/)

---

## Solution Guide (Non-WiFi Mode)

### Step 1. Install Wireshark

We will be using Wireshark to analyze the real-time MAVLink traffic. This should already be installed with your Kali Linux distribution. If not, you can install it from:

https://www.wireshark.org/download.html

### Step 2. Install MAVLink on Kali

Install MAVLink following the official guide:

https://mavlink.io/en/getting_started/installation.html

```bash
sudo apt install python3 python3-pip
git clone https://github.com/mavlink/mavlink.git --recursive
cd mavlink
python3 -m venv mavenv
source mavenv/bin/activate
pip install -r pymavlink/requirements.txt
```

### Step 3. Build MAVLink Libraries

Generate the MAVLink WLua libraries:

```bash
python3 -m pymavlink.tools.mavgen --lang=WLua --wire-protocol=2.0 \
  --output=mavlink_2_common \
  message_definitions/v1.0/ardupilotmega.xml
```

### Step 4. Configure Wireshark

1. Copy the generated `.lua` file to your Wireshark plugins directory
2. Restart Wireshark
3. Apply the MAVLink dissector

### Step 5. Capture MAVLink Traffic

In Wireshark, filter for MAVLink traffic:
```
udp.port == 14550
```

Analyze message types such as:
- `HEARTBEAT` — drone system status
- `GLOBAL_POSITION_INT` — GPS coordinates
- `ATTITUDE` — pitch, roll, yaw
- `SYS_STATUS` — battery, sensor health
- `COMMAND_LONG` — commands sent to drone

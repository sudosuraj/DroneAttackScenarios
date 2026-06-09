# Damn Vulnerable Drone — Attack Scenarios Index

A complete collection of attack scenarios from the [Damn Vulnerable Drone](https://github.com/nicholasaleks/Damn-Vulnerable-Drone) wiki, organized for use with NotebookLM and security research.

<img width="1774" height="887" alt="main" src="https://github.com/user-attachments/assets/a19997fa-251b-4822-be51-65eb2046af96" />


---

## Reconnaissance

| # | Scenario | File |
|---|----------|------|
| 1 | Wifi Analysis & Cracking | [01-Wifi-Analysis-and-Cracking.md](./01-Wifi-Analysis-and-Cracking.md) |
| 6 | Protocol Fingerprinting | [06-Protocol-Fingerprinting.md](./06-Protocol-Fingerprinting.md) |
| 7 | Packet Sniffing | [07-Packet-Sniffing.md](./07-Packet-Sniffing.md) |
| 8 | Ground Control Station Discovery | [08-Ground-Control-Station-Discovery.md](./08-Ground-Control-Station-Discovery.md) |
| 23 | ROS 2 DDS Graph Enumeration | [23-ROS2-DDS-Graph-Enumeration.md](./23-ROS2-DDS-Graph-Enumeration.md) |

## Denial of Service

| # | Scenario | File |
|---|----------|------|
| 3 | Wifi Deauth Attack | [03-Wifi-Deauth-Attack.md](./03-Wifi-Deauth-Attack.md) |
| 11 | Flight Termination | [11-Flight-Termination.md](./11-Flight-Termination.md) |
| 12 | Geofencing Attack | [12-Geofencing-Attack.md](./12-Geofencing-Attack.md) |
| 13 | GPS Offset Glitching | [13-GPS-Offset-Glitching.md](./13-GPS-Offset-Glitching.md) |

## Injection

| # | Scenario | File |
|---|----------|------|
| 4 | Ground Control Station Spoofing (ARP) | [04-Ground-Control-Station-Spoofing.md](./04-Ground-Control-Station-Spoofing.md) |
| 9 | MAVLink Injection Attack | [09-MAVLink-Injection-Attack.md](./09-MAVLink-Injection-Attack.md) |
| 10 | Flight Mode Injection | [10-Flight-Mode-Injection.md](./10-Flight-Mode-Injection.md) |
| 14 | GPS Data Injection | [14-GPS-Data-Injection.md](./14-GPS-Data-Injection.md) |
| 15 | Waypoint Injection | [15-Waypoint-Injection.md](./15-Waypoint-Injection.md) |
| 16 | Return to Home Point Override | [16-Return-to-Home-Point-Override.md](./16-Return-to-Home-Point-Override.md) |
| 24 | ROS 2 Rogue Publisher Injection | [24-ROS2-Rogue-Publisher-Injection.md](./24-ROS2-Rogue-Publisher-Injection.md) |

## Protocol Tampering

| # | Scenario | File |
|---|----------|------|
| 2 | Attitude Spoofing | [02-Attitude-Spoofing.md](./02-Attitude-Spoofing.md) |
| 5 | GPS Spoofing | [05-GPS-Spoofing.md](./05-GPS-Spoofing.md) |
| 20 | Satellite Spoofing | [20-Satellite-Spoofing.md](./20-Satellite-Spoofing.md) |
| 21 | System Status Spoofing | [21-System-Status-Spoofing.md](./21-System-Status-Spoofing.md) |
| 22 | VFR HUD Spoofing | [22-VFR-HUD-Spoofing.md](./22-VFR-HUD-Spoofing.md) |

## Exfiltration

| # | Scenario | File |
|---|----------|------|
| 17 | Mission Extraction | [17-Mission-Extraction.md](./17-Mission-Extraction.md) |
| 18 | Parameter Extraction | [18-Parameter-Extraction.md](./18-Parameter-Extraction.md) |
| 19 | FTP Eavesdropping | [19-FTP-Eavesdropping.md](./19-FTP-Eavesdropping.md) |
| 25 | ROS 2 Topic Replay | [25-ROS2-Topic-Replay.md](./25-ROS2-Topic-Replay.md) |

## Case Studies & Research

| # | Scenario | File |
|---|----------|------|
| 26 | Parrot ANAFI Penetration Testing | [26-Parrot-ANAFI-Case-Study.md](./26-Parrot-ANAFI-Case-Study.md) |

---

## About This Collection

These scenarios are from the **Damn Vulnerable Drone** project — a deliberately vulnerable drone simulation designed for cybersecurity research and education. All scenarios target:

- **MAVLink protocol** vulnerabilities (unauthenticated command injection, telemetry spoofing)
- **WiFi security** weaknesses (WEP cracking, deauth attacks)
- **ROS 2 DDS** security gaps (unauthenticated topic publishing, full graph enumeration)
- **GPS/Sensor** spoofing (GNSS, attitude, system status)
- **Data exfiltration** (mission files, parameters, logs)

> ⚠️ **Disclaimer**: These scenarios are for authorized security testing and research only. Use only in controlled environments with explicit permission.

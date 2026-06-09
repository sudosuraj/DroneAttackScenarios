# Parrot ANAFI Penetration Testing Case Study

**Category:** Case Study / Academic Research

**Tagline:** *A threat modeling and penetration testing case study on the Parrot ANAFI commercial drone.*

**Source:** Extracted from "Hacking a Commercial Drone" by Tommie Höglund Gran and Erik Mickols (KTH Royal Institute of Technology, 2020)

---

## Description

This scenario details a black-box security evaluation of the Parrot ANAFI, demonstrating how to apply structured threat modeling (STRIDE and DREAD methodologies) and execute penetration tests against a commercial drone. While earlier Parrot drones (like the AR.Drone 2.0) were notoriously vulnerable to "SkyJack" attacks due to open Wi-Fi, the ANAFI employs WPA2 encryption and management frame protection.

This case study focuses on finding vulnerabilities in the drone's Wi-Fi communication, embedded web server, and file parsing mechanisms.

---

## Threat Modeling Overview

The researchers used **STRIDE** (Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege) to identify potential threats, and **DREAD** to calculate risk scores. 

Identified High/Medium Risk Threats:
1. Prevent user access (Deauthentication)
2. Intercept and sniff traffic (ARP Spoofing / MITM)
3. Upload and execute malicious software (Reverse Shell)
4. Internal access via vulnerable services (WebDAV hacking)

Key open ports discovered via Nmap:
- `80/tcp` - HTTP (Web server with REST API)
- `554/tcp` - RTSP (Real Time Streaming Protocol for video)
- `61/tcp` - FTP (Camera file access)
- `67/udp` - DHCP
- `44444/tcp` - Parrot ARSDK server

---

## Solution Guide & Tested Attacks

### Attack 1: Wi-Fi Deauthentication (Denial of Service)
The system communicates over WPA2 but is potentially vulnerable to deauthentication. 
- **Method:** The researchers used `airodump-ng` to find the MAC address and `aireplay-ng` to broadcast deauth frames.
- **Findings:** The drone implemented IEEE 802.11w-2009 (Management Frame Protection) for the controller, meaning the deauth packets were encrypted and largely ignored. However, the smartphone connection lacked this protection and could be continuously deauthenticated. 

### Attack 2: ARP Spoofing (MITM)
- **Method:** Using `Ettercap` and `Wireshark` to spoof ARP tables and intercept data between the smartphone and the drone.
- **Findings:** By forcing a reconnection (combining with the deauthentication attack), the researchers captured the Wi-Fi password being sent in cleartext from the drone to the smartphone. 

### Attack 3: Web Server & WebDAV Exploitation
- **Method:** Spidering the web server (192.168.42.1) using OWASP ZAP revealed hidden WebDAV collections (`/js/`, `/fonts/`, `/statics/`).
- **Findings:** Using `DAVTest` and `cadaver`, the researchers attempted to upload files using `PUT`. However, write operations required HTTP Digest authentication. Brute-forcing the credentials (`hydra` with `rockyou.txt`) failed, indicating strong default passwords.

### Attack 4: Malicious Software Upload via SD Card Parsing
- **Method:** The researchers discovered that media files stored on the SD card (`/DCIM/100MEDIA/`) were indexed by a SQLite database (`media.db`) and exposed via the web server (`/data/media/`).
- **Execution:** They crafted a PHP reverse shell using `msfvenom`, disguised it as a JPEG image, and injected the `FF D8 FF E0` JPEG magic bytes to bypass basic file validation. They manually inserted a spoofed record into `media.db` and uploaded the modified database to the SD card.
- **Findings:** Despite the payload successfully resting on the web server, the server refused to interpret the `.JPG` file as PHP. Any attempt to access or execute it simply returned the raw image bytes or a `400 BAD REQUEST`.

---

## Conclusion

The Parrot ANAFI demonstrated strong security awareness from the manufacturer. Vulnerabilities that plagued earlier models (like open APs) were mitigated using WPA2 and management frame protection. The embedded web server correctly restricted file execution, preventing remote code execution (RCE) via reverse shells. This case study serves as a strong baseline for testing commercial IoT drones.

# Wifi Analysis & Cracking

**Category:** Reconnaissance

**Tagline:** *Breaking WiFi security to gain unauthorized access to the drone network.*

**Source:** [Damn Vulnerable Drone Wiki](https://github.com/nicholasaleks/Damn-Vulnerable-Drone/wiki/Wifi-Analysis-%26-Cracking)

---

## Description

To penetrate and analyze the security of wireless networks by identifying vulnerabilities in Wi-Fi encryption and authentication mechanisms. This involves capturing network traffic to crack the network's password and gain unauthorized access to the network's data and devices connected to it.

Wi-Fi Analysis and Cracking entails the use of specialized software tools to monitor, capture, and analyze Wi-Fi network traffic. This scenario typically begins with the identification of available Wi-Fi networks and the gathering of information such as the network's SSID (Service Set Identifier), BSSID (Basic Service Set Identifier), and the type of encryption used (WPA, WPA2, WEP, etc.).

---

## Solution Guide

### Step 1. Start Airodump-ng

Capture Beacon frames using `wlan0mon` (which is already in monitor mode) to identify the target network:

> **Note:** Damn Vulnerable Drone is configured to use the [mac80211_hwsim](https://www.kernel.org/doc/html/next/networking/mac80211_hwsim/mac80211_hwsim.html) kernel module. This module creates virtual wireless interfaces that can be used to simulate a wireless network. The virtual wireless interface used in this scenario is `wlan0mon`. However, in real-world scenarios, you may need to use the appropriate wireless hardware interfaces capable of monitoring-mode.

```bash
sudo airodump-ng wlan0mon
```

You should see a network SSID called `Drone_Wifi`, using `WEP` encryption, running on channel number `6` and has a BSSID of `02:00:00:00:01:00`. Make a note of these parameters as they will be used in the next steps.

> **Note:** If your network card is not in monitor mode, you can use the following commands to enable it:

```bash
sudo ip link set wlan0 down
sudo iw wlan0 set type monitor
sudo ip link set wlan0 up
```

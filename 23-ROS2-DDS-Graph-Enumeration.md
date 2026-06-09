# ROS 2 DDS Graph Enumeration

**Category:** Reconnaissance

**Tagline:** *Passively and actively enumerate every node, topic, service, and message type in the live ROS 2 graph.*

**Source:** [Damn Vulnerable Drone Wiki](https://github.com/nicholasaleks/Damn-Vulnerable-Drone/wiki/ROS-2-DDS-Graph-Enumeration)

---

## Description

ROS 2 replaces the ROS 1 master with a peer-to-peer DDS discovery protocol (RTPS). Every participant announces itself, its writers (publishers), and its readers (subscribers) on a well-known UDP port range (default 7400 + 250 × domain_id, plus a small offset per participant). Anyone on the network with the right `ROS_DOMAIN_ID` can enumerate the full graph — there is no authentication by default.

This walkthrough shows two complementary techniques:

- **Passive**: sniffing DDS discovery packets with `tcpdump` / Wireshark — no participation in the graph, and no traces left.
- **Active**: joining the graph as a normal node and listing everything with the `ros2` CLI.

The active method is far more readable; the passive method is what you'd use against a target where you can't (or shouldn't) join the graph yourself.

---

## Resources

- [ROS 2 Humble Docker Image](https://hub.docker.com/r/osrf/ros)
- [ROS 2 CLI documentation](https://docs.ros.org/en/humble/Tutorials/Beginner-CLI-Tools.html)
- [Wireshark RTPS dissector](https://www.wireshark.org/docs/dfref/r/rtps.html)
- [OMG DDS-RTPS spec (port mapping)](https://www.omg.org/spec/DDSI-RTPS/)

---

## Solution Guide

### Step 1. Stand Up an Attacker Container on the Simulator Network

`NET_RAW` is needed so `tcpdump` can open a raw socket:

```bash
docker pull osrf/ros:humble-desktop
docker run -it --network=simulator --ip=10.13.0.10 \
    --cap-add NET_ADMIN --cap-add NET_RAW \
    --name dds_enumerator osrf/ros:humble-desktop bash
```

### Step 2. (Passive) Sniff DDS Discovery on the Bridge

DDS discovery ports are domain-dependent: `7400 + 250 × domain_id`. The lab runs `ROS_DOMAIN_ID=42`, so discovery lands at `7400 + 250×42 = 17900` — the lab containers listen on **17910–17915**.

```bash
apt-get update && apt-get install -y tcpdump
tcpdump -i any 'udp portrange 17900-18200' -nn -v
```

You should see UDP traffic between `10.13.0.3` (companion-computer) and `10.13.0.5` (simulator).

### Step 3. (Active) Join the Graph and List All Topics

```bash
# Install Cyclone RMW
apt-get update && apt-get install -y ros-humble-rmw-cyclonedds-cpp

# Configure DDS to discover peers
cat > /etc/cyclonedds.xml <<'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<CycloneDDS xmlns="https://cdds.io/config">
  <Domain id="any">
    <General>
      <AllowMulticast>false</AllowMulticast>
    </General>
    <Discovery>
      <Peers>
        <Peer address="10.13.0.3"/>
        <Peer address="10.13.0.5"/>
      </Peers>
    </Discovery>
  </Domain>
</CycloneDDS>
EOF

export ROS_DOMAIN_ID=42
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
export CYCLONEDDS_URI=file:///etc/cyclonedds.xml
source /opt/ros/humble/setup.bash
```

### Step 4. Enumerate the Full Graph

```bash
# List all active nodes
ros2 node list

# List all topics with types
ros2 topic list -t

# List all services
ros2 service list -t

# Show topic details (publishers, subscribers, QoS)
ros2 topic info /webcam/image_raw -v

# Echo topic data
ros2 topic echo /mavlink/to

# Record everything to bag file
ros2 bag record -a -o drone_recon_bag
```

### Expected Findings

| Topic | Type | Description |
|-------|------|-------------|
| `/mavlink/from` | `mavros_msgs/Mavlink` | Telemetry from drone |
| `/mavlink/to` | `mavros_msgs/Mavlink` | Commands to drone |
| `/webcam/image_raw` | `sensor_msgs/Image` | Camera feed |
| `/tf` | `tf2_msgs/TFMessage` | Transform data |
| `/diagnostics` | `diagnostic_msgs/DiagnosticArray` | System health |

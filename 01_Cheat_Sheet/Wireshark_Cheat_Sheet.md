# Wireshark Master Academy

## Wireshark Cheat Sheet

**Version:** 1.0

**Document Type:** Quick Reference Guide

**Language:** English

**Difficulty Level:** Beginner • Intermediate • Advanced

**Compatible With:** Wireshark 4.x+

---

### Description

This cheat sheet provides a concise reference to the most commonly used Wireshark display filters, capture filters, protocol analysis techniques, packet inspection methods, and best practices. It is designed for cybersecurity students, network engineers, penetration testers, SOC analysts, incident responders, digital forensics investigators, and security professionals who need a fast and reliable reference during packet analysis, network troubleshooting, security assessments, or while learning Wireshark.

---

**Master Academy**

Professional Cybersecurity Documentation Series

---

# 1. Basic Interface

The Wireshark interface provides a comprehensive environment for capturing, inspecting, and analyzing network traffic. Understanding each interface component is essential before performing packet analysis, troubleshooting network issues, or investigating cybersecurity incidents.

The following sections introduce the primary interface elements that form the foundation of every Wireshark analysis workflow.

---

## Main Interface Components

| Component | Description |
|-----------|-------------|
| Menu Bar | Provides access to all Wireshark features, preferences, and analysis tools. |
| Main Toolbar | Contains shortcuts for starting, stopping, and managing packet captures. |
| Display Filter Toolbar | Allows filtering captured packets without modifying the original capture. |
| Packet List Pane | Displays every captured packet in chronological order. |
| Packet Details Pane | Shows the decoded protocol hierarchy and packet fields. |
| Packet Bytes Pane | Displays the raw hexadecimal and ASCII representation of the selected packet. |
| Status Bar | Displays capture statistics, file information, and analysis status. |

---

## Interface Layout

```text
+---------------------------------------------------------------+
| Menu Bar                                                      |
+---------------------------------------------------------------+
| Main Toolbar                                                  |
+---------------------------------------------------------------+
| Display Filter Toolbar                                        |
+---------------------------------------------------------------+
| Packet List Pane                                              |
+---------------------------------------------------------------+
| Packet Details Pane                                           |
+---------------------------------------------------------------+
| Packet Bytes Pane                                             |
+---------------------------------------------------------------+
| Status Bar                                                    |
+---------------------------------------------------------------+
```

---

## Default Packet Columns

| Column | Description |
|---------|-------------|
| No. | Packet number within the capture. |
| Time | Timestamp indicating when the packet was captured. |
| Source | Source IP address or MAC address. |
| Destination | Destination IP address or MAC address. |
| Protocol | Protocol identified by Wireshark. |
| Length | Packet size in bytes. |
| Info | Human-readable summary of the packet contents. |

---

## Common Navigation Actions

| Action | Description |
|---------|-------------|
| Select Packet | View protocol details and raw packet bytes. |
| Expand Protocol | Display individual protocol fields. |
| Collapse Protocol | Hide protocol fields. |
| Apply Display Filter | Display only packets matching specific criteria. |
| Clear Display Filter | Return to the complete packet list. |
| Follow Stream | View an entire communication session. |

---

## Analysis Workflow

```text
Open or Capture Traffic
          │
          ▼
Select a Packet
          │
          ▼
Inspect Protocol Layers
          │
          ▼
Analyze Individual Fields
          │
          ▼
Review Raw Packet Bytes
          │
          ▼
Continue Investigation
```

---

## Best Practices

- Become familiar with each interface pane before analyzing protocols.
- Use the Packet Details pane to understand protocol encapsulation.
- Apply display filters instead of manually browsing large captures.
- Customize visible columns according to your analysis workflow.
- Maximize the Packet Details pane when studying unfamiliar protocols.

---

## Notes

- The Packet List pane provides only a summary of captured packets.
- Protocol decoding is performed automatically by Wireshark.
- The Packet Bytes pane always displays the original captured data.
- Efficient navigation of the interface significantly improves packet analysis speed and accuracy.

---

# 2. Packet Capture

Packet capture is the process of collecting network traffic as it travels across a network interface. Wireshark captures packets in real time, allowing analysts to observe communication between devices, troubleshoot network problems, investigate security incidents, and analyze protocol behavior.

Before any packet analysis can begin, traffic must first be captured from the appropriate network interface.

---

## Common Capture Actions

| Action | Description |
|---------|-------------|
| Select Interface | Choose the network interface to monitor. |
| Start Capture | Begin capturing network traffic. |
| Stop Capture | Stop the current packet capture. |
| Restart Capture | Stop and immediately begin a new capture session. |
| Open Capture File | Open an existing PCAP or PCAPNG file. |
| Save Capture | Save captured packets for later analysis. |

---

## Capture Toolbar

| Button | Function |
|--------|----------|
| Start | Begin packet capture. |
| Stop | Stop packet capture. |
| Restart | Restart the capture session. |
| Options | Configure capture settings. |
| Open | Open an existing capture file. |
| Save | Save the current capture. |

---

## Supported Capture File Formats

| Format | Description |
|--------|-------------|
| PCAP | Traditional packet capture format supported by many tools. |
| PCAPNG | Modern packet capture format supporting additional metadata. |

---

## Typical Capture Workflow

```text
Select Network Interface
           │
           ▼
Configure Capture Options
           │
           ▼
Start Packet Capture
           │
           ▼
Generate Network Traffic
           │
           ▼
Stop Capture
           │
           ▼
Analyze Captured Packets
```

---

## Capture Options

| Option | Description |
|--------|-------------|
| Promiscuous Mode | Capture packets regardless of destination MAC address. |
| Monitor Mode | Capture wireless management and control frames (supported adapters only). |
| Capture Filter | Capture only packets matching specific criteria. |
| Multiple Interfaces | Capture traffic from more than one interface simultaneously. |
| Name Resolution | Resolve IP addresses into hostnames during capture. |

---

## Common Capture Scenarios

| Scenario | Recommended Interface |
|----------|----------------------|
| Web Browsing | Ethernet or Wi-Fi |
| Local Network Analysis | Ethernet |
| Wireless Analysis | Wireless Adapter (Monitor Mode if supported) |
| Virtual Machine Analysis | Virtual Network Adapter |
| Server Monitoring | Active Network Interface |

---

## Best Practices

- Select the correct network interface before starting a capture.
- Use capture filters to reduce unnecessary traffic.
- Keep capture sessions as short as possible when troubleshooting.
- Save original capture files before modifying or filtering them.
- Record the purpose and timestamp of important captures.

---

## Notes

- Wireshark captures only traffic visible to the selected interface.
- Large captures may consume significant disk space and memory.
- Administrator or root privileges may be required for live packet capture.
- PCAPNG is the default capture format in modern versions of Wireshark.

---

# 3. Packet Structure

Every captured packet consists of multiple protocol layers, each containing specific information required for network communication. Wireshark automatically decodes these layers, allowing analysts to inspect every field from the Data Link Layer to the Application Layer.

Understanding packet structure is essential for troubleshooting, protocol analysis, digital forensics, and cybersecurity investigations.

---

## Protocol Stack

| Layer | Common Protocols |
|-------|------------------|
| Application | HTTP, HTTPS, DNS, DHCP, FTP, SSH, SMTP |
| Transport | TCP, UDP |
| Internet | IPv4, IPv6, ICMP |
| Data Link | Ethernet, ARP, VLAN |
| Physical | Network Medium |

---

## Packet Components

| Component | Description |
|-----------|-------------|
| Frame | Complete packet captured from the network. |
| Ethernet Header | Contains source and destination MAC addresses. |
| Network Header | Contains source and destination IP addresses. |
| Transport Header | Contains TCP or UDP information. |
| Application Data | Contains the transmitted application data (payload). |

---

## Packet Hierarchy

```text
Frame
│
├── Ethernet II
│
├── Internet Protocol (IPv4 / IPv6)
│
├── TCP / UDP
│
└── Application Protocol
      ├── HTTP
      ├── DNS
      ├── DHCP
      ├── FTP
      └── TLS
```

---

## Packet Analysis Panes

| Pane | Purpose |
|------|---------|
| Packet List | Displays packet summaries. |
| Packet Details | Displays decoded protocol layers. |
| Packet Bytes | Displays hexadecimal and ASCII data. |

---

## Typical Packet Analysis Workflow

```text
Select Packet
      │
      ▼
Expand Protocol Layer
      │
      ▼
Inspect Header Fields
      │
      ▼
Analyze Payload
      │
      ▼
Identify Communication
```

---

## Example Packet

```text
Frame 25
└── Ethernet II
      └── IPv4
            └── TCP
                  └── HTTP GET
```

---

## Encapsulation Process

```text
Application Data
      │
      ▼
TCP Header Added
      │
      ▼
IP Header Added
      │
      ▼
Ethernet Header Added
      │
      ▼
Packet Sent
```

---

## Best Practices

- Analyze packets from the lowest layer upward.
- Verify MAC and IP addresses before inspecting application data.
- Expand only the protocol layers relevant to your investigation.
- Compare multiple packets to understand communication patterns.
- Follow complete conversations instead of analyzing isolated packets.

---

## Notes

- Every protocol layer adds its own header to the packet.
- Wireshark automatically decodes supported protocols.
- Some protocols may appear nested depending on the communication.
- Understanding packet encapsulation greatly improves protocol analysis skills.

---

# 4. Display Filters

Display Filters allow you to display only the packets that match specific criteria without modifying or deleting the original capture. They are one of Wireshark's most powerful features and are essential for efficiently analyzing large packet captures.

Unlike Capture Filters, Display Filters are applied after packets have already been captured.

---

## Common Display Filters

| Filter | Description |
|--------|-------------|
| `ip` | Display all IPv4 packets. |
| `ipv6` | Display all IPv6 packets. |
| `tcp` | Display all TCP packets. |
| `udp` | Display all UDP packets. |
| `icmp` | Display all ICMP packets. |
| `arp` | Display all ARP packets. |
| `dns` | Display all DNS packets. |
| `dhcp` | Display all DHCP packets. |
| `http` | Display all HTTP traffic. |
| `tls` | Display TLS/SSL traffic. |
| `ftp` | Display FTP traffic. |
| `ssh` | Display SSH traffic. |

---

## Filter by IP Address

| Filter | Description |
|--------|-------------|
| `ip.addr == 192.168.1.10` | Source or destination IP. |
| `ip.src == 192.168.1.10` | Source IP only. |
| `ip.dst == 192.168.1.10` | Destination IP only. |
| `ipv6.addr == 2001:db8::1` | IPv6 address. |

---

## Filter by Port

| Filter | Description |
|--------|-------------|
| `tcp.port == 80` | TCP port 80. |
| `udp.port == 53` | UDP port 53. |
| `tcp.srcport == 443` | Source TCP port. |
| `tcp.dstport == 443` | Destination TCP port. |

---

## Filter by Protocol

| Filter | Description |
|--------|-------------|
| `http` | HTTP protocol. |
| `dns` | DNS protocol. |
| `icmp` | ICMP protocol. |
| `arp` | ARP protocol. |
| `tls` | TLS protocol. |
| `ftp` | FTP protocol. |

---

## Comparison Operators

| Operator | Meaning |
|----------|---------|
| `==` | Equal |
| `!=` | Not Equal |
| `>` | Greater Than |
| `<` | Less Than |
| `>=` | Greater Than or Equal |
| `<=` | Less Than or Equal |

---

## Logical Operators

| Operator | Description |
|----------|-------------|
| `and` | Both conditions must be true. |
| `or` | At least one condition must be true. |
| `not` | Exclude matching packets. |

---

## Example Filters

```text
http

tcp.port == 80

ip.addr == 192.168.1.10

dns and ip.addr == 8.8.8.8

http and tcp.port == 80

tcp and not arp

icmp or dns

tcp.flags.syn == 1

tcp.flags.reset == 1

frame.len > 1000
```

---

## Display Filter Workflow

```text
Captured Packets
        │
        ▼
Apply Display Filter
        │
        ▼
Matching Packets
        │
        ▼
Analyze Results
```

---

## Color Indicators

| Color | Meaning |
|--------|---------|
| Green | Valid filter syntax. |
| Red | Invalid filter syntax. |
| Yellow | Warning or incomplete filter. |

---

## Best Practices

- Use Display Filters instead of manually scrolling through captures.
- Combine multiple conditions for precise analysis.
- Verify filter syntax before applying it.
- Save commonly used filters for future investigations.
- Keep filters simple whenever possible to improve readability.

---

## Notes

- Display Filters never modify the original capture file.
- Filters can be changed or removed at any time.
- Wireshark validates filter syntax automatically.
- Display Filters can be combined using logical operators for advanced packet analysis.

---

# 5. Capture Filters

Capture Filters determine which packets are recorded during a live packet capture. Unlike Display Filters, Capture Filters reduce the amount of captured traffic by filtering packets before they are saved.

Using Capture Filters improves performance, reduces storage requirements, and simplifies packet analysis by collecting only relevant network traffic.

---

## Common Capture Filters

| Filter | Description |
|--------|-------------|
| `host 192.168.1.10` | Capture traffic to or from a specific host. |
| `src host 192.168.1.10` | Capture packets from the specified source host. |
| `dst host 192.168.1.10` | Capture packets destined for the specified host. |
| `net 192.168.1.0/24` | Capture traffic from a network. |
| `port 80` | Capture packets on port 80. |
| `src port 443` | Capture packets from source port 443. |
| `dst port 53` | Capture packets destined for port 53. |

---

## Capture by Protocol

| Filter | Description |
|--------|-------------|
| `tcp` | Capture all TCP traffic. |
| `udp` | Capture all UDP traffic. |
| `icmp` | Capture all ICMP traffic. |
| `arp` | Capture all ARP traffic. |
| `ip` | Capture all IPv4 packets. |
| `ip6` | Capture all IPv6 packets. |

---

## Capture by Port

| Filter | Description |
|--------|-------------|
| `port 80` | HTTP traffic. |
| `port 443` | HTTPS traffic. |
| `port 53` | DNS traffic. |
| `port 22` | SSH traffic. |
| `port 21` | FTP traffic. |
| `port 25` | SMTP traffic. |

---

## Capture by Network

| Filter | Description |
|--------|-------------|
| `net 192.168.1.0/24` | Entire subnet. |
| `src net 10.0.0.0/8` | Source network only. |
| `dst net 172.16.0.0/16` | Destination network only. |

---

## Logical Operators

| Operator | Description |
|----------|-------------|
| `and` | Both conditions must match. |
| `or` | Either condition may match. |
| `not` | Exclude matching packets. |

---

## Example Capture Filters

```text
host 192.168.1.10

tcp

udp

icmp

arp

port 80

port 443

tcp and port 80

udp and port 53

host 192.168.1.10 and tcp

net 192.168.1.0/24

not arp

src host 10.0.0.5

dst port 22
```

---

## Capture Filter Workflow

```text
Incoming Network Traffic
            │
            ▼
Apply Capture Filter
            │
            ▼
Matching Packets Only
            │
            ▼
Save to Capture File
```

---

## Display Filters vs Capture Filters

| Feature | Display Filter | Capture Filter |
|---------|----------------|----------------|
| Applied Before Capture | ❌ | ✅ |
| Applied After Capture | ✅ | ❌ |
| Removes Existing Packets | ❌ | N/A |
| Improves Capture Performance | ❌ | ✅ |
| Uses Wireshark Syntax | ✅ | ❌ |
| Uses BPF Syntax | ❌ | ✅ |

---

## Best Practices

- Apply Capture Filters before starting packet capture.
- Capture only the traffic required for the investigation.
- Use protocol and port filters to reduce unnecessary traffic.
- Test filters before long capture sessions.
- Keep capture filters simple to avoid unexpected results.

---

## Notes

- Capture Filters cannot be modified after the capture has started.
- Capture Filters use Berkeley Packet Filter (BPF) syntax.
- Smaller capture files are easier to analyze and share.
- Capture Filters reduce CPU, memory, and storage usage during packet collection.

---

# 6. Ethernet Analysis

Ethernet is the most widely used Data Link Layer protocol in modern computer networks. Every Ethernet frame contains source and destination MAC addresses, frame information, and encapsulated upper-layer protocols such as IPv4, IPv6, or ARP.

Understanding Ethernet frames is the foundation for analyzing local network communication and identifying Layer 2 issues.

---

## Ethernet Frame Structure

| Field | Description |
|--------|-------------|
| Destination MAC | MAC address of the receiving device. |
| Source MAC | MAC address of the sending device. |
| EtherType | Identifies the encapsulated protocol. |
| Payload | Contains the encapsulated packet (IPv4, IPv6, ARP, etc.). |
| Frame Check Sequence (FCS) | Used for error detection (usually not captured). |

---

## Ethernet Frame Layout

```text
+----------------+----------------+-----------+----------------+------+
| Destination MAC| Source MAC     | EtherType | Payload        | FCS  |
+----------------+----------------+-----------+----------------+------+
```

---

## Common EtherType Values

| EtherType | Protocol |
|-----------|----------|
| `0x0800` | IPv4 |
| `0x0806` | ARP |
| `0x86DD` | IPv6 |
| `0x8100` | IEEE 802.1Q VLAN |
| `0x88CC` | LLDP |

---

## Common Ethernet Display Filters

| Filter | Description |
|--------|-------------|
| `eth` | Display all Ethernet frames. |
| `eth.addr == 00:11:22:33:44:55` | Source or destination MAC address. |
| `eth.src == 00:11:22:33:44:55` | Source MAC address. |
| `eth.dst == 00:11:22:33:44:55` | Destination MAC address. |
| `eth.type == 0x0800` | IPv4 frames. |
| `eth.type == 0x0806` | ARP frames. |
| `vlan` | VLAN tagged frames. |

---

## Common Ethernet Fields

| Field | Purpose |
|--------|---------|
| Source | Identifies the sender. |
| Destination | Identifies the receiver. |
| Type | Indicates the next protocol. |
| Payload Length | Size of encapsulated data. |

---

## Example Ethernet Frame

```text
Ethernet II
    Destination: 08:00:27:AA:BB:CC
    Source:      08:00:27:11:22:33
    Type: IPv4 (0x0800)
```

---

## Ethernet Analysis Workflow

```text
Select Ethernet Frame
          │
          ▼
Verify Source MAC
          │
          ▼
Verify Destination MAC
          │
          ▼
Check EtherType
          │
          ▼
Analyze Encapsulated Protocol
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Device Communication | Source and destination MAC addresses. |
| VLAN Troubleshooting | VLAN tags (802.1Q). |
| Broadcast Traffic | Broadcast destination MAC. |
| Unknown Devices | Source MAC vendor information. |
| Layer 2 Problems | Missing or unexpected Ethernet frames. |

---

## Best Practices

- Verify MAC addresses before analyzing higher-layer protocols.
- Check EtherType to identify the encapsulated protocol.
- Investigate unexpected broadcast traffic.
- Compare source and destination MAC addresses during communication analysis.
- Use Ethernet filters to isolate Layer 2 traffic.

---

## Notes

- Ethernet operates at the Data Link Layer (Layer 2) of the OSI model.
- Every Ethernet frame contains source and destination MAC addresses.
- Most local area network communication begins with Ethernet.
- Higher-layer protocols are encapsulated inside the Ethernet payload.

---

# 7. Address Resolution Protocol (ARP)

The Address Resolution Protocol (ARP) is responsible for mapping IPv4 addresses to MAC addresses within a local network. Before a device can send an Ethernet frame to another host on the same subnet, it must first determine the destination's MAC address using ARP.

ARP is one of the first protocols analysts examine when troubleshooting local connectivity issues or investigating suspicious network activity.

---

## ARP Packet Structure

| Field | Description |
|--------|-------------|
| Hardware Type | Type of physical network (usually Ethernet). |
| Protocol Type | Network protocol (typically IPv4). |
| Hardware Size | Length of the hardware (MAC) address. |
| Protocol Size | Length of the protocol (IP) address. |
| Opcode | ARP Request or ARP Reply. |
| Sender MAC Address | MAC address of the sender. |
| Sender IP Address | IPv4 address of the sender. |
| Target MAC Address | MAC address of the destination (unknown in requests). |
| Target IP Address | IPv4 address being queried. |

---

## ARP Communication Process

```text
Host A
   │
   │  ARP Request
   │  "Who has 192.168.1.20?"
   ▼
Broadcast Network
   │
   ▼
Host B
   │
   │  ARP Reply
   │  "192.168.1.20 is at 00:11:22:33:44:55"
   ▼
Host A updates ARP Cache
```

---

## Common ARP Display Filters

| Filter | Description |
|--------|-------------|
| `arp` | Display all ARP packets. |
| `arp.opcode == 1` | ARP Requests only. |
| `arp.opcode == 2` | ARP Replies only. |
| `arp.src.proto_ipv4 == 192.168.1.10` | Sender IP address. |
| `arp.dst.proto_ipv4 == 192.168.1.20` | Target IP address. |

---

## ARP Operation Codes

| Opcode | Meaning |
|---------|---------|
| 1 | ARP Request |
| 2 | ARP Reply |

---

## Example ARP Request

```text
Who has 192.168.1.20?
Tell 192.168.1.10
```

---

## Example ARP Reply

```text
192.168.1.20 is at
00:11:22:33:44:55
```

---

## ARP Analysis Workflow

```text
Locate ARP Packet
        │
        ▼
Determine Request or Reply
        │
        ▼
Verify Sender Information
        │
        ▼
Verify Target Information
        │
        ▼
Identify Communication
```

---

## Common ARP Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Device Discovery | ARP Requests on the network. |
| Connectivity Issues | Missing ARP Replies. |
| Duplicate IP Address | Multiple MAC addresses for one IP. |
| ARP Cache Problems | Repeated ARP Requests. |
| ARP Spoofing | Unexpected ARP Replies or changing MAC addresses. |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Frequent ARP Replies | ARP Spoofing or Poisoning |
| Duplicate MAC Addresses | Network Misconfiguration |
| Duplicate IP Addresses | IP Address Conflict |
| Continuous ARP Requests | Device Cannot Reach Target |
| Rapid MAC Address Changes | Potential Man-in-the-Middle Attack |

---

## Best Practices

- Verify both sender and target information.
- Compare ARP activity with Ethernet frames.
- Investigate unexpected MAC address changes.
- Monitor excessive ARP traffic.
- Validate ARP communications before analyzing higher-layer protocols.

---

## Notes

- ARP operates between the Data Link Layer and Network Layer.
- ARP is used only for IPv4 networks.
- IPv6 uses Neighbor Discovery Protocol (NDP) instead of ARP.
- ARP packets are normally broadcast requests followed by unicast replies.

---

# 8. Internet Protocol Version 4 (IPv4)

Internet Protocol Version 4 (IPv4) is the primary Network Layer protocol responsible for addressing and routing packets between devices across local and wide-area networks. Every IPv4 packet contains source and destination IP addresses along with routing information required to deliver the packet to its destination.

IPv4 analysis is fundamental for network troubleshooting, cybersecurity investigations, malware analysis, and protocol analysis.

---

## IPv4 Header Structure

| Field | Description |
|--------|-------------|
| Version | IP protocol version (IPv4). |
| Header Length (IHL) | Size of the IP header. |
| Type of Service (DSCP/ECN) | Traffic priority and quality of service information. |
| Total Length | Total size of the IP packet. |
| Identification | Used for fragmentation and reassembly. |
| Flags | Controls fragmentation behavior. |
| Fragment Offset | Position of a packet fragment. |
| Time To Live (TTL) | Maximum number of hops before the packet is discarded. |
| Protocol | Encapsulated upper-layer protocol (TCP, UDP, ICMP, etc.). |
| Header Checksum | Error detection for the IP header. |
| Source Address | Sender's IPv4 address. |
| Destination Address | Receiver's IPv4 address. |

---

## IPv4 Header Layout

```text
+------------------------------------------------------+
| Version | IHL | DSCP | ECN | Total Length            |
+------------------------------------------------------+
| Identification | Flags | Fragment Offset             |
+------------------------------------------------------+
| TTL | Protocol | Header Checksum                    |
+------------------------------------------------------+
| Source IP Address                                   |
+------------------------------------------------------+
| Destination IP Address                              |
+------------------------------------------------------+
| Payload                                              |
+------------------------------------------------------+
```

---

## Common IPv4 Display Filters

| Filter | Description |
|--------|-------------|
| `ip` | Display all IPv4 packets. |
| `ip.addr == 192.168.1.10` | Source or destination IP. |
| `ip.src == 192.168.1.10` | Source IP only. |
| `ip.dst == 192.168.1.20` | Destination IP only. |
| `ip.proto == 6` | TCP packets. |
| `ip.proto == 17` | UDP packets. |
| `ip.proto == 1` | ICMP packets. |
| `ip.ttl < 10` | Low TTL packets. |

---

## Common Protocol Numbers

| Protocol Number | Protocol |
|-----------------|----------|
| 1 | ICMP |
| 2 | IGMP |
| 6 | TCP |
| 17 | UDP |
| 47 | GRE |
| 50 | ESP |
| 51 | AH |
| 89 | OSPF |

---

## Example IPv4 Packet

```text
Internet Protocol Version 4

Source:      192.168.1.10

Destination: 8.8.8.8

Protocol:    TCP

TTL:         64
```

---

## IPv4 Analysis Workflow

```text
Locate IPv4 Packet
        │
        ▼
Verify Source Address
        │
        ▼
Verify Destination Address
        │
        ▼
Inspect TTL
        │
        ▼
Identify Upper-Layer Protocol
        │
        ▼
Continue Packet Analysis
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Routing Issues | Source and destination IP addresses. |
| Packet Loss | TTL values and fragmentation. |
| Network Scanning | Sequential destination IP addresses. |
| Malware Communication | External destination IPs. |
| Connectivity Problems | Missing replies or unreachable hosts. |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Sequential Destination IPs | Network Scanning |
| Extremely Low TTL | Routing Issues or Packet Manipulation |
| High Number of External Connections | Malware or Data Exfiltration |
| Repeated Fragmented Packets | Evasion Techniques or Network Problems |
| Unknown Public IP Addresses | Suspicious Communication |

---

## Best Practices

- Verify source and destination addresses first.
- Inspect TTL values for routing anomalies.
- Examine protocol numbers before moving to TCP or UDP analysis.
- Investigate fragmented packets carefully.
- Correlate IPv4 information with Ethernet and transport-layer data.

---

## Notes

- IPv4 operates at Layer 3 (Network Layer) of the OSI model.
- IPv4 addresses are 32 bits in length.
- Every routed packet contains an IPv4 header.
- Wireshark automatically decodes IPv4 header fields for analysis.

---

# 9. Internet Protocol Version 6 (IPv6)

Internet Protocol Version 6 (IPv6) is the successor to IPv4 and was developed to address IPv4 address exhaustion while providing improved routing efficiency, simplified packet headers, built-in support for IPsec, and a vastly larger address space.

Wireshark fully supports IPv6 packet analysis, allowing analysts to inspect IPv6 communications, Neighbor Discovery, routing protocols, and modern enterprise network traffic.

---

## IPv6 Header Structure

| Field | Description |
|--------|-------------|
| Version | IP protocol version (IPv6). |
| Traffic Class | Packet priority and Quality of Service information. |
| Flow Label | Identifies packets belonging to the same traffic flow. |
| Payload Length | Size of the payload excluding the IPv6 header. |
| Next Header | Specifies the encapsulated upper-layer protocol. |
| Hop Limit | Maximum number of hops before the packet is discarded. |
| Source Address | Sender's IPv6 address. |
| Destination Address | Receiver's IPv6 address. |

---

## IPv6 Header Layout

```text
+------------------------------------------------------+
| Version | Traffic Class | Flow Label                 |
+------------------------------------------------------+
| Payload Length | Next Header | Hop Limit             |
+------------------------------------------------------+
| Source IPv6 Address                                 |
+------------------------------------------------------+
| Destination IPv6 Address                            |
+------------------------------------------------------+
| Payload                                              |
+------------------------------------------------------+
```

---

## Common IPv6 Display Filters

| Filter | Description |
|--------|-------------|
| `ipv6` | Display all IPv6 packets. |
| `ipv6.addr == 2001:db8::1` | Source or destination IPv6 address. |
| `ipv6.src == 2001:db8::1` | Source IPv6 address. |
| `ipv6.dst == 2001:db8::2` | Destination IPv6 address. |
| `ipv6.hlim < 10` | Low Hop Limit packets. |
| `icmpv6` | Display ICMPv6 packets. |

---

## Common Next Header Values

| Value | Protocol |
|-------|----------|
| 6 | TCP |
| 17 | UDP |
| 58 | ICMPv6 |
| 43 | Routing Header |
| 44 | Fragment Header |
| 50 | ESP |
| 51 | AH |

---

## Example IPv6 Packet

```text
Internet Protocol Version 6

Source:
2001:db8::10

Destination:
2001:4860:4860::8888

Next Header:
TCP

Hop Limit:
64
```

---

## IPv6 Analysis Workflow

```text
Locate IPv6 Packet
         │
         ▼
Verify Source Address
         │
         ▼
Verify Destination Address
         │
         ▼
Inspect Hop Limit
         │
         ▼
Check Next Header
         │
         ▼
Continue Protocol Analysis
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| IPv6 Connectivity | Source and destination IPv6 addresses. |
| Routing Problems | Hop Limit values and routing headers. |
| ICMPv6 Issues | Neighbor Discovery and Router Advertisements. |
| Security Analysis | Unexpected external IPv6 communications. |
| Fragmentation | Fragment Extension Header. |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Numerous ICMPv6 Messages | Network Discovery or Misconfiguration |
| Frequent Neighbor Advertisements | Neighbor Discovery Issues |
| Unexpected External IPv6 Traffic | Malware or Unauthorized Communication |
| Abnormal Extension Headers | Packet Manipulation or Evasion |
| Large Numbers of Fragmented Packets | Fragmentation Attack or Network Problem |

---

## IPv4 vs IPv6

| Feature | IPv4 | IPv6 |
|---------|------|------|
| Address Length | 32-bit | 128-bit |
| Address Space | Limited | Extremely Large |
| Header Size | Variable | Fixed (40 Bytes) |
| Broadcast | Supported | Not Supported |
| Multicast | Supported | Supported |
| ARP | Yes | No (Uses NDP) |
| Fragmentation | Routers and Hosts | Sending Host Only |

---

## Best Practices

- Verify IPv6 addresses before examining upper-layer protocols.
- Inspect the Next Header field to identify encapsulated protocols.
- Analyze ICMPv6 traffic when troubleshooting IPv6 networks.
- Pay attention to Extension Headers during security investigations.
- Compare IPv4 and IPv6 traffic when analyzing dual-stack environments.

---

## Notes

- IPv6 operates at Layer 3 (Network Layer) of the OSI model.
- IPv6 addresses are 128 bits long.
- IPv6 replaces ARP with Neighbor Discovery Protocol (NDP).
- Most modern operating systems support IPv6 by default.
- Wireshark automatically decodes IPv6 Extension Headers and upper-layer protocols.

---

# 10. Transmission Control Protocol (TCP)

Transmission Control Protocol (TCP) is a connection-oriented Transport Layer protocol that provides reliable, ordered, and error-checked delivery of data between hosts. TCP is widely used by applications requiring guaranteed communication, including HTTP, HTTPS, SSH, FTP, SMTP, and many others.

Analyzing TCP traffic is one of the most important skills in network troubleshooting, penetration testing, malware analysis, and digital forensics.

---

## TCP Header Structure

| Field | Description |
|--------|-------------|
| Source Port | Port number of the sending application. |
| Destination Port | Port number of the receiving application. |
| Sequence Number | Identifies the position of data within the TCP stream. |
| Acknowledgment Number | Confirms received data from the remote host. |
| Header Length | Size of the TCP header. |
| Flags | Control bits that manage the TCP connection. |
| Window Size | Number of bytes the receiver is willing to accept. |
| Checksum | Error detection for the TCP segment. |
| Urgent Pointer | Indicates urgent data when URG flag is set. |
| Options | Additional TCP features such as MSS and Window Scaling. |

---

## TCP Header Layout

```text
+------------------------------------------------------+
| Source Port | Destination Port                      |
+------------------------------------------------------+
| Sequence Number                                     |
+------------------------------------------------------+
| Acknowledgment Number                               |
+------------------------------------------------------+
| Offset | Flags | Window Size                        |
+------------------------------------------------------+
| Checksum | Urgent Pointer                           |
+------------------------------------------------------+
| Options (Optional)                                  |
+------------------------------------------------------+
| Payload                                              |
+------------------------------------------------------+
```

---

## Common TCP Display Filters

| Filter | Description |
|--------|-------------|
| `tcp` | Display all TCP packets. |
| `tcp.port == 80` | Packets using TCP port 80. |
| `tcp.srcport == 443` | Source TCP port 443. |
| `tcp.dstport == 22` | Destination TCP port 22. |
| `tcp.len > 0` | TCP packets containing payload data. |
| `tcp.analysis.flags` | Display TCP analysis events. |

---

## TCP Flags

| Flag | Name | Description |
|------|------|-------------|
| SYN | Synchronize | Starts a TCP connection. |
| ACK | Acknowledgment | Confirms received data. |
| FIN | Finish | Gracefully closes a connection. |
| RST | Reset | Immediately terminates a connection. |
| PSH | Push | Delivers data immediately to the application. |
| URG | Urgent | Indicates urgent data. |
| ECE | ECN Echo | Used for Explicit Congestion Notification. |
| CWR | Congestion Window Reduced | Congestion control notification. |

---

## TCP Three-Way Handshake

```text
Client                    Server

SYN --------------------->

        <----------------- SYN, ACK

ACK --------------------->
```

---

## TCP Connection Termination

```text
Client                    Server

FIN --------------------->

        <----------------- ACK

        <----------------- FIN

ACK --------------------->
```

---

## Common TCP Analysis Filters

| Filter | Description |
|--------|-------------|
| `tcp.flags.syn == 1` | SYN packets. |
| `tcp.flags.fin == 1` | FIN packets. |
| `tcp.flags.reset == 1` | Reset packets. |
| `tcp.flags.push == 1` | PSH packets. |
| `tcp.analysis.retransmission` | Retransmitted packets. |
| `tcp.analysis.lost_segment` | Lost TCP segments. |
| `tcp.analysis.duplicate_ack` | Duplicate acknowledgments. |
| `tcp.analysis.out_of_order` | Out-of-order packets. |

---

## Example TCP Packet

```text
Transmission Control Protocol

Source Port:
443

Destination Port:
52134

Sequence Number:
1025

Acknowledgment Number:
2049

Flags:
SYN, ACK
```

---

## TCP Analysis Workflow

```text
Locate TCP Packet
        │
        ▼
Verify Source/Destination Ports
        │
        ▼
Inspect TCP Flags
        │
        ▼
Analyze Sequence Numbers
        │
        ▼
Review Acknowledgments
        │
        ▼
Inspect Payload
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Connection Establishment | Three-Way Handshake |
| Slow Network | Retransmissions and Window Size |
| Connection Reset | RST packets |
| File Transfer | Sequence and Acknowledgment Numbers |
| Web Traffic | HTTP/HTTPS over TCP |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Excessive SYN Packets | SYN Flood Attack |
| Numerous RST Packets | Connection Reset or Port Scanning |
| Frequent Retransmissions | Network Congestion or Packet Loss |
| Duplicate ACKs | Lost Packets |
| Out-of-Order Packets | Routing Issues or Network Instability |

---

## Best Practices

- Always verify the TCP handshake before analyzing application traffic.
- Examine TCP flags to understand connection state.
- Investigate retransmissions and duplicate acknowledgments.
- Use Follow TCP Stream to reconstruct complete conversations.
- Correlate TCP analysis with IP and Ethernet layers.

---

## Notes

- TCP operates at Layer 4 (Transport Layer) of the OSI model.
- TCP guarantees reliable and ordered delivery of data.
- Most web, email, file transfer, and remote administration protocols use TCP.
- Wireshark provides advanced TCP analysis to identify performance and connectivity issues.

---

# 11. User Datagram Protocol (UDP)

User Datagram Protocol (UDP) is a connectionless Transport Layer protocol that provides fast data transmission with minimal overhead. Unlike TCP, UDP does not establish a connection, guarantee packet delivery, or perform retransmissions.

UDP is commonly used for applications where speed is more important than reliability, such as DNS, DHCP, VoIP, streaming media, online gaming, and network management.

---

## UDP Header Structure

| Field | Description |
|--------|-------------|
| Source Port | Port number of the sending application. |
| Destination Port | Port number of the receiving application. |
| Length | Total length of the UDP header and payload. |
| Checksum | Error detection for the UDP datagram. |

---

## UDP Header Layout

```text
+---------------------------------------------+
| Source Port | Destination Port             |
+---------------------------------------------+
| Length      | Checksum                     |
+---------------------------------------------+
| Payload                                    |
+---------------------------------------------+
```

---

## Common UDP Display Filters

| Filter | Description |
|--------|-------------|
| `udp` | Display all UDP packets. |
| `udp.port == 53` | UDP port 53 (DNS). |
| `udp.port == 67` | DHCP Server traffic. |
| `udp.port == 68` | DHCP Client traffic. |
| `udp.port == 123` | NTP traffic. |
| `udp.port == 161` | SNMP traffic. |
| `udp.length > 100` | UDP packets larger than 100 bytes. |

---

## Common UDP Ports

| Port | Protocol |
|------|----------|
| 53 | DNS |
| 67 | DHCP Server |
| 68 | DHCP Client |
| 69 | TFTP |
| 123 | NTP |
| 161 | SNMP |
| 162 | SNMP Trap |
| 514 | Syslog |

---

## Example UDP Packet

```text
User Datagram Protocol

Source Port:
52781

Destination Port:
53

Length:
62

Checksum:
0x4af2
```

---

## UDP Communication

```text
Client
    │
    │ UDP Packet
    ▼
Server

(No Handshake)

(No Acknowledgment)

(No Retransmission)
```

---

## UDP Analysis Workflow

```text
Locate UDP Packet
        │
        ▼
Verify Source Port
        │
        ▼
Verify Destination Port
        │
        ▼
Inspect Payload Length
        │
        ▼
Identify Application Protocol
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| DNS Resolution | UDP port 53 |
| DHCP Communication | Ports 67 and 68 |
| Time Synchronization | UDP port 123 |
| Network Monitoring | SNMP packets |
| Streaming Traffic | Continuous UDP communication |

---

## UDP vs TCP

| Feature | TCP | UDP |
|---------|-----|-----|
| Connection-Oriented | Yes | No |
| Reliable Delivery | Yes | No |
| Packet Ordering | Yes | No |
| Retransmission | Yes | No |
| Speed | Moderate | High |
| Header Size | 20+ Bytes | 8 Bytes |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Large DNS Queries | DNS Tunneling |
| High UDP Traffic | UDP Flood Attack |
| Unexpected SNMP Traffic | Network Enumeration |
| Unknown High UDP Ports | Malware Communication |
| Continuous Broadcast Packets | Network Misconfiguration |

---

## Best Practices

- Verify both source and destination ports.
- Identify the application protocol using the destination port.
- Correlate UDP traffic with DNS, DHCP, or other upper-layer protocols.
- Investigate unusually large UDP payloads.
- Monitor excessive UDP traffic for potential denial-of-service attacks.

---

## Notes

- UDP operates at Layer 4 (Transport Layer) of the OSI model.
- UDP provides fast communication with minimal protocol overhead.
- UDP does not guarantee delivery, ordering, or error recovery.
- Many real-time applications rely on UDP for performance.
- Wireshark can automatically decode many application protocols running over UDP.

---

# 12. Internet Control Message Protocol (ICMP)

Internet Control Message Protocol (ICMP) is a Network Layer protocol used for diagnostics, error reporting, and network troubleshooting. Unlike TCP and UDP, ICMP does not transport application data. Instead, it provides status information about network connectivity and packet delivery.

ICMP is widely used by tools such as **ping** and **traceroute**, making it an essential protocol for network administrators and cybersecurity professionals.

---

## ICMP Message Structure

| Field | Description |
|--------|-------------|
| Type | Identifies the ICMP message type. |
| Code | Provides additional information about the message. |
| Checksum | Used for error detection. |
| Identifier | Matches requests with replies. |
| Sequence Number | Tracks request and response order. |
| Data | Additional payload information. |

---

## ICMP Packet Layout

```text
+--------------------------------------------+
| Type | Code | Checksum                    |
+--------------------------------------------+
| Identifier | Sequence Number              |
+--------------------------------------------+
| Data                                       |
+--------------------------------------------+
```

---

## Common ICMP Display Filters

| Filter | Description |
|--------|-------------|
| `icmp` | Display all ICMP packets. |
| `icmp.type == 0` | Echo Reply messages. |
| `icmp.type == 8` | Echo Request messages. |
| `icmp.type == 3` | Destination Unreachable. |
| `icmp.type == 11` | Time Exceeded. |
| `icmp.code == 0` | Specific ICMP code value. |

---

## Common ICMP Message Types

| Type | Name | Description |
|------|------|-------------|
| 0 | Echo Reply | Response to a Ping request. |
| 3 | Destination Unreachable | Destination cannot be reached. |
| 5 | Redirect | Suggests a better route. |
| 8 | Echo Request | Ping request. |
| 11 | Time Exceeded | TTL expired during routing. |
| 12 | Parameter Problem | Invalid packet header. |

---

## Ping Communication

```text
Host A
   │
   │ Echo Request
   ▼
Host B
   │
   │ Echo Reply
   ▼
Host A
```

---

## Traceroute Communication

```text
TTL = 1
Router 1 replies

TTL = 2
Router 2 replies

TTL = 3
Router 3 replies

...

Destination replies
```

---

## Example ICMP Packet

```text
Internet Control Message Protocol

Type:
8 (Echo Request)

Code:
0

Identifier:
0x1234

Sequence:
15
```

---

## ICMP Analysis Workflow

```text
Locate ICMP Packet
        │
        ▼
Identify Message Type
        │
        ▼
Check Code Value
        │
        ▼
Verify Source/Destination
        │
        ▼
Determine Network Condition
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Connectivity Testing | Echo Requests and Replies |
| Routing Problems | Time Exceeded messages |
| Network Failure | Destination Unreachable |
| Latency Testing | Response times |
| Firewall Verification | Blocked ICMP packets |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Excessive Echo Requests | Ping Sweep |
| Sequential ICMP Requests | Network Discovery |
| High ICMP Traffic Volume | ICMP Flood Attack |
| Repeated Destination Unreachable | Routing or Firewall Issues |
| Unexpected External ICMP Traffic | Reconnaissance Activity |

---

## Best Practices

- Compare Echo Requests with corresponding Echo Replies.
- Investigate repeated Destination Unreachable messages.
- Monitor abnormal ICMP traffic volumes.
- Use ICMP analysis to troubleshoot connectivity problems.
- Correlate ICMP packets with TCP and UDP communications.

---

## Notes

- ICMP operates at Layer 3 (Network Layer) of the OSI model.
- ICMP is primarily used for diagnostics and error reporting.
- ICMP does not provide reliable data transport.
- Ping and traceroute rely heavily on ICMP.
- Wireshark automatically decodes ICMP message types and codes for easier analysis.

---

# 13. Domain Name System (DNS)

The Domain Name System (DNS) is an application-layer protocol responsible for translating human-readable domain names into IP addresses. Instead of remembering numeric IP addresses, users access resources using domain names such as `example.com`, while DNS resolves those names into the appropriate network addresses.

DNS is one of the most frequently analyzed protocols in Wireshark because nearly every internet communication begins with a DNS query.

---

## DNS Message Structure

| Field | Description |
|--------|-------------|
| Transaction ID | Identifies DNS requests and responses. |
| Flags | Defines query or response information. |
| Questions | Number of DNS questions. |
| Answer RRs | Number of answer records. |
| Authority RRs | Number of authority records. |
| Additional RRs | Additional resource records. |

---

## DNS Communication Flow

```text
Client
   │
   │ DNS Query
   ▼
DNS Resolver
   │
   │ Recursive Lookup
   ▼
Authoritative DNS Server
   │
   │ DNS Response
   ▼
Client
```

---

## Common DNS Display Filters

| Filter | Description |
|--------|-------------|
| `dns` | Display all DNS packets. |
| `dns.flags.response == 0` | DNS Queries only. |
| `dns.flags.response == 1` | DNS Responses only. |
| `dns.qry.name == "example.com"` | Filter by queried domain. |
| `dns.a` | IPv4 (A) records. |
| `dns.aaaa` | IPv6 (AAAA) records. |
| `dns.cname` | Canonical Name records. |
| `dns.mx` | Mail Exchange records. |

---

## Common DNS Record Types

| Record | Description |
|--------|-------------|
| A | Maps a hostname to an IPv4 address. |
| AAAA | Maps a hostname to an IPv6 address. |
| CNAME | Alias for another hostname. |
| MX | Mail server record. |
| NS | Name server record. |
| TXT | Text information. |
| PTR | Reverse DNS lookup. |
| SOA | Start of Authority. |

---

## Common DNS Ports

| Protocol | Port |
|----------|------|
| DNS (UDP) | 53 |
| DNS (TCP) | 53 |
| DNS over TLS (DoT) | 853 |
| DNS over HTTPS (DoH) | HTTPS (443) |

---

## Example DNS Query

```text
Standard Query

Transaction ID:
0x3A51

Query:
example.com

Type:
A
```

---

## Example DNS Response

```text
Standard Query Response

example.com

Address:
93.184.216.34
```

---

## DNS Analysis Workflow

```text
Locate DNS Packet
        │
        ▼
Determine Query or Response
        │
        ▼
Inspect Domain Name
        │
        ▼
Verify Record Type
        │
        ▼
Review Returned IP Address
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Website Access | DNS Query and Response |
| DNS Resolution Failure | Missing or Failed Responses |
| Malware Analysis | Suspicious Domains |
| DNS Tunneling | Large TXT Queries |
| Slow Browsing | Delayed DNS Responses |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Numerous Random Domains | Domain Generation Algorithm (DGA) |
| Large TXT Records | DNS Tunneling |
| Excessive NXDOMAIN Responses | Malware or Misconfiguration |
| Frequent External DNS Servers | Unauthorized DNS Usage |
| High DNS Query Rate | Malware Beaconing |

---

## Best Practices

- Match every DNS Query with its corresponding Response.
- Verify returned IP addresses before continuing analysis.
- Monitor repeated failed DNS lookups.
- Investigate unusual TXT, NULL, or ANY record requests.
- Correlate DNS activity with subsequent HTTP, HTTPS, or TCP connections.

---

## Notes

- DNS operates at Layer 7 (Application Layer) of the OSI model.
- Most DNS traffic uses UDP port 53.
- Large DNS responses may use TCP.
- DNS is often the first protocol observed before establishing application connections.
- Wireshark automatically decodes DNS queries, responses, record types, and flags.

---

# 14. Hypertext Transfer Protocol (HTTP)

Hypertext Transfer Protocol (HTTP) is a stateless Application Layer protocol used for communication between web clients and web servers. HTTP enables browsers, APIs, and web applications to exchange requests and responses over TCP.

Although modern websites primarily use HTTPS, understanding HTTP is essential because it reveals how web communication works before encryption is applied.

---

## HTTP Communication Flow

```text
Client
   │
   │ HTTP Request
   ▼
Web Server
   │
   │ HTTP Response
   ▼
Client
```

---

## HTTP Request Structure

| Component | Description |
|-----------|-------------|
| Request Method | Action to perform (GET, POST, PUT, DELETE, etc.). |
| Request URI | Resource being requested. |
| HTTP Version | HTTP protocol version. |
| Headers | Additional request information. |
| Body | Optional data sent to the server. |

---

## HTTP Response Structure

| Component | Description |
|-----------|-------------|
| Status Line | HTTP version and status code. |
| Headers | Response metadata. |
| Body | Returned resource or content. |

---

## Common HTTP Methods

| Method | Description |
|--------|-------------|
| GET | Retrieve a resource. |
| POST | Submit data to the server. |
| PUT | Replace an existing resource. |
| PATCH | Partially update a resource. |
| DELETE | Remove a resource. |
| HEAD | Retrieve headers only. |
| OPTIONS | List supported methods. |

---

## Common HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200 | OK |
| 201 | Created |
| 204 | No Content |
| 301 | Moved Permanently |
| 302 | Found |
| 304 | Not Modified |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |

---

## Common HTTP Display Filters

| Filter | Description |
|--------|-------------|
| `http` | Display all HTTP traffic. |
| `http.request` | HTTP requests only. |
| `http.response` | HTTP responses only. |
| `http.request.method == "GET"` | GET requests. |
| `http.request.method == "POST"` | POST requests. |
| `http.response.code == 404` | HTTP 404 responses. |
| `http.host` | HTTP Host header. |
| `http.user_agent` | User-Agent header. |

---

## Example HTTP Request

```http
GET /index.html HTTP/1.1

Host: example.com

User-Agent: Mozilla/5.0

Accept: */*
```

---

## Example HTTP Response

```http
HTTP/1.1 200 OK

Content-Type: text/html

Content-Length: 1524
```

---

## HTTP Analysis Workflow

```text
Locate HTTP Packet
        │
        ▼
Identify Request or Response
        │
        ▼
Inspect HTTP Method
        │
        ▼
Review Headers
        │
        ▼
Analyze Response Code
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Website Access | HTTP Requests |
| API Communication | Methods and JSON Payload |
| Broken Web Pages | 404 and 500 Errors |
| File Download | HTTP Response Body |
| Web Performance | Response Time |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Large POST Requests | Data Exfiltration |
| Numerous 404 Responses | Directory Enumeration |
| Suspicious User-Agent | Automated Tools |
| Repeated Login Requests | Brute Force Attack |
| Unexpected HTTP Downloads | Malware Delivery |

---

## Best Practices

- Analyze complete request-response pairs.
- Inspect Host and User-Agent headers.
- Verify HTTP status codes.
- Follow TCP Streams to reconstruct conversations.
- Correlate HTTP activity with DNS lookups.

---

## Notes

- HTTP operates at Layer 7 (Application Layer).
- HTTP commonly uses TCP port 80.
- HTTP traffic is transmitted in plaintext.
- Modern web applications typically use HTTPS instead of HTTP.
- Wireshark can automatically decode HTTP headers, requests, responses, and transferred content.

---

# 15. Hypertext Transfer Protocol Secure (HTTPS)

Hypertext Transfer Protocol Secure (HTTPS) is the secure version of HTTP that encrypts communication between clients and servers using Transport Layer Security (TLS). HTTPS ensures confidentiality, integrity, and authentication, making it the standard protocol for modern web applications.

Unlike HTTP, HTTPS encrypts application data, preventing attackers from reading sensitive information such as passwords, session cookies, and personal data while in transit.

---

## HTTPS Communication Flow

```text
Client
   │
   │ TCP Connection
   ▼
Server
   │
   │ TLS Handshake
   ▼
Encrypted Channel Established
   │
   │ HTTPS Request
   ▼
HTTPS Response
```

---

## HTTPS Components

| Component | Description |
|-----------|-------------|
| TCP | Establishes the transport connection. |
| TLS Handshake | Negotiates encryption parameters. |
| Certificate | Verifies the server's identity. |
| Session Keys | Encrypt and decrypt application data. |
| HTTP Payload | Encrypted application data. |

---

## Common HTTPS Display Filters

| Filter | Description |
|--------|-------------|
| `tls` | Display all TLS traffic. |
| `tcp.port == 443` | HTTPS traffic on TCP port 443. |
| `tls.handshake` | TLS handshake packets. |
| `tls.record` | TLS record layer packets. |
| `tls.handshake.type == 1` | Client Hello messages. |
| `tls.handshake.type == 2` | Server Hello messages. |
| `tls.handshake.certificate` | TLS certificates. |

---

## TLS Handshake Sequence

```text
Client                       Server

Client Hello ------------->

                  <--------- Server Hello

                  <--------- Certificate

                  <--------- Key Exchange

Finished ----------------->

                  <--------- Finished

Encrypted Communication
```

---

## Common TLS Handshake Types

| Type | Description |
|------|-------------|
| Client Hello | Client initiates the TLS connection. |
| Server Hello | Server selects encryption parameters. |
| Certificate | Server sends its digital certificate. |
| Certificate Verify | Verifies certificate ownership. |
| Finished | Handshake completed successfully. |

---

## Example TLS Packet

```text
Transport Layer Security

Handshake Protocol

Client Hello

Version:
TLS 1.3

Cipher Suite:
TLS_AES_256_GCM_SHA384
```

---

## HTTPS Analysis Workflow

```text
Locate TLS Packet
        │
        ▼
Verify TLS Handshake
        │
        ▼
Inspect Certificate
        │
        ▼
Identify TLS Version
        │
        ▼
Review Cipher Suite
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Website Access | TLS Handshake |
| Certificate Problems | Certificate Details |
| TLS Version Issues | Supported TLS Versions |
| Secure API Calls | TLS Session |
| Performance Analysis | Handshake Duration |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Self-Signed Certificates | Internal Service or MITM Attack |
| Expired Certificates | Misconfiguration |
| Weak Cipher Suites | Insecure Configuration |
| Frequent TLS Handshakes | Automated Connections |
| Invalid Certificate Chain | Certificate Trust Issue |

---

## Best Practices

- Verify certificate validity before trusting a connection.
- Ensure modern TLS versions are used.
- Investigate weak or deprecated cipher suites.
- Compare certificate information with the expected domain.
- Correlate HTTPS traffic with DNS lookups and TCP sessions.

---

## Notes

- HTTPS operates at Layer 7 (Application Layer).
- HTTPS commonly uses TCP port 443.
- TLS provides encryption, authentication, and data integrity.
- Encrypted HTTPS payloads cannot be inspected without decryption keys.
- Wireshark can analyze TLS handshakes, certificates, protocol versions, and cipher suites even when application data is encrypted.

---

# 16. Transport Layer Security (TLS)

Transport Layer Security (TLS) is a cryptographic protocol that provides secure communication over a network. TLS ensures confidentiality, integrity, and authentication by encrypting data exchanged between clients and servers.

Wireshark allows analysts to inspect TLS handshakes, certificates, protocol versions, cipher suites, and encrypted sessions, making TLS analysis essential for network troubleshooting and cybersecurity investigations.

---

## TLS Communication Flow

```text
Client
   │
   │ Client Hello
   ▼
Server
   │
   │ Server Hello
   │ Certificate
   │ Key Exchange
   ▼
Secure Session Established
   │
   │ Encrypted Application Data
   ▼
Session Termination
```

---

## TLS Record Structure

| Field | Description |
|--------|-------------|
| Content Type | Type of TLS record. |
| Version | TLS protocol version. |
| Length | Length of the encrypted record. |
| Encrypted Payload | Protected application data or handshake messages. |

---

## Common TLS Display Filters

| Filter | Description |
|--------|-------------|
| `tls` | Display all TLS packets. |
| `tls.handshake` | TLS handshake messages. |
| `tls.record` | TLS records. |
| `tls.alert_message` | TLS alert messages. |
| `tls.handshake.type == 1` | Client Hello. |
| `tls.handshake.type == 2` | Server Hello. |
| `tls.handshake.certificate` | Certificate exchange. |
| `tls.handshake.extensions_server_name` | Server Name Indication (SNI). |

---

## Common TLS Handshake Messages

| Message | Description |
|----------|-------------|
| Client Hello | Initiates the TLS connection. |
| Server Hello | Server selects protocol version and cipher suite. |
| Certificate | Server presents its certificate. |
| Certificate Verify | Proves ownership of the private key. |
| Finished | Completes the TLS handshake. |

---

## TLS Versions

| Version | Status |
|----------|--------|
| SSL 2.0 | Obsolete |
| SSL 3.0 | Obsolete |
| TLS 1.0 | Deprecated |
| TLS 1.1 | Deprecated |
| TLS 1.2 | Widely Supported |
| TLS 1.3 | Recommended |

---

## Example TLS Handshake

```text
Client Hello

TLS Version:
TLS 1.3

Cipher Suites:
TLS_AES_256_GCM_SHA384
TLS_CHACHA20_POLY1305_SHA256

Extensions:
Server Name Indication
Supported Groups
Signature Algorithms
```

---

## TLS Analysis Workflow

```text
Locate TLS Traffic
         │
         ▼
Inspect Client Hello
         │
         ▼
Inspect Server Hello
         │
         ▼
Verify Certificate
         │
         ▼
Review Cipher Suite
         │
         ▼
Analyze Secure Session
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Certificate Errors | Certificate Chain |
| Weak Encryption | Cipher Suite |
| TLS Negotiation Failure | Handshake Messages |
| Expired Certificate | Certificate Validity |
| Secure Website Analysis | TLS Version |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Deprecated TLS Versions | Weak Security Configuration |
| Self-Signed Certificates | Internal Service or MITM Attack |
| Invalid Certificate Chain | Certificate Misconfiguration |
| Frequent Handshake Failures | TLS Configuration Issue |
| Weak Cipher Suites | Outdated Server Configuration |

---

## Best Practices

- Prefer TLS 1.3 whenever available.
- Disable deprecated SSL and TLS versions.
- Validate certificate chains during analysis.
- Review negotiated cipher suites.
- Monitor TLS alerts for connection failures.

---

## Notes

- TLS operates above TCP and below application protocols.
- HTTPS, FTPS, SMTPS, and many other protocols rely on TLS.
- Application data is encrypted after the handshake completes.
- Wireshark can analyze handshake metadata without decrypting application payloads.
- Decryption requires the appropriate session keys or private keys.

---

# 17. Dynamic Host Configuration Protocol (DHCP)

Dynamic Host Configuration Protocol (DHCP) is an Application Layer protocol that automatically assigns IP configuration information to devices joining a network. Instead of manually configuring IP addresses, subnet masks, gateways, and DNS servers, clients obtain these settings from a DHCP server.

DHCP simplifies network administration and ensures efficient IP address management in enterprise and home networks.

---

## DHCP Communication Process

```text
Client
   │
   │ DHCP Discover
   ▼
DHCP Server
   │
   │ DHCP Offer
   ▼
Client
   │
   │ DHCP Request
   ▼
DHCP Server
   │
   │ DHCP Acknowledgment (ACK)
   ▼
Client Receives IP Configuration
```

---

## DORA Process

| Step | Description |
|------|-------------|
| Discover | Client searches for available DHCP servers. |
| Offer | DHCP server offers an available IP address. |
| Request | Client requests the offered IP address. |
| Acknowledgment (ACK) | Server confirms the lease assignment. |

---

## DHCP Packet Structure

| Field | Description |
|--------|-------------|
| Operation | Request or Reply message. |
| Hardware Type | Usually Ethernet. |
| Hardware Address Length | MAC address length. |
| Transaction ID | Unique identifier for the DHCP session. |
| Client IP Address | Assigned client IP (if available). |
| Your IP Address | IP address offered to the client. |
| Server IP Address | DHCP server address. |
| Client MAC Address | MAC address of the requesting client. |
| Options | DHCP configuration parameters. |

---

## Common DHCP Display Filters

| Filter | Description |
|--------|-------------|
| `dhcp` | Display all DHCP traffic. |
| `bootp` | DHCP packets (legacy filter). |
| `dhcp.option.type` | DHCP option fields. |
| `bootp.option.dhcp` | DHCP message type. |

---

## DHCP Message Types

| Type | Description |
|------|-------------|
| Discover | Client searches for DHCP servers. |
| Offer | Server offers an IP address. |
| Request | Client requests the offered lease. |
| ACK | Server confirms the lease. |
| NAK | Server rejects the request. |
| Release | Client releases the IP lease. |
| Inform | Client requests configuration only. |

---

## Common DHCP Options

| Option | Description |
|--------|-------------|
| 1 | Subnet Mask |
| 3 | Default Gateway |
| 6 | DNS Server |
| 15 | Domain Name |
| 50 | Requested IP Address |
| 51 | Lease Time |
| 53 | DHCP Message Type |
| 54 | DHCP Server Identifier |
| 55 | Parameter Request List |

---

## Example DHCP Discover

```text
DHCP Discover

Client MAC:
08:00:27:12:34:56

Requested IP:
0.0.0.0
```

---

## Example DHCP ACK

```text
DHCP ACK

Assigned IP:
192.168.1.25

Lease Time:
86400 Seconds

Gateway:
192.168.1.1

DNS:
8.8.8.8
```

---

## DHCP Analysis Workflow

```text
Locate DHCP Traffic
         │
         ▼
Identify DORA Stage
         │
         ▼
Verify Transaction ID
         │
         ▼
Inspect Assigned IP
         │
         ▼
Review DHCP Options
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Client Cannot Obtain IP | Missing DORA messages |
| Incorrect Network Settings | DHCP Options |
| IP Address Conflict | Duplicate leases |
| Slow Network Startup | Delayed DHCP responses |
| Unauthorized DHCP Server | Multiple DHCP Offers |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Multiple DHCP Offers | Rogue DHCP Server |
| Frequent Discover Messages | Client Cannot Obtain Lease |
| Repeated NAK Responses | Invalid Client Configuration |
| Very Short Lease Time | DHCP Misconfiguration |
| Unexpected DHCP Server | Unauthorized Network Device |

---

## Best Practices

- Verify the complete DORA process.
- Match Discover, Offer, Request, and ACK using the Transaction ID.
- Review DHCP options to ensure correct network configuration.
- Monitor for unauthorized DHCP servers.
- Correlate DHCP traffic with ARP and DNS activity.

---

## Notes

- DHCP operates at Layer 7 (Application Layer) of the OSI model.
- DHCP uses UDP ports 67 (Server) and 68 (Client).
- DHCP automates IP address assignment and network configuration.
- Modern enterprise networks rely heavily on DHCP for client provisioning.
- Wireshark automatically decodes DHCP options, leases, and message types.

---

# 18. File Transfer Protocol (FTP)

File Transfer Protocol (FTP) is an Application Layer protocol used to transfer files between a client and a server over a TCP/IP network. FTP supports file uploads, downloads, directory browsing, and file management operations.

Unlike modern secure alternatives such as SFTP and FTPS, traditional FTP transmits credentials and data in plaintext, making it an important protocol to analyze during security assessments.

---

## FTP Communication Model

```text
FTP Client
     │
     │ Control Connection (TCP 21)
     ▼
FTP Server
     │
     │ Data Connection (TCP 20 or Ephemeral Port)
     ▼
File Transfer
```

---

## FTP Connections

| Connection | Description |
|------------|-------------|
| Control Connection | Used for authentication and FTP commands. |
| Data Connection | Used for transferring files and directory listings. |

---

## Common FTP Display Filters

| Filter | Description |
|--------|-------------|
| `ftp` | Display all FTP traffic. |
| `ftp.request` | FTP client requests. |
| `ftp.response` | FTP server responses. |
| `ftp.request.command == "USER"` | Username command. |
| `ftp.request.command == "PASS"` | Password command. |
| `ftp.request.command == "RETR"` | File download command. |
| `ftp.request.command == "STOR"` | File upload command. |

---

## Common FTP Commands

| Command | Description |
|---------|-------------|
| USER | Specify username. |
| PASS | Specify password. |
| LIST | Display directory contents. |
| PWD | Show current directory. |
| CWD | Change directory. |
| RETR | Download a file. |
| STOR | Upload a file. |
| DELE | Delete a file. |
| MKD | Create a directory. |
| QUIT | Close the session. |

---

## Common FTP Response Codes

| Code | Meaning |
|------|---------|
| 150 | File status okay. |
| 200 | Command successful. |
| 220 | Service ready. |
| 226 | Transfer completed successfully. |
| 230 | User logged in. |
| 331 | Username accepted, password required. |
| 421 | Service unavailable. |
| 425 | Data connection failed. |
| 530 | Login failed. |
| 550 | Requested file unavailable. |

---

## FTP Active Mode

```text
Client                Server

Control (21)
--------------------->

Server opens

Data (20)
<---------------------
```

---

## FTP Passive Mode

```text
Client                Server

Control (21)
--------------------->

PASV Command

Server returns port

Client opens

Data Connection
--------------------->
```

---

## Example FTP Login

```text
USER administrator

331 Password Required

PASS ********

230 Login Successful
```

---

## FTP Analysis Workflow

```text
Locate FTP Session
         │
         ▼
Inspect USER Command
         │
         ▼
Inspect PASS Command
         │
         ▼
Review FTP Commands
         │
         ▼
Analyze File Transfer
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Login Failure | USER and PASS commands |
| File Upload | STOR command |
| File Download | RETR command |
| Directory Browsing | LIST command |
| Session Problems | FTP response codes |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Multiple Failed Logins | Brute Force Attack |
| Unexpected File Uploads | Malware Upload |
| Large File Downloads | Data Exfiltration |
| Anonymous Login | Weak Configuration |
| Unknown FTP Server | Unauthorized Service |

---

## Best Practices

- Analyze both the control and data connections.
- Review authentication attempts for failed logins.
- Inspect uploaded and downloaded filenames.
- Monitor for anonymous FTP access.
- Correlate FTP activity with DNS and TCP sessions.

---

## Notes

- FTP operates at Layer 7 (Application Layer).
- FTP uses TCP port 21 for the control connection.
- Active Mode typically uses TCP port 20 for data transfer.
- Passive Mode uses dynamically assigned server ports.
- Traditional FTP transmits usernames, passwords, and files in plaintext.
- Modern environments generally prefer SFTP or FTPS for secure file transfers.

---

# 19. Secure Shell (SSH)

Secure Shell (SSH) is a cryptographic network protocol used for secure remote administration, encrypted file transfers, and secure communication over untrusted networks. SSH replaces insecure protocols such as Telnet by providing strong encryption, authentication, and integrity verification.

SSH is widely used by system administrators, DevOps engineers, cloud engineers, and cybersecurity professionals to remotely manage Linux, UNIX, network devices, and servers.

---

## SSH Communication Flow

```text
SSH Client
      │
      │ TCP Connection (22)
      ▼
SSH Server
      │
      │ Version Exchange
      ▼
Key Exchange (KEX)
      │
      ▼
Authentication
      │
      ▼
Encrypted Session
```

---

## SSH Session Stages

| Stage | Description |
|--------|-------------|
| TCP Connection | Client connects to TCP port 22. |
| Protocol Version Exchange | Client and server exchange supported SSH versions. |
| Key Exchange | Secure session keys are negotiated. |
| Authentication | User identity is verified. |
| Encrypted Communication | Secure shell session begins. |

---

## Common SSH Display Filters

| Filter | Description |
|--------|-------------|
| `ssh` | Display all SSH traffic. |
| `tcp.port == 22` | Traffic using SSH port. |
| `tcp.dstport == 22` | Destination SSH traffic. |
| `tcp.srcport == 22` | Source SSH traffic. |

---

## SSH Authentication Methods

| Method | Description |
|--------|-------------|
| Password Authentication | Username and password login. |
| Public Key Authentication | RSA, ECDSA, or Ed25519 keys. |
| Keyboard Interactive | Interactive authentication. |
| Host-Based Authentication | Trusted host authentication. |

---

## Common SSH Algorithms

| Category | Examples |
|----------|----------|
| Key Exchange | ECDH, Curve25519, Diffie-Hellman |
| Encryption | AES-128, AES-256, ChaCha20 |
| MAC | HMAC-SHA2-256, HMAC-SHA2-512 |
| Host Keys | RSA, ECDSA, Ed25519 |

---

## Example SSH Handshake

```text
Client

SSH-2.0-OpenSSH_9.6

↓

Server

SSH-2.0-OpenSSH_9.5

↓

Key Exchange

↓

Authentication

↓

Encrypted Session
```

---

## SSH Analysis Workflow

```text
Locate SSH Session
         │
         ▼
Verify TCP Connection
         │
         ▼
Inspect Version Exchange
         │
         ▼
Review Key Exchange
         │
         ▼
Analyze Session Duration
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Remote Administration | SSH Connection |
| Failed Login | Authentication Attempts |
| Long-Lived Sessions | Session Duration |
| Automated Access | Repeated Connections |
| Secure File Transfer | SCP/SFTP Traffic |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Numerous Connection Attempts | SSH Brute Force Attack |
| Repeated Authentication Failures | Invalid Credentials |
| Unexpected External SSH Access | Unauthorized Remote Login |
| Long Idle Sessions | Unattended Administrative Session |
| Connections from Unknown IPs | Potential Intrusion |

---

## Best Practices

- Verify the source IP address before investigating the session.
- Monitor repeated authentication failures.
- Use key-based authentication instead of passwords whenever possible.
- Review long-running SSH sessions.
- Correlate SSH traffic with authentication logs when available.

---

## Notes

- SSH operates at Layer 7 (Application Layer).
- SSH commonly uses TCP port 22.
- SSH encrypts authentication credentials and all session data.
- Wireshark can analyze the SSH handshake and protocol metadata, but encrypted session contents cannot be viewed without session keys.
- SSH is commonly used for remote administration, automation, tunneling, and secure file transfers.

---

# 20. Simple Mail Transfer Protocol (SMTP)

Simple Mail Transfer Protocol (SMTP) is an Application Layer protocol used for sending email messages between clients and mail servers or between mail servers themselves. SMTP handles email submission, relay, and delivery across networks.

SMTP is commonly analyzed during email troubleshooting, phishing investigations, malware analysis, and digital forensics.

---

## SMTP Communication Flow

```text
Mail Client
      │
      │ SMTP Connection
      ▼
Mail Server
      │
      │ Relay (Optional)
      ▼
Destination Mail Server
      │
      ▼
Recipient Mailbox
```

---

## Default SMTP Ports

| Port | Purpose |
|------|---------|
| 25 | Server-to-server SMTP |
| 465 | SMTP over SSL/TLS (SMTPS) |
| 587 | Mail Submission (STARTTLS) |
| 2525 | Alternative SMTP Port |

---

## Common SMTP Commands

| Command | Description |
|---------|-------------|
| HELO | Introduce the client. |
| EHLO | Extended SMTP introduction. |
| MAIL FROM | Specify sender address. |
| RCPT TO | Specify recipient address. |
| DATA | Begin email message content. |
| RSET | Reset the current mail transaction. |
| NOOP | No operation command. |
| VRFY | Verify a mailbox. |
| QUIT | Close the SMTP session. |

---

## Common SMTP Response Codes

| Code | Meaning |
|------|---------|
| 220 | Service Ready |
| 221 | Service Closing Connection |
| 235 | Authentication Successful |
| 250 | Requested Action Completed |
| 354 | Start Mail Input |
| 421 | Service Unavailable |
| 450 | Mailbox Unavailable |
| 451 | Local Processing Error |
| 550 | Mailbox Not Found |
| 554 | Transaction Failed |

---

## Common SMTP Display Filters

| Filter | Description |
|--------|-------------|
| `smtp` | Display all SMTP packets. |
| `smtp.req` | SMTP requests. |
| `smtp.rsp` | SMTP responses. |
| `tcp.port == 25` | SMTP traffic. |
| `tcp.port == 587` | Mail submission traffic. |
| `tcp.port == 465` | SMTPS traffic. |

---

## Example SMTP Conversation

```text
220 mail.example.com

EHLO client.example.com

250 OK

MAIL FROM:<alice@example.com>

250 OK

RCPT TO:<bob@example.com>

250 OK

DATA

354 End data with <CR><LF>.<CR><LF>

Subject: Hello

This is a test email.

.

250 Message Accepted

QUIT
```

---

## SMTP Session Workflow

```text
TCP Connection
       │
       ▼
EHLO / HELO
       │
       ▼
Authentication
       │
       ▼
MAIL FROM
       │
       ▼
RCPT TO
       │
       ▼
DATA
       │
       ▼
QUIT
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Email Delivery Failure | SMTP response codes |
| Authentication Problems | AUTH commands |
| Spam Investigation | Sender and recipient addresses |
| Mail Relay Issues | SMTP relay responses |
| Phishing Analysis | Email headers and SMTP session |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Large Number of SMTP Connections | Spam Campaign |
| Numerous Failed AUTH Attempts | Brute Force Attack |
| Unknown External Mail Server | Unauthorized Relay |
| High Email Volume | Spam Bot Activity |
| Suspicious Sender Domains | Phishing or Malware |

---

## Best Practices

- Verify SMTP response codes during troubleshooting.
- Inspect sender and recipient addresses.
- Monitor repeated authentication failures.
- Review email headers for routing information.
- Correlate SMTP traffic with DNS, TLS, and authentication logs.

---

## Notes

- SMTP operates at Layer 7 (Application Layer).
- SMTP is responsible for sending email, not retrieving it.
- Modern SMTP deployments commonly use STARTTLS or SMTPS for encryption.
- Email retrieval is typically handled by POP3 or IMAP.
- Wireshark can decode SMTP commands, responses, headers, and message metadata when traffic is not encrypted.

---

# 21. Post Office Protocol Version 3 (POP3)

Post Office Protocol Version 3 (POP3) is an Application Layer protocol used by email clients to retrieve messages from a mail server. Unlike IMAP, POP3 is designed to download emails to the local device, where they can be read offline. In many configurations, downloaded messages are removed from the mail server after retrieval.

POP3 is commonly encountered during email troubleshooting, digital forensics, and legacy email infrastructure analysis.

---

## POP3 Communication Flow

```text
Mail Client
      │
      │ TCP Connection
      ▼
POP3 Server
      │
      │ Authentication
      ▼
Mailbox Access
      │
      │ Retrieve Messages
      ▼
Delete (Optional)
      │
      ▼
Session Closed
```

---

## Default POP3 Ports

| Port | Purpose |
|------|---------|
| 110 | POP3 |
| 995 | POP3 over SSL/TLS (POP3S) |

---

## POP3 Session States

| State | Description |
|-------|-------------|
| Authorization | Client authenticates with the server. |
| Transaction | Client retrieves, deletes, or lists messages. |
| Update | Server updates mailbox and ends the session. |

---

## Common POP3 Commands

| Command | Description |
|---------|-------------|
| USER | Specify username. |
| PASS | Specify password. |
| STAT | Display mailbox statistics. |
| LIST | List available messages. |
| RETR | Retrieve a message. |
| DELE | Mark a message for deletion. |
| NOOP | No operation. |
| RSET | Reset deletion marks. |
| QUIT | End the session. |

---

## Common POP3 Display Filters

| Filter | Description |
|--------|-------------|
| `pop` | Display POP3 traffic. |
| `tcp.port == 110` | POP3 traffic. |
| `tcp.port == 995` | POP3 over TLS. |

---

## Example POP3 Session

```text
+OK POP3 Server Ready

USER alice

+OK

PASS ********

+OK Mailbox Locked

STAT

+OK 5 18425

LIST

+OK

RETR 1

+OK Message Follows

QUIT
```

---

## POP3 Analysis Workflow

```text
Locate POP3 Session
         │
         ▼
Verify Authentication
         │
         ▼
Inspect Mailbox Commands
         │
         ▼
Review Retrieved Messages
         │
         ▼
Verify Session Termination
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Login Failure | USER and PASS commands |
| Email Retrieval | RETR command |
| Missing Emails | DELE command |
| Mailbox Statistics | STAT response |
| Session Errors | Server responses |

---

## POP3 vs IMAP

| Feature | POP3 | IMAP |
|---------|------|------|
| Downloads Emails | Yes | Optional |
| Offline Access | Excellent | Limited |
| Synchronizes Multiple Devices | No | Yes |
| Keeps Emails on Server | Optional | Yes |
| Folder Synchronization | No | Yes |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Numerous Login Attempts | Password Guessing |
| Large Mail Downloads | Data Exfiltration |
| Unknown Client IP | Unauthorized Access |
| Frequent RETR Commands | Bulk Email Collection |
| Login Outside Business Hours | Suspicious Activity |

---

## Best Practices

- Verify successful authentication before investigating email retrieval.
- Monitor repeated login failures.
- Review RETR and DELE commands carefully.
- Correlate POP3 activity with SMTP communications.
- Use encrypted POP3S whenever possible.

---

## Notes

- POP3 operates at Layer 7 (Application Layer).
- POP3 commonly uses TCP port 110.
- POP3S uses TCP port 995 with TLS encryption.
- POP3 is primarily designed for downloading emails to a local device.
- Modern organizations increasingly prefer IMAP for synchronized mailbox access.

---

# 22. Internet Message Access Protocol (IMAP)

Internet Message Access Protocol (IMAP) is an Application Layer protocol used by email clients to access and manage email messages directly on a mail server. Unlike POP3, IMAP keeps emails synchronized across multiple devices, allowing users to access the same mailbox from desktops, laptops, tablets, and smartphones.

IMAP is the standard protocol for modern email systems because it provides centralized mailbox management and real-time synchronization.

---

## IMAP Communication Flow

```text
Mail Client
      │
      │ TCP Connection
      ▼
IMAP Server
      │
      │ Authentication
      ▼
Mailbox Synchronization
      │
      │ Read / Search / Move
      ▼
Mailbox Updated
```

---

## Default IMAP Ports

| Port | Purpose |
|------|---------|
| 143 | IMAP |
| 993 | IMAP over SSL/TLS (IMAPS) |

---

## IMAP Session States

| State | Description |
|-------|-------------|
| Non-Authenticated | Client has connected but not logged in. |
| Authenticated | User authentication is successful. |
| Selected | A mailbox has been selected. |
| Logout | Session is terminated. |

---

## Common IMAP Commands

| Command | Description |
|---------|-------------|
| LOGIN | Authenticate with username and password. |
| CAPABILITY | List server capabilities. |
| SELECT | Open a mailbox. |
| LIST | List available mailboxes. |
| FETCH | Retrieve message contents. |
| SEARCH | Search for messages. |
| STORE | Modify message flags. |
| COPY | Copy messages. |
| MOVE | Move messages between folders. |
| EXPUNGE | Permanently delete marked messages. |
| LOGOUT | Close the session. |

---

## Common IMAP Display Filters

| Filter | Description |
|--------|-------------|
| `imap` | Display all IMAP traffic. |
| `tcp.port == 143` | IMAP traffic. |
| `tcp.port == 993` | IMAPS traffic. |

---

## Example IMAP Session

```text
A001 LOGIN alice ********

A001 OK LOGIN Completed

A002 SELECT INBOX

A002 OK Mailbox Selected

A003 FETCH 1 BODY[]

A003 OK FETCH Completed

A004 LOGOUT

A004 OK Logout Completed
```

---

## IMAP Analysis Workflow

```text
Locate IMAP Session
         │
         ▼
Verify Authentication
         │
         ▼
Inspect Mailbox Selection
         │
         ▼
Review FETCH Commands
         │
         ▼
Analyze Session Activity
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Login Problems | LOGIN command |
| Mail Synchronization | SELECT and FETCH |
| Missing Emails | EXPUNGE and STORE |
| Mailbox Enumeration | LIST command |
| Search Issues | SEARCH command |

---

## IMAP vs POP3

| Feature | IMAP | POP3 |
|---------|------|------|
| Mail Stored on Server | Yes | Optional |
| Multi-Device Synchronization | Yes | No |
| Folder Support | Yes | No |
| Offline Access | Limited | Excellent |
| Email Status Synchronization | Yes | No |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Multiple Failed LOGIN Attempts | Brute Force Attack |
| Large Number of FETCH Commands | Data Collection |
| Unknown Client Device | Unauthorized Access |
| Unusual Mailbox Access | Account Compromise |
| Login from Multiple Locations | Stolen Credentials |

---

## Best Practices

- Verify successful authentication before examining mailbox activity.
- Review FETCH commands to determine accessed messages.
- Monitor repeated failed LOGIN attempts.
- Correlate IMAP sessions with SMTP activity.
- Use IMAPS whenever possible to protect email communications.

---

## Notes

- IMAP operates at Layer 7 (Application Layer).
- IMAP commonly uses TCP port 143.
- IMAPS uses TCP port 993 with TLS encryption.
- IMAP keeps emails synchronized across multiple devices.
- Wireshark can decode IMAP commands and responses when traffic is not encrypted.

---

# 23. Simple Network Management Protocol (SNMP)

Simple Network Management Protocol (SNMP) is an Application Layer protocol used to monitor, manage, and configure network devices such as routers, switches, firewalls, servers, printers, and wireless access points. SNMP enables administrators to collect performance metrics, monitor device health, and receive notifications about network events.

Because SNMP often exposes valuable information about network infrastructure, it is frequently analyzed during network troubleshooting, penetration testing, and security assessments.

---

## SNMP Architecture

```text
               SNMP Manager
                     │
     ┌───────────────┼───────────────┐
     │               │               │
     ▼               ▼               ▼
SNMP Agent      SNMP Agent      SNMP Agent
 (Router)        (Switch)        (Server)
```

---

## SNMP Components

| Component | Description |
|-----------|-------------|
| SNMP Manager | Central system that queries and manages network devices. |
| SNMP Agent | Software running on a managed device. |
| Managed Device | Network device being monitored. |
| MIB | Management Information Base containing managed objects. |
| OID | Object Identifier representing a managed object. |

---

## Default SNMP Ports

| Port | Purpose |
|------|---------|
| UDP 161 | SNMP Requests and Responses |
| UDP 162 | SNMP Trap Messages |

---

## Common SNMP Operations

| Operation | Description |
|-----------|-------------|
| GET | Retrieve the value of an object. |
| GETNEXT | Retrieve the next object in the MIB tree. |
| GETBULK | Retrieve multiple objects efficiently. |
| SET | Modify an object's value. |
| RESPONSE | Reply from the SNMP Agent. |
| TRAP | Unsolicited event notification. |
| INFORM | Acknowledged notification message. |

---

## Common SNMP Display Filters

| Filter | Description |
|---------|-------------|
| `snmp` | Display all SNMP packets. |
| `udp.port == 161` | SNMP management traffic. |
| `udp.port == 162` | SNMP trap messages. |
| `snmp.version` | Filter by SNMP version. |
| `snmp.community` | Display community strings. |

---

## SNMP Versions

| Version | Description |
|----------|-------------|
| SNMPv1 | Original version with community-string authentication. |
| SNMPv2c | Improved performance while retaining community strings. |
| SNMPv3 | Adds authentication, integrity, and encryption. |

---

## Example SNMP GET Request

```text
Version:
SNMPv2c

Community:
public

Operation:
GET

OID:
1.3.6.1.2.1.1.5.0
```

---

## Example SNMP Response

```text
Response

OID:
1.3.6.1.2.1.1.5.0

Value:
Core-Switch-01
```

---

## SNMP Analysis Workflow

```text
Locate SNMP Packet
         │
         ▼
Determine SNMP Version
         │
         ▼
Inspect Community String
         │
         ▼
Identify Requested OID
         │
         ▼
Analyze Response or Trap
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Network Monitoring | GET and RESPONSE messages |
| Device Discovery | System OIDs |
| Configuration Changes | SET requests |
| Event Monitoring | Trap messages |
| Performance Monitoring | Interface and CPU statistics |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Community String "public" | Weak Configuration |
| Numerous GET Requests | Network Enumeration |
| Unexpected SET Requests | Unauthorized Configuration Changes |
| Unknown SNMP Manager | Unauthorized Monitoring |
| Excessive Trap Messages | Device Failure or Attack |

---

## Best Practices

- Prefer SNMPv3 over older versions.
- Disable default community strings such as **public** and **private**.
- Restrict SNMP access using access control lists (ACLs).
- Monitor unauthorized SNMP queries.
- Investigate unexpected configuration changes.

---

## Notes

- SNMP operates at Layer 7 (Application Layer).
- SNMP primarily uses UDP instead of TCP.
- UDP port 161 is used for requests and responses.
- UDP port 162 is used for Trap and Inform messages.
- Wireshark can decode SNMP versions, OIDs, community strings, requests, responses, and trap messages.

---

# 24. Network Time Protocol (NTP)

Network Time Protocol (NTP) is an Application Layer protocol used to synchronize the clocks of computers and network devices over IP networks. Accurate time synchronization is essential for authentication systems, log correlation, digital forensics, distributed systems, and security monitoring.

NTP enables devices to maintain consistent system time by communicating with trusted time servers.

---

## NTP Communication Flow

```text
Client
   │
   │ NTP Request
   ▼
NTP Server
   │
   │ Timestamp Information
   ▼
Client
   │
   │ Adjust Local Clock
   ▼
Synchronized Time
```

---

## Default NTP Port

| Port | Purpose |
|------|---------|
| UDP 123 | Network Time Protocol |

---

## NTP Packet Structure

| Field | Description |
|--------|-------------|
| Leap Indicator (LI) | Warns about leap second adjustments. |
| Version Number | NTP protocol version. |
| Mode | Defines client, server, broadcast, etc. |
| Stratum | Indicates the distance from the reference clock. |
| Poll Interval | Maximum interval between synchronization attempts. |
| Precision | Precision of the local clock. |
| Root Delay | Total delay to the reference clock. |
| Root Dispersion | Maximum clock error. |
| Reference Timestamp | Time when the system clock was last updated. |
| Originate Timestamp | Time when the request left the client. |
| Receive Timestamp | Time when the server received the request. |
| Transmit Timestamp | Time when the server sent the response. |

---

## Common NTP Display Filters

| Filter | Description |
|--------|-------------|
| `ntp` | Display all NTP packets. |
| `udp.port == 123` | NTP traffic. |
| `ntp.flags.mode == 3` | Client requests. |
| `ntp.flags.mode == 4` | Server responses. |

---

## NTP Modes

| Mode | Description |
|------|-------------|
| 1 | Symmetric Active |
| 2 | Symmetric Passive |
| 3 | Client |
| 4 | Server |
| 5 | Broadcast |
| 6 | NTP Control |
| 7 | Private |

---

## NTP Stratum Levels

| Stratum | Description |
|----------|-------------|
| 0 | Reference Clock (GPS, Atomic Clock) |
| 1 | Primary Time Server |
| 2 | Secondary Time Server |
| 3-15 | Lower-Level Time Servers |
| 16 | Unsynchronized |

---

## Example NTP Request

```text
Network Time Protocol

Version:
4

Mode:
Client

Stratum:
0
```

---

## Example NTP Response

```text
Network Time Protocol

Version:
4

Mode:
Server

Stratum:
2

Transmit Timestamp:
2026-07-27 15:30:42 UTC
```

---

## NTP Analysis Workflow

```text
Locate NTP Packet
        │
        ▼
Verify Version
        │
        ▼
Inspect Mode
        │
        ▼
Check Stratum
        │
        ▼
Compare Timestamps
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Time Synchronization Failure | Missing server responses |
| Incorrect System Time | Timestamp differences |
| Unsynchronized Device | Stratum value |
| Authentication Problems | NTP authentication (if enabled) |
| Network Delay | Root Delay and Root Dispersion |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Unexpected NTP Server | Unauthorized Time Source |
| Frequent NTP Requests | Misconfigured Client |
| High Stratum Value | Poor Time Accuracy |
| Large Time Offset | Clock Drift |
| Abnormal NTP Traffic | Reflection or Amplification Attack |

---

## Best Practices

- Use trusted NTP servers.
- Monitor clock synchronization regularly.
- Keep time synchronized across all infrastructure.
- Restrict public NTP access when possible.
- Correlate timestamps across network captures and system logs.

---

## Notes

- NTP operates at Layer 7 (Application Layer).
- NTP uses UDP port 123.
- Accurate time synchronization is critical for log analysis and incident response.
- NTP is widely used in enterprise, cloud, and security environments.
- Wireshark can decode NTP versions, modes, timestamps, and synchronization parameters.

---

# 26. Telnet

Telnet is an Application Layer protocol that provides remote command-line access to network devices and servers over TCP/IP networks. Unlike SSH, Telnet does not encrypt transmitted data, making usernames, passwords, and commands visible in plaintext.

Although Telnet has largely been replaced by SSH in modern environments, it is still encountered in legacy systems, embedded devices, industrial control systems (ICS), and laboratory environments.

---

## Telnet Communication Flow

```text
Telnet Client
       │
       │ TCP Connection (23)
       ▼
Telnet Server
       │
       │ Username
       ▼
Password
       │
       ▼
Remote Command Session
```

---

## Default Telnet Port

| Port | Purpose |
|------|---------|
| TCP 23 | Telnet Remote Access |

---

## Telnet Session Stages

| Stage | Description |
|--------|-------------|
| TCP Connection | Client connects to the Telnet server. |
| Option Negotiation | Client and server negotiate session options. |
| Authentication | Username and password are entered. |
| Remote Session | User executes commands. |
| Session Termination | Connection is closed. |

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `telnet` | Display Telnet traffic. |
| `tcp.port == 23` | Telnet traffic on TCP port 23. |
| `tcp.stream` | Follow a Telnet session. |
| `ip.addr == 192.168.1.100` | Traffic for a specific host. |

---

## Common Telnet Commands

| Command | Description |
|---------|-------------|
| `open` | Connect to a remote host. |
| `close` | Close the current connection. |
| `quit` | Exit the Telnet client. |
| `status` | Display connection status. |
| `set` | Configure Telnet client options. |

---

## Example Telnet Session

```text
Connecting To 192.168.1.20...

Login:
administrator

Password:
********

Welcome to Linux Server

$
```

---

## Telnet Analysis Workflow

```text
Locate Telnet Traffic
         │
         ▼
Verify TCP Port 23
         │
         ▼
Inspect Login Process
         │
         ▼
Review Commands
         │
         ▼
Analyze Session Activity
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Login Failure | Username and password exchange |
| Unauthorized Access | Remote login attempts |
| Command Execution | Plaintext commands |
| Session Duration | Connection timestamps |
| Legacy Device Management | Administrative sessions |

---

## Telnet vs SSH

| Feature | Telnet | SSH |
|---------|--------|-----|
| Encryption | No | Yes |
| Authentication | Plaintext | Encrypted |
| Default Port | TCP 23 | TCP 22 |
| Data Integrity | No | Yes |
| Recommended Today | No | Yes |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Repeated Login Attempts | Brute Force Attack |
| Unknown Remote Connections | Unauthorized Access |
| Plaintext Passwords | Insecure Configuration |
| Long Administrative Sessions | Persistent Remote Access |
| External Telnet Traffic | Legacy Service Exposure |

---

## Best Practices

- Replace Telnet with SSH whenever possible.
- Disable Telnet on production systems.
- Monitor TCP port 23 for unauthorized access.
- Investigate plaintext credentials immediately.
- Restrict legacy Telnet access using firewalls and ACLs.

---

## Notes

- Telnet operates at Layer 7 (Application Layer).
- Telnet uses TCP port 23.
- All authentication credentials and commands are transmitted in plaintext.
- Telnet is considered insecure for modern networks.
- Wireshark can fully reconstruct Telnet sessions because the protocol is not encrypted.

---

# 27. Secure Sockets Layer (SSL)

Secure Sockets Layer (SSL) is a cryptographic protocol that was originally developed to secure communications over computer networks. Although SSL has been deprecated and replaced by Transport Layer Security (TLS), analysts still encounter SSL traffic in legacy applications, outdated servers, and historical packet captures.

Understanding SSL helps identify insecure configurations and legacy systems that require upgrades.

---

## SSL Communication Flow

```text
Client
   │
   │ Client Hello
   ▼
Server
   │
   │ Server Hello
   │ Certificate
   ▼
Key Exchange
   │
   ▼
Encrypted Communication
```

---

## SSL Protocol Versions

| Version | Status |
|----------|--------|
| SSL 2.0 | Obsolete |
| SSL 3.0 | Obsolete |
| TLS 1.0 | Deprecated |
| TLS 1.1 | Deprecated |
| TLS 1.2 | Supported |
| TLS 1.3 | Recommended |

---

## SSL Handshake Process

| Step | Description |
|------|-------------|
| Client Hello | Client proposes supported SSL/TLS versions and cipher suites. |
| Server Hello | Server selects protocol version and cipher suite. |
| Certificate | Server presents its digital certificate. |
| Key Exchange | Shared encryption keys are negotiated. |
| Finished | Secure communication begins. |

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `ssl` | Display legacy SSL packets. |
| `tls` | Display TLS traffic. |
| `ssl.record` | SSL record layer packets. |
| `tls.handshake` | TLS handshake packets. |
| `tcp.port == 443` | HTTPS traffic. |

---

## SSL Record Types

| Record Type | Description |
|-------------|-------------|
| Handshake | Negotiates a secure session. |
| Change Cipher Spec | Switches to encrypted communication. |
| Alert | Reports errors or warnings. |
| Application Data | Encrypted application payload. |

---

## Example SSL Handshake

```text
Client Hello

↓

Server Hello

↓

Certificate

↓

Key Exchange

↓

Finished

↓

Encrypted Data
```

---

## SSL Analysis Workflow

```text
Locate SSL/TLS Session
         │
         ▼
Identify Protocol Version
         │
         ▼
Inspect Certificate
         │
         ▼
Verify Cipher Suite
         │
         ▼
Review Encrypted Session
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Legacy Web Server | SSL Version |
| Certificate Problems | Certificate Chain |
| Weak Encryption | Cipher Suites |
| Failed Handshake | Alert Messages |
| HTTPS Troubleshooting | TLS Negotiation |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| SSL 2.0 or SSL 3.0 Usage | Legacy or Vulnerable System |
| Weak Cipher Suites | Insecure Configuration |
| Self-Signed Certificate | Internal Service or Potential MITM |
| Frequent Handshake Failures | TLS Misconfiguration |
| Expired Certificate | Certificate Management Issue |

---

## Best Practices

- Disable SSL 2.0 and SSL 3.0.
- Upgrade legacy systems to TLS 1.3 whenever possible.
- Monitor weak cipher suites.
- Verify certificate validity and trust chains.
- Investigate deprecated protocol usage.

---

## Notes

- SSL operates above TCP and below application protocols.
- SSL has been officially deprecated and replaced by TLS.
- Modern browsers no longer support SSL 2.0 or SSL 3.0.
- Legacy packet captures may still contain SSL traffic.
- Wireshark can decode SSL/TLS handshake information, certificates, and protocol metadata, but encrypted application data requires session keys for decryption.

---

# 28. Internet Relay Chat (IRC)

Internet Relay Chat (IRC) is a text-based Application Layer protocol designed for real-time communication over the Internet. Users connect to IRC servers, join channels, exchange messages, and communicate privately with other users.

Although IRC usage has declined in favor of modern messaging platforms, it is still encountered in legacy environments, open-source communities, penetration testing labs, and malware command-and-control (C2) infrastructures.

---

## IRC Communication Flow

```text
IRC Client
      │
      │ TCP Connection
      ▼
IRC Server
      │
      │ User Authentication
      ▼
Channel Join
      │
      ▼
Chat Messages
```

---

## Default IRC Ports

| Port | Purpose |
|------|---------|
| TCP 6667 | Standard IRC |
| TCP 6697 | IRC over TLS (Secure IRC) |

---

## IRC Architecture

```text
Client A
      │
      ▼
 IRC Server
      ▲
      │
Client B
```

---

## Common IRC Commands

| Command | Description |
|---------|-------------|
| NICK | Set nickname. |
| USER | Register user information. |
| JOIN | Join a channel. |
| PART | Leave a channel. |
| PRIVMSG | Send a private or channel message. |
| NOTICE | Send informational messages. |
| QUIT | Disconnect from the server. |
| PING | Connection keep-alive. |
| PONG | Response to PING. |

---

## Common IRC Display Filters

| Filter | Description |
|--------|-------------|
| `irc` | Display IRC traffic. |
| `tcp.port == 6667` | Standard IRC traffic. |
| `tcp.port == 6697` | Secure IRC traffic. |
| `tcp.stream` | Follow IRC conversation. |

---

## Example IRC Session

```text
NICK analyst

USER analyst 0 * :Security Analyst

JOIN #wireshark

PRIVMSG #wireshark :Hello everyone!

PING

PONG

QUIT
```

---

## IRC Analysis Workflow

```text
Locate IRC Session
        │
        ▼
Inspect Connection
        │
        ▼
Identify Nickname
        │
        ▼
Review Channel Activity
        │
        ▼
Analyze Messages
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Chat Communication | PRIVMSG packets |
| User Login | NICK and USER commands |
| Channel Activity | JOIN and PART commands |
| Connection Stability | PING/PONG messages |
| Malware Analysis | IRC C2 communication |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Unknown IRC Server | Malware Command & Control |
| Continuous IRC Connections | Bot Communication |
| Long-Lived IRC Sessions | Persistent Remote Control |
| Numerous PRIVMSG Commands | Automated Bot Activity |
| External IRC Traffic | Unauthorized Communication |

---

## Best Practices

- Verify the destination IRC server.
- Monitor long-running IRC sessions.
- Investigate unexpected IRC traffic in enterprise environments.
- Correlate IRC activity with DNS and TCP sessions.
- Inspect encrypted IRC connections separately when TLS is used.

---

## Notes

- IRC operates at Layer 7 (Application Layer).
- Standard IRC commonly uses TCP port 6667.
- Secure IRC (IRCS) commonly uses TCP port 6697.
- IRC supports both public channels and private messaging.
- Wireshark can decode IRC commands and conversations when traffic is not encrypted.
- IRC is frequently encountered in malware analysis due to its historical use as a Command-and-Control (C2) channel.

---

# 29. Internet Control Message Protocol Version 6 (ICMPv6)

Internet Control Message Protocol Version 6 (ICMPv6) is an essential network protocol used by IPv6 for error reporting, diagnostics, address resolution, router discovery, and neighbor discovery. Unlike IPv4, where ARP performs address resolution separately, IPv6 integrates these functions directly into ICMPv6.

ICMPv6 is fundamental to IPv6 network operation and is required for Neighbor Discovery Protocol (NDP), Stateless Address Autoconfiguration (SLAAC), Path MTU Discovery, and Router Discovery.

---

## ICMPv6 Communication Flow

```text
Host A
   │
   │ Echo Request
   ▼
Router / Host B
   │
   │ Echo Reply
   ▼
Host A
```

---

## ICMPv6 Packet Structure

| Field | Description |
|--------|-------------|
| Type | ICMPv6 message type |
| Code | Subtype information |
| Checksum | Error detection |
| Message Body | Depends on the message type |

---

## Common ICMPv6 Message Types

| Type | Description |
|------|-------------|
| 1 | Destination Unreachable |
| 2 | Packet Too Big |
| 3 | Time Exceeded |
| 4 | Parameter Problem |
| 128 | Echo Request |
| 129 | Echo Reply |
| 133 | Router Solicitation |
| 134 | Router Advertisement |
| 135 | Neighbor Solicitation |
| 136 | Neighbor Advertisement |
| 137 | Redirect |

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `icmpv6` | Display all ICMPv6 packets |
| `ipv6.nxt == 58` | ICMPv6 Next Header |
| `icmpv6.type == 128` | Echo Request |
| `icmpv6.type == 129` | Echo Reply |
| `icmpv6.type == 133` | Router Solicitation |
| `icmpv6.type == 134` | Router Advertisement |
| `icmpv6.type == 135` | Neighbor Solicitation |
| `icmpv6.type == 136` | Neighbor Advertisement |

---

## Echo Request / Reply

```text
Host A

Echo Request
────────────►

             Host B

Echo Reply
◄────────────
```

---

## Router Discovery

```text
Host

Router Solicitation
────────────►

Router

Router Advertisement
◄────────────
```

---

## Neighbor Discovery

```text
Host A

Neighbor Solicitation
────────────►

Host B

Neighbor Advertisement
◄────────────
```

---

## ICMPv6 Analysis Workflow

```text
Locate ICMPv6 Packet
         │
         ▼
Determine Message Type
         │
         ▼
Inspect Source/Destination
         │
         ▼
Analyze Neighbor Discovery
         │
         ▼
Verify IPv6 Connectivity
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| IPv6 Connectivity | Echo Request / Reply |
| Router Discovery | Router Advertisement |
| Address Resolution | Neighbor Solicitation |
| Duplicate Address Detection | Neighbor Discovery |
| MTU Issues | Packet Too Big |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Excessive Neighbor Solicitation | Neighbor Discovery Attack |
| Fake Router Advertisement | Rogue IPv6 Router |
| Large Number of Echo Requests | ICMP Flood |
| Unexpected Redirect Messages | Traffic Manipulation |
| Numerous Packet Too Big Messages | MTU Misconfiguration or Attack |

---

## Best Practices

- Monitor Router Advertisement messages.
- Detect rogue IPv6 routers.
- Validate Neighbor Discovery traffic.
- Investigate excessive ICMPv6 activity.
- Correlate ICMPv6 traffic with IPv6 routing behavior.

---

## Notes

- ICMPv6 operates at Layer 3 (Network Layer).
- ICMPv6 replaces several IPv4 mechanisms including ARP.
- Neighbor Discovery is implemented using ICMPv6.
- Router discovery and SLAAC depend on ICMPv6.
- Wireshark provides detailed decoding for all ICMPv6 message types.

---

# 30. Neighbor Discovery Protocol (NDP)

Neighbor Discovery Protocol (NDP) is an IPv6 protocol used for discovering neighboring devices, resolving IPv6 addresses to MAC addresses, identifying routers, detecting duplicate IP addresses, and automatically configuring IPv6 hosts.

Unlike IPv4, which relies on ARP for address resolution, IPv6 performs these operations through ICMPv6-based Neighbor Discovery messages.

---

## NDP Communication Overview

```text
Host A
   │
   │ Neighbor Solicitation (NS)
   ▼
Host B
   │
   │ Neighbor Advertisement (NA)
   ▼
Host A
```

---

## NDP Functions

| Function | Description |
|----------|-------------|
| Address Resolution | Maps IPv6 addresses to MAC addresses |
| Neighbor Discovery | Detects nearby IPv6 devices |
| Router Discovery | Finds available IPv6 routers |
| Prefix Discovery | Learns network prefixes |
| Duplicate Address Detection (DAD) | Checks for duplicate IPv6 addresses |
| Redirect | Learns better routes from routers |

---

## ICMPv6 Messages Used by NDP

| Type | Message |
|------|---------|
| 133 | Router Solicitation (RS) |
| 134 | Router Advertisement (RA) |
| 135 | Neighbor Solicitation (NS) |
| 136 | Neighbor Advertisement (NA) |
| 137 | Redirect |

---

## Neighbor Discovery Process

```text
Host A
   │
   │ Neighbor Solicitation
   ▼
Host B

Host B
   │
   │ Neighbor Advertisement
   ▼
Host A

Communication Starts
```

---

## Duplicate Address Detection (DAD)

```text
Host

Generate IPv6 Address
        │
        ▼
Neighbor Solicitation
        │
        ▼
Any Response?
     │
 ┌───┴────┐
 │        │
No       Yes
 │        │
 ▼        ▼
Address  Duplicate
Valid    Address
```

---

## Router Discovery

```text
Host

Router Solicitation
────────────►

Router

Router Advertisement
◄────────────
```

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `icmpv6.type == 133` | Router Solicitation |
| `icmpv6.type == 134` | Router Advertisement |
| `icmpv6.type == 135` | Neighbor Solicitation |
| `icmpv6.type == 136` | Neighbor Advertisement |
| `icmpv6.type == 137` | Redirect |
| `icmpv6` | All ICMPv6 traffic |
| `ipv6` | IPv6 traffic |

---

## NDP Flags (Neighbor Advertisement)

| Flag | Meaning |
|------|---------|
| R | Router |
| S | Solicited |
| O | Override |

---

## NDP Analysis Workflow

```text
Locate ICMPv6 Packets
         │
         ▼
Identify NDP Messages
         │
         ▼
Inspect Source and Target IPv6 Addresses
         │
         ▼
Verify Neighbor Advertisement
         │
         ▼
Confirm Successful Discovery
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| IPv6 Address Resolution | Neighbor Solicitation / Advertisement |
| Router Discovery | Router Advertisement |
| Duplicate Address Detection | Neighbor Solicitation without Reply |
| SLAAC Configuration | Router Advertisement Options |
| IPv6 Connectivity Issues | Missing Neighbor Advertisement |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Excessive Neighbor Solicitations | Neighbor Discovery Flood |
| Numerous Router Advertisements | Rogue Router Attack |
| Fake Neighbor Advertisements | Neighbor Spoofing |
| Frequent Redirect Messages | Traffic Manipulation |
| Duplicate IPv6 Addresses | Address Conflict |

---

## Best Practices

- Monitor Router Advertisement messages.
- Detect unauthorized IPv6 routers.
- Investigate excessive Neighbor Solicitation traffic.
- Validate Neighbor Advertisement responses.
- Monitor Duplicate Address Detection failures.
- Use RA Guard where supported by network equipment.

---

## Notes

- NDP operates at Layer 3 (Network Layer).
- NDP replaces ARP in IPv6 networks.
- NDP is implemented entirely through ICMPv6.
- SLAAC depends on Router Advertisement messages.
- Wireshark fully decodes Neighbor Discovery messages, including flags, options, and address information.

---

# 31. IEEE 802.1Q (VLAN)

IEEE 802.1Q is the networking standard used to implement Virtual Local Area Networks (VLANs) on Ethernet networks. VLANs logically divide a physical network into multiple isolated broadcast domains, improving security, performance, and network management.

An IEEE 802.1Q header is inserted into the Ethernet frame, allowing switches to identify which VLAN a frame belongs to.

---

## VLAN Communication

```text
PC A (VLAN 10)
       │
       ▼
Switch
       │
       │ VLAN Tag (10)
       ▼
Trunk Link
       │
       ▼
Switch
       │
       ▼
PC B (VLAN 10)
```

---

## IEEE 802.1Q Frame Structure

```text
+-------------+-------------+---------+-------------+---------+
| Destination | Source MAC  | 802.1Q  | EtherType   | Payload |
| MAC Address | Address     | Tag     |             |         |
+-------------+-------------+---------+-------------+---------+
```

---

## VLAN Tag Structure

| Field | Size | Description |
|--------|------|-------------|
| TPID | 16 bits | Tag Protocol Identifier (0x8100) |
| PCP | 3 bits | Priority Code Point (QoS) |
| DEI | 1 bit | Drop Eligible Indicator |
| VLAN ID | 12 bits | VLAN Identifier (1-4094) |

---

## VLAN ID Ranges

| VLAN ID | Description |
|---------|-------------|
| 0 | Priority Tag |
| 1 | Default VLAN |
| 2-1001 | Normal VLANs |
| 1002-1005 | Reserved (Legacy) |
| 1006-4094 | Extended VLAN Range |
| 4095 | Reserved |

---

## Access Port vs Trunk Port

| Feature | Access Port | Trunk Port |
|---------|-------------|------------|
| VLAN Support | Single VLAN | Multiple VLANs |
| VLAN Tag | Removed | Preserved |
| Typical Device | PC, Printer | Switch, Router, Firewall |
| Frame Type | Untagged | Tagged |

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `vlan` | Display VLAN traffic |
| `vlan.id == 10` | VLAN ID 10 |
| `vlan.priority` | VLAN Priority |
| `eth.type == 0x8100` | IEEE 802.1Q Frames |
| `eth` | Ethernet Traffic |

---

## Example VLAN Packet

```text
Ethernet II

Destination MAC:
00:11:22:33:44:55

Source MAC:
AA:BB:CC:DD:EE:FF

802.1Q VLAN

Priority:
0

VLAN ID:
20

EtherType:
IPv4
```

---

## VLAN Analysis Workflow

```text
Locate Ethernet Frame
         │
         ▼
Check for VLAN Tag
         │
         ▼
Inspect VLAN ID
         │
         ▼
Verify EtherType
         │
         ▼
Analyze Communication
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| VLAN Misconfiguration | Incorrect VLAN ID |
| Inter-VLAN Routing | Tagged Frames |
| Missing VLAN Tag | Access Port Issue |
| Trunk Problems | Multiple VLAN IDs |
| Broadcast Issues | VLAN Membership |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Unexpected VLAN ID | Misconfiguration or VLAN Hopping Attempt |
| Multiple Unknown VLANs | Unauthorized Network Changes |
| Missing VLAN Tags | Incorrect Switch Configuration |
| Broadcast Traffic Across VLANs | VLAN Isolation Failure |
| Duplicate VLAN IDs | Configuration Error |

---

## Best Practices

- Use dedicated VLANs for different network segments.
- Restrict VLANs allowed on trunk ports.
- Disable unused switch ports.
- Monitor unexpected VLAN IDs.
- Implement VLAN hopping protections.
- Document VLAN assignments across the network.

---

## Notes

- IEEE 802.1Q operates at Layer 2 (Data Link Layer).
- VLAN tagging adds a 4-byte header to Ethernet frames.
- VLAN IDs range from 1 to 4094.
- Trunk ports carry traffic for multiple VLANs, while access ports belong to a single VLAN.
- Wireshark automatically detects and decodes IEEE 802.1Q tags, including VLAN ID, priority, and encapsulated protocol.

---

# 32. Spanning Tree Protocol (STP)

Spanning Tree Protocol (STP) is a Layer 2 protocol defined in IEEE 802.1D that prevents switching loops in Ethernet networks. Without STP, redundant links between switches can create broadcast storms, MAC address table instability, and multiple frame copies, potentially bringing down the entire network.

STP detects redundant paths, elects a Root Bridge, and blocks unnecessary links while keeping them available as backup paths.

---

## STP Network Topology

```text
          Root Bridge
             Switch A
            /        \
           /          \
          /            \
    Switch B -------- Switch C
           \          /
            \        /
             \______/

Blocked Link
```

---

## STP Operation

```text
Network Starts
        │
        ▼
Root Bridge Election
        │
        ▼
Path Cost Calculation
        │
        ▼
Port Roles Assigned
        │
        ▼
Redundant Links Blocked
```

---

## Bridge ID Structure

| Field | Description |
|--------|-------------|
| Bridge Priority | Determines bridge preference |
| Extended System ID | VLAN Identifier |
| MAC Address | Unique switch identifier |

---

## Port Roles

| Role | Description |
|------|-------------|
| Root Port (RP) | Best path toward the Root Bridge |
| Designated Port (DP) | Forwards traffic for a network segment |
| Alternate Port | Backup path to the Root Bridge |
| Backup Port | Backup for a Designated Port |

---

## Port States (IEEE 802.1D)

| State | Description |
|--------|-------------|
| Disabled | Port is administratively down |
| Blocking | Receives BPDUs but does not forward traffic |
| Listening | Determines network topology |
| Learning | Learns MAC addresses |
| Forwarding | Sends and receives frames |

---

## BPDU (Bridge Protocol Data Unit)

```text
+----------------------+
| Protocol Identifier  |
+----------------------+
| Protocol Version     |
+----------------------+
| BPDU Type            |
+----------------------+
| Flags                |
+----------------------+
| Root Bridge ID       |
+----------------------+
| Root Path Cost       |
+----------------------+
| Bridge ID            |
+----------------------+
| Port ID              |
+----------------------+
| Timers               |
+----------------------+
```

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `stp` | Display STP packets |
| `stp.root` | Root Bridge information |
| `stp.flags` | STP flags |
| `llc` | Logical Link Control frames |
| `eth.dst == 01:80:c2:00:00:00` | STP multicast destination MAC |

---

## Root Bridge Election

```text
Switch A
Priority: 32768

Switch B
Priority: 4096

Switch C
Priority: 8192

↓

Root Bridge

Switch B
```

---

## STP Analysis Workflow

```text
Locate STP Packets
        │
        ▼
Identify Root Bridge
        │
        ▼
Verify Port Roles
        │
        ▼
Inspect Port States
        │
        ▼
Analyze Network Topology
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Switching Loop | BPDU activity |
| Root Bridge Election | Lowest Bridge ID |
| Port Blocking | Port State |
| Network Convergence | STP timers |
| Redundant Links | Alternate ports |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Frequent Topology Changes | Unstable Network |
| Unexpected Root Bridge | Rogue Switch |
| Missing BPDUs | STP Disabled |
| Constant Port State Changes | Loop or Link Flapping |
| Duplicate Bridge IDs | Configuration Error |

---

## Best Practices

- Configure a predictable Root Bridge by setting bridge priorities.
- Enable BPDU Guard on access ports.
- Use Root Guard to prevent unauthorized Root Bridge elections.
- Monitor topology change notifications (TCNs).
- Disable unused switch ports.
- Regularly verify STP status across all switches.

---

## Notes

- STP operates at Layer 2 (Data Link Layer).
- STP is defined in IEEE 802.1D.
- STP prevents Layer 2 switching loops.
- STP uses Bridge Protocol Data Units (BPDUs) to exchange topology information.
- Wireshark can decode BPDUs, Root Bridge elections, port roles, timers, and topology changes for troubleshooting switched Ethernet networks.

---

# 33. Link Layer Discovery Protocol (LLDP)

Link Layer Discovery Protocol (LLDP) is a vendor-neutral Layer 2 protocol standardized by IEEE 802.1AB. It allows network devices to advertise their identity, capabilities, configuration, and neighboring information to directly connected devices.

Unlike Cisco Discovery Protocol (CDP), LLDP is supported by equipment from multiple vendors, making it widely used in heterogeneous enterprise networks.

---

## LLDP Communication Flow

```text
Switch A
   │
   │ LLDP Advertisement
   ▼
Switch B
   │
   │ LLDP Advertisement
   ▼
Neighbor Information Updated
```

---

## LLDP Architecture

```text
+----------------------+
| Application          |
+----------------------+
| LLDP Agent           |
+----------------------+
| Ethernet (Layer 2)   |
+----------------------+
| Physical Layer       |
+----------------------+
```

---

## Default Ethernet Type

| Value | Description |
|-------|-------------|
| 0x88CC | LLDP EtherType |

---

## LLDP Destination MAC Address

| MAC Address | Description |
|-------------|-------------|
| 01:80:C2:00:00:0E | LLDP Multicast Address |

---

## Common LLDP TLVs (Type-Length-Value)

| TLV | Description |
|-----|-------------|
| Chassis ID | Unique identifier of the sending device |
| Port ID | Sending interface |
| Time To Live (TTL) | Validity period of the information |
| Port Description | Interface description |
| System Name | Hostname of the device |
| System Description | Device model and operating system |
| System Capabilities | Supported functions |
| Management Address | Device management IP address |

---

## LLDP Packet Structure

```text
Ethernet Header

↓

LLDPDU

↓

TLV 1

↓

TLV 2

↓

TLV 3

↓

...

↓

End of LLDPDU
```

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `lldp` | Display all LLDP packets |
| `eth.type == 0x88cc` | LLDP Ethernet frames |
| `lldp.tlv.type` | Display TLV types |
| `eth.dst == 01:80:c2:00:00:0e` | LLDP destination MAC |

---

## Example LLDP Information

```text
System Name:
Core-SW-01

Port ID:
GigabitEthernet1/0/24

System Description:
Cisco Catalyst 9300

Management Address:
192.168.10.1
```

---

## LLDP Analysis Workflow

```text
Locate LLDP Frame
         │
         ▼
Inspect Chassis ID
         │
         ▼
Verify Port ID
         │
         ▼
Check System Information
         │
         ▼
Map Neighbor Relationship
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Switch Discovery | Chassis ID |
| Port Identification | Port ID |
| Network Documentation | System Name |
| Topology Mapping | Neighbor Information |
| Management Access | Management Address |

---

## LLDP vs CDP

| Feature | LLDP | CDP |
|---------|------|-----|
| Standard | IEEE 802.1AB | Cisco Proprietary |
| Vendor Support | Multi-Vendor | Cisco Only |
| Layer | Layer 2 | Layer 2 |
| EtherType | 0x88CC | SNAP Encapsulation |
| Recommended | Yes | Cisco Networks |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Unknown Neighbor Device | Unauthorized Device |
| Unexpected Management Address | Rogue Switch |
| Frequent LLDP Changes | Interface Instability |
| Incorrect System Name | Device Misconfiguration |
| Missing LLDP Advertisements | LLDP Disabled or Link Failure |

---

## Best Practices

- Enable LLDP on managed network devices.
- Periodically review LLDP neighbor tables.
- Verify management IP addresses advertised through LLDP.
- Disable LLDP on ports where device discovery is unnecessary.
- Use LLDP information to simplify troubleshooting and topology mapping.

---

## Notes

- LLDP operates at Layer 2 (Data Link Layer).
- LLDP is defined in IEEE 802.1AB.
- LLDP uses EtherType **0x88CC**.
- LLDP advertisements are exchanged only between directly connected neighbors.
- Wireshark can decode all LLDP TLVs, making it an excellent tool for discovering network topology and verifying device configurations.

---

# 34. Cisco Discovery Protocol (CDP)

Cisco Discovery Protocol (CDP) is a Cisco proprietary Layer 2 protocol used by Cisco devices to discover directly connected Cisco neighbors. CDP exchanges information such as device identity, interface details, IP addresses, software versions, and platform information without requiring IP connectivity.

Network administrators commonly use CDP for topology discovery, troubleshooting, inventory management, and network documentation.

---

## CDP Communication Flow

```text
Cisco Switch A
      │
      │ CDP Advertisement
      ▼
Cisco Switch B
      │
      │ CDP Advertisement
      ▼
Neighbor Information Updated
```

---

## CDP Architecture

```text
+----------------------+
| Application          |
+----------------------+
| CDP Process          |
+----------------------+
| SNAP                |
+----------------------+
| Ethernet (Layer 2)   |
+----------------------+
| Physical Layer       |
+----------------------+
```

---

## CDP Characteristics

| Feature | Description |
|----------|-------------|
| Standard | Cisco Proprietary |
| Layer | Layer 2 |
| IP Required | No |
| Default Interval | 60 seconds |
| Hold Time | 180 seconds |

---

## Information Advertised by CDP

| Information | Description |
|-------------|-------------|
| Device ID | Hostname of the Cisco device |
| Port ID | Local interface |
| Platform | Device model |
| Software Version | Cisco IOS/NX-OS version |
| Capabilities | Router, Switch, Phone, etc. |
| Management Address | Management IP |
| Native VLAN | Native VLAN ID |
| Duplex Mode | Half/Full Duplex |
| Power Information | PoE capabilities |

---

## CDP Packet Structure

```text
Ethernet Frame

↓

SNAP Header

↓

CDP Header

↓

TLV 1

↓

TLV 2

↓

TLV 3

↓

...

↓

End of CDP Packet
```

---

## Common CDP TLVs

| TLV | Description |
|-----|-------------|
| Device ID | Device hostname |
| Address | Management IP |
| Port ID | Sending interface |
| Capabilities | Device functions |
| IOS Version | Cisco software version |
| Platform | Hardware model |
| Native VLAN | VLAN configuration |
| Duplex | Duplex setting |

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `cdp` | Display all CDP packets |
| `cdp.deviceid` | Filter by Device ID |
| `cdp.portid` | Filter by Port ID |
| `eth` | Ethernet frames |

---

## Example CDP Advertisement

```text
Device ID:
CORE-SW01

Platform:
Cisco Catalyst 9300

Software Version:
Cisco IOS XE 17.x

Port ID:
GigabitEthernet1/0/24

Management Address:
192.168.1.1
```

---

## CDP Analysis Workflow

```text
Locate CDP Packet
         │
         ▼
Identify Device ID
         │
         ▼
Inspect Platform
         │
         ▼
Verify Interface
         │
         ▼
Map Neighbor Device
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Network Discovery | Device ID |
| Interface Mapping | Port ID |
| Inventory Collection | Platform |
| Cisco Device Identification | IOS Version |
| Management Access | Management Address |

---

## CDP vs LLDP

| Feature | CDP | LLDP |
|---------|-----|------|
| Standard | Cisco Proprietary | IEEE 802.1AB |
| Vendor Support | Cisco Only | Multi-Vendor |
| Layer | Layer 2 | Layer 2 |
| Default Advertisement | 60 Seconds | 30 Seconds |
| Recommended | Cisco Networks | Mixed Environments |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Unknown Cisco Device | Unauthorized Network Device |
| Unexpected Management IP | Rogue Switch |
| Frequent CDP Changes | Interface Flapping |
| Missing CDP Advertisements | CDP Disabled |
| Incorrect Platform Information | Device Misconfiguration |

---

## Best Practices

- Enable CDP only where Cisco neighbor discovery is required.
- Disable CDP on Internet-facing or untrusted interfaces.
- Regularly verify advertised management addresses.
- Use CDP information for network documentation.
- Monitor unexpected Cisco devices joining the network.

---

## Notes

- CDP operates at Layer 2 (Data Link Layer).
- CDP is a Cisco proprietary protocol.
- CDP does not require IP connectivity.
- CDP exchanges information only with directly connected Cisco devices.
- Wireshark can decode CDP advertisements, including device identity, platform, interfaces, capabilities, and software version, making it useful for Cisco network discovery and troubleshooting.

---

# 35. Generic Routing Encapsulation (GRE)

Generic Routing Encapsulation (GRE) is a tunneling protocol developed by Cisco that encapsulates a wide variety of network layer protocols inside virtual point-to-point tunnels. GRE itself does not provide encryption or authentication; instead, it is commonly combined with IPsec to create secure VPN solutions.

GRE is frequently used for site-to-site VPNs, routing protocol transport, multicast traffic, and connecting remote enterprise networks.

---

## GRE Communication Flow

```text
Site A
   │
   │ Original IP Packet
   ▼
GRE Tunnel
   │
   │ Encapsulated Packet
   ▼
Site B
   │
   │ Decapsulation
   ▼
Original IP Packet
```

---

## GRE Encapsulation

```text
+----------------------+
| Outer IP Header      |
+----------------------+
| GRE Header           |
+----------------------+
| Inner IP Header      |
+----------------------+
| Original Payload     |
+----------------------+
```

---

## GRE Header Structure

| Field | Description |
|--------|-------------|
| Flags | GRE options and control bits |
| Version | GRE protocol version |
| Protocol Type | Encapsulated protocol (IPv4, IPv6, MPLS, etc.) |
| Checksum *(Optional)* | Error detection |
| Key *(Optional)* | Tunnel identification |
| Sequence Number *(Optional)* | Packet ordering |

---

## GRE Characteristics

| Feature | Description |
|----------|-------------|
| RFC | RFC 2784 |
| Layer | Layer 3 (Network Layer) |
| Encryption | No |
| Authentication | No |
| Multicast Support | Yes |
| Routing Protocol Support | Yes |

---

## Common Encapsulated Protocols

| Protocol | Supported |
|-----------|-----------|
| IPv4 | Yes |
| IPv6 | Yes |
| MPLS | Yes |
| OSPF | Yes |
| EIGRP | Yes |
| Multicast Traffic | Yes |

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `gre` | Display GRE packets |
| `ip.proto == 47` | GRE protocol number |
| `gre.proto` | GRE encapsulated protocol |
| `ip` | Outer IP packets |

---

## Example GRE Packet

```text
Outer IP Header

↓

GRE Header

↓

Inner IPv4 Packet

↓

TCP

↓

HTTP Request
```

---

## GRE Analysis Workflow

```text
Locate GRE Packet
         │
         ▼
Verify Outer IP Header
         │
         ▼
Inspect GRE Header
         │
         ▼
Identify Encapsulated Protocol
         │
         ▼
Analyze Inner Packet
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Site-to-Site VPN | GRE Tunnel Endpoints |
| Routing Protocol Transport | Inner Routing Packets |
| Tunnel Failure | Missing GRE Traffic |
| Packet Loss | Sequence Numbers |
| Encapsulation Errors | GRE Header |

---

## GRE vs IPsec

| Feature | GRE | IPsec |
|---------|-----|-------|
| Encryption | No | Yes |
| Authentication | No | Yes |
| Tunneling | Yes | Yes |
| Multicast Support | Yes | Limited |
| Routing Protocol Support | Yes | Limited Without GRE |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Unknown GRE Tunnel | Unauthorized VPN |
| Excessive GRE Traffic | Tunnel Misconfiguration |
| Unexpected Tunnel Endpoints | Rogue Connection |
| Inner Private Networks | Hidden Network Communication |
| Large Encapsulated Traffic | Potential Data Exfiltration |

---

## Best Practices

- Use GRE together with IPsec when confidentiality is required.
- Monitor GRE tunnel endpoints regularly.
- Verify encapsulated routing protocols.
- Restrict GRE traffic using firewall policies.
- Investigate unexpected GRE tunnels in enterprise environments.

---

## Notes

- GRE operates at Layer 3 (Network Layer).
- GRE uses **IP Protocol Number 47**, not TCP or UDP ports.
- GRE provides tunneling but does not provide encryption or authentication.
- GRE is commonly paired with IPsec to build secure site-to-site VPNs.
- Wireshark can decode both the GRE header and the encapsulated protocol, making tunnel troubleshooting significantly easier.

---

# 36. Multi-Protocol Label Switching (MPLS)

Multi-Protocol Label Switching (MPLS) is a high-performance packet forwarding technology that directs packets using short labels instead of traditional IP routing table lookups. By forwarding packets based on labels, MPLS reduces routing overhead and improves network efficiency.

MPLS is widely deployed by Internet Service Providers (ISPs), enterprise WANs, data centers, and VPN infrastructures to deliver scalable, low-latency, and traffic-engineered networks.

---

## MPLS Communication Flow

```text
Client
   │
   ▼
Ingress Router (LER)
   │
   │ Push Label
   ▼
MPLS Core (LSR)
   │
   │ Swap Label
   ▼
Egress Router (LER)
   │
   │ Pop Label
   ▼
Destination Network
```

---

## MPLS Architecture

```text
Customer Network

        │

        ▼

Ingress LER

        │

Push Label

        ▼

LSR

        │

Swap Label

        ▼

LSR

        │

Swap Label

        ▼

Egress LER

        │

Pop Label

        ▼

Destination
```

---

## MPLS Header Structure

```text
+-----------+-----+---+------+
| Label     | TC  | S | TTL  |
+-----------+-----+---+------+
 20 bits     3     1   8 bits
```

---

## MPLS Header Fields

| Field | Description |
|--------|-------------|
| Label | Forwarding label assigned by MPLS |
| TC (Traffic Class) | Quality of Service (QoS) information |
| S (Bottom of Stack) | Indicates the last label in the stack |
| TTL | Prevents routing loops |

---

## MPLS Router Types

| Router | Description |
|---------|-------------|
| LER (Label Edge Router) | Adds or removes MPLS labels |
| LSR (Label Switch Router) | Switches labels inside the MPLS cloud |

---

## MPLS Label Operations

| Operation | Description |
|-----------|-------------|
| Push | Add a new label |
| Swap | Replace the current label |
| Pop | Remove the label |

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `mpls` | Display MPLS packets |
| `mpls.label` | Filter by MPLS label |
| `mpls.ttl` | Display TTL values |
| `mpls.exp` | Display Traffic Class (QoS) |
| `ip.proto` | Inspect encapsulated IP traffic |

---

## Example MPLS Packet

```text
Ethernet

↓

MPLS Label

↓

IPv4

↓

TCP

↓

HTTP
```

---

## Label Switching Example

```text
Ingress Router

Push Label 100
        │
        ▼

Core Router

Swap 100 → 205
        │
        ▼

Core Router

Swap 205 → 330
        │
        ▼

Egress Router

Pop Label

↓

Forward Native IP Packet
```

---

## MPLS Analysis Workflow

```text
Locate MPLS Packet
         │
         ▼
Inspect MPLS Label
         │
         ▼
Verify Label Stack
         │
         ▼
Check TTL
         │
         ▼
Analyze Encapsulated Traffic
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| MPLS VPN | Label Stack |
| Traffic Engineering | Label Changes |
| QoS Verification | Traffic Class |
| Routing Problems | Label Switching |
| Packet Loss | TTL Values |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Unexpected MPLS Labels | Routing Misconfiguration |
| Frequent Label Changes | MPLS Instability |
| Incorrect Label Stack | Configuration Error |
| Unexpected Tunnel Path | Routing Issue |
| TTL Anomalies | Forwarding Problems |

---

## MPLS vs Traditional IP Routing

| Feature | MPLS | Traditional IP |
|---------|------|----------------|
| Forwarding Method | Label Switching | IP Routing Lookup |
| Performance | High | Moderate |
| Traffic Engineering | Supported | Limited |
| QoS Support | Excellent | Good |
| VPN Support | Native MPLS VPN | Requires Additional Technologies |

---

## Best Practices

- Monitor MPLS label consistency across the network.
- Verify Traffic Class (QoS) values for critical applications.
- Periodically inspect Label Switched Paths (LSPs).
- Investigate unexpected label changes.
- Correlate MPLS traffic with routing protocol updates.
- Validate encapsulated traffic after label removal.

---

## Notes

- MPLS operates between **Layer 2 (Data Link)** and **Layer 3 (Network)**, often referred to as **Layer 2.5**.
- MPLS forwards packets based on labels instead of destination IP addresses.
- MPLS is commonly used for enterprise WANs, ISP backbones, and Layer 3 VPN services.
- MPLS supports Traffic Engineering (TE), Quality of Service (QoS), and Virtual Private Networks (VPNs).
- Wireshark can decode MPLS label stacks, Traffic Class values, TTL fields, and encapsulated protocols, making it valuable for troubleshooting provider and enterprise MPLS networks.

---

# 37. IEEE 802.11 (Wi-Fi)

IEEE 802.11 is the family of wireless networking standards used for Wireless Local Area Networks (WLANs). It enables devices such as laptops, smartphones, tablets, IoT devices, and access points (APs) to communicate over radio frequencies instead of physical Ethernet cables.

Wireshark provides extensive support for analyzing IEEE 802.11 frames, making it one of the most important tools for wireless troubleshooting, security assessments, and performance analysis.

---

## Wi-Fi Communication Overview

```text
Wireless Client
        │
        │ 802.11 Frames
        ▼
Access Point (AP)
        │
        │ Ethernet
        ▼
Switch
        │
        ▼
Router
        │
        ▼
Internet
```

---

## IEEE 802.11 Architecture

```text
+----------------------+
| Application Layer    |
+----------------------+
| Transport Layer      |
+----------------------+
| Network Layer        |
+----------------------+
| IEEE 802.11 MAC      |
+----------------------+
| IEEE 802.11 PHY      |
+----------------------+
| Radio Medium         |
+----------------------+
```

---

## Common IEEE 802.11 Standards

| Standard | Frequency | Maximum Data Rate |
|-----------|-----------|-------------------|
| 802.11a | 5 GHz | 54 Mbps |
| 802.11b | 2.4 GHz | 11 Mbps |
| 802.11g | 2.4 GHz | 54 Mbps |
| 802.11n (Wi-Fi 4) | 2.4 / 5 GHz | Up to 600 Mbps |
| 802.11ac (Wi-Fi 5) | 5 GHz | Several Gbps |
| 802.11ax (Wi-Fi 6 / 6E) | 2.4 / 5 / 6 GHz | Multi-Gigabit |

---

## Wi-Fi Frame Types

| Frame Type | Purpose |
|------------|---------|
| Management | Network discovery and management |
| Control | Coordinates wireless communication |
| Data | Carries user traffic |

---

## Common Management Frames

| Frame | Description |
|--------|-------------|
| Beacon | Advertises the wireless network |
| Probe Request | Searches for nearby networks |
| Probe Response | Responds to a probe request |
| Authentication | Starts authentication |
| Association Request | Client requests to join AP |
| Association Response | AP accepts or rejects client |
| Disassociation | Ends association |
| Deauthentication | Terminates authentication |

---

## IEEE 802.11 Frame Structure

```text
+----------------------+
| Frame Control        |
+----------------------+
| Duration             |
+----------------------+
| Receiver Address     |
+----------------------+
| Transmitter Address  |
+----------------------+
| BSSID                |
+----------------------+
| Sequence Control     |
+----------------------+
| Payload              |
+----------------------+
| FCS                  |
+----------------------+
```

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `wlan` | Display all Wi-Fi frames |
| `wlan.fc.type == 0` | Management frames |
| `wlan.fc.type == 1` | Control frames |
| `wlan.fc.type == 2` | Data frames |
| `wlan.bssid` | Filter by Access Point |
| `wlan.addr` | Filter by MAC address |
| `wlan.fc.subtype == 8` | Beacon frames |
| `wlan.fc.subtype == 4` | Probe Request |
| `wlan.fc.subtype == 5` | Probe Response |

---

## Wi-Fi Connection Process

```text
Client

↓

Beacon Discovery

↓

Probe Request

↓

Probe Response

↓

Authentication

↓

Association

↓

Data Transfer
```

---

## Wi-Fi Analysis Workflow

```text
Locate WLAN Traffic
         │
         ▼
Identify Access Point
         │
         ▼
Inspect Management Frames
         │
         ▼
Verify Authentication
         │
         ▼
Analyze Data Frames
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Client Cannot Connect | Authentication and Association Frames |
| Weak Wireless Signal | RSSI and Retransmissions |
| Roaming Between APs | Reassociation Frames |
| Slow Wireless Performance | Retransmissions and Data Rates |
| Network Discovery | Beacon Frames |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Excessive Deauthentication Frames | Deauthentication Attack |
| Multiple Fake SSIDs | Evil Twin Attack |
| Numerous Probe Requests | Wireless Scanning |
| Unexpected Access Point | Rogue AP |
| Excessive Retransmissions | RF Interference or Weak Signal |

---

## Best Practices

- Capture traffic using a wireless adapter that supports Monitor Mode.
- Record signal strength (RSSI) when troubleshooting.
- Monitor Beacon intervals and channel utilization.
- Investigate repeated authentication failures.
- Detect rogue access points and unauthorized clients.
- Correlate wireless captures with DHCP and DNS traffic.

---

## Notes

- IEEE 802.11 operates at **Layer 1 (Physical)** and **Layer 2 (Data Link)**.
- Wi-Fi communication occurs over radio frequencies rather than Ethernet cables.
- Wireless captures often require **Monitor Mode** to observe all nearby frames.
- Management frames reveal valuable information about wireless networks, clients, and access points.
- Wireshark can decode management, control, and data frames, making it indispensable for wireless troubleshooting and wireless security analysis.

---

# 38. Wi-Fi Protected Access (WPA / WPA2 / WPA3)

Wi-Fi Protected Access (WPA) is a family of wireless security protocols designed to protect IEEE 802.11 wireless networks. Each generation improves authentication, encryption, and resistance against attacks.

Understanding WPA protocols is essential for wireless security analysis, penetration testing, incident response, and Wireshark packet analysis.

---

## Evolution of Wi-Fi Security

```text
WEP
 │
 ▼
WPA
 │
 ▼
WPA2
 │
 ▼
WPA3
```

---

## WPA Versions

| Protocol | Year | Encryption | Status |
|----------|------|------------|--------|
| WEP | 1997 | RC4 | Obsolete |
| WPA | 2003 | TKIP | Deprecated |
| WPA2 | 2004 | AES-CCMP | Widely Used |
| WPA3 | 2018 | SAE + AES-GCMP | Recommended |

---

## Authentication Methods

| Method | Description |
|---------|-------------|
| Personal (PSK) | Uses a shared password. |
| Enterprise (802.1X) | Uses a RADIUS authentication server. |
| SAE | Modern password authentication used in WPA3. |

---

## WPA2 Four-Way Handshake

```text
Client
      │
      │ Message 1 (ANonce)
      ▼
Access Point
      │
      │ Message 2 (SNonce)
      ▼
Client
      │
      │ Message 3 (Install Keys)
      ▼
Access Point
      │
      │ Message 4 (Confirmation)
      ▼
Secure Communication
```

---

## WPA3 Authentication

```text
Client

↓

SAE Authentication

↓

Key Agreement

↓

Secure Association

↓

Encrypted Communication
```

---

## Encryption Comparison

| Protocol | Encryption |
|-----------|------------|
| WEP | RC4 |
| WPA | TKIP |
| WPA2 | AES-CCMP |
| WPA3 | AES-GCMP |

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `eapol` | WPA/WPA2 handshake packets |
| `wlan.rsn` | RSN (Robust Security Network) information |
| `wlan.fc.type_subtype == 0x08` | Beacon frames |
| `wlan.fc.type_subtype == 0x0b` | Authentication frames |
| `wlan_mgt.rsn.akms.type` | Authentication method |
| `wlan_mgt.rsn.pcs.type` | Encryption suite |

---

## WPA2 Handshake Analysis Workflow

```text
Locate EAPOL Frames
         │
         ▼
Verify Four Messages
         │
         ▼
Inspect RSN Information
         │
         ▼
Verify Cipher Suite
         │
         ▼
Analyze Authentication
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Failed Authentication | Missing EAPOL Messages |
| Incorrect Password | Handshake Failure |
| Weak Encryption | TKIP Usage |
| WPA3 Compatibility Issues | SAE Exchange |
| Client Connection Problems | Authentication Frames |

---

## WPA2 vs WPA3

| Feature | WPA2 | WPA3 |
|----------|-------|-------|
| Authentication | PSK / 802.1X | SAE / 802.1X |
| Offline Dictionary Attack Protection | No | Yes |
| Encryption | AES-CCMP | AES-GCMP |
| Security | High | Very High |
| Recommendation | Good | Best |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Numerous Authentication Failures | Password Guessing |
| Repeated EAPOL Exchanges | Client Connection Problems |
| TKIP Usage | Legacy or Weak Configuration |
| Unexpected Deauthentication Frames | Deauthentication Attack |
| Rogue Access Point | Evil Twin Attack |

---

## Best Practices

- Use WPA3 whenever supported.
- Disable WEP and WPA.
- Avoid TKIP-based encryption.
- Use strong passphrases for WPA2-Personal.
- Deploy WPA2/WPA3 Enterprise with 802.1X in corporate environments.
- Monitor authentication failures and wireless security events.

---

## Notes

- WPA security protocols operate at **Layer 2 (Data Link Layer)**.
- WPA2 introduced AES-CCMP as the standard encryption algorithm.
- WPA3 replaces PSK authentication with SAE for improved security.
- The **EAPOL Four-Way Handshake** is one of the most important packet sequences analyzed during wireless investigations.
- Wireshark can decode EAPOL frames, RSN information, cipher suites, authentication methods, and security capabilities, making it an essential tool for Wi-Fi security analysis.

---

# 39. Extensible Authentication Protocol (EAP / IEEE 802.1X)

Extensible Authentication Protocol (EAP) is an authentication framework used in wired and wireless networks. IEEE 802.1X defines Port-Based Network Access Control (PNAC), allowing only authenticated devices to access the network.

EAP is widely used in enterprise Wi-Fi (WPA2-Enterprise/WPA3-Enterprise), corporate LANs, universities, government networks, and data centers.

---

## IEEE 802.1X Architecture

```text
+-----------+      +---------------+      +----------------+
| Supplicant| ---> | Authenticator | ---> | Authentication |
| (Client)  |      | (Switch / AP) |      | Server (RADIUS)|
+-----------+      +---------------+      +----------------+
```

---

## Authentication Components

| Component | Description |
|-----------|-------------|
| Supplicant | The client requesting network access |
| Authenticator | Switch or Access Point controlling access |
| Authentication Server | Usually a RADIUS server validating credentials |

---

## Authentication Flow

```text
Client

↓

Association

↓

EAPOL-Start

↓

Identity Request

↓

Identity Response

↓

EAP Authentication

↓

RADIUS Validation

↓

Access Granted
```

---

## EAP Packet Types

| Type | Description |
|------|-------------|
| Request | Authentication request |
| Response | Authentication response |
| Success | Authentication successful |
| Failure | Authentication failed |

---

## Common EAP Methods

| Method | Description |
|---------|-------------|
| EAP-TLS | Certificate-based authentication |
| PEAP | Protected EAP using TLS tunnel |
| EAP-TTLS | Tunneled TLS authentication |
| EAP-FAST | Cisco authentication method |
| EAP-MD5 | Password-based authentication (legacy) |

---

## EAPOL Frame Types

| Type | Description |
|------|-------------|
| EAP Packet | Authentication messages |
| EAPOL-Start | Starts authentication |
| EAPOL-Logoff | Terminates session |
| EAPOL-Key | Key exchange (WPA/WPA2) |

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `eap` | Display EAP packets |
| `eapol` | Display EAP over LAN frames |
| `radius` | Display RADIUS packets |
| `wlan.rsn` | RSN Information |
| `eap.code == 1` | Request packets |
| `eap.code == 2` | Response packets |
| `eap.code == 3` | Success packets |
| `eap.code == 4` | Failure packets |

---

## Example Authentication Exchange

```text
Supplicant

EAPOL-Start
────────────►

Authenticator

EAP Request Identity
◄────────────

Supplicant

EAP Response Identity
────────────►

Authenticator

RADIUS Request
────────────►

Authentication Server

Access Accept
◄────────────

Network Access Granted
```

---

## Authentication Workflow

```text
Locate EAPOL Frames
         │
         ▼
Identify Authentication Method
         │
         ▼
Inspect Identity Exchange
         │
         ▼
Verify RADIUS Response
         │
         ▼
Confirm Successful Authentication
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Failed Login | EAP Failure packets |
| Certificate Problems | EAP-TLS exchange |
| Incorrect Credentials | Identity Response |
| RADIUS Issues | Access-Reject packets |
| Enterprise Wi-Fi Problems | EAPOL handshake |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Numerous EAP Failures | Brute Force Attack |
| Unknown Authentication Server | Rogue RADIUS Server |
| Unexpected Identity Requests | Unauthorized Authenticator |
| Frequent Authentication Attempts | Credential Guessing |
| Authentication Loop | Configuration Error |

---

## Best Practices

- Prefer EAP-TLS for high-security environments.
- Disable legacy EAP methods such as EAP-MD5.
- Use trusted certificates for authentication.
- Monitor repeated authentication failures.
- Verify RADIUS server certificates.
- Investigate unauthorized authenticators.

---

## Notes

- EAP is an authentication framework, not a standalone transport protocol.
- IEEE 802.1X provides Port-Based Network Access Control.
- Enterprise Wi-Fi commonly relies on EAP and RADIUS.
- EAPOL (EAP over LAN) carries authentication messages between the client and authenticator.
- Wireshark can decode EAP, EAPOL, and RADIUS packets, making it invaluable for troubleshooting enterprise authentication and wireless access control.

---

# 40. Session Initiation Protocol (SIP)

Session Initiation Protocol (SIP) is an Application Layer signaling protocol used to establish, modify, manage, and terminate multimedia communication sessions such as Voice over IP (VoIP), video conferencing, instant messaging, and IP telephony.

SIP is responsible for signaling only. The actual voice or video data is typically transported using the Real-time Transport Protocol (RTP).

---

## SIP Communication Overview

```text
Caller (User Agent Client)
          │
          │ SIP INVITE
          ▼
SIP Server / Proxy
          │
          │ Forward INVITE
          ▼
Receiver (User Agent Server)
          │
          │ 180 Ringing
          ▼
Caller
          │
          │ 200 OK
          ▼
Receiver
          │
          │ ACK
          ▼
Voice Session (RTP)
```

---

## SIP Architecture

```text
+-------------------------+
| User Agent Client (UAC) |
+-------------------------+
            │
            ▼
+-------------------------+
| Proxy Server            |
+-------------------------+
            │
            ▼
+-------------------------+
| User Agent Server (UAS) |
+-------------------------+
```

---

## Default SIP Ports

| Port | Transport | Description |
|------|-----------|-------------|
| 5060 | UDP / TCP | Standard SIP |
| 5061 | TCP | SIP over TLS (SIPS) |

---

## Common SIP Methods

| Method | Description |
|---------|-------------|
| INVITE | Initiates a session |
| ACK | Confirms session establishment |
| BYE | Terminates a session |
| CANCEL | Cancels a pending request |
| REGISTER | Registers a user with a SIP server |
| OPTIONS | Queries server capabilities |
| INFO | Transfers session-related information |
| REFER | Requests call transfer |

---

## Common SIP Response Codes

| Code | Meaning |
|------|---------|
| 100 | Trying |
| 180 | Ringing |
| 183 | Session Progress |
| 200 | OK |
| 302 | Moved Temporarily |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 486 | Busy Here |
| 500 | Server Internal Error |
| 603 | Decline |

---

## SIP Call Setup

```text
Caller               Receiver

INVITE
────────────►

180 Ringing
◄────────────

200 OK
◄────────────

ACK
────────────►

RTP Voice Traffic
═════════════════
```

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `sip` | Display SIP traffic |
| `sip.Method == "INVITE"` | INVITE requests |
| `sip.Method == "REGISTER"` | REGISTER requests |
| `sip.Status-Code == 200` | Successful responses |
| `udp.port == 5060` | SIP over UDP |
| `tcp.port == 5060` | SIP over TCP |
| `tcp.port == 5061` | SIP over TLS |

---

## SIP Analysis Workflow

```text
Locate SIP Packets
         │
         ▼
Identify Call Setup
         │
         ▼
Inspect SIP Headers
         │
         ▼
Verify Response Codes
         │
         ▼
Correlate RTP Stream
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Call Setup Failure | INVITE and Response Codes |
| Registration Failure | REGISTER Messages |
| Authentication Issues | 401 Unauthorized Responses |
| Call Drops | BYE and CANCEL Messages |
| One-Way Audio | RTP Stream Association |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Numerous REGISTER Requests | Brute Force Attack |
| Repeated INVITE Messages | SIP Flood Attack |
| Unauthorized Registration | Account Hijacking |
| Unexpected BYE Messages | Call Termination Attack |
| Unknown SIP Server | Rogue VoIP Infrastructure |

---

## Best Practices

- Use SIP over TLS (SIPS) whenever possible.
- Secure authentication with strong credentials.
- Monitor excessive REGISTER and INVITE requests.
- Restrict SIP access using firewalls and ACLs.
- Correlate SIP signaling with RTP media streams during troubleshooting.

---

## Notes

- SIP operates at **Layer 7 (Application Layer)**.
- SIP manages session establishment but does **not** transport voice or video.
- RTP is typically responsible for carrying media streams after SIP signaling completes.
- SIP commonly uses ports **5060** and **5061**.
- Wireshark can decode SIP headers, methods, response codes, authentication exchanges, and call setup procedures, making it one of the primary tools for VoIP analysis.

---

# 41. Real-time Transport Protocol (RTP)

Real-time Transport Protocol (RTP) is an Application Layer protocol used to transport real-time multimedia data such as voice and video across IP networks. RTP is commonly used with VoIP, video conferencing, IP cameras, streaming services, and unified communication systems.

RTP is responsible for delivering media streams, while SIP is typically responsible for establishing and managing the communication session.

---

## RTP Communication Flow

```text
Caller

SIP INVITE
────────────►

Call Established

═══════════════════════════════════════

RTP Voice Packets
═══════════════════════════════════════►

◄═══════════════════════════════════════
RTP Voice Packets

═══════════════════════════════════════

SIP BYE
────────────►
```

---

## RTP Architecture

```text
Application

        │

        ▼

RTP

        │

        ▼

UDP

        │

        ▼

IP

        │

        ▼

Ethernet
```

---

## Default RTP Ports

| Port | Description |
|------|-------------|
| Dynamic UDP Ports | RTP Media Traffic |
| Common Range | UDP 16384–32767 (implementation dependent) |

> **Note:** RTP does not have a fixed port number. The UDP ports are negotiated during SIP session establishment using SDP (Session Description Protocol).

---

## RTP Packet Structure

```text
+---------------------------+
| Version                   |
+---------------------------+
| Padding                   |
+---------------------------+
| Extension                 |
+---------------------------+
| CSRC Count                |
+---------------------------+
| Marker                    |
+---------------------------+
| Payload Type              |
+---------------------------+
| Sequence Number           |
+---------------------------+
| Timestamp                 |
+---------------------------+
| Synchronization Source    |
| (SSRC)                    |
+---------------------------+
| Payload                   |
+---------------------------+
```

---

## RTP Header Fields

| Field | Description |
|--------|-------------|
| Version | RTP protocol version |
| Payload Type | Codec identifier |
| Sequence Number | Detects packet loss |
| Timestamp | Playback synchronization |
| SSRC | Stream identifier |
| Marker | Significant event indicator |

---

## Common Payload Types

| Payload Type | Codec |
|--------------|-------|
| 0 | PCMU (G.711 μ-law) |
| 3 | GSM |
| 8 | PCMA (G.711 A-law) |
| 9 | G.722 |
| 18 | G.729 |
| 96-127 | Dynamic Payload Types |

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `rtp` | Display RTP packets |
| `udp` | UDP traffic |
| `rtp.ssrc` | RTP stream identifier |
| `rtp.marker == 1` | Marker bit set |
| `rtp.payload_type` | RTP codec identifier |
| `udp.stream` | UDP conversation |

---

## RTP Stream Example

```text
Source:
192.168.1.10

Destination:
192.168.1.20

Payload Type:
PCMU

Sequence:
25413

Timestamp:
987654321
```

---

## RTP Analysis Workflow

```text
Locate RTP Packets
         │
         ▼
Identify RTP Stream
         │
         ▼
Verify Payload Type
         │
         ▼
Inspect Sequence Numbers
         │
         ▼
Analyze Packet Timing
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Choppy Audio | Packet Loss |
| One-Way Audio | Missing RTP Stream |
| Delay Problems | Timestamp Analysis |
| Codec Mismatch | Payload Type |
| Voice Quality Issues | Jitter and Packet Arrival |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Unknown RTP Stream | Unauthorized Media Session |
| High Packet Loss | Network Congestion |
| Large Jitter | Unstable Network |
| Unexpected Codec | Misconfiguration |
| RTP Without SIP | Possible Hidden Media Session |

---

## Best Practices

- Correlate RTP traffic with SIP signaling.
- Monitor packet loss and jitter.
- Verify negotiated codecs.
- Analyze sequence numbers for missing packets.
- Investigate RTP streams from unknown endpoints.
- Use Wireshark's **Telephony → RTP → RTP Streams** feature to analyze voice quality.

---

## Notes

- RTP operates at **Layer 7 (Application Layer)**.
- RTP normally runs over **UDP**.
- RTP itself does **not** provide encryption or authentication.
- Secure RTP (SRTP) should be used for confidential voice and video communications.
- Wireshark can automatically identify RTP streams, calculate packet loss and jitter, display codec information, and even reconstruct audio streams for troubleshooting.

---

# 42. Real-time Transport Control Protocol (RTCP)

Real-time Transport Control Protocol (RTCP) is a companion protocol to the Real-time Transport Protocol (RTP). While RTP transports audio and video data, RTCP provides control, monitoring, and quality feedback for RTP sessions.

RTCP allows participants to exchange statistics such as packet loss, jitter, latency, and synchronization information, enabling applications to monitor media quality and adapt to changing network conditions.

---

## RTP and RTCP Relationship

```text
Caller
   │
   │ RTP (Voice / Video)
   ▼
Receiver

══════════════════════════════

Receiver
   │
   │ RTCP Reports
   ▼
Caller
```

---

## RTCP Architecture

```text
Application

       │

       ▼

RTCP

       │

       ▼

UDP

       │

       ▼

IP

       │

       ▼

Ethernet
```

---

## RTCP Port Usage

| Protocol | Port |
|----------|------|
| RTP | Dynamic UDP Port |
| RTCP | Usually RTP Port + 1 |

**Example**

| RTP | RTCP |
|------|------|
| UDP 5004 | UDP 5005 |
| UDP 16384 | UDP 16385 |

---

## RTCP Packet Types

| Packet Type | Description |
|-------------|-------------|
| Sender Report (SR) | Sent by active media senders with transmission statistics. |
| Receiver Report (RR) | Reports packet loss, jitter, and reception quality. |
| Source Description (SDES) | Shares information about participants (e.g., CNAME). |
| BYE | Indicates that a participant is leaving the session. |
| APP | Application-specific control messages. |

---

## RTCP Packet Structure

```text
+---------------------------+
| Version                   |
+---------------------------+
| Padding                   |
+---------------------------+
| Report Count              |
+---------------------------+
| Packet Type               |
+---------------------------+
| Length                    |
+---------------------------+
| Sender SSRC               |
+---------------------------+
| Report Blocks             |
+---------------------------+
```

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `rtcp` | Display RTCP packets |
| `rtcp.sr` | Sender Reports |
| `rtcp.rr` | Receiver Reports |
| `rtcp.sdes` | Source Description packets |
| `rtcp.bye` | Session termination packets |

---

## RTCP Session Example

```text
Caller

RTP Voice Packets
════════════════════►

Receiver

Receiver Report
◄════════════════════

Caller

Sender Report
════════════════════►
```

---

## RTCP Analysis Workflow

```text
Locate RTCP Packets
         │
         ▼
Identify Packet Type
         │
         ▼
Inspect Sender/Receiver Reports
         │
         ▼
Analyze Packet Loss & Jitter
         │
         ▼
Evaluate Media Quality
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Poor Voice Quality | Receiver Reports |
| High Packet Loss | Packet Loss Statistics |
| Audio Delay | Jitter Measurements |
| Synchronization Problems | Sender Reports |
| Call Termination | BYE Messages |

---

## Quality Metrics

| Metric | Description |
|---------|-------------|
| Packet Loss | Number of lost RTP packets |
| Jitter | Variation in packet arrival time |
| Round Trip Time (RTT) | Estimated network delay |
| Fraction Lost | Percentage of packets lost |
| Last SR Timestamp | Synchronization reference |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| High Packet Loss | Network Congestion or Attack |
| Large Jitter Values | Unstable Network |
| Missing RTCP Reports | Monitoring Failure |
| Unexpected BYE Messages | Abnormal Session Termination |
| Unknown SSRC | Unauthorized Media Source |

---

## Best Practices

- Analyze RTP and RTCP together for complete VoIP troubleshooting.
- Monitor packet loss and jitter continuously.
- Investigate repeated BYE messages.
- Correlate RTCP statistics with SIP call setup information.
- Use RTCP reports to identify network quality issues before users report them.

---

## Notes

- RTCP operates at **Layer 7 (Application Layer)**.
- RTCP does **not** carry audio or video payloads; it transports control and quality information.
- RTCP typically uses the UDP port immediately following the associated RTP port.
- RTCP provides valuable statistics for monitoring VoIP and video conferencing quality.
- Wireshark can decode RTCP Sender Reports (SR), Receiver Reports (RR), SDES, BYE, and application-specific packets, making it an essential tool for diagnosing real-time communication problems.

---

# 43. Server Message Block (SMB / CIFS)

Server Message Block (SMB) is an Application Layer protocol used for file sharing, printer sharing, remote administration, named pipes, and inter-process communication across a network. SMB is the primary file-sharing protocol used by Microsoft Windows operating systems and is also supported by Linux (via Samba) and macOS.

SMB allows users and applications to access files and resources on remote systems as if they were local.

---

## SMB Communication Overview

```text
Client
   │
   │ SMB Request
   ▼
File Server
   │
   │ File Access
   ▼
Shared Folder
```

---

## SMB Architecture

```text
Application

        │

        ▼

SMB

        │

        ▼

TCP

        │

        ▼

IP

        │

        ▼

Ethernet
```

---

## Default SMB Ports

| Port | Protocol | Description |
|------|----------|-------------|
| TCP 445 | SMB | Direct SMB over TCP |
| TCP 139 | NetBIOS Session Service | Legacy SMB |
| UDP 137 | NetBIOS Name Service | Name Resolution |
| UDP 138 | NetBIOS Datagram Service | Legacy Communication |

---

## SMB Versions

| Version | Description |
|----------|-------------|
| SMB 1.0 | Legacy (Deprecated) |
| SMB 2.0 | Performance Improvements |
| SMB 2.1 | Enhanced Features |
| SMB 3.0 | Encryption Support |
| SMB 3.1.1 | Modern Secure Version |

---

## Common SMB Operations

| Operation | Description |
|-----------|-------------|
| Negotiate Protocol | Select SMB version |
| Session Setup | Authenticate user |
| Tree Connect | Connect to a shared resource |
| Create/Open | Open a file |
| Read | Read file contents |
| Write | Write data |
| Close | Close file |
| Tree Disconnect | Disconnect from share |
| Logoff | End SMB session |

---

## SMB Session Flow

```text
Client

↓

TCP Connection

↓

Negotiate Protocol

↓

Authentication

↓

Tree Connect

↓

Open File

↓

Read / Write

↓

Close File

↓

Disconnect
```

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `smb` | Display SMB traffic |
| `smb2` | Display SMB2/SMB3 packets |
| `tcp.port == 445` | SMB over TCP |
| `tcp.port == 139` | Legacy SMB |
| `smb2.cmd` | SMB command type |
| `smb2.filename` | File name |
| `smb2.tree` | Shared resource |

---

## Example SMB Exchange

```text
Client

Session Setup
────────────►

Server

Authentication Success
◄────────────

Tree Connect
────────────►

Open File
────────────►

Read Request
────────────►

Read Response
◄────────────
```

---

## SMB Analysis Workflow

```text
Locate SMB Session
         │
         ▼
Verify SMB Version
         │
         ▼
Inspect Authentication
         │
         ▼
Analyze File Operations
         │
         ▼
Review Session Termination
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| File Access Failure | Session Setup |
| Authentication Failure | NTLM/Kerberos Exchange |
| Slow File Transfer | Read/Write Requests |
| Shared Folder Issues | Tree Connect |
| Unauthorized File Access | Open/Create Requests |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| SMBv1 Traffic | Legacy or Vulnerable System |
| Numerous Failed Logins | Brute Force Attack |
| Excessive File Enumeration | Reconnaissance Activity |
| Access to Administrative Shares | Lateral Movement |
| Large File Transfers | Potential Data Exfiltration |
| Unexpected SMB Traffic | Malware Propagation |

---

## SMB vs NFS

| Feature | SMB | NFS |
|---------|-----|-----|
| Primary Platform | Windows | Linux / UNIX |
| Authentication | NTLM / Kerberos | UID / GID / Kerberos |
| Encryption | SMB3 Supported | Optional |
| Default Port | TCP 445 | TCP 2049 |
| File Sharing | Yes | Yes |

---

## Best Practices

- Disable SMBv1 on all systems.
- Use SMB 3.1.1 whenever possible.
- Enable SMB encryption for sensitive shares.
- Restrict access to administrative shares.
- Monitor authentication failures and abnormal file activity.
- Correlate SMB events with Windows Security Logs and Active Directory authentication.

---

## Notes

- SMB operates at **Layer 7 (Application Layer)**.
- Modern Windows systems primarily use **TCP port 445**.
- SMB supports file sharing, printer sharing, named pipes, and remote administration.
- SMB authentication commonly relies on **NTLM** or **Kerberos**.
- Wireshark can decode SMB, SMB2, and SMB3 negotiations, authentication exchanges, file operations, share access, and session metadata, making it one of the most valuable protocols for Windows network analysis and digital forensics.

---

# 44. NetBIOS (Network Basic Input/Output System)

Network Basic Input/Output System (NetBIOS) is an API and networking protocol that enables communication between applications on different computers within a local network. It provides services for name resolution, session establishment, and datagram communication.

Although modern Windows networks primarily use SMB over TCP/IP, NetBIOS is still encountered in legacy environments and older enterprise infrastructures.

---

## NetBIOS Architecture

```text
Application

        │

        ▼

NetBIOS API

        │

        ▼

NetBIOS Services

        │

        ▼

TCP / UDP

        │

        ▼

IP Network
```

---

## NetBIOS Services

| Service | Description |
|----------|-------------|
| Name Service (NBNS) | Resolves NetBIOS names to IP addresses |
| Datagram Service | Connectionless communication |
| Session Service | Connection-oriented communication |

---

## Default NetBIOS Ports

| Port | Protocol | Purpose |
|------|----------|---------|
| UDP 137 | NBNS | Name Resolution |
| UDP 138 | Datagram Service | Connectionless Communication |
| TCP 139 | Session Service | SMB over NetBIOS |

---

## NetBIOS Name Resolution Process

```text
Client

Name Query
────────────►

NBNS Server

Name Response
◄────────────

Client

Session Request
────────────►
```

---

## NetBIOS Name Types

| Suffix | Description |
|---------|-------------|
| <00> | Workstation Service |
| <03> | Messenger Service |
| <20> | File Server Service |
| <1B> | Domain Master Browser |
| <1C> | Domain Controllers |
| <1D> | Master Browser |
| <1E> | Browser Service Elections |

---

## NetBIOS Session Flow

```text
Client

Name Resolution

↓

Session Request

↓

Session Established

↓

SMB Communication

↓

Session Closed
```

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `nbns` | Display NetBIOS Name Service packets |
| `nbss` | Display NetBIOS Session Service packets |
| `nbdgm` | Display NetBIOS Datagram packets |
| `tcp.port == 139` | NetBIOS Session Service |
| `udp.port == 137` | NetBIOS Name Service |
| `udp.port == 138` | NetBIOS Datagram Service |

---

## Example NetBIOS Name Query

```text
Name Query

Requested Name:
FILESERVER

Query Type:
NB

Response

Address:
192.168.1.15
```

---

## NetBIOS Analysis Workflow

```text
Locate NetBIOS Traffic
         │
         ▼
Inspect Name Queries
         │
         ▼
Verify Name Responses
         │
         ▼
Analyze Session Establishment
         │
         ▼
Review SMB Communication
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Name Resolution Failure | NBNS Queries |
| Session Problems | Session Service Packets |
| Legacy Windows Network | NetBIOS Sessions |
| Browser Election Issues | Browser Service Packets |
| SMB Connectivity | TCP Port 139 |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Excessive NBNS Queries | Network Enumeration |
| Unknown NetBIOS Names | Unauthorized Device |
| Frequent Browser Elections | Network Instability |
| Unexpected TCP 139 Traffic | Legacy SMB Usage |
| Large Number of Name Requests | Reconnaissance Activity |

---

## NetBIOS vs DNS

| Feature | NetBIOS | DNS |
|----------|----------|-----|
| Name Type | NetBIOS Name | Domain Name |
| Scope | Local Network | Local & Internet |
| Default Port | UDP 137 | UDP/TCP 53 |
| Modern Usage | Legacy Systems | Standard |
| Scalability | Limited | High |

---

## Best Practices

- Prefer DNS over NetBIOS for name resolution.
- Disable NetBIOS where it is no longer required.
- Block unnecessary NetBIOS traffic at network boundaries.
- Monitor UDP 137 and TCP 139 for unusual activity.
- Investigate unknown NetBIOS names appearing on the network.
- Replace legacy SMB over NetBIOS with direct SMB over TCP (port 445).

---

## Notes

- NetBIOS operates primarily at **Layer 5 (Session Layer)**, with supporting functions across the Application Layer.
- NetBIOS itself is **not** a file-sharing protocol; it provides services used by protocols such as SMB.
- Modern Windows environments typically use **SMB over TCP port 445** instead of NetBIOS Session Service.
- NetBIOS remains important in legacy Windows environments and digital forensic investigations.
- Wireshark can decode NBNS, NetBIOS Session Service, Datagram Service, browser elections, and name registration packets, making it valuable for analyzing legacy Microsoft networking.

---

# 45. Network File System (NFS)

Network File System (NFS) is a distributed file system protocol that allows users and applications to access files located on remote systems as if they were stored locally. Originally developed by Sun Microsystems, NFS is widely used in Linux, UNIX, NAS (Network Attached Storage), virtualization platforms, cloud environments, and enterprise data centers.

NFS enables centralized file storage while providing transparent access to clients across the network.

---

## NFS Communication Overview

```text
NFS Client
     │
     │ NFS Request
     ▼
NFS Server
     │
     │ Read / Write Files
     ▼
Shared Directory
```

---

## NFS Architecture

```text
Application

        │

        ▼

NFS Client

        │

        ▼

RPC (Remote Procedure Call)

        │

        ▼

TCP / UDP

        │

        ▼

IP

        │

        ▼

Ethernet
```

---

## Default NFS Ports

| Port | Protocol | Description |
|------|----------|-------------|
| TCP/UDP 2049 | NFS | Network File System |
| TCP/UDP 111 | Portmapper (RPCBind) | RPC Service Discovery |

---

## NFS Versions

| Version | Description |
|----------|-------------|
| NFSv2 | Legacy Version |
| NFSv3 | Improved Performance |
| NFSv4 | Stateful Operations and Security |
| NFSv4.1 | Sessions and Parallel Operations |
| NFSv4.2 | Modern Enterprise Features |

---

## Common NFS Operations

| Operation | Description |
|-----------|-------------|
| LOOKUP | Locate a file |
| READ | Read file contents |
| WRITE | Write file contents |
| CREATE | Create a file |
| REMOVE | Delete a file |
| RENAME | Rename a file |
| MKDIR | Create a directory |
| RMDIR | Remove a directory |
| GETATTR | Retrieve file attributes |
| SETATTR | Modify file attributes |

---

## NFS Session Flow

```text
Client

↓

RPCBind

↓

Mount Request

↓

File Handle

↓

Read / Write Operations

↓

Unmount
```

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `nfs` | Display NFS traffic |
| `rpc` | Display RPC traffic |
| `mount` | Display mount protocol |
| `tcp.port == 2049` | NFS packets |
| `tcp.port == 111` | RPCBind traffic |
| `nfs.procedure` | Filter by NFS operation |

---

## Example NFS Exchange

```text
Client

LOOKUP file.txt
────────────►

Server

File Handle
◄────────────

READ Request
────────────►

READ Response
◄────────────
```

---

## NFS Analysis Workflow

```text
Locate NFS Traffic
         │
         ▼
Verify RPC Communication
         │
         ▼
Inspect Mount Requests
         │
         ▼
Analyze File Operations
         │
         ▼
Review Server Responses
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Mount Failure | Mount Requests |
| File Access Problems | LOOKUP and READ Operations |
| Slow Performance | RPC Delays |
| Permission Issues | Server Responses |
| File Locking Problems | NFSv4 State Information |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Numerous Mount Requests | Unauthorized Access Attempts |
| Large File Transfers | Potential Data Exfiltration |
| Unexpected NFS Clients | Unauthorized Systems |
| Repeated RPC Failures | Service Misconfiguration |
| Unknown Shared Directories | Misconfigured Exports |

---

## NFS vs SMB

| Feature | NFS | SMB |
|----------|-----|-----|
| Primary Platform | Linux / UNIX | Windows |
| Default Port | TCP/UDP 2049 | TCP 445 |
| Authentication | UID/GID, Kerberos | NTLM, Kerberos |
| Performance | Excellent on UNIX Systems | Excellent on Windows Systems |
| Encryption | NFSv4 + Kerberos | SMB3 Encryption |

---

## Best Practices

- Prefer NFSv4.x over older versions.
- Limit exported directories to authorized clients.
- Use Kerberos authentication for secure environments.
- Disable unnecessary NFS exports.
- Monitor mount requests and unusual file activity.
- Correlate NFS traffic with authentication and system logs.

---

## Notes

- NFS operates at **Layer 7 (Application Layer)**.
- NFS relies on **RPC (Remote Procedure Call)** for communication.
- Modern NFS implementations primarily use **TCP port 2049**.
- NFS is widely used in Linux servers, NAS devices, Kubernetes storage, and virtualization platforms.
- Wireshark can decode RPC calls, mount operations, file handles, and NFS procedures, making it an essential tool for analyzing distributed file systems and troubleshooting storage networks.

---

# 46. Lightweight Directory Access Protocol (LDAP)

Lightweight Directory Access Protocol (LDAP) is an Application Layer protocol used to access, query, and manage directory services over IP networks. LDAP is commonly deployed for centralized authentication, user management, group management, and directory lookups in enterprise environments.

Microsoft Active Directory, OpenLDAP, and many identity management solutions use LDAP for directory operations.

---

## LDAP Communication Overview

```text
LDAP Client
      │
      │ LDAP Request
      ▼
LDAP Server
      │
      │ Directory Query
      ▼
Directory Database
      │
      │ LDAP Response
      ▼
LDAP Client
```

---

## LDAP Architecture

```text
Application

       │

       ▼

LDAP

       │

       ▼

TCP

       │

       ▼

IP

       │

       ▼

Ethernet
```

---

## Default LDAP Ports

| Port | Protocol | Description |
|------|----------|-------------|
| TCP 389 | LDAP | Standard LDAP |
| TCP 636 | LDAPS | LDAP over SSL/TLS |
| TCP 3268 | Global Catalog | Active Directory Search |
| TCP 3269 | Secure Global Catalog | Global Catalog over TLS |

---

## LDAP Directory Structure

```text
dc=company,dc=com
│
├── ou=Users
│     ├── cn=John Smith
│     ├── cn=Alice Brown
│
├── ou=Groups
│     ├── cn=IT
│     ├── cn=HR
│
└── ou=Computers
      ├── PC-01
      ├── PC-02
```

---

## Distinguished Name (DN)

| Component | Description |
|-----------|-------------|
| CN | Common Name |
| OU | Organizational Unit |
| DC | Domain Component |
| UID | User Identifier |

**Example**

```text
cn=Administrator,
ou=IT,
dc=company,
dc=com
```

---

## Common LDAP Operations

| Operation | Description |
|-----------|-------------|
| Bind | Authenticate to the server |
| Search | Query directory objects |
| Compare | Compare attribute values |
| Add | Create a new object |
| Modify | Update an object |
| Delete | Remove an object |
| ModifyDN | Rename or move an object |
| Unbind | Close the LDAP session |

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `ldap` | Display LDAP traffic |
| `tcp.port == 389` | Standard LDAP |
| `tcp.port == 636` | Secure LDAP (LDAPS) |
| `ldap.messageID` | LDAP Message ID |
| `ldap.request` | LDAP Requests |
| `ldap.response` | LDAP Responses |

---

## Example LDAP Search

```text
Bind Request

↓

Bind Response

↓

Search Request

Base DN:
dc=company,dc=com

↓

Search Result

cn=Administrator
```

---

## LDAP Analysis Workflow

```text
Locate LDAP Session
         │
         ▼
Inspect Bind Request
         │
         ▼
Verify Authentication
         │
         ▼
Analyze Search Queries
         │
         ▼
Review Server Responses
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Login Failure | Bind Request/Response |
| Slow Directory Search | Search Requests |
| User Lookup | Distinguished Name (DN) |
| Group Membership | Search Results |
| Active Directory Problems | LDAP Responses |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Numerous Bind Attempts | Password Guessing |
| Large LDAP Searches | Directory Enumeration |
| Anonymous Bind | Weak Security Configuration |
| Unexpected LDAP Server | Rogue Directory Service |
| Excessive Search Requests | Active Directory Reconnaissance |

---

## LDAP vs LDAPS

| Feature | LDAP | LDAPS |
|----------|------|--------|
| Default Port | TCP 389 | TCP 636 |
| Encryption | No | TLS/SSL |
| Authentication | Supported | Supported |
| Confidentiality | Low | High |
| Recommended | No | Yes |

---

## Best Practices

- Use **LDAPS (TCP 636)** whenever possible.
- Disable anonymous binds unless absolutely necessary.
- Restrict LDAP queries using access controls.
- Monitor excessive directory searches.
- Correlate LDAP traffic with Kerberos authentication events.
- Audit privileged account lookups regularly.

---

## Notes

- LDAP operates at **Layer 7 (Application Layer)**.
- LDAP provides centralized directory and identity services.
- Microsoft Active Directory heavily relies on LDAP for object queries.
- LDAP is often used together with **Kerberos**, **DNS**, and **SMB** in Windows enterprise environments.
- Wireshark can decode LDAP Bind requests, Search operations, Distinguished Names (DNs), object attributes, and directory responses, making it indispensable for Active Directory troubleshooting and security analysis.

---

# 47. Kerberos

Kerberos is a secure network authentication protocol designed to provide strong mutual authentication between clients and services using secret-key cryptography. Developed by MIT, Kerberos is the default authentication protocol used in Microsoft Active Directory environments.

Unlike legacy authentication methods, Kerberos allows users to authenticate once and securely access multiple services without repeatedly transmitting passwords across the network.

---

## Kerberos Authentication Overview

```text
Client
   │
   │ Authentication Request (AS-REQ)
   ▼
Key Distribution Center (KDC)
   │
   │ Authentication Response (AS-REP)
   ▼
Client
   │
   │ Ticket Request (TGS-REQ)
   ▼
Ticket Granting Service (TGS)
   │
   │ Service Ticket (TGS-REP)
   ▼
Client
   │
   │ AP-REQ
   ▼
Application Server
   │
   │ AP-REP
   ▼
Authenticated Session
```

---

## Kerberos Architecture

```text
+----------------------+
| Client               |
+----------------------+
          │
          ▼
+----------------------+
| Key Distribution     |
| Center (KDC)         |
+----------------------+
     │            │
     ▼            ▼
Authentication   Ticket Granting
Server (AS)      Server (TGS)

          │
          ▼
+----------------------+
| Application Server   |
+----------------------+
```

---

## Default Kerberos Ports

| Port | Protocol | Description |
|------|----------|-------------|
| TCP 88 | Kerberos | Authentication |
| UDP 88 | Kerberos | Authentication |
| TCP 464 | Kerberos Password Change |
| UDP 464 | Kerberos Password Change |

---

## Kerberos Components

| Component | Description |
|-----------|-------------|
| Client | User requesting authentication |
| KDC | Central authentication server |
| Authentication Server (AS) | Verifies user identity |
| Ticket Granting Server (TGS) | Issues service tickets |
| Service Server | Provides the requested service |

---

## Kerberos Ticket Types

| Ticket | Purpose |
|---------|---------|
| TGT (Ticket Granting Ticket) | Used to request additional service tickets |
| Service Ticket | Grants access to a specific service |

---

## Kerberos Authentication Process

```text
User Login

↓

AS-REQ

↓

AS-REP

↓

Receive TGT

↓

TGS-REQ

↓

TGS-REP

↓

Receive Service Ticket

↓

AP-REQ

↓

Access Granted
```

---

## Common Kerberos Messages

| Message | Description |
|----------|-------------|
| AS-REQ | Authentication Service Request |
| AS-REP | Authentication Service Reply |
| TGS-REQ | Ticket Granting Service Request |
| TGS-REP | Ticket Granting Service Reply |
| AP-REQ | Application Request |
| AP-REP | Application Response |
| KRB-ERROR | Authentication Error |

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `kerberos` | Display all Kerberos packets |
| `tcp.port == 88` | Kerberos over TCP |
| `udp.port == 88` | Kerberos over UDP |
| `kerberos.msg_type` | Kerberos message type |
| `kerberos.CNameString` | Client username |
| `kerberos.SNameString` | Service name |

---

## Example Authentication Exchange

```text
Client

AS-REQ
────────────►

KDC

AS-REP
◄────────────

TGS-REQ
────────────►

TGS-REP
◄────────────

AP-REQ
────────────►

Application Server

AP-REP
◄────────────
```

---

## Kerberos Analysis Workflow

```text
Locate Kerberos Traffic
         │
         ▼
Inspect AS-REQ / AS-REP
         │
         ▼
Verify TGT Issuance
         │
         ▼
Analyze TGS Requests
         │
         ▼
Confirm Service Authentication
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Login Failure | AS-REQ / KRB-ERROR |
| Service Access Failure | TGS-REQ / TGS-REP |
| Time Synchronization Issues | Kerberos Error Codes |
| Active Directory Authentication | Ticket Exchange |
| Cross-Domain Authentication | Service Principal Names (SPNs) |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Large Number of AS-REQ Messages | Password Spraying |
| Numerous TGS Requests | Kerberoasting Attack |
| Repeated Authentication Failures | Brute Force Attack |
| Requests for Unusual SPNs | Service Enumeration |
| Invalid Timestamps | Clock Synchronization Problems |
| Unusual Ticket Lifetime | Ticket Manipulation |

---

## Kerberos vs NTLM

| Feature | Kerberos | NTLM |
|----------|----------|------|
| Authentication | Ticket-Based | Challenge/Response |
| Mutual Authentication | Yes | No |
| Password Transmission | Never Sent | Challenge-Based |
| Single Sign-On | Yes | Limited |
| Security | High | Lower |
| Default in Active Directory | Yes | Legacy/Fallback |

---

## Best Practices

- Synchronize system clocks using NTP.
- Prefer Kerberos over NTLM whenever possible.
- Monitor abnormal AS-REQ and TGS-REQ activity.
- Audit privileged Service Principal Names (SPNs).
- Investigate repeated authentication failures.
- Detect excessive ticket requests that may indicate Kerberoasting.
- Regularly rotate service account passwords.

---

## Notes

- Kerberos operates at **Layer 7 (Application Layer)**.
- Kerberos is the default authentication protocol in Microsoft Active Directory.
- Authentication is performed using encrypted tickets instead of transmitting passwords.
- Accurate time synchronization is essential because Kerberos relies on timestamps to prevent replay attacks.
- Wireshark can decode Kerberos messages, ticket exchanges, principal names, encryption types, and authentication flows, making it one of the most valuable protocols for Active Directory troubleshooting and security investigations. 

---

# 48. Open Shortest Path First (OSPF)

Open Shortest Path First (OSPF) is a link-state Interior Gateway Protocol (IGP) used to exchange routing information within an Autonomous System (AS). OSPF calculates the shortest path using Dijkstra's Shortest Path First (SPF) algorithm and quickly adapts to network topology changes.

OSPF is one of the most widely deployed dynamic routing protocols in enterprise networks due to its fast convergence, scalability, and efficient route calculation.

---

## OSPF Communication Overview

```text
Router A
     │
     │ Hello Packet
     ▼
Router B
     │
     │ Hello Packet
     ▼
Neighbor Relationship

↓

Database Exchange

↓

Shortest Path Calculation

↓

Routing Table Updated
```

---

## OSPF Architecture

```text
+----------------------+
| Routing Table        |
+----------------------+
| SPF Algorithm        |
+----------------------+
| Link-State Database  |
+----------------------+
| OSPF Protocol        |
+----------------------+
| IP (Protocol 89)     |
+----------------------+
```

---

## OSPF Characteristics

| Feature | Description |
|----------|-------------|
| Protocol Type | Link-State IGP |
| RFC | RFC 2328 |
| IP Protocol Number | 89 |
| Transport | Directly over IP (No TCP/UDP) |
| Metric | Cost |
| Algorithm | Dijkstra SPF |

---

## OSPF Neighbor States

| State | Description |
|--------|-------------|
| Down | No communication |
| Init | Hello received |
| 2-Way | Bidirectional communication established |
| ExStart | Master/Slave negotiation |
| Exchange | Database Description packets exchanged |
| Loading | Link-State Advertisements requested |
| Full | Neighbor fully synchronized |

---

## OSPF Packet Types

| Type | Description |
|------|-------------|
| Hello | Neighbor discovery |
| Database Description (DBD) | Exchange LSDB summaries |
| Link State Request (LSR) | Request missing LSAs |
| Link State Update (LSU) | Send LSAs |
| Link State Acknowledgment (LSAck) | Confirm receipt of LSAs |

---

## OSPF Area Types

| Area | Description |
|------|-------------|
| Area 0 | Backbone Area |
| Standard Area | Normal routing |
| Stub Area | Blocks external routes |
| Totally Stubby Area | Cisco enhancement |
| NSSA | Not-So-Stubby Area |

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `ospf` | Display OSPF packets |
| `ip.proto == 89` | OSPF IP protocol |
| `ospf.hello` | Hello packets |
| `ospf.lsu` | Link State Updates |
| `ospf.lsa` | Link State Advertisements |

---

## OSPF Neighbor Formation

```text
Router A

Hello
────────────►

Router B

Hello
◄────────────

2-Way

↓

Exchange

↓

Loading

↓

Full
```

---

## OSPF Analysis Workflow

```text
Locate OSPF Traffic
         │
         ▼
Verify Hello Packets
         │
         ▼
Inspect Neighbor States
         │
         ▼
Analyze LSAs
         │
         ▼
Confirm Route Synchronization
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Neighbor Not Forming | Hello Packets |
| Route Missing | Link-State Database |
| Slow Convergence | LSU Packets |
| Area Misconfiguration | Area IDs |
| Authentication Failure | OSPF Authentication |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Unknown OSPF Neighbor | Unauthorized Router |
| Frequent LSU Packets | Routing Instability |
| Continuous SPF Calculations | Network Flapping |
| Unexpected Area ID | Configuration Error |
| Large Number of LSAs | Topology Changes or Attack |

---

## OSPF vs RIP

| Feature | OSPF | RIP |
|----------|------|-----|
| Routing Type | Link-State | Distance Vector |
| Metric | Cost | Hop Count |
| Maximum Network Size | Large | Small |
| Convergence | Fast | Slow |
| Scalability | Excellent | Limited |

---

## Best Practices

- Always configure **Area 0** as the backbone.
- Enable OSPF authentication on production networks.
- Monitor neighbor state transitions.
- Investigate frequent SPF recalculations.
- Document Area IDs and Router IDs.
- Monitor unexpected OSPF neighbors and LSAs.

---

## Notes

- OSPF operates at **Layer 3 (Network Layer)**.
- OSPF uses **IP Protocol Number 89** and does **not** use TCP or UDP.
- OSPF maintains a synchronized **Link-State Database (LSDB)** across routers.
- Route calculation is performed using **Dijkstra's Shortest Path First (SPF)** algorithm.
- Wireshark can decode Hello packets, LSAs, neighbor states, area information, authentication fields, and SPF-related messages, making it indispensable for routing analysis and enterprise network troubleshooting.

---

# 49. Routing Information Protocol (RIP)

Routing Information Protocol (RIP) is one of the oldest Interior Gateway Protocols (IGPs) used to exchange routing information between routers within an Autonomous System (AS). RIP is a distance-vector routing protocol that determines the best route based on hop count.

Although RIP has largely been replaced by more advanced protocols such as OSPF and EIGRP, it is still encountered in small networks, educational environments, and legacy infrastructures.

---

## RIP Communication Overview

```text
Router A
     │
     │ Routing Update
     ▼
Router B
     │
     │ Update Routing Table
     ▼
Router C
```

---

## RIP Architecture

```text
+----------------------+
| Routing Table        |
+----------------------+
| RIP Protocol         |
+----------------------+
| UDP Port 520         |
+----------------------+
| IP                   |
+----------------------+
| Ethernet             |
+----------------------+
```

---

## RIP Characteristics

| Feature | Description |
|----------|-------------|
| Protocol Type | Distance Vector |
| RFC | RFC 2453 (RIPv2) |
| Transport | UDP |
| Default Port | UDP 520 |
| Metric | Hop Count |
| Maximum Hop Count | 15 |
| Infinite Distance | 16 Hops |

---

## RIP Versions

| Version | Description |
|----------|-------------|
| RIPv1 | Classful Routing |
| RIPv2 | Classless Routing (CIDR Support) |
| RIPng | RIP for IPv6 |

---

## RIP Packet Types

| Type | Description |
|------|-------------|
| Request | Ask for routing information |
| Response | Send routing updates |

---

## RIP Update Process

```text
Router Starts

↓

Routing Table Created

↓

Every 30 Seconds

↓

Routing Update Sent

↓

Neighbor Updates Table

↓

Network Converges
```

---

## RIP Timers

| Timer | Default Value |
|--------|---------------|
| Update Timer | 30 Seconds |
| Invalid Timer | 180 Seconds |
| Hold Down Timer | 180 Seconds |
| Flush Timer | 240 Seconds |

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `rip` | Display RIP packets |
| `udp.port == 520` | RIP Traffic |
| `rip.command` | RIP Command |
| `rip.version` | RIP Version |
| `rip.metric` | Hop Count Metric |

---

## Example RIP Exchange

```text
Router A

Routing Update
────────────►

Router B

Routing Table Updated

↓

Routing Update
────────────►

Router C
```

---

## RIP Analysis Workflow

```text
Locate RIP Traffic
         │
         ▼
Inspect Routing Updates
         │
         ▼
Verify Hop Count
         │
         ▼
Analyze Routing Table Changes
         │
         ▼
Confirm Route Propagation
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Missing Route | RIP Updates |
| Slow Convergence | Update Frequency |
| Routing Loop | Hop Count Changes |
| Incorrect Network Advertisement | Routing Entries |
| Legacy Router Communication | RIP Version |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Unknown Routing Updates | Rogue Router |
| Frequent Routing Changes | Routing Instability |
| Unexpected Networks Advertised | Misconfiguration |
| Metric Fluctuations | Routing Loop |
| Excessive RIP Traffic | Routing Attack or Loop |

---

## RIP vs OSPF

| Feature | RIP | OSPF |
|----------|-----|------|
| Routing Type | Distance Vector | Link-State |
| Metric | Hop Count | Cost |
| Maximum Size | Small Networks | Large Networks |
| Convergence | Slow | Fast |
| Scalability | Limited | Excellent |
| Algorithm | Bellman-Ford | Dijkstra SPF |

---

## Best Practices

- Prefer OSPF or another modern routing protocol for enterprise networks.
- Avoid using RIP in large or complex network topologies.
- Monitor routing updates for unexpected changes.
- Configure route authentication where supported.
- Remove unused RIP advertisements.
- Document all advertised networks.

---

## Notes

- RIP operates at **Layer 3 (Network Layer)**.
- RIP uses **UDP Port 520** for routing updates.
- Routers exchange their routing tables every **30 seconds** by default.
- The maximum valid path length is **15 hops**; a metric of **16** indicates an unreachable network.
- Wireshark can decode RIP Requests, Responses, routing metrics, advertised networks, version information, and timers, making it useful for troubleshooting legacy routing environments.

---

# 50. Border Gateway Protocol (BGP)

Border Gateway Protocol (BGP) is the routing protocol that enables Autonomous Systems (AS) to exchange routing information across the Internet. Unlike Interior Gateway Protocols (IGPs) such as OSPF and RIP, BGP is an Exterior Gateway Protocol (EGP) designed for inter-domain routing.

BGP is considered the backbone routing protocol of the Internet, allowing Internet Service Providers (ISPs), cloud providers, and large enterprises to exchange millions of network prefixes efficiently.

---

## BGP Communication Overview

```text
Autonomous System 65001

        │

        │ BGP Update

        ▼

Autonomous System 65002

        │

        │ Route Advertisement

        ▼

Internet
```

---

## BGP Architecture

```text
+----------------------+
| Routing Table        |
+----------------------+
| BGP Decision Process |
+----------------------+
| BGP Protocol         |
+----------------------+
| TCP Port 179         |
+----------------------+
| IP                   |
+----------------------+
| Ethernet             |
+----------------------+
```

---

## BGP Characteristics

| Feature | Description |
|----------|-------------|
| Protocol Type | Path Vector |
| RFC | RFC 4271 |
| Transport | TCP |
| Default Port | TCP 179 |
| Administrative Scope | Inter-Domain |
| Metric | Path Attributes |

---

## BGP Neighbor States

| State | Description |
|--------|-------------|
| Idle | Waiting to start connection |
| Connect | TCP connection initiated |
| Active | Attempting to establish session |
| OpenSent | OPEN message sent |
| OpenConfirm | KEEPALIVE expected |
| Established | BGP session operational |

---

## BGP Message Types

| Message | Description |
|----------|-------------|
| OPEN | Establish a BGP session |
| UPDATE | Advertise or withdraw routes |
| KEEPALIVE | Maintain neighbor relationship |
| NOTIFICATION | Report errors and terminate session |
| ROUTE-REFRESH | Request route re-advertisement |

---

## BGP Path Attributes

| Attribute | Description |
|-----------|-------------|
| AS_PATH | Sequence of Autonomous Systems |
| NEXT_HOP | Next router toward destination |
| LOCAL_PREF | Preferred outbound path |
| MED | Multi-Exit Discriminator |
| ORIGIN | Source of route |
| COMMUNITY | Route grouping and policy |

---

## BGP Session Establishment

```text
Router A

TCP Connection
────────────►

Router B

OPEN
────────────►

OPEN
◄────────────

KEEPALIVE
────────────►

KEEPALIVE
◄────────────

Established
```

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `bgp` | Display all BGP packets |
| `tcp.port == 179` | BGP traffic |
| `bgp.type == 1` | OPEN messages |
| `bgp.type == 2` | UPDATE messages |
| `bgp.type == 3` | NOTIFICATION messages |
| `bgp.type == 4` | KEEPALIVE messages |

---

## BGP Route Advertisement Example

```text
Router A

Network:
192.168.10.0/24

↓

BGP UPDATE

────────────►

Router B

↓

Routing Table Updated
```

---

## BGP Analysis Workflow

```text
Locate BGP Traffic
         │
         ▼
Verify TCP Session
         │
         ▼
Inspect OPEN Messages
         │
         ▼
Analyze UPDATE Messages
         │
         ▼
Confirm KEEPALIVE Exchange
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Neighbor Not Established | TCP Port 179 |
| Route Not Advertised | UPDATE Messages |
| Frequent Disconnects | KEEPALIVE / NOTIFICATION |
| Routing Policy Issue | Path Attributes |
| Route Flapping | UPDATE Frequency |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Unexpected BGP Neighbor | Unauthorized Router |
| Frequent Route Withdrawals | Route Flapping |
| Large Number of UPDATE Messages | Routing Instability |
| Unexpected AS_PATH | Route Hijacking |
| Excessive NOTIFICATION Messages | Session Errors |
| Invalid NEXT_HOP | Misconfiguration |

---

## BGP vs OSPF

| Feature | BGP | OSPF |
|----------|------|------|
| Routing Type | Path Vector | Link-State |
| Scope | Inter-Domain | Intra-Domain |
| Transport | TCP 179 | IP Protocol 89 |
| Metric | Path Attributes | Cost |
| Typical Usage | Internet Routing | Enterprise Networks |
| Convergence | Slower | Faster |

---

## Best Practices

- Configure authentication for BGP peer sessions where supported.
- Monitor BGP neighbor state changes continuously.
- Filter incoming and outgoing route advertisements.
- Validate AS_PATH information to prevent route hijacking.
- Implement prefix filtering and maximum-prefix limits.
- Investigate unexpected route withdrawals and UPDATE storms.

---

## Notes

- BGP operates at **Layer 7 (Application Layer)** while relying on **TCP Port 179** for reliable communication.
- Every Internet Service Provider (ISP) relies on BGP to exchange routing information with other Autonomous Systems.
- BGP selects the best route using multiple **path attributes** rather than a single metric like hop count.
- Because BGP influences global Internet routing, configuration errors can have widespread consequences.
- Wireshark can decode OPEN, UPDATE, KEEPALIVE, and NOTIFICATION messages, along with path attributes such as AS_PATH, NEXT_HOP, LOCAL_PREF, MED, and COMMUNITY, making it essential for troubleshooting enterprise and Internet-scale routing.

---

# 51. Dynamic Host Configuration Protocol for IPv6 (DHCPv6)

Dynamic Host Configuration Protocol for IPv6 (DHCPv6) is an Application Layer protocol that automatically assigns IPv6 network configuration parameters to clients. Unlike DHCP for IPv4, DHCPv6 works alongside IPv6 Neighbor Discovery (NDP) and Stateless Address Autoconfiguration (SLAAC), allowing flexible address assignment and network configuration.

DHCPv6 is commonly used in enterprise networks to provide centralized management of IPv6 addresses, DNS servers, domain names, and other network configuration options.

---

## DHCPv6 Communication Overview

```text
Client

        │ Solicit

        ▼

DHCPv6 Server

        │ Advertise

        ▼

Client

        │ Request

        ▼

DHCPv6 Server

        │ Reply

        ▼

IPv6 Configuration Completed
```

---

## DHCPv6 Architecture

```text
+----------------------+
| Application          |
+----------------------+
| DHCPv6               |
+----------------------+
| UDP                  |
+----------------------+
| IPv6                 |
+----------------------+
| Ethernet             |
+----------------------+
```

---

## Default DHCPv6 Ports

| Port | Protocol | Description |
|------|----------|-------------|
| UDP 546 | Client | DHCPv6 Client |
| UDP 547 | Server | DHCPv6 Server |

---

## DHCPv6 Message Types

| Message | Description |
|----------|-------------|
| Solicit | Client searches for DHCPv6 servers |
| Advertise | Server responds to Solicit |
| Request | Client requests configuration |
| Confirm | Verify existing configuration |
| Renew | Renew lease with original server |
| Rebind | Renew lease with any server |
| Reply | Server provides configuration |
| Release | Client releases address |
| Decline | Client rejects assigned address |
| Reconfigure | Server requests client reconfiguration |
| Information-Request | Client requests configuration without an address |

---

## DHCPv6 Address Assignment Process

```text
Client

↓

Solicit

↓

Advertise

↓

Request

↓

Reply

↓

IPv6 Address Assigned
```

---

## DHCPv6 Operation Modes

| Mode | Description |
|------|-------------|
| Stateful | DHCPv6 assigns IPv6 addresses |
| Stateless | DHCPv6 supplies only configuration (DNS, Domain Name, etc.) |
| SLAAC + DHCPv6 | Address via SLAAC, configuration via DHCPv6 |

---

## Common Wireshark Display Filters

| Filter | Description |
|--------|-------------|
| `dhcpv6` | Display DHCPv6 packets |
| `udp.port == 546` | DHCPv6 Client |
| `udp.port == 547` | DHCPv6 Server |
| `dhcpv6.msgtype` | DHCPv6 Message Type |
| `ipv6` | IPv6 Traffic |

---

## Example DHCPv6 Exchange

```text
Client

Solicit
────────────►

Server

Advertise
◄────────────

Request
────────────►

Reply
◄────────────
```

---

## DHCPv6 Analysis Workflow

```text
Locate DHCPv6 Traffic
         │
         ▼
Verify Solicit Message
         │
         ▼
Inspect Advertise Response
         │
         ▼
Analyze Request/Reply
         │
         ▼
Confirm IPv6 Configuration
```

---

## Common Analysis Scenarios

| Scenario | What to Inspect |
|----------|-----------------|
| Client Not Receiving Address | Solicit / Advertise |
| Incorrect DNS Configuration | Reply Options |
| Lease Renewal Failure | Renew / Rebind |
| Server Not Responding | UDP Port 547 |
| Duplicate Address Issues | Reply and NDP Traffic |

---

## Indicators of Suspicious Activity

| Indicator | Possible Cause |
|-----------|----------------|
| Multiple DHCPv6 Servers | Rogue DHCPv6 Server |
| Excessive Solicit Messages | Client Connectivity Problem |
| Unexpected Reply Messages | Unauthorized DHCP Server |
| Frequent Renew Requests | Lease Configuration Issue |
| Unknown IPv6 Prefixes | Network Misconfiguration |

---

## DHCPv6 vs DHCP

| Feature | DHCPv4 | DHCPv6 |
|----------|---------|---------|
| IP Version | IPv4 | IPv6 |
| Client Port | UDP 68 | UDP 546 |
| Server Port | UDP 67 | UDP 547 |
| Broadcast | Yes | No (Uses Multicast) |
| Address Assignment | DHCP | DHCPv6 and/or SLAAC |

---

## Best Practices

- Prefer Stateful DHCPv6 when centralized address management is required.
- Combine SLAAC and Stateless DHCPv6 where appropriate.
- Monitor for rogue DHCPv6 servers.
- Verify DNS and domain configuration options.
- Regularly audit lease assignments.
- Correlate DHCPv6 traffic with Neighbor Discovery activity.

---

## Notes

- DHCPv6 operates at **Layer 7 (Application Layer)**.
- Unlike DHCPv4, DHCPv6 does **not** rely on broadcast; it uses **IPv6 multicast** communication.
- DHCPv6 can operate independently or together with **SLAAC (Stateless Address Autoconfiguration)**.
- Enterprise IPv6 deployments often use DHCPv6 for centralized configuration management.
- Wireshark can decode Solicit, Advertise, Request, Reply, Renew, Rebind, and other DHCPv6 messages, along with IPv6 configuration options, making it valuable for IPv6 troubleshooting and network administration.

---
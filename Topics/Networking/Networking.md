---
title: Networking
aliases: [Networking Overview, Networking Glossary, Networking MOC, Computer Networking]
area: Networking
tags: [topic, networking, moc, glossary]
related: ["[[Virtual Switch]]", "[[Virtualization]]", "[[Hyper-V]]", "[[Containers]]", "[[Failover Clustering]]", "[[Live Migration]]"]
created: 2026-12-11
last_reviewed: 2026-12-11
next_review: 2026-12-12
confidence:
status: new
---

# Networking

> **Core in one line:** Rules, devices and media that let computers exchange data reliably across any distance.

This is a **map of content (MOC)**: a hierarchical glossary of networking terms, each with a one-line explanation. Every `[[term]]` is a future note. When you create a note, give it **exactly** the link name as its filename (e.g. `[[OSPF]]` becomes `OSPF.md`) and the link resolves automatically.

**Naming conventions used in this file**
- Established acronyms are used as the note name when that is how professionals say it (`[[TCP]]`, `[[DNS]]`, `[[BGP]]`); the full name follows in the explanation.
- Ambiguous words get a qualifier so filenames stay unique: `[[Network Bridge]]`, `[[Ethernet Frame]]`, `[[Port Number]]`, `[[Switch Port]]`.
- Version numbers stay in the name where they matter (`[[TLS 1.3]]`, `[[HTTP 2]]`, `[[SNMPv3]]`); no slashes, colons or other special characters.
- ✅ marks a term that **already has a note** in `Topics/IT Infrastructure/`.
- ⏳ marks **time-sensitive** information (standards, versions, market state as of Dec 2026). Re-check before relying on it.

---

## Table of contents
1. [[#1. Fundamentals and Core Concepts]]
2. [[#2. Reference Models and Encapsulation]]
3. [[#3. Physical Layer, Media and Cabling]]
4. [[#4. Data Link Layer and Switching]]
5. [[#5. Network Layer and IP Addressing]]
6. [[#6. Routing]]
7. [[#7. Transport Layer]]
8. [[#8. Application Layer Protocols and Network Services]]
9. [[#9. Wireless and Mobile Networking]]
10. [[#10. WAN, Access and Service Provider Networks]]
11. [[#11. Network Security]]
12. [[#12. Virtualization, SDN, NFV and Cloud Networking]]
13. [[#13. Data Center and Storage Networking]]
14. [[#14. Quality of Service and Traffic Engineering]]
15. [[#15. Network Management, Monitoring and Automation]]
16. [[#16. Troubleshooting Tools and Commands]]
17. [[#17. Network Hardware and Devices]]
18. [[#18. Internet Infrastructure and Governance]]
19. [[#19. Industrial, IoT and Specialized Networks]]
20. [[#20. Voice, Video and Real-Time Communication]]
21. [[#21. Design, Architecture and Operations]]
22. [[#22. Standards Bodies and Organizations]]
23. [[#23. Emerging and Future Topics]]
24. [[#24. Quick Reference Tables]]
25. [[#25. Existing Notes Linked Here]]

---

## Relational overview

### Overall mindmap

```mermaid
mindmap
  root((Networking))
    Fundamentals
      Topologies
      Network types LAN WAN
      Bandwidth and latency
      Packet switching
    Models
      OSI model
      TCP/IP model
      Encapsulation
    Physical
      Copper and fiber
      Connectors
      Signal encoding
    Data Link
      Ethernet
      MAC address
      VLAN
      Spanning Tree
    Network Layer
      IPv4 and IPv6
      Subnetting
      NAT
      ICMP
    Routing
      Static routing
      OSPF and IS-IS
      BGP
      MPLS
    Transport
      TCP
      UDP
      QUIC
    Applications
      DNS
      DHCP
      HTTP
      Email and file transfer
    Wireless
      Wi-Fi
      Cellular 5G
      Bluetooth and IoT radio
    WAN and Access
      Fiber and DSL
      SD-WAN
      VPN
    Security
      Firewalls
      Encryption and TLS
      Attacks
      Zero Trust
    Virtual and Cloud
      SDN and NFV
      Virtual switch
      Cloud VPC
    Data Center
      Spine-leaf
      VXLAN EVPN
      Storage networks
    Operations
      Monitoring
      Automation
      Troubleshooting
      Hardware
```

### How the layers depend on each other

```mermaid
graph TD
  APP["Application layer: DNS, HTTP, SMTP"] -->|uses| TRN["Transport layer: TCP, UDP, QUIC"]
  TRN -->|uses| NET["Network layer: IP, ICMP"]
  NET -->|uses| DL["Data link layer: Ethernet, Wi-Fi MAC"]
  DL -->|uses| PHY["Physical layer: copper, fiber, radio"]
  RT["Routing protocols: OSPF, BGP"] -->|populate tables for| NET
  SW["Switching: VLAN, STP"] -->|organizes| DL
  SEC["Security: firewalls, TLS, IPsec"] -.->|protects| APP
  SEC -.->|protects| NET
  MGMT["Management: SNMP, NetFlow, automation"] -.->|observes and controls| NET
  VIRT["Virtualization and SDN"] -.->|abstracts| DL
  VIRT -.->|abstracts| NET
  style NET fill:#f9d77e,stroke:#333
```

---

## 1. Fundamentals and Core Concepts

```mermaid
mindmap
  root((Fundamentals))
    Network types
      PAN LAN MAN WAN
      Intranet Internet
    Topologies
      Star Mesh Ring Bus
    Communication
      Unicast Multicast
      Simplex Duplex
    Switching methods
      Packet switching
      Circuit switching
    Performance
      Bandwidth Throughput
      Latency Jitter
      Packet loss
    Architectures
      Client-server
      Peer-to-peer
```

### 1.1 What a network is
- [[Computer Network]]: Two or more devices connected to share data and resources.
- [[Node]]: Any addressable device or connection point in a network.
- [[Host]]: An end device (PC, server, phone) that sends or receives data, as opposed to devices that only forward it.
- [[End Device]]: A device at the edge of the network where data originates or terminates.
- [[Intermediary Device]]: A device that forwards traffic between hosts (switch, router, access point).
- [[Network Interface]]: The point where a device attaches to a network, physical or virtual.
- [[Link]]: The communication channel connecting two nodes.
- [[Network Protocol]]: An agreed set of rules for message format, order and actions between communicating parties.
- [[Protocol Stack]]: A layered set of protocols working together, each serving the layer above.
- [[Protocol Suite]]: A family of related protocols designed to work together, e.g. the Internet protocol suite.
- [[Network Standard]]: A published, agreed specification (IEEE, IETF RFC, ITU) that ensures interoperability.
- [[Interoperability]]: The ability of equipment from different vendors to work together through shared standards.
- [[Payload]]: The actual user data carried inside a packet, excluding headers.
- [[Header]]: Control information prepended to data (addresses, lengths, flags).
- [[Trailer]]: Control information appended to data, e.g. a frame check sequence.
- [[Overhead]]: Bytes and time spent on control information instead of payload.
- [[Data Communication]]: Exchange of data between devices over a transmission medium.

### 1.2 Network types by size and scope
- [[PAN]]: Personal Area Network, a few metres around one person (Bluetooth, USB).
- [[BAN]]: Body Area Network of wearable or implanted sensors.
- [[LAN]]: Local Area Network covering a home, office or building.
- [[WLAN]]: Wireless LAN, usually Wi-Fi.
- [[CAN Campus Area Network]]: Several LANs interconnected across a campus.
- [[MAN]]: Metropolitan Area Network spanning a city.
- [[WAN]]: Wide Area Network spanning regions or countries.
- [[GAN]]: Global Area Network, e.g. satellite networks covering the globe.
- [[SAN]]: Storage Area Network, a dedicated network for block storage (see section 13).
- [[Internet]]: The global network of interconnected networks running the Internet protocol suite.
- [[Intranet]]: A private network using Internet technologies, accessible only to an organization.
- [[Extranet]]: An intranet extended in a controlled way to partners or customers.
- [[Darknet]]: An overlay network reachable only with special software or authorization (e.g. Tor).
- [[Home Network]]: Small LAN in a household, typically behind one router.
- [[SOHO]]: Small Office/Home Office network class and equipment segment.
- [[Enterprise Network]]: Large organizational network with campus, WAN, data center and security domains.
- [[Carrier Network]]: Network operated by a telecom or service provider.

### 1.3 Topologies
- [[Network Topology]]: The arrangement of nodes and links in a network.
- [[Physical Topology]]: How devices and cables are actually laid out.
- [[Logical Topology]]: How data actually flows, regardless of cabling.
- [[Bus Topology]]: All nodes share one backbone cable; legacy coaxial Ethernet.
- [[Star Topology]]: All nodes connect to a central device; standard for modern Ethernet.
- [[Ring Topology]]: Nodes form a closed loop; data passes from node to node.
- [[Dual Ring]]: Two counter-rotating rings for redundancy (FDDI, SONET).
- [[Mesh Topology]]: Nodes interconnect with multiple paths.
- [[Full Mesh]]: Every node is directly connected to every other node; n(n−1)/2 links.
- [[Partial Mesh]]: Only some nodes have redundant direct links.
- [[Tree Topology]]: Hierarchical stars connected to each other.
- [[Hybrid Topology]]: Combination of two or more topologies.
- [[Point-to-Point]]: A direct link between exactly two endpoints.
- [[Point-to-Multipoint]]: One central node linking to several remote nodes.
- [[Hub and Spoke]]: Central site connected to branch sites; branches talk via the hub.
- [[Daisy Chain]]: Devices connected in series, one after another.

### 1.4 Communication modes and delivery types
- [[Simplex]]: Data flows in one direction only.
- [[Half Duplex]]: Both directions, but only one at a time.
- [[Full Duplex]]: Both directions simultaneously.
- [[Unicast]]: One sender to one receiver.
- [[Broadcast]]: One sender to all nodes in a segment.
- [[Multicast]]: One sender to a subscribed group of receivers.
- [[Anycast]]: One sender to the nearest of several receivers sharing the same address.
- [[Geocast]]: Delivery to nodes within a geographic area.
- [[Synchronous Transmission]]: Sender and receiver share a clock; continuous bit stream.
- [[Asynchronous Transmission]]: Each character framed by start and stop bits; no shared clock.
- [[Serial Transmission]]: Bits sent one after another over one channel.
- [[Parallel Transmission]]: Multiple bits sent simultaneously over multiple channels.
- [[Baseband]]: The medium carries a single digital signal at a time (e.g. Ethernet).
- [[Broadband Signaling]]: The medium carries multiple signals on different frequencies (e.g. cable TV).

### 1.5 Switching methods
- [[Circuit Switching]]: A dedicated path is reserved for the whole session (classic telephone network).
- [[Packet Switching]]: Data split into packets that travel independently and share links.
- [[Message Switching]]: Whole messages stored and forwarded hop by hop; historic.
- [[Datagram]]: A self-contained packet routed independently, with no prior connection.
- [[Virtual Circuit]]: A logical path set up before data flows over a packet network (Frame Relay, ATM, MPLS LSP).
- [[Connection-Oriented Communication]]: A session is established before data is exchanged (TCP).
- [[Connectionless Communication]]: Data is sent without prior setup (UDP, IP).
- [[Store and Forward]]: A device receives the entire unit before forwarding it.
- [[Statistical Multiplexing]]: Link capacity shared dynamically according to demand.

### 1.6 Performance metrics
- [[Bandwidth]]: The maximum data rate a link can carry, in bits per second.
- [[Throughput]]: The actual data rate achieved.
- [[Goodput]]: Throughput of useful application data, excluding overhead and retransmissions.
- [[Bit Rate]]: Number of bits transmitted per second.
- [[Baud Rate]]: Number of symbol changes per second; can differ from bit rate.
- [[Latency]]: Time for data to travel from source to destination.
- [[Propagation Delay]]: Time a signal needs to travel the physical distance.
- [[Transmission Delay]]: Time to push all bits of a packet onto the link (size ÷ rate).
- [[Queuing Delay]]: Time a packet waits in a buffer before being sent.
- [[Processing Delay]]: Time a device spends examining and forwarding a packet.
- [[Round-Trip Time]]: Time for a packet to go to a destination and the reply to come back (RTT).
- [[Jitter]]: Variation in packet delay; harmful for voice and video.
- [[Packet Loss]]: Percentage of packets that never arrive.
- [[Bandwidth-Delay Product]]: Bandwidth × RTT; amount of data "in flight" needed to fill a link.
- [[Utilization]]: Percentage of link capacity in use.
- [[Congestion]]: Demand exceeds capacity, causing queuing and loss.
- [[Bottleneck]]: The slowest link limiting end-to-end throughput.
- [[Bufferbloat]]: Excessive buffering causing high latency under load.
- [[Head-of-Line Blocking]]: A delayed first item blocks everything queued behind it.
- [[Availability]]: Share of time a service is operational, e.g. 99.999 % ("five nines").
- [[MTBF]]: Mean Time Between Failures.
- [[MTTR]]: Mean Time To Repair or Recover.
- [[Bit Error Rate]]: Ratio of erroneous bits to total bits transmitted (BER).
- [[Signal-to-Noise Ratio]]: Strength of the signal relative to background noise (SNR), in dB.
- [[Shannon-Hartley Theorem]]: Maximum channel capacity depends on bandwidth and SNR.
- [[Nyquist Theorem]]: Maximum symbol rate of a noiseless channel is twice its bandwidth.

### 1.7 Units and numbers
- [[Bits vs Bytes]]: Network speeds use bits (b), storage uses bytes (B); 1 B = 8 b.
- [[Kbps Mbps Gbps]]: Decimal prefixes for bit rates (1 Gbps = 10⁹ bit/s).
- [[Binary Prefixes]]: KiB, MiB, GiB (powers of 1024) vs. decimal KB, MB, GB.
- [[Octet]]: Exactly 8 bits; preferred term in networking standards.
- [[Nibble]]: 4 bits; one hexadecimal digit.
- [[Hexadecimal]]: Base-16 notation used for MAC and IPv6 addresses.
- [[Binary Notation]]: Base-2 notation used for subnet calculations.
- [[Decibel]]: Logarithmic ratio unit used for signal levels and loss (dB, dBm).
- [[dBm]]: Power level relative to 1 milliwatt; typical Wi-Fi RSSI is −30 to −90 dBm.

### 1.8 Architectures and communication models
- [[Client-Server Model]]: Clients request services from central servers.
- [[Peer-to-Peer]]: Nodes act as both client and server (P2P).
- [[Three-Tier Architecture]]: Presentation, application and data tiers separated across systems.
- [[Publish-Subscribe]]: Senders publish to topics, receivers subscribe (MQTT, Kafka).
- [[Request-Response]]: A client sends a request and waits for a reply (HTTP).
- [[Distributed System]]: Multiple networked computers cooperating as one system.
- [[Edge Computing]]: Processing data near where it is created, not in a central cloud.
- [[Fog Computing]]: A layer of compute between edge devices and the cloud.
- [[Thin Client]]: A lightweight device relying on a server for processing.
- [[Network Effect]]: A network gains value as more users join (Metcalfe's law).
- [[Metcalfes Law]]: Network value grows roughly with the square of connected users; a heuristic, not a law of nature.
- [[End-to-End Principle]]: Put intelligence in end hosts, keep the network core simple.
- [[Robustness Principle]]: "Be conservative in what you send, liberal in what you accept" (Postel's law); now debated.
- [[Best Effort Delivery]]: The network tries to deliver but guarantees nothing (IP).

---

## 2. Reference Models and Encapsulation

```mermaid
mindmap
  root((Reference Models))
    OSI model
      7 Application
      6 Presentation
      5 Session
      4 Transport
      3 Network
      2 Data Link
      1 Physical
    TCP/IP model
      Application
      Transport
      Internet
      Link
    Encapsulation
      Data Segment Packet Frame Bits
      Headers and trailers
    Concepts
      PDU and SDU
      Peer layers
      Service access point
```

### 2.1 Models
- [[OSI Model]]: ISO's seven-layer reference model for describing network functions.
- [[TCP IP Model]]: Four-layer (sometimes five-layer) practical model of the Internet protocol suite.
- [[Internet Protocol Suite]]: The full family of Internet protocols (TCP, UDP, IP, ICMP, etc.).
- [[Five-Layer Model]]: Teaching hybrid of OSI and TCP/IP with separate physical and data link layers.
- [[DoD Model]]: Original name of the TCP/IP model from the US Department of Defense.
- [[Hourglass Model]]: The Internet's "narrow waist": many apps and media, one IP layer in between.

### 2.2 OSI layers
- [[Physical Layer]]: Layer 1, transmits raw bits as electrical, optical or radio signals.
- [[Data Link Layer]]: Layer 2, frames data and handles local delivery with MAC addresses.
- [[LLC Sublayer]]: Upper part of layer 2 (IEEE 802.2), interfaces with the network layer.
- [[MAC Sublayer]]: Lower part of layer 2, controls medium access and hardware addressing.
- [[Network Layer]]: Layer 3, logical addressing and routing between networks.
- [[Transport Layer]]: Layer 4, end-to-end delivery, ports, reliability and flow control.
- [[Session Layer]]: Layer 5, sets up, manages and ends sessions between applications.
- [[Presentation Layer]]: Layer 6, data formatting, encoding, compression and encryption.
- [[Application Layer]]: Layer 7, network services used directly by applications.
- [[Layer 2.5]]: Informal label for protocols between layers 2 and 3, e.g. MPLS.
- [[Layer 8]]: Joke "user layer"; human error as the cause of a problem.
- [[Mnemonic OSI Layers]]: Memory aids such as "Please Do Not Throw Sausage Pizza Away" (layers 1 to 7).

### 2.3 Encapsulation and data units
- [[Encapsulation]]: Each layer wraps data from the layer above with its own header (and trailer).
- [[Decapsulation]]: The receiving side removes headers layer by layer.
- [[PDU]]: Protocol Data Unit, the unit of data at a given layer.
- [[SDU]]: Service Data Unit, the data handed down from the layer above before encapsulation.
- [[Bit]]: The PDU of layer 1.
- [[Ethernet Frame]]: The PDU of layer 2 on Ethernet.
- [[Packet]]: The PDU of layer 3 (IP packet).
- [[Segment]]: The PDU of TCP at layer 4.
- [[UDP Datagram]]: The PDU of UDP at layer 4.
- [[Message]]: Generic term for application-layer data.
- [[Peer-to-Peer Communication Layers]]: Each layer logically talks to the same layer on the remote device.
- [[Service Access Point]]: The interface where one layer offers services to the layer above (SAP).
- [[Protocol Multiplexing]]: Several upper-layer protocols share one lower layer, distinguished by type fields (EtherType, protocol number, port).
- [[Cross-Layer Design]]: Deliberately sharing information across layers for optimization.
- [[Tunneling]]: Encapsulating one protocol inside another to carry it across a network.

---

## 3. Physical Layer, Media and Cabling

```mermaid
mindmap
  root((Physical Layer))
    Copper
      Twisted pair
      Cat5e Cat6 Cat6A Cat8
      Coaxial
    Fiber
      Single-mode
      Multimode
      Connectors LC SC
    Wireless media
      Radio
      Infrared
    Signaling
      Encoding NRZ PAM4
      Modulation QAM
      Multiplexing
    Problems
      Attenuation
      Crosstalk
      EMI
    Infrastructure
      Patch panel
      Structured cabling
      PoE
```

### 3.1 Transmission media
- [[Transmission Medium]]: The physical path signals travel through: copper, fiber or air.
- [[Guided Media]]: Media that physically direct the signal (cables).
- [[Unguided Media]]: Wireless media where signals propagate through air or space.
- [[Twisted Pair Cable]]: Pairs of copper wires twisted to cancel interference.
- [[UTP]]: Unshielded Twisted Pair, the common office Ethernet cable.
- [[STP Cable]]: Shielded Twisted Pair (not to be confused with Spanning Tree Protocol).
- [[FTP Cable]]: Foiled Twisted Pair with an overall foil shield (not File Transfer Protocol).
- [[SFTP Cable]]: Braided and foil shielded twisted pair; naming varies (see ISO/IEC 11801 codes like U/UTP, S/FTP).
- [[Coaxial Cable]]: Central conductor surrounded by shielding; used for cable TV and DOCSIS.
- [[Twinax]]: Two-conductor shielded cable used in short Direct Attach Copper links.
- [[Fiber Optic Cable]]: Glass or plastic fibers carrying light pulses; high bandwidth, long distance.
- [[Single-Mode Fiber]]: Narrow core (~9 µm), one light path, long distances (km).
- [[Multimode Fiber]]: Wider core (50 or 62.5 µm), many light paths, shorter distances.
- [[OM1 to OM5]]: Multimode fiber grades; OM3 and OM4 are common for 10 to 100 Gbps in data centers.
- [[OS1 and OS2]]: Single-mode fiber grades; OS2 for long-haul and outdoor.
- [[Plastic Optical Fiber]]: Inexpensive fiber for very short links (cars, home).
- [[Dark Fiber]]: Installed but unused fiber, leasable by customers who add their own equipment.
- [[Submarine Cable]]: Undersea fiber cables that carry most intercontinental traffic.
- [[Powerline Communication]]: Data over electrical wiring (HomePlug, G.hn).

### 3.2 Cable categories (copper)
- [[Cat5e]]: Up to 1 Gbps at 100 m; also 2.5GBASE-T.
- [[Cat6]]: 1 Gbps at 100 m, 10 Gbps up to about 55 m.
- [[Cat6A]]: 10 Gbps at 100 m, 500 MHz.
- [[Cat7]]: ISO class F shielded cable; not a TIA standard, uses GG45/TERA connectors officially.
- [[Cat8]]: 25 or 40 Gbps up to 30 m for data center links.
- [[Plenum Cable]]: Fire-resistant jacket for air-handling spaces (CMP rating).
- [[Riser Cable]]: Rated for vertical runs between floors (CMR rating).
- [[Patch Cable]]: Short cable connecting devices to ports or patch panels.
- [[Straight-Through Cable]]: Same pinout on both ends; connects unlike devices.
- [[Crossover Cable]]: Swapped transmit and receive pairs; connected like devices before Auto-MDIX.
- [[Rollover Cable]]: Console cable with reversed pinout for Cisco-style devices.
- [[T568A and T568B]]: The two standard wiring orders for RJ45 connectors.
- [[Auto-MDIX]]: Port feature detecting and correcting cable type automatically.

### 3.3 Connectors and transceivers
- [[RJ45]]: 8P8C modular connector used for twisted-pair Ethernet.
- [[RJ11]]: Smaller modular connector for telephone lines and DSL.
- [[BNC Connector]]: Bayonet connector for coaxial cable (legacy 10BASE2, video).
- [[F-Type Connector]]: Screw-on coax connector for cable TV and modems.
- [[LC Connector]]: Small form-factor fiber connector; data center standard.
- [[SC Connector]]: Square push-pull fiber connector, common in FTTH.
- [[ST Connector]]: Bayonet-style round fiber connector, legacy.
- [[MPO MTP Connector]]: Multi-fiber connector for parallel optics (40G, 100G, 400G).
- [[UPC and APC Polish]]: Fiber end-face polish types; APC (green) is angled for lower reflection.
- [[Transceiver]]: Module converting electrical signals to optical or copper line signals.
- [[SFP]]: Small Form-factor Pluggable transceiver, 1 Gbps.
- [[SFP Plus]]: Enhanced SFP for 10 Gbps (SFP+).
- [[SFP28]]: 25 Gbps SFP variant.
- [[QSFP]]: Quad SFP; QSFP+ (40G), QSFP28 (100G), QSFP56 (200G).
- [[QSFP-DD]]: Double-density QSFP for 400G and 800G.
- [[OSFP]]: Octal SFP form factor for 400G, 800G and 1.6T. ⏳
- [[GBIC]]: Older, larger predecessor of SFP.
- [[DAC Cable]]: Direct Attach Copper; twinax cable with transceivers built on.
- [[AOC Cable]]: Active Optical Cable; fiber with fixed transceivers on each end.
- [[Co-Packaged Optics]]: Optics placed next to the switch ASIC to save power. ⏳
- [[Media Converter]]: Device converting between copper and fiber.
- [[Console Port]]: Serial management port for out-of-band device configuration.

### 3.4 Signaling, encoding and modulation
- [[Analog Signal]]: Continuous signal with infinitely many values.
- [[Digital Signal]]: Signal with discrete levels representing bits.
- [[Line Coding]]: Mapping of bits to physical signal levels.
- [[NRZ]]: Non-Return-to-Zero; two levels, one bit per symbol.
- [[Manchester Encoding]]: Transition in each bit period; used by 10 Mbps Ethernet.
- [[4B5B Encoding]]: Maps 4 data bits to 5 code bits for clock recovery (Fast Ethernet).
- [[8b 10b Encoding]]: Maps 8 bits to 10 bits for DC balance (Gigabit Ethernet fiber, Fibre Channel).
- [[64b 66b Encoding]]: Low-overhead block encoding for 10G and faster Ethernet.
- [[PAM4]]: Four-level Pulse Amplitude Modulation, 2 bits per symbol; used in 50G+ lanes.
- [[Modulation]]: Varying a carrier wave to encode data.
- [[Amplitude Modulation]]: Information encoded in carrier amplitude (AM, ASK).
- [[Frequency Modulation]]: Information encoded in carrier frequency (FM, FSK).
- [[Phase Modulation]]: Information encoded in carrier phase (PSK, BPSK, QPSK).
- [[QAM]]: Quadrature Amplitude Modulation; combines amplitude and phase (16-, 64-, 256-, 1024-, 4096-QAM).
- [[OFDM]]: Orthogonal Frequency-Division Multiplexing; many narrow subcarriers (Wi-Fi, LTE, DSL).
- [[Symbol]]: One signal state on the line, carrying one or more bits.
- [[Carrier Wave]]: The base frequency that is modulated to carry data.
- [[Clock Recovery]]: Receiver deriving timing from the received signal.
- [[Forward Error Correction]]: Adding redundancy so the receiver can fix errors without retransmission (FEC).
- [[Scrambling]]: Randomizing bit patterns to avoid long runs and aid clock recovery.

### 3.5 Multiplexing
- [[Multiplexing]]: Combining multiple signals over one shared medium.
- [[Demultiplexing]]: Separating combined signals back out.
- [[TDM]]: Time-Division Multiplexing; each signal gets a time slot.
- [[FDM]]: Frequency-Division Multiplexing; each signal gets a frequency band.
- [[WDM]]: Wavelength-Division Multiplexing; multiple light colors on one fiber.
- [[CWDM]]: Coarse WDM, up to 18 widely spaced wavelengths, cheaper.
- [[DWDM]]: Dense WDM, many tightly spaced wavelengths for long-haul capacity.
- [[CDM]]: Code-Division Multiplexing; signals separated by codes (CDMA).
- [[SDM Space Division]]: Separate physical paths or antennas (MIMO, multi-core fiber).
- [[Inverse Multiplexing]]: Splitting one stream across several links.

### 3.6 Physical impairments
- [[Attenuation]]: Signal loss over distance, measured in dB.
- [[Noise]]: Unwanted electrical or radio energy disturbing the signal.
- [[EMI]]: Electromagnetic Interference from motors, power lines, etc.
- [[RFI]]: Radio Frequency Interference.
- [[Crosstalk]]: Signal leaking from one pair into another.
- [[NEXT]]: Near-End Crosstalk, measured at the transmitting end.
- [[FEXT]]: Far-End Crosstalk, measured at the far end.
- [[Alien Crosstalk]]: Interference between adjacent cables, critical for 10GBASE-T.
- [[Dispersion]]: Pulse spreading in fiber, limiting distance and speed.
- [[Chromatic Dispersion]]: Different wavelengths travel at different speeds.
- [[Modal Dispersion]]: Different light paths in multimode fiber arrive at different times.
- [[Insertion Loss]]: Loss caused by a connector or component in the path.
- [[Return Loss]]: Signal reflected back toward the source; higher is better.
- [[Optical Power Budget]]: Allowed total loss between transmitter and receiver.
- [[Impedance Mismatch]]: Causes reflections when cable impedance changes.
- [[Ground Loop]]: Unwanted current between different ground potentials.
- [[Reflection]]: Signal bouncing back due to impedance change or bad connectors.
- [[Bend Radius]]: Minimum radius a cable may be bent without damage or loss.

### 3.7 Structured cabling and facilities
- [[Structured Cabling]]: Standardized cabling system (TIA-568, ISO/IEC 11801) for buildings.
- [[Horizontal Cabling]]: Cabling from the telecom room to wall outlets (max 90 m permanent link).
- [[Backbone Cabling]]: Vertical cabling between telecom rooms and buildings.
- [[Patch Panel]]: Panel of ports terminating cable runs for flexible patching.
- [[Keystone Jack]]: Snap-in modular jack for wall plates and patch panels.
- [[Punch Down Block]]: Terminal block where wires are punched in (110, Krone, 66).
- [[Wall Outlet]]: Network socket where end devices plug in.
- [[MDF]]: Main Distribution Frame, the central wiring point.
- [[IDF]]: Intermediate Distribution Frame, a floor or wing wiring closet.
- [[Telecommunications Room]]: Room housing IDF equipment.
- [[Demarcation Point]]: Where the provider's responsibility ends and the customer's begins (demarc).
- [[Smart Jack]]: Provider device at the demarc that supports remote loopback tests.
- [[Server Rack]]: Standard 19-inch frame holding network gear, measured in rack units (U).
- [[Rack Unit]]: 1U = 1.75 inches (44.45 mm) of rack height.
- [[Cable Management]]: Organizing cables with trays, ladders and labels.
- [[Fiber Splice]]: Permanent joint between two fibers (fusion or mechanical).
- [[Fusion Splicing]]: Melting fibers together with an electric arc for lowest loss.
- [[Cable Certification]]: Testing installed cable against category standards.

### 3.8 Power over Ethernet
- [[PoE]]: Power over Ethernet; delivers DC power and data on the same cable.
- [[IEEE 802.3af]]: Original PoE, up to 15.4 W at the source.
- [[IEEE 802.3at]]: PoE+, up to 30 W at the source.
- [[IEEE 802.3bt]]: PoE++ Types 3 and 4, up to 60 W and 90 W.
- [[PSE]]: Power Sourcing Equipment, the switch or injector that provides power.
- [[PD]]: Powered Device, e.g. an access point, IP phone or camera.
- [[PoE Injector]]: Adds power to a link when the switch has no PoE.
- [[PoE Budget]]: Total power a switch can deliver across all ports.
- [[Passive PoE]]: Non-standard always-on power; can damage non-PoE devices.
- [[SPE]]: Single Pair Ethernet (802.3cg and others) with PoDL power for industrial and automotive use.

---

## 4. Data Link Layer and Switching

```mermaid
mindmap
  root((Data Link and Switching))
    Ethernet
      Frame format
      MAC address
      Speeds 10M to 800G
    Access control
      CSMA/CD
      CSMA/CA
    Switching
      MAC table
      Forwarding methods
      Collision and broadcast domains
    VLANs
      802.1Q tagging
      Trunk and access ports
      Inter-VLAN routing
    Loop prevention
      STP RSTP MSTP
      BPDU Guard
    Aggregation
      LACP
      MLAG
    Port security
      802.1X
      DHCP snooping
```

### 4.1 Layer 2 basics
- [[MAC Address]]: 48-bit hardware address of a network interface, written as 12 hex digits.
- [[OUI]]: Organizationally Unique Identifier, the first 24 bits of a MAC identifying the vendor.
- [[EUI-48]]: IEEE name for 48-bit MAC addresses.
- [[EUI-64]]: 64-bit identifier; also a method to derive IPv6 interface IDs from a MAC.
- [[Burned-In Address]]: The factory-assigned MAC address (BIA).
- [[Locally Administered Address]]: A MAC set by software or admin; second-least-significant bit of first octet is 1.
- [[MAC Randomization]]: Devices use random MACs to protect privacy, especially on Wi-Fi.
- [[Broadcast MAC Address]]: FF:FF:FF:FF:FF:FF, reaches every device in the segment.
- [[Multicast MAC Address]]: MAC with the least significant bit of the first octet set; IPv4 multicast maps to 01:00:5E.
- [[Frame Check Sequence]]: CRC-32 trailer used to detect corrupted frames (FCS).
- [[CRC]]: Cyclic Redundancy Check, an error-detecting code.
- [[Checksum]]: Simple sum-based value for detecting errors.
- [[Parity Bit]]: One extra bit for basic error detection.
- [[Error Detection]]: Discovering that data was corrupted (CRC, checksum).
- [[Error Correction]]: Repairing corrupted data (FEC, retransmission).
- [[Framing]]: Marking the start and end of frames in a bit stream.
- [[Preamble]]: Alternating bit pattern before an Ethernet frame for synchronization.
- [[Start Frame Delimiter]]: Byte that marks the start of the frame after the preamble (SFD).
- [[EtherType]]: 2-byte field indicating the payload protocol (0x0800 IPv4, 0x86DD IPv6, 0x0806 ARP).
- [[Interframe Gap]]: Mandatory idle time between frames (96 bit times).
- [[Runt Frame]]: A frame shorter than 64 bytes, usually from collisions.
- [[Giant Frame]]: A frame larger than the allowed maximum.
- [[Jumbo Frame]]: Ethernet frames with payloads above 1500 bytes, commonly 9000; must be configured end to end.
- [[Baby Giant Frame]]: Frame slightly above 1518 bytes due to tags (e.g. 1522 with 802.1Q).
- [[MTU]]: Maximum Transmission Unit, largest payload a link carries (1500 bytes on standard Ethernet).
- [[Flow Control Ethernet]]: IEEE 802.3x PAUSE frames ask the sender to stop briefly.
- [[Priority Flow Control]]: Per-priority PAUSE (802.1Qbb) used for lossless data center traffic (PFC).
- [[HDLC]]: High-Level Data Link Control, bit-oriented serial WAN framing.
- [[PPP]]: Point-to-Point Protocol for serial and dial-up links with authentication (PAP, CHAP).
- [[PPPoE]]: PPP over Ethernet, still used by many DSL and fiber ISPs to authenticate subscribers.
- [[SLIP]]: Serial Line IP, a primitive predecessor of PPP.
- [[LLDP]]: Link Layer Discovery Protocol (802.1AB), vendor-neutral neighbor discovery.
- [[LLDP-MED]]: LLDP extension for VoIP phones (VLAN, PoE, location).
- [[CDP]]: Cisco Discovery Protocol, proprietary neighbor discovery.
- [[Token Ring]]: IEEE 802.5 legacy LAN where a token grants permission to send.
- [[FDDI]]: Fiber Distributed Data Interface, legacy 100 Mbps dual-ring LAN.
- [[ARCNET]]: Legacy token-passing LAN technology.

### 4.2 Medium access control
- [[Media Access Control]]: Rules for which device may transmit on a shared medium and when.
- [[CSMA]]: Carrier Sense Multiple Access, listen before talking.
- [[CSMA CD]]: CSMA with Collision Detection, used by half-duplex Ethernet.
- [[CSMA CA]]: CSMA with Collision Avoidance, used by Wi-Fi.
- [[Collision]]: Two devices transmit at once on a shared medium and the signals corrupt each other.
- [[Late Collision]]: Collision after the first 64 bytes; typically a duplex mismatch or cable too long.
- [[Exponential Backoff]]: Waiting a random, growing time after collisions before retrying.
- [[Token Passing]]: A token circulates and only its holder may transmit.
- [[ALOHA]]: Early random-access radio protocol; ancestor of Ethernet.
- [[Polling]]: A controller asks each station in turn whether it has data.
- [[TDMA]]: Time Division Multiple Access, users share a channel by time slots.
- [[FDMA]]: Frequency Division Multiple Access.
- [[CDMA]]: Code Division Multiple Access, used in 3G networks.
- [[OFDMA]]: Orthogonal Frequency Division Multiple Access, used in LTE, 5G and Wi-Fi 6.

### 4.3 Ethernet standards
- [[Ethernet]]: The dominant wired LAN technology, standardized as IEEE 802.3.
- [[IEEE 802.3]]: The working group and standard family for Ethernet.
- [[Ethernet II]]: The DIX frame format used by almost all IP traffic.
- [[IEEE 802.2]]: Logical Link Control standard used with 802.3 length-field frames.
- [[SNAP]]: Subnetwork Access Protocol header extending 802.2 LLC.
- [[10BASE-T]]: 10 Mbps Ethernet over twisted pair.
- [[10BASE5 and 10BASE2]]: Legacy thick and thin coaxial Ethernet.
- [[Fast Ethernet]]: 100 Mbps Ethernet (100BASE-TX).
- [[Gigabit Ethernet]]: 1 Gbps Ethernet (1000BASE-T, 1000BASE-SX, 1000BASE-LX).
- [[Multi-Gigabit Ethernet]]: 2.5GBASE-T and 5GBASE-T over Cat5e and Cat6 (802.3bz).
- [[10 Gigabit Ethernet]]: 10GBASE-T, 10GBASE-SR, 10GBASE-LR and others.
- [[25 Gigabit Ethernet]]: Common server uplink speed in data centers.
- [[40 Gigabit Ethernet]]: Four 10G lanes; mostly replaced by 100G.
- [[100 Gigabit Ethernet]]: Core and spine speed; four 25G lanes or two 50G lanes or one 100G lane.
- [[400 Gigabit Ethernet]]: High-end data center and carrier links (802.3bs).
- [[800 Gigabit Ethernet]]: Current top-end, driven by AI clusters (802.3df). ⏳
- [[1.6 Terabit Ethernet]]: Next speed step under standardization and early deployment. ⏳
- [[Ethernet Naming Convention]]: Speed + BASE (baseband) + medium code, e.g. 10GBASE-LR = 10 Gbps, long reach.
- [[Autonegotiation]]: Link partners agree on speed and duplex automatically.
- [[Duplex Mismatch]]: One side full, the other half duplex; causes late collisions and slowness.
- [[Energy-Efficient Ethernet]]: 802.3az; links sleep during idle periods (EEE).
- [[Synchronous Ethernet]]: Distributes frequency timing over the Ethernet physical layer (SyncE).
- [[Carrier Ethernet]]: Ethernet services delivered by providers across MANs and WANs (MEF).
- [[Metro Ethernet]]: Ethernet-based MAN services.
- [[Automotive Ethernet]]: Single-pair Ethernet in vehicles (100BASE-T1, 1000BASE-T1).
- [[PHY]]: The chip implementing the physical layer of a port.
- [[MII]]: Media Independent Interface between MAC and PHY (GMII, RGMII, SGMII, XGMII).
- [[SerDes]]: Serializer/Deserializer; converts parallel data to high-speed serial lanes.

### 4.4 Switching concepts
- [[Network Switch]]: Layer 2 device forwarding frames based on destination MAC address.
- [[Network Bridge]]: Connects two LAN segments and filters traffic by MAC; a switch is a multiport bridge.
- [[Network Hub]]: Legacy layer 1 device repeating all signals to all ports.
- [[Repeater]]: Regenerates a signal to extend distance.
- [[MAC Address Table]]: Switch table mapping MAC addresses to ports (also CAM table).
- [[CAM Table]]: Content Addressable Memory that stores the MAC table for fast lookup.
- [[TCAM]]: Ternary CAM; stores entries with "don't care" bits for ACLs and routes in hardware.
- [[MAC Learning]]: Switch records the source MAC and incoming port of each frame.
- [[MAC Aging]]: Unused MAC entries are removed after a timeout (default often 300 s).
- [[Flooding]]: Sending a frame out all ports except the source when the destination is unknown.
- [[Unknown Unicast]]: Frame whose destination MAC is not in the table; it gets flooded.
- [[BUM Traffic]]: Broadcast, Unknown unicast and Multicast traffic that is flooded.
- [[Forwarding]]: Sending a frame out the single correct port.
- [[Filtering]]: Dropping a frame whose destination is on the same port it came from.
- [[Store-and-Forward Switching]]: Switch receives the whole frame and checks the FCS before forwarding.
- [[Cut-Through Switching]]: Switch forwards as soon as the destination MAC is read; lower latency.
- [[Fragment-Free Switching]]: Forwards after the first 64 bytes to avoid runts.
- [[Collision Domain]]: Area where frames can collide; each switch port is its own.
- [[Broadcast Domain]]: Area reached by a broadcast; bounded by routers or VLANs.
- [[Microsegmentation Switching]]: Each host on its own switch port, eliminating collisions.
- [[Backplane]]: Internal switching fabric capacity of a switch.
- [[Switching Fabric]]: Internal architecture moving frames between ports.
- [[Wire Speed]]: Forwarding at full line rate on all ports simultaneously (non-blocking).
- [[Oversubscription]]: More potential port bandwidth than uplink or fabric capacity.
- [[Head-of-Line Blocking Switch]]: A blocked frame at the head of an input queue delays others; solved with VOQs.
- [[Virtual Output Queue]]: Separate queues per output port to avoid HOL blocking (VOQ).
- [[Managed Switch]]: Configurable switch with VLANs, monitoring and CLI or GUI.
- [[Unmanaged Switch]]: Plug-and-play switch without configuration.
- [[Smart Switch]]: Partially managed switch with a web GUI.
- [[Layer 3 Switch]]: Switch that can also route between VLANs in hardware.
- [[Multilayer Switch]]: Switch operating at layers 2 to 4.
- [[Stackable Switch]]: Several switches managed as one logical unit.
- [[Switch Stacking]]: Connecting switches with stack cables into one logical device.
- [[Chassis Switch]]: Modular switch with line cards and supervisors.
- [[Switch Port]]: A physical interface on a switch.
- [[Uplink Port]]: Port connecting a switch toward the network core.
- [[Port Mirroring]]: Copying traffic from ports or VLANs to a monitor port (SPAN).
- [[SPAN]]: Switched Port Analyzer, Cisco term for local port mirroring.
- [[RSPAN]]: Remote SPAN; mirrored traffic carried over a VLAN.
- [[ERSPAN]]: Encapsulated Remote SPAN over GRE across layer 3.
- [[Storm Control]]: Limits broadcast, multicast or unknown unicast rate on a port.
- [[Broadcast Storm]]: Broadcasts multiply endlessly, usually due to a layer 2 loop.
- [[Switching Loop]]: Redundant layer 2 paths without loop prevention; frames circle forever.
- [[Switch Virtual Interface]]: Virtual layer 3 interface for a VLAN on a switch (SVI).
- [[Private VLAN]]: Isolates ports within the same VLAN (promiscuous, isolated, community).
- [[Port Isolation]]: Prevents communication between certain ports on the same switch.
- [[Virtual Switch]] ✅: Software switch inside a hypervisor connecting VMs (see section 12).

### 4.5 VLANs
- [[VLAN]]: Virtual LAN; logically separates a switch into multiple broadcast domains.
- [[IEEE 802.1Q]]: Standard for VLAN tagging, inserting a 4-byte tag into Ethernet frames.
- [[VLAN Tag]]: 802.1Q field holding TPID, priority (PCP), DEI and 12-bit VLAN ID.
- [[VLAN ID]]: 12-bit number identifying a VLAN, usable 1 to 4094.
- [[Access Port]]: Switch port carrying one untagged VLAN, typically for end devices.
- [[Trunk Port]]: Switch port carrying multiple tagged VLANs between switches.
- [[Native VLAN]]: VLAN sent untagged on an 802.1Q trunk.
- [[Default VLAN]]: VLAN 1, to which all ports belong initially.
- [[Voice VLAN]]: Separate VLAN for IP phones, often signaled by CDP or LLDP-MED.
- [[Management VLAN]]: VLAN reserved for device management interfaces.
- [[ISL]]: Inter-Switch Link, obsolete Cisco proprietary trunking protocol.
- [[DTP]]: Dynamic Trunking Protocol, Cisco auto-negotiation of trunks; disable for security.
- [[VTP]]: VLAN Trunking Protocol, Cisco protocol to distribute VLAN definitions.
- [[MVRP]]: Multiple VLAN Registration Protocol, standard dynamic VLAN registration.
- [[QinQ]]: 802.1ad stacked VLAN tags; providers carry customer VLANs inside an outer tag.
- [[IEEE 802.1ad]]: Provider Bridging standard (QinQ).
- [[IEEE 802.1ah]]: Provider Backbone Bridging, MAC-in-MAC encapsulation (PBB).
- [[Inter-VLAN Routing]]: Routing traffic between VLANs with a router or layer 3 switch.
- [[Router on a Stick]]: One router interface with subinterfaces routes between VLANs over a trunk.
- [[Subinterface]]: Logical interface on a physical port, often one per VLAN.
- [[VLAN Hopping]]: Attack reaching other VLANs via switch spoofing or double tagging.
- [[Double Tagging Attack]]: Abuses the native VLAN to inject frames into another VLAN.
- [[Dynamic VLAN Assignment]]: VLAN chosen by RADIUS after 802.1X authentication.

### 4.6 Loop prevention: Spanning Tree
- [[STP]]: Spanning Tree Protocol (802.1D); blocks redundant layer 2 paths to prevent loops.
- [[RSTP]]: Rapid Spanning Tree (802.1w); converges in seconds instead of 30 to 50 seconds.
- [[MSTP]]: Multiple Spanning Tree (802.1s); maps VLAN groups to separate tree instances.
- [[PVST Plus]]: Cisco Per-VLAN Spanning Tree Plus.
- [[Rapid PVST Plus]]: Cisco per-VLAN version of RSTP.
- [[BPDU]]: Bridge Protocol Data Unit, the STP message.
- [[Root Bridge]]: The switch with the lowest Bridge ID, the tree's reference point.
- [[Bridge ID]]: Priority plus MAC address used to elect the root bridge.
- [[Bridge Priority]]: Configurable value (default 32768, steps of 4096) influencing root election.
- [[Root Port]]: Port with the lowest-cost path to the root bridge.
- [[Designated Port]]: Forwarding port on each segment toward the leaves.
- [[Blocking Port]]: Port that discards frames to break a loop (alternate or backup in RSTP).
- [[Alternate Port]]: RSTP backup path to the root.
- [[Backup Port]]: RSTP backup for a designated port on the same segment.
- [[STP Port States]]: Blocking, Listening, Learning, Forwarding, Disabled (RSTP: Discarding, Learning, Forwarding).
- [[Path Cost]]: STP cost value derived from link speed.
- [[STP Timers]]: Hello (2 s), Forward Delay (15 s), Max Age (20 s).
- [[Topology Change Notification]]: STP message that triggers faster MAC aging after a change (TCN).
- [[PortFast]]: Edge port goes straight to forwarding; for end-device ports only.
- [[Edge Port]]: RSTP term for a port connecting to an end host.
- [[BPDU Guard]]: Shuts down an edge port that receives a BPDU.
- [[BPDU Filter]]: Stops sending and receiving BPDUs on a port; risky.
- [[Root Guard]]: Prevents a port from becoming a root port.
- [[Loop Guard]]: Prevents ports from moving to forwarding when BPDUs stop arriving.
- [[UDLD]]: Unidirectional Link Detection, catches one-way fiber failures.
- [[SPB]]: Shortest Path Bridging (802.1aq), IS-IS-based replacement for STP.
- [[TRILL]]: Transparent Interconnection of Lots of Links; IETF alternative to STP, largely obsolete.

### 4.7 Link aggregation and redundancy
- [[Link Aggregation]]: Combining several physical links into one logical link for bandwidth and redundancy.
- [[LACP]]: Link Aggregation Control Protocol (802.1AX, formerly 802.3ad).
- [[PAgP]]: Port Aggregation Protocol, Cisco proprietary.
- [[EtherChannel]]: Cisco name for link aggregation.
- [[Port Channel]]: The logical interface representing an aggregated link.
- [[LAG]]: Link Aggregation Group.
- [[Load Balancing Hash]]: Algorithm choosing a member link per flow based on MAC, IP or ports.
- [[MLAG]]: Multi-Chassis Link Aggregation; one LAG spanning two switches.
- [[Cisco vPC]]: Cisco virtual Port Channel, an MLAG implementation.
- [[NIC Teaming]]: Combining server NICs for redundancy or throughput (e.g. Switch Embedded Teaming in Hyper-V).
- [[Bonding]]: Linux term for NIC teaming (modes 0 to 6).
- [[ESI Multihoming]]: EVPN-based multihoming replacing MLAG in modern fabrics (see section 13).

### 4.8 Layer 2 security features
- [[Port Security]]: Limits which or how many MACs may use a port.
- [[Sticky MAC]]: Learned MACs saved into config automatically.
- [[IEEE 802.1X]]: Port-based network access control with EAP authentication.
- [[EAP]]: Extensible Authentication Protocol framework.
- [[EAPOL]]: EAP over LAN, carries EAP between client and switch or AP.
- [[Supplicant]]: The client requesting access in 802.1X.
- [[Authenticator]]: The switch or AP enforcing 802.1X.
- [[Authentication Server]]: Usually a RADIUS server that decides on access.
- [[MAB]]: MAC Authentication Bypass for devices without 802.1X support.
- [[DHCP Snooping]]: Blocks rogue DHCP servers and builds a binding table.
- [[Dynamic ARP Inspection]]: Validates ARP packets against DHCP snooping bindings (DAI).
- [[IP Source Guard]]: Filters IP traffic not matching the snooping binding.
- [[MACsec]]: IEEE 802.1AE hop-by-hop encryption of Ethernet frames.
- [[MAC Flooding]]: Attack filling the CAM table so the switch floods all traffic.
- [[RA Guard]]: Blocks rogue IPv6 Router Advertisements.

---

## 5. Network Layer and IP Addressing

```mermaid
mindmap
  root((Network Layer))
    IPv4
      Header fields
      Address classes
      Private ranges
      Subnetting and CIDR
    IPv6
      128-bit addresses
      SLAAC
      Neighbor Discovery
    Translation
      NAT and PAT
      NAT64 DNS64
    Support protocols
      ARP
      ICMP
      IGMP
    Packet handling
      TTL
      Fragmentation
      MTU and PMTUD
```

### 5.1 Internet Protocol
- [[IP]]: Internet Protocol, connectionless best-effort delivery of packets between networks.
- [[IPv4]]: IP version 4 with 32-bit addresses (about 4.3 billion).
- [[IPv6]]: IP version 6 with 128-bit addresses, simplified header and built-in autoconfiguration.
- [[IP Address]]: Logical address identifying an interface on an IP network.
- [[IPv4 Header]]: 20-byte minimum header with version, TTL, protocol, addresses, checksum and options.
- [[IPv6 Header]]: Fixed 40-byte header; options moved to extension headers.
- [[IPv6 Extension Header]]: Optional chained headers (hop-by-hop, routing, fragment, AH, ESP).
- [[TTL]]: Time To Live; decremented each hop, packet discarded at 0 to stop loops.
- [[Hop Limit]]: IPv6 equivalent of TTL.
- [[Protocol Number]]: IPv4 field naming the payload protocol (1 ICMP, 6 TCP, 17 UDP, 50 ESP).
- [[Next Header]]: IPv6 field naming the next header or payload protocol.
- [[DSCP]]: Differentiated Services Code Point, 6 bits for QoS marking (see section 14).
- [[ECN]]: Explicit Congestion Notification, marks packets instead of dropping them.
- [[Flow Label]]: 20-bit IPv6 field identifying a flow for load balancing.
- [[IP Fragmentation]]: Splitting a packet that exceeds the next link's MTU.
- [[Fragment Offset]]: Header field locating a fragment within the original packet.
- [[DF Bit]]: Don't Fragment flag; routers drop instead and send ICMP "fragmentation needed".
- [[Reassembly]]: Destination reconstructs the original packet from fragments.
- [[Path MTU Discovery]]: Finding the smallest MTU on a path (PMTUD), relying on ICMP.
- [[PMTUD Black Hole]]: Blocked ICMP breaks PMTUD so large packets silently vanish.
- [[MSS Clamping]]: Router rewrites TCP MSS to avoid fragmentation, common with PPPoE and VPNs.
- [[IP Options]]: Rarely used IPv4 header extensions (record route, source route).
- [[Source Routing]]: Sender specifies the path; usually blocked for security.
- [[Loopback Address]]: 127.0.0.1 (IPv4) or ::1 (IPv6); the host itself.
- [[Default Gateway]]: Router a host sends packets to for destinations outside its subnet.
- [[Next Hop]]: The next router toward a destination.
- [[Hop]]: One router-to-router step along a path.

### 5.2 IPv4 addressing
- [[Dotted Decimal Notation]]: IPv4 written as four decimal octets, e.g. 192.168.1.10.
- [[Network Address]]: First address of a subnet, identifying the network itself.
- [[Broadcast Address]]: Last address of an IPv4 subnet, reaching all hosts in it.
- [[Directed Broadcast]]: Broadcast to a remote subnet; disabled by default (smurf attacks).
- [[Limited Broadcast]]: 255.255.255.255; stays in the local segment.
- [[Host Address]]: Usable address assigned to a device.
- [[Classful Addressing]]: Historic split into Class A, B, C (unicast), D (multicast), E (reserved).
- [[Class A Address]]: 1.0.0.0 to 126.255.255.255, default /8.
- [[Class B Address]]: 128.0.0.0 to 191.255.255.255, default /16.
- [[Class C Address]]: 192.0.0.0 to 223.255.255.255, default /24.
- [[Class D Address]]: 224.0.0.0 to 239.255.255.255, multicast.
- [[Class E Address]]: 240.0.0.0 to 255.255.255.255, reserved.
- [[Private IP Address]]: RFC 1918 ranges not routed on the Internet: 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16.
- [[RFC 1918]]: Standard defining private IPv4 address space.
- [[Public IP Address]]: Globally routable, assigned via RIRs and ISPs.
- [[APIPA]]: Automatic Private IP Addressing, 169.254.0.0/16 when DHCP fails (link-local).
- [[Link-Local Address]]: Address valid only on the local link (169.254/16, fe80::/10).
- [[Carrier-Grade NAT Address Space]]: 100.64.0.0/10 for provider-side NAT (RFC 6598).
- [[Documentation Addresses]]: 192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24, 2001:db8::/32 for examples.
- [[Bogon]]: Address that should never appear on the public Internet (private, reserved, unallocated).
- [[IPv4 Exhaustion]]: RIR free pools ran out in the 2010s; addresses now traded and leased. ⏳
- [[IPv4 Address Market]]: Buying and leasing IPv4 blocks; prices fluctuate. ⏳

### 5.3 Subnetting and CIDR
- [[Subnet]]: A logical subdivision of an IP network.
- [[Subnetting]]: Dividing a network into smaller subnets by borrowing host bits.
- [[Subnet Mask]]: 32-bit mask separating network and host bits, e.g. 255.255.255.0.
- [[CIDR]]: Classless Inter-Domain Routing; arbitrary prefix lengths instead of classes.
- [[Prefix Length]]: Number of network bits, written /24 etc.
- [[CIDR Notation]]: Address plus prefix length, e.g. 10.0.0.0/8.
- [[Wildcard Mask]]: Inverted mask used in ACLs and OSPF, e.g. 0.0.0.255.
- [[VLSM]]: Variable Length Subnet Masking; different prefix lengths within one network.
- [[Supernetting]]: Combining several networks into a larger prefix.
- [[Route Summarization]]: Advertising one aggregate prefix instead of many specific routes.
- [[Host Bits]]: Bits of the address identifying the host within a subnet.
- [[Network Bits]]: Bits identifying the network.
- [[Usable Hosts Formula]]: 2^h − 2 usable IPv4 hosts per subnet (except /31 and /32).
- [[Slash 31 Subnet]]: Point-to-point links with two addresses and no broadcast (RFC 3021).
- [[Slash 32 Host Route]]: A route to exactly one address, e.g. loopbacks.
- [[Bitwise AND]]: Operation applied to address and mask to obtain the network address.
- [[IP Address Management]]: Planning and tracking address space with tools (IPAM).
- [[Address Plan]]: Structured allocation of prefixes per site, VLAN and purpose.

### 5.4 IPv6 addressing
- [[IPv6 Address Notation]]: Eight groups of four hex digits separated by colons.
- [[IPv6 Zero Compression]]: Leading zeros omitted and one run of zero groups replaced by ::.
- [[IPv6 Prefix]]: Network portion; a /64 is standard for a LAN.
- [[Interface Identifier]]: Lower 64 bits identifying the interface.
- [[Global Unicast Address]]: Public routable IPv6 address, currently from 2000::/3.
- [[Unique Local Address]]: fc00::/7 (in practice fd00::/8), private IPv6 addresses (ULA).
- [[IPv6 Link-Local Address]]: fe80::/10, present on every IPv6 interface.
- [[IPv6 Multicast Address]]: ff00::/8; replaces broadcast.
- [[Solicited-Node Multicast Address]]: ff02::1:ffXX:XXXX used by Neighbor Discovery.
- [[IPv6 Anycast Address]]: Unicast address assigned to several interfaces.
- [[Unspecified Address]]: :: (all zeros), used before an address is known.
- [[SLAAC]]: Stateless Address Autoconfiguration from router advertisements.
- [[Privacy Extensions]]: Temporary random interface IDs to prevent tracking (RFC 8981).
- [[Stable Privacy Address]]: Stable but opaque interface IDs per network (RFC 7217).
- [[Modified EUI-64]]: Interface ID built from the MAC with FFFE inserted and U/L bit flipped.
- [[DHCPv6]]: Stateful or stateless DHCP for IPv6.
- [[Prefix Delegation]]: DHCPv6-PD hands a prefix (e.g. /56) to a customer router.
- [[Dual Stack]]: Running IPv4 and IPv6 in parallel.
- [[IPv6-Only Network]]: Network without native IPv4, using translation for legacy access. ⏳
- [[Happy Eyeballs]]: Clients race IPv6 and IPv4 connections and use the faster one (RFC 8305).
- [[6to4]]: Deprecated automatic IPv6-in-IPv4 tunneling.
- [[Teredo]]: IPv6 over UDP through IPv4 NAT; deprecated.
- [[ISATAP]]: Intra-site IPv6 tunneling over IPv4; legacy.
- [[6rd]]: IPv6 Rapid Deployment; provider-operated 6to4 variant.
- [[DS-Lite]]: Dual-Stack Lite; IPv4 tunneled over IPv6 to a provider NAT.
- [[MAP-E and MAP-T]]: Stateless IPv4 sharing over IPv6 provider networks.
- [[464XLAT]]: Combines client-side and provider-side translation so IPv4 apps work on IPv6-only mobile networks.

### 5.5 Network address translation
- [[NAT]]: Network Address Translation; rewrites IP addresses as packets cross a boundary.
- [[Static NAT]]: Fixed one-to-one mapping between inside and outside addresses.
- [[Dynamic NAT]]: Inside hosts take addresses from a pool.
- [[PAT]]: Port Address Translation (NAT overload, masquerading); many hosts share one IP using ports.
- [[SNAT]]: Source NAT, rewrites the source address.
- [[DNAT]]: Destination NAT, rewrites the destination address.
- [[Port Forwarding]]: Maps an outside port to an inside host and port.
- [[NAT Traversal]]: Techniques to let connections pass through NAT (STUN, TURN, ICE, UDP hole punching).
- [[UDP Hole Punching]]: Both peers send outbound packets to open NAT mappings toward each other.
- [[Hairpin NAT]]: Inside clients reach an inside server via its public address (NAT loopback).
- [[CGNAT]]: Carrier-Grade NAT; ISPs share public IPv4 among many customers.
- [[NAT64]]: Translates between IPv6 clients and IPv4 servers.
- [[DNS64]]: Synthesizes AAAA records so IPv6-only clients reach IPv4 servers through NAT64.
- [[NPTv6]]: IPv6-to-IPv6 Network Prefix Translation.
- [[Inside Local and Inside Global]]: Cisco NAT terms for private and translated public addresses.
- [[NAT Table]]: Translation state kept by the NAT device.
- [[Full Cone NAT]]: NAT behavior classes (full cone, restricted, port-restricted, symmetric) affecting P2P.
- [[Symmetric NAT]]: Different mapping per destination; hardest for P2P traversal.
- [[UPnP IGD]]: Lets devices open ports on home routers automatically; a security risk.
- [[NAT-PMP and PCP]]: Protocols for clients to request port mappings (Port Control Protocol).

### 5.6 Supporting protocols
- [[ARP]]: Address Resolution Protocol; finds the MAC address for an IPv4 address.
- [[ARP Cache]]: Table of recently resolved IP-to-MAC mappings.
- [[Gratuitous ARP]]: Unrequested ARP announcing a host's own mapping; used for failover.
- [[Proxy ARP]]: Router answers ARP on behalf of another network.
- [[RARP]]: Reverse ARP; historic MAC-to-IP lookup replaced by BOOTP and DHCP.
- [[ARP Spoofing]]: Forging ARP replies to intercept traffic.
- [[ICMP]]: Internet Control Message Protocol for errors and diagnostics.
- [[ICMP Types and Codes]]: E.g. type 0 echo reply, 3 destination unreachable, 8 echo request, 11 time exceeded.
- [[ICMPv6]]: ICMP for IPv6, also carrying Neighbor Discovery and MLD.
- [[Echo Request and Reply]]: ICMP messages used by ping.
- [[Destination Unreachable]]: ICMP error when a network, host or port cannot be reached.
- [[Time Exceeded]]: ICMP error when TTL reaches zero; used by traceroute.
- [[ICMP Redirect]]: Router tells a host about a better next hop.
- [[Neighbor Discovery Protocol]]: IPv6 replacement for ARP, router discovery and redirects (NDP).
- [[Neighbor Solicitation]]: NDP message asking for a neighbor's link-layer address.
- [[Neighbor Advertisement]]: NDP reply with the link-layer address.
- [[Router Solicitation]]: Host asks routers to announce themselves.
- [[Router Advertisement]]: Router announces prefixes, default gateway and flags.
- [[Duplicate Address Detection]]: Checks that an IPv6 address is unique before use (DAD).
- [[IGMP]]: Internet Group Management Protocol; hosts join IPv4 multicast groups.
- [[MLD]]: Multicast Listener Discovery, the IPv6 version of IGMP.
- [[IGMP Snooping]]: Switch forwards multicast only to ports with interested receivers.
- [[IGMP Querier]]: Device sending periodic membership queries.

---

## 6. Routing

```mermaid
mindmap
  root((Routing))
    Basics
      Routing table
      Longest prefix match
      Administrative distance
      Metric
    Static
      Default route
      Floating static
    Dynamic IGP
      RIP
      OSPF
      IS-IS
      EIGRP
    EGP
      BGP
      Autonomous systems
      Path attributes
    Advanced
      Policy-based routing
      VRF
      MPLS
      Segment routing
    Redundancy
      HSRP VRRP GLBP
      BFD
    Multicast
      PIM
      RP
```

### 6.1 Routing fundamentals
- [[Routing]]: Selecting paths and forwarding packets between networks.
- [[Router]]: Layer 3 device forwarding packets between networks based on IP addresses.
- [[Routing Table]]: List of known destination prefixes with next hops and interfaces (RIB).
- [[RIB]]: Routing Information Base, the control-plane routing table.
- [[FIB]]: Forwarding Information Base, the optimized table used to forward packets.
- [[Adjacency Table]]: Layer 2 rewrite information for next hops used with the FIB.
- [[CEF]]: Cisco Express Forwarding, FIB-based hardware or software forwarding.
- [[Longest Prefix Match]]: The most specific matching route wins.
- [[Directly Connected Route]]: Route to a network on one of the router's own interfaces.
- [[Static Routing]]: Routes configured manually.
- [[Static Route]]: A manually configured route to a prefix.
- [[Default Route]]: 0.0.0.0/0 or ::/0, used when no more specific route matches ("gateway of last resort").
- [[Floating Static Route]]: Static backup route with a higher administrative distance.
- [[Null Route]]: Route that discards matching traffic (blackhole, Null0).
- [[Recursive Route Lookup]]: Resolving a next hop that itself requires a route lookup.
- [[Dynamic Routing]]: Routers exchange reachability information automatically.
- [[Routing Protocol]]: Protocol by which routers share routes (OSPF, BGP, etc.).
- [[Routed Protocol]]: Protocol carrying user data that gets routed (IP).
- [[Administrative Distance]]: Trust value to choose between route sources (Cisco: connected 0, static 1, eBGP 20, OSPF 110, RIP 120).
- [[Metric]]: Value a routing protocol uses to compare paths (hop count, cost, bandwidth, delay).
- [[Convergence]]: All routers agree on a consistent view after a change.
- [[ECMP]]: Equal-Cost Multi-Path; traffic is spread over several best paths.
- [[UCMP]]: Unequal-Cost Multi-Path load sharing.
- [[Routing Loop]]: Packets circulate because routers disagree on paths.
- [[Count to Infinity]]: Distance-vector problem where metrics slowly increase during a loop.
- [[Split Horizon]]: Don't advertise a route back out the interface it was learned on.
- [[Route Poisoning]]: Advertising a failed route with an infinite metric.
- [[Poison Reverse]]: Advertising a route back with infinite metric to break loops.
- [[Hold-Down Timer]]: Ignore updates for a failed route for a time to avoid flapping.
- [[Route Flapping]]: Route repeatedly appears and disappears.
- [[Route Dampening]]: Suppresses unstable routes (mainly in BGP).
- [[Control Plane]]: Functions that build forwarding state (routing protocols).
- [[Data Plane]]: Functions that forward packets (also forwarding plane).
- [[Management Plane]]: Functions for configuring and monitoring devices (SSH, SNMP).
- [[Route Redistribution]]: Injecting routes from one routing source into another.
- [[Route Map]]: Policy tool to match and modify routes or traffic.
- [[Prefix List]]: Ordered list matching prefixes and lengths for filtering.
- [[Distribute List]]: Filters routing updates using ACLs or prefix lists.
- [[Passive Interface]]: Interface advertised in a routing protocol without forming neighbors on it.
- [[Router ID]]: 32-bit identifier of a router in OSPF, BGP and others.
- [[Loopback Interface]]: Always-up virtual interface used for router IDs and management.
- [[Policy-Based Routing]]: Forwarding decisions based on criteria other than destination (PBR).
- [[Source-Based Routing]]: Choosing path by source address.
- [[Asymmetric Routing]]: Traffic returns on a different path than it went; troublesome for stateful firewalls.
- [[uRPF]]: Unicast Reverse Path Forwarding; drops packets with spoofed sources.
- [[Graceful Restart]]: Neighbors keep forwarding while a router's control plane restarts.
- [[Non-Stop Forwarding]]: Data plane keeps forwarding during control-plane failover (NSF).
- [[Fast Reroute]]: Precomputed backup paths for sub-50 ms failover (LFA, TI-LFA).
- [[Loop-Free Alternate]]: Precomputed backup next hop that is guaranteed loop free (LFA).
- [[BFD]]: Bidirectional Forwarding Detection; millisecond failure detection for routing protocols.

### 6.2 Routing algorithm classes
- [[Distance Vector Routing]]: Routers share their table with neighbors; Bellman-Ford based (RIP).
- [[Link-State Routing]]: Routers flood link information and compute a full topology map with Dijkstra (OSPF, IS-IS).
- [[Path Vector Routing]]: Routes carry the full AS path for loop prevention (BGP).
- [[Advanced Distance Vector]]: Hybrid with features of both (EIGRP).
- [[Dijkstra Algorithm]]: Shortest Path First algorithm used by link-state protocols (SPF).
- [[Bellman-Ford Algorithm]]: Shortest-path algorithm underlying distance-vector protocols.
- [[DUAL Algorithm]]: Diffusing Update Algorithm guaranteeing loop-free paths in EIGRP.
- [[IGP]]: Interior Gateway Protocol, routing within one autonomous system.
- [[EGP Exterior Gateway Protocol]]: Routing between autonomous systems (today: BGP).
- [[Classful Routing Protocol]]: Does not send subnet masks (RIPv1); obsolete.
- [[Classless Routing Protocol]]: Sends prefix lengths with routes (RIPv2, OSPF, BGP).

### 6.3 Interior routing protocols
- [[RIP]]: Routing Information Protocol; distance vector, hop-count metric, maximum 15 hops.
- [[RIPv2]]: Classless RIP with multicast updates and authentication.
- [[RIPng]]: RIP for IPv6.
- [[OSPF]]: Open Shortest Path First; link-state IGP with areas, cost metric.
- [[OSPFv2]]: OSPF for IPv4.
- [[OSPFv3]]: OSPF for IPv6 (and optionally IPv4 address families).
- [[OSPF Area]]: Logical group of routers sharing one link-state database.
- [[Backbone Area]]: OSPF area 0 to which all other areas must connect.
- [[ABR]]: Area Border Router, connects OSPF areas.
- [[ASBR]]: Autonomous System Boundary Router, injects external routes.
- [[Stub Area]]: OSPF area that blocks external routes; uses a default instead.
- [[Totally Stubby Area]]: Blocks external and inter-area routes (Cisco).
- [[NSSA]]: Not-So-Stubby Area, a stub area that may import some external routes.
- [[LSA]]: Link-State Advertisement; types 1 to 7 (router, network, summary, ASBR summary, external, NSSA).
- [[LSDB]]: Link-State Database, the collection of LSAs.
- [[OSPF Neighbor States]]: Down, Init, 2-Way, ExStart, Exchange, Loading, Full.
- [[Designated Router]]: Elected OSPF router on multi-access segments reducing adjacencies (DR).
- [[Backup Designated Router]]: Standby for the DR (BDR).
- [[OSPF Cost]]: Metric = reference bandwidth ÷ interface bandwidth.
- [[Hello Packet]]: Periodic message to discover and maintain neighbors.
- [[Dead Interval]]: Time without hellos before a neighbor is declared down.
- [[Virtual Link]]: OSPF workaround connecting an area to area 0 through another area.
- [[OSPF Network Types]]: Broadcast, point-to-point, NBMA, point-to-multipoint.
- [[IS-IS]]: Intermediate System to Intermediate System; link-state IGP popular with ISPs.
- [[IS-IS Levels]]: Level 1 (intra-area) and Level 2 (backbone) routing.
- [[NET Address]]: Network Entity Title, the CLNS address identifying an IS-IS router.
- [[CLNS]]: OSI Connectionless Network Service, underlying IS-IS addressing.
- [[EIGRP]]: Enhanced Interior Gateway Routing Protocol; Cisco advanced distance vector, partially open (RFC 7868).
- [[Successor Route]]: EIGRP best path.
- [[Feasible Successor]]: EIGRP precomputed loop-free backup path.
- [[Feasible Distance]]: EIGRP total metric to a destination.
- [[Reported Distance]]: Neighbor's metric to the destination (advertised distance).
- [[IGRP]]: EIGRP's obsolete predecessor.
- [[Babel]]: Loop-avoiding distance-vector protocol used in mesh and home networks.
- [[RPL Routing Protocol]]: Routing Protocol for Low-Power and Lossy Networks (IoT).
- [[OLSR]]: Optimized Link State Routing for mobile ad hoc networks.
- [[AODV]]: Ad hoc On-Demand Distance Vector routing for MANETs.

### 6.4 BGP and inter-domain routing
- [[BGP]]: Border Gateway Protocol; path-vector protocol that routes the Internet between autonomous systems.
- [[BGP-4]]: Current BGP version, with multiprotocol extensions.
- [[Autonomous System]]: Network under one administrative routing policy (AS).
- [[ASN]]: Autonomous System Number, 16-bit or 32-bit (private ranges 64512 to 65534 and 4200000000 to 4294967294).
- [[eBGP]]: External BGP between different ASes.
- [[iBGP]]: Internal BGP within one AS; requires full mesh or route reflectors.
- [[BGP Peer]]: A configured BGP neighbor; sessions run over TCP port 179.
- [[BGP States]]: Idle, Connect, Active, OpenSent, OpenConfirm, Established.
- [[BGP Messages]]: OPEN, UPDATE, KEEPALIVE, NOTIFICATION, ROUTE-REFRESH.
- [[BGP Path Attributes]]: Properties attached to routes used in best-path selection.
- [[AS Path]]: List of ASes a route has passed through; loop prevention and tie-breaking.
- [[AS Path Prepending]]: Repeating your ASN to make a path less attractive.
- [[Next Hop Attribute]]: BGP attribute naming the next-hop address.
- [[Local Preference]]: iBGP attribute; higher value preferred for outbound traffic.
- [[MED]]: Multi-Exit Discriminator; hints to a neighbor AS which entry point to use.
- [[Weight Attribute]]: Cisco-local BGP preference value.
- [[Origin Attribute]]: Indicates how a route entered BGP (IGP, EGP, incomplete).
- [[BGP Community]]: Tag on routes for policy signaling (standard, extended, large communities).
- [[BGP Best Path Selection]]: Ordered algorithm choosing one best route per prefix.
- [[Route Reflector]]: iBGP router that re-advertises routes to clients, avoiding full mesh.
- [[BGP Confederation]]: Splits an AS into sub-ASes to scale iBGP.
- [[MP-BGP]]: Multiprotocol BGP carrying IPv6, VPNv4, EVPN and other address families.
- [[Address Family]]: Type of routing information (IPv4 unicast, IPv6, VPNv4, L2VPN EVPN).
- [[BGP Hijacking]]: Announcing someone else's prefixes, intentionally or by mistake.
- [[Route Leak]]: Propagating routes beyond their intended scope.
- [[RPKI]]: Resource Public Key Infrastructure; cryptographically proves which AS may originate a prefix.
- [[ROA]]: Route Origin Authorization, signed object in RPKI.
- [[ROV]]: Route Origin Validation using RPKI. ⏳ (adoption growing)
- [[ASPA]]: Autonomous System Provider Authorization, RPKI-based path validation in standardization. ⏳
- [[BGPsec]]: Cryptographic AS path validation; very little deployment. ⏳
- [[MANRS]]: Mutually Agreed Norms for Routing Security, an industry initiative.
- [[IRR]]: Internet Routing Registry, databases of routing policies and route objects.
- [[Full Table]]: Complete Internet BGP table; roughly 1 million IPv4 and over 200,000 IPv6 prefixes. ⏳
- [[Default-Free Zone]]: Routers holding the full Internet table without a default route (DFZ).
- [[Multihoming]]: Connecting to more than one ISP for redundancy.
- [[Transit]]: Paid service where a provider carries traffic to the entire Internet.
- [[Peering]]: Two networks exchange traffic directly, often settlement-free.
- [[Tier 1 Network]]: Network that reaches the whole Internet through peering only, without buying transit.
- [[Looking Glass]]: Public tool to view another network's BGP routes.
- [[Route Server]]: Server at an IXP redistributing routes between many peers.
- [[Anycast Routing]]: Announcing the same prefix from many locations so users reach the nearest.
- [[Blackhole Community]]: BGP community requesting upstream discard of attack traffic (RTBH).
- [[RTBH]]: Remotely Triggered Black Hole filtering for DDoS mitigation.
- [[FlowSpec]]: BGP extension to distribute traffic filtering rules.
- [[BGP-LS]]: BGP Link-State; exports topology to controllers.
- [[Add-Path]]: Advertising multiple paths for the same prefix.

### 6.5 First-hop redundancy
- [[FHRP]]: First Hop Redundancy Protocol; gives hosts a highly available default gateway.
- [[HSRP]]: Hot Standby Router Protocol, Cisco active/standby gateway.
- [[VRRP]]: Virtual Router Redundancy Protocol, open standard (RFC 5798).
- [[GLBP]]: Gateway Load Balancing Protocol, Cisco, load balances between gateways.
- [[CARP]]: Common Address Redundancy Protocol, BSD alternative to VRRP.
- [[Virtual IP Address]]: Shared address that moves between devices on failover (VIP).
- [[Preemption]]: Higher-priority router reclaims the active role when it returns.
- [[Anycast Gateway]]: Same gateway IP and MAC on every leaf switch in a fabric.

### 6.6 Virtual routing and MPLS
- [[VRF]]: Virtual Routing and Forwarding; multiple isolated routing tables on one router.
- [[VRF-Lite]]: VRFs without MPLS.
- [[MPLS]]: Multiprotocol Label Switching; forwards on short labels instead of IP lookups.
- [[Label]]: 20-bit MPLS identifier in a 4-byte shim header.
- [[Label Stack]]: Multiple labels for services such as VPNs.
- [[LSR]]: Label Switching Router in the MPLS core (P router).
- [[LER]]: Label Edge Router that pushes or pops labels (PE router).
- [[LSP]]: Label Switched Path through an MPLS network.
- [[Push Swap Pop]]: The three MPLS label operations.
- [[PHP]]: Penultimate Hop Popping; second-to-last router removes the top label.
- [[LDP]]: Label Distribution Protocol.
- [[RSVP-TE]]: Resource Reservation Protocol with Traffic Engineering extensions for MPLS tunnels.
- [[MPLS TE]]: Traffic Engineering steering traffic onto explicit paths.
- [[CE PE P Routers]]: Customer Edge, Provider Edge and Provider core router roles.
- [[MPLS L3VPN]]: Provider VPN carrying customer IP routes with VRFs and MP-BGP (RFC 4364).
- [[Route Distinguisher]]: Makes overlapping customer prefixes unique in MP-BGP (RD).
- [[Route Target]]: Extended community controlling VRF import and export (RT).
- [[MPLS L2VPN]]: Provider transport of layer 2 services.
- [[VPWS]]: Virtual Private Wire Service; point-to-point pseudowire.
- [[VPLS]]: Virtual Private LAN Service; multipoint Ethernet over MPLS.
- [[Pseudowire]]: Emulated circuit over a packet network.
- [[Segment Routing]]: Source routing where the path is encoded as a list of segments (SR).
- [[SR-MPLS]]: Segment Routing using MPLS labels.
- [[SRv6]]: Segment Routing using IPv6 addresses as segment identifiers.
- [[SID]]: Segment Identifier.
- [[TI-LFA]]: Topology-Independent Loop-Free Alternate, fast reroute with segment routing.
- [[PCE]]: Path Computation Element; central path calculation (PCEP protocol).

### 6.7 Multicast routing
- [[Multicast Routing]]: Delivering one stream to many receivers efficiently.
- [[Multicast Group]]: Set of receivers identified by a multicast address.
- [[PIM]]: Protocol Independent Multicast, the main multicast routing protocol.
- [[PIM Sparse Mode]]: Receivers explicitly join via a rendezvous point (PIM-SM).
- [[PIM Dense Mode]]: Flood and prune; rarely used.
- [[PIM SSM]]: Source-Specific Multicast; receivers join (source, group) channels.
- [[Bidirectional PIM]]: Shared tree for many-to-many applications.
- [[Rendezvous Point]]: Meeting point for sources and receivers in PIM-SM (RP).
- [[Shared Tree]]: Multicast distribution tree rooted at the RP (*,G).
- [[Source Tree]]: Shortest-path tree rooted at the source (S,G).
- [[RPF Check]]: Reverse Path Forwarding check preventing multicast loops.
- [[MSDP]]: Multicast Source Discovery Protocol between PIM domains.
- [[Auto-RP and BSR]]: Methods to distribute RP information automatically.
- [[DVMRP]]: Distance Vector Multicast Routing Protocol; historic (MBone).
- [[BIER]]: Bit Index Explicit Replication, stateless multicast in the core. ⏳

---

## 7. Transport Layer

```mermaid
mindmap
  root((Transport Layer))
    TCP
      Three-way handshake
      Sequence and ACK
      Flow control window
      Congestion control
    UDP
      Connectionless
      Low overhead
    QUIC
      UDP based
      Built-in TLS 1.3
    Other
      SCTP
      DCCP
      RDMA transports
    Ports
      Well-known
      Registered
      Ephemeral
      Sockets
```

### 7.1 Core concepts
- [[Port Number]]: 16-bit number identifying an application endpoint on a host (0 to 65535).
- [[Well-Known Ports]]: 0 to 1023, assigned to standard services.
- [[Registered Ports]]: 1024 to 49151, registered with IANA for applications.
- [[Ephemeral Ports]]: Temporary client ports, IANA range 49152 to 65535 (operating systems vary).
- [[Socket]]: Combination of IP address, protocol and port; the API endpoint for network I/O.
- [[Five-Tuple]]: Source IP, destination IP, source port, destination port and protocol; identifies a flow.
- [[Flow]]: Sequence of packets sharing the same five-tuple.
- [[Multiplexing Transport]]: Ports let many applications share one IP address.
- [[Reliable Delivery]]: Guarantees data arrives complete and in order (TCP).
- [[Unreliable Delivery]]: No delivery guarantees (UDP).
- [[Flow Control]]: Receiver limits how fast the sender sends so its buffer does not overflow.
- [[Congestion Control]]: Sender limits rate to avoid overloading the network.
- [[Retransmission]]: Resending lost data.
- [[Acknowledgment]]: Receiver confirms data receipt (ACK).
- [[Sliding Window]]: Number of unacknowledged bytes allowed in flight.
- [[Stop-and-Wait]]: Sender waits for each ACK before sending more; simple and slow.
- [[Go-Back-N]]: ARQ scheme resending everything after a lost packet.
- [[Selective Repeat]]: ARQ scheme resending only lost packets.
- [[ARQ]]: Automatic Repeat reQuest; error control via ACKs and retransmission.

### 7.2 TCP
- [[TCP]]: Transmission Control Protocol; reliable, ordered, connection-oriented byte stream.
- [[TCP Header]]: 20 to 60 bytes with ports, sequence and ACK numbers, flags, window and options.
- [[Three-Way Handshake]]: SYN, SYN-ACK, ACK to open a TCP connection.
- [[Four-Way Handshake]]: FIN, ACK, FIN, ACK to close a connection gracefully.
- [[TCP Flags]]: SYN, ACK, FIN, RST, PSH, URG, ECE, CWR.
- [[SYN]]: Synchronize flag that starts a connection.
- [[RST]]: Reset flag that aborts a connection immediately.
- [[FIN]]: Finish flag that closes one direction.
- [[Sequence Number]]: Byte position of the data in the stream.
- [[Acknowledgment Number]]: Next byte the receiver expects.
- [[Initial Sequence Number]]: Randomized starting sequence number to resist spoofing (ISN).
- [[TCP States]]: LISTEN, SYN-SENT, SYN-RECEIVED, ESTABLISHED, FIN-WAIT, CLOSE-WAIT, TIME-WAIT, CLOSED, etc.
- [[TIME-WAIT]]: Closed socket held about 2 × MSL to absorb late packets.
- [[Half-Open Connection]]: One side thinks the connection is open, the other does not.
- [[Receive Window]]: Free buffer space the receiver advertises (rwnd).
- [[Window Scaling]]: TCP option allowing windows larger than 64 KB.
- [[MSS]]: Maximum Segment Size, the largest TCP payload (typically 1460 bytes on Ethernet).
- [[SACK]]: Selective Acknowledgment; receiver reports which blocks arrived.
- [[TCP Timestamps]]: Option for RTT measurement and protection against wrapped sequence numbers.
- [[Nagle Algorithm]]: Combines small writes into fewer segments; can add latency.
- [[Delayed ACK]]: Receiver waits briefly to combine ACKs.
- [[TCP Keepalive]]: Periodic probes to detect dead peers.
- [[Retransmission Timeout]]: Time after which unacknowledged data is resent (RTO).
- [[Fast Retransmit]]: Resend after three duplicate ACKs instead of waiting for timeout.
- [[Fast Recovery]]: Avoids slow start after fast retransmit.
- [[Duplicate ACK]]: Repeated ACK signaling a missing segment.
- [[Zero Window]]: Receiver buffer full; sender must pause.
- [[TCP Fast Open]]: Sends data in the SYN to save a round trip (TFO).
- [[MPTCP]]: Multipath TCP; one connection over several paths (e.g. Wi-Fi and cellular).
- [[TCP Offload]]: NIC performs TCP functions (checksum, segmentation: TSO, LRO).
- [[Silly Window Syndrome]]: Inefficient tiny segments caused by small window updates.

### 7.3 Congestion control
- [[Congestion Window]]: Sender-side limit on data in flight (cwnd).
- [[Slow Start]]: Exponential cwnd growth at connection start.
- [[Congestion Avoidance]]: Linear cwnd growth after reaching the threshold.
- [[Slow Start Threshold]]: cwnd value where slow start ends (ssthresh).
- [[AIMD]]: Additive Increase, Multiplicative Decrease, classic TCP behavior.
- [[TCP Reno]]: Classic algorithm with fast retransmit and recovery.
- [[TCP NewReno]]: Improved Reno handling multiple losses.
- [[TCP CUBIC]]: Default congestion control in Linux, Windows and macOS. ⏳
- [[TCP BBR]]: Google's model-based algorithm using bottleneck bandwidth and RTT; BBRv3 is current. ⏳
- [[TCP Vegas]]: Delay-based congestion control.
- [[DCTCP]]: Data Center TCP using ECN for low latency.
- [[L4S]]: Low Latency, Low Loss, Scalable throughput architecture with ECN-based signaling. ⏳
- [[Active Queue Management]]: Routers drop or mark early to control queues (AQM).
- [[RED]]: Random Early Detection AQM.
- [[WRED]]: Weighted RED, different drop profiles per class.
- [[CoDel]]: Controlled Delay AQM targeting queue sojourn time.
- [[FQ-CoDel]]: Fair-queuing CoDel, a common anti-bufferbloat default on Linux.
- [[Global Synchronization]]: Many TCP flows backing off and ramping up together; RED mitigates it.
- [[TCP Incast]]: Many senders reply simultaneously and overflow switch buffers, common in data centers.

### 7.4 UDP and other transport protocols
- [[UDP]]: User Datagram Protocol; connectionless, minimal 8-byte header, no reliability.
- [[UDP Header]]: Source port, destination port, length, checksum.
- [[QUIC]]: Encrypted, multiplexed transport over UDP with built-in TLS 1.3; basis of HTTP/3 (RFC 9000).
- [[QUIC Connection ID]]: Identifier allowing connections to survive IP address changes.
- [[0-RTT]]: Sending data in the first flight when resuming; vulnerable to replay.
- [[SCTP]]: Stream Control Transmission Protocol; message-oriented, multi-streaming, multihoming (used in telecom signaling).
- [[DCCP]]: Datagram Congestion Control Protocol; unreliable but congestion-controlled.
- [[RUDP]]: Reliable UDP, a family of custom reliability layers over UDP.
- [[UDP-Lite]]: UDP with partial checksum coverage for media.
- [[RTP]]: Real-time Transport Protocol for audio and video (see section 20).
- [[RDMA]]: Remote Direct Memory Access; memory-to-memory transfer bypassing the CPU (see section 13).
- Transport Layer Security: see [[TLS]] in section 11; often described as sitting above the transport layer.

---

## 8. Application Layer Protocols and Network Services

```mermaid
mindmap
  root((Application Layer))
    Naming
      DNS
      mDNS
      Hosts file
    Addressing services
      DHCP
      NTP and PTP
    Web
      HTTP 1.1 2 3
      REST and APIs
      WebSocket
    Messaging
      SMTP IMAP POP3
      MQTT
    File and storage
      FTP SFTP
      SMB NFS
    Remote access
      SSH
      RDP
    Directory
      LDAP
      Kerberos
    Management
      SNMP
      Syslog
```

### 8.1 DNS (Domain Name System)
- [[DNS]]: Domain Name System; translates names like example.com into IP addresses.
- [[Domain Name]]: Human-readable name in the DNS hierarchy.
- [[FQDN]]: Fully Qualified Domain Name including all labels up to the root (e.g. www.example.com.).
- [[DNS Hierarchy]]: Root, top-level domains, second-level domains, subdomains.
- [[Root Zone]]: Top of the DNS tree, served by 13 named root server identities (many anycast instances).
- [[Root Server]]: Server answering for the root zone, named a.root-servers.net to m.root-servers.net.
- [[TLD]]: Top-Level Domain such as .com, .org, .de.
- [[gTLD]]: Generic TLD (.com, .net, new gTLDs like .app).
- [[ccTLD]]: Country-code TLD (.de, .uk, .io).
- [[DNS Zone]]: Portion of the namespace managed as one unit.
- [[Zone File]]: Text file containing a zone's resource records.
- [[Authoritative Name Server]]: Server holding the definitive records for a zone.
- [[Recursive Resolver]]: Server that resolves queries on behalf of clients by asking other servers.
- [[Stub Resolver]]: The simple DNS client in an operating system.
- [[Forwarder]]: DNS server passing queries to another resolver.
- [[Recursive Query]]: Client asks for a complete answer.
- [[Iterative Query]]: Server returns a referral to another server.
- [[DNS Caching]]: Storing answers for their TTL to speed up resolution.
- [[DNS TTL]]: How long a record may be cached.
- [[Negative Caching]]: Caching "does not exist" (NXDOMAIN) answers.
- [[Resource Record]]: A DNS entry with name, type, class, TTL and data (RR).
- [[A Record]]: Maps a name to an IPv4 address.
- [[AAAA Record]]: Maps a name to an IPv6 address.
- [[CNAME Record]]: Alias pointing one name to another canonical name.
- [[MX Record]]: Mail exchanger for a domain, with priority.
- [[NS Record]]: Delegates a zone to name servers.
- [[SOA Record]]: Start of Authority with zone serial number and timers.
- [[PTR Record]]: Reverse mapping from IP address to name.
- [[TXT Record]]: Free text, used for SPF, DKIM, domain verification.
- [[SRV Record]]: Service location with host, port, priority and weight.
- [[CAA Record]]: Lists certificate authorities allowed to issue for a domain.
- [[HTTPS and SVCB Records]]: Service binding records advertising ALPN, ECH keys and endpoints.
- [[NAPTR Record]]: Rewriting rules used in VoIP and ENUM.
- [[ALIAS Record]]: Provider-specific CNAME-like record at the zone apex (also ANAME).
- [[Reverse DNS]]: Looking up names from IP addresses via in-addr.arpa and ip6.arpa.
- [[Zone Transfer]]: Copying a zone between primary and secondary servers (AXFR, IXFR).
- [[Primary and Secondary DNS]]: Primary holds the editable zone; secondaries replicate it.
- [[Dynamic DNS]]: Automatic record updates when IP addresses change (DDNS).
- [[Split-Horizon DNS]]: Different answers for internal and external clients.
- [[DNSSEC]]: DNS Security Extensions; signs records to prove authenticity.
- [[DNSKEY RRSIG DS]]: Key, signature and delegation-signer record types of DNSSEC.
- [[Chain of Trust]]: Validation path from the root key down to a signed zone.
- [[DoH]]: DNS over HTTPS (port 443).
- [[DoT]]: DNS over TLS (port 853).
- [[DoQ]]: DNS over QUIC.
- [[EDNS]]: Extension Mechanisms for DNS (EDNS0) allowing larger messages and options.
- [[ECS]]: EDNS Client Subnet; passes part of the client IP for geo-aware answers.
- [[DNS Over UDP and TCP]]: DNS uses UDP 53 normally and TCP 53 for large responses and transfers.
- [[Glue Record]]: A record supplied by the parent zone to resolve in-zone name servers.
- [[Wildcard DNS Record]]: *.example.com matching any undefined subdomain.
- [[Hosts File]]: Local static name-to-IP mapping checked before DNS.
- [[mDNS]]: Multicast DNS for local name resolution without a server (.local).
- [[DNS-SD]]: DNS Service Discovery, used with mDNS (Bonjour, Avahi).
- [[LLMNR]]: Link-Local Multicast Name Resolution (Windows); being phased out, abused by attackers.
- [[NetBIOS Name Service]]: Legacy Windows name resolution (NBNS); disable where possible.
- [[WINS]]: Windows Internet Name Service, legacy NetBIOS name server.
- [[Domain Registrar]]: Company that registers domain names on behalf of customers.
- [[Domain Registry]]: Organization operating a TLD.
- [[WHOIS]]: Protocol and database for domain and IP registration data; RDAP is replacing it. ⏳
- [[RDAP]]: Registration Data Access Protocol, structured JSON successor to WHOIS.
- [[DNS Propagation]]: Delay until caches worldwide see changed records (really TTL expiry).
- [[DNS Load Balancing]]: Multiple records or smart answers spreading clients across servers.
- [[GeoDNS]]: Answers based on the client's geographic location.
- [[DNS Filtering]]: Blocking malicious or unwanted domains at the resolver (e.g. Pi-hole).
- [[Public DNS Resolver]]: Open resolvers such as 1.1.1.1, 8.8.8.8 and 9.9.9.9.

### 8.2 DHCP and address services
- [[DHCP]]: Dynamic Host Configuration Protocol; automatically assigns IP settings (UDP 67 and 68).
- [[DORA]]: Discover, Offer, Request, Acknowledge, the DHCP lease process.
- [[DHCP Lease]]: Time-limited address assignment.
- [[DHCP Scope]]: Range of addresses and options a server hands out for a subnet.
- [[DHCP Reservation]]: Fixed address assigned to a specific MAC.
- [[DHCP Options]]: Extra parameters such as gateway (3), DNS (6), domain (15), TFTP server (66, 150).
- [[DHCP Relay]]: Forwards DHCP broadcasts to a server on another subnet (IP helper).
- [[Option 82]]: Relay Agent Information option identifying the switch and port.
- [[DHCP Failover]]: Two servers sharing scopes for redundancy.
- [[DHCP Starvation]]: Attack exhausting the address pool with fake requests.
- [[Rogue DHCP Server]]: Unauthorized server handing out wrong settings.
- [[BOOTP]]: Bootstrap Protocol, DHCP's predecessor.
- [[PXE]]: Preboot Execution Environment; network boot using DHCP and TFTP (see [[Generation 2 VM]] ✅ for PXE in Hyper-V).
- [[iPXE]]: Open-source network boot firmware with HTTP and scripting support.
- [[Zero-Touch Provisioning]]: Devices fetch configuration automatically on first boot (ZTP).

### 8.3 Time synchronization
- [[NTP]]: Network Time Protocol; synchronizes clocks to milliseconds (UDP 123).
- [[Stratum]]: NTP hierarchy level; stratum 0 is a reference clock, 1 is directly attached.
- [[SNTP]]: Simple NTP, reduced client implementation.
- [[NTS]]: Network Time Security, authenticated NTP.
- [[PTP]]: Precision Time Protocol (IEEE 1588); sub-microsecond time sync.
- [[Grandmaster Clock]]: Best reference clock in a PTP domain.
- [[Boundary Clock and Transparent Clock]]: PTP-aware switch modes that preserve precision.
- [[GPS Time Source]]: Satellite receivers used as reference clocks.
- [[Clock Drift]]: Gradual deviation of a local clock from true time.

### 8.4 Web and APIs
- [[HTTP]]: Hypertext Transfer Protocol, the request-response protocol of the web.
- [[HTTPS]]: HTTP over TLS (port 443).
- [[HTTP 1.1]]: Text-based HTTP with persistent connections and pipelining.
- [[HTTP 2]]: Binary framing, multiplexed streams, header compression (HPACK).
- [[HTTP 3]]: HTTP over QUIC, header compression with QPACK.
- [[HTTP Methods]]: GET, POST, PUT, PATCH, DELETE, HEAD, OPTIONS, CONNECT, TRACE.
- [[HTTP Status Codes]]: 1xx info, 2xx success, 3xx redirect, 4xx client error, 5xx server error.
- [[HTTP Headers]]: Metadata fields such as Host, Content-Type, Cache-Control, Cookie.
- [[URL]]: Uniform Resource Locator: scheme, host, port, path, query, fragment.
- [[URI]]: Uniform Resource Identifier, the general form of URLs and URNs.
- [[Cookie]]: Small piece of state the server stores in the browser.
- [[Keep-Alive]]: Reusing one TCP connection for several HTTP requests.
- [[HTTP Caching]]: Reusing responses based on Cache-Control, ETag and Expires.
- [[Content Negotiation]]: Client and server agree on format, language and encoding.
- [[CORS]]: Cross-Origin Resource Sharing; browser rules for cross-site requests.
- [[ALPN]]: Application-Layer Protocol Negotiation inside TLS (selects h2, h3, etc.).
- [[SNI]]: Server Name Indication; client names the host in the TLS handshake.
- [[WebSocket]]: Full-duplex channel over a single upgraded HTTP connection.
- [[Server-Sent Events]]: One-way server push over HTTP.
- [[WebTransport]]: Low-latency bidirectional transport over HTTP 3. ⏳
- [[REST]]: Architectural style using HTTP methods on resources.
- [[API]]: Application Programming Interface.
- [[gRPC]]: High-performance RPC framework over HTTP 2 using Protocol Buffers.
- [[GraphQL]]: Query language letting clients request exactly the data they need.
- [[SOAP]]: XML-based messaging protocol, mostly legacy enterprise.
- [[RPC]]: Remote Procedure Call; calling a function on another machine.
- [[JSON]]: Lightweight data format common in APIs.
- [[XML]]: Markup format for structured data.
- [[Protocol Buffers]]: Google's compact binary serialization format.
- [[Webhook]]: HTTP callback sent when an event occurs.
- [[Web Server]]: Software serving HTTP content (Nginx, Apache, IIS).
- [[Reverse Proxy]]: Server in front of backends handling TLS, caching and routing.
- [[Forward Proxy]]: Server through which clients access the Internet.
- [[Transparent Proxy]]: Intercepts traffic without client configuration.
- [[PAC File]]: Proxy Auto-Config script telling browsers which proxy to use (WPAD).
- [[SOCKS]]: Generic proxy protocol (SOCKS5) for any TCP or UDP traffic.
- [[CDN]]: Content Delivery Network caching content near users (see section 18).

### 8.5 Email
- [[SMTP]]: Simple Mail Transfer Protocol for sending and relaying mail (25, 587, 465).
- [[POP3]]: Post Office Protocol, downloads mail to the client (110, 995).
- [[IMAP]]: Internet Message Access Protocol; mail stays on the server (143, 993).
- [[MIME]]: Multipurpose Internet Mail Extensions for attachments and character sets.
- [[MTA]]: Mail Transfer Agent, the server relaying mail.
- [[MUA]]: Mail User Agent, the email client.
- [[MDA]]: Mail Delivery Agent, stores mail in mailboxes.
- [[Open Relay]]: Mail server that forwards anyone's mail; abused for spam.
- [[SPF]]: Sender Policy Framework; DNS list of servers allowed to send for a domain.
- [[DKIM]]: DomainKeys Identified Mail; cryptographic signature on messages.
- [[DMARC]]: Policy combining SPF and DKIM alignment with reporting.
- [[MTA-STS]]: Enforces TLS for mail transport between servers.
- [[STARTTLS]]: Upgrading a plaintext connection to TLS.
- [[BIMI]]: Brand Indicators for Message Identification; shows logos for authenticated mail.

### 8.6 File transfer and sharing
- [[FTP]]: File Transfer Protocol; separate control (21) and data (20) channels, unencrypted.
- [[Active and Passive FTP]]: Who opens the data connection; passive works better with NAT.
- [[FTPS]]: FTP over TLS.
- [[SFTP]]: SSH File Transfer Protocol (port 22); unrelated to FTP.
- [[SCP]]: Secure Copy over SSH; considered legacy in favor of SFTP.
- [[TFTP]]: Trivial FTP over UDP 69; used for PXE and device configs.
- [[SMB]]: Server Message Block; Windows file and printer sharing (445). SMB 3 adds encryption.
- [[SMB Direct]]: SMB over RDMA for high-performance storage (used with Hyper-V and [[Cluster Shared Volumes]] ✅).
- [[SMB Multichannel]]: SMB using several network connections at once.
- [[CIFS]]: Old dialect of SMB; term often used loosely.
- [[Samba]]: Open-source SMB implementation for Unix and Linux.
- [[NFS]]: Network File System for Unix and Linux file sharing (NFSv3, NFSv4).
- [[AFP]]: Apple Filing Protocol; deprecated in favor of SMB.
- [[WebDAV]]: HTTP extension for remote file management.
- [[rsync]]: Efficient file synchronization transferring only differences.
- [[BitTorrent]]: Peer-to-peer file distribution protocol.
- [[NAS]]: Network Attached Storage, file-level storage on the network.

### 8.7 Remote access and terminals
- [[SSH]]: Secure Shell; encrypted remote login, tunneling and file transfer (port 22).
- [[SSH Key Pair]]: Public and private keys for passwordless SSH authentication.
- [[SSH Tunneling]]: Forwarding ports through SSH (local, remote, dynamic).
- [[Telnet]]: Unencrypted remote terminal (port 23); avoid.
- [[RDP]]: Remote Desktop Protocol, Microsoft (port 3389) (see [[Enhanced Session Mode]] ✅).
- [[VNC]]: Virtual Network Computing, cross-platform remote desktop (RFB protocol).
- [[Bastion Host]]: Hardened jump server for administrative access.
- [[Jump Server]]: Intermediate host used to reach protected networks.
- [[Out-of-Band Management]]: Separate network or console path for device management (OOB).
- [[IPMI]]: Intelligent Platform Management Interface for server hardware management.
- [[BMC]]: Baseboard Management Controller (iDRAC, iLO) running IPMI or Redfish.
- [[Redfish]]: RESTful successor to IPMI for server management.
- [[Serial Console Server]]: Device providing remote access to console ports.

### 8.8 Directory, identity and authentication services
- [[LDAP]]: Lightweight Directory Access Protocol (389, LDAPS 636).
- [[Active Directory]]: Microsoft directory service built on LDAP, Kerberos and DNS.
- [[Kerberos]]: Ticket-based authentication protocol using a trusted KDC (port 88).
- [[NTLM]]: Legacy Windows challenge-response authentication; being deprecated by Microsoft. ⏳
- [[RADIUS]]: Remote Authentication Dial-In User Service for AAA (UDP 1812, 1813).
- [[TACACS Plus]]: Cisco-origin AAA protocol separating authentication, authorization and accounting (TCP 49).
- [[Diameter]]: Successor to RADIUS used in mobile networks.
- [[SAML]]: XML-based single sign-on standard.
- [[OAuth 2.0]]: Authorization framework for delegated access tokens.
- [[OpenID Connect]]: Identity layer on top of OAuth 2.0 (OIDC).
- [[Single Sign-On]]: One login grants access to many systems (SSO).

### 8.9 Other application services
- [[Syslog]]: Standard logging protocol (UDP 514, TLS 6514).
- [[SNMP]]: Simple Network Management Protocol (see section 15).
- [[Printing Protocols]]: IPP (631), LPD (515), raw port 9100.
- [[SIP]]: Session Initiation Protocol for VoIP (see section 20).
- [[MQTT]]: Lightweight publish-subscribe protocol for IoT (1883, 8883).
- [[CoAP]]: Constrained Application Protocol; REST-like over UDP for IoT.
- [[AMQP]]: Advanced Message Queuing Protocol (RabbitMQ).
- [[XMPP]]: Extensible Messaging and Presence Protocol for chat.
- [[IRC]]: Internet Relay Chat.
- [[NNTP]]: Network News Transfer Protocol (Usenet).
- [[Gopher]]: Pre-web document retrieval protocol; historic.
- [[SSDP]]: Simple Service Discovery Protocol used by UPnP.
- [[UPnP]]: Universal Plug and Play device discovery and control.
- [[Zeroconf]]: Zero-configuration networking: link-local addressing, mDNS and DNS-SD.
- [[DLNA]]: Media sharing standard for home networks.
- [[Wake-on-LAN]]: Magic packet that powers on a sleeping computer (WoL).

---

## 9. Wireless and Mobile Networking

```mermaid
mindmap
  root((Wireless))
    Wi-Fi
      802.11 standards
      Wi-Fi 6 6E 7
      Bands 2.4 5 6 GHz
      Security WPA3
    RF basics
      Frequency and channels
      Antennas
      SNR RSSI
    WLAN design
      Controller and APs
      Roaming
      Site survey
    Cellular
      LTE
      5G NR
      Core network
    Short range
      Bluetooth
      NFC and RFID
      Zigbee Thread
    Long range IoT
      LoRaWAN
      NB-IoT
    Satellite
      GEO
      LEO
```

### 9.1 RF fundamentals
- [[Radio Frequency]]: Electromagnetic waves used for wireless communication (RF).
- [[Electromagnetic Spectrum]]: Range of frequencies from radio to gamma rays.
- [[Frequency]]: Cycles per second, in Hertz.
- [[Wavelength]]: Distance of one wave cycle; inversely proportional to frequency.
- [[Amplitude]]: Signal strength or height of a wave.
- [[Frequency Band]]: Range of frequencies allocated to a service.
- [[Licensed Spectrum]]: Bands requiring a regulatory license (cellular).
- [[Unlicensed Spectrum]]: Bands usable without a license, e.g. ISM bands (Wi-Fi, Bluetooth).
- [[ISM Band]]: Industrial, Scientific and Medical bands such as 2.4 GHz.
- [[Channel]]: A defined frequency range within a band.
- [[Channel Width]]: Bandwidth of a channel: 20, 40, 80, 160, 320 MHz.
- [[Channel Bonding]]: Combining adjacent channels for higher throughput.
- [[Non-Overlapping Channels]]: Channels 1, 6 and 11 in 2.4 GHz (in most regions).
- [[Co-Channel Interference]]: Devices on the same channel competing for airtime.
- [[Adjacent Channel Interference]]: Overlapping neighboring channels causing noise.
- [[RSSI]]: Received Signal Strength Indicator.
- [[Noise Floor]]: Background RF noise level.
- [[SINR]]: Signal to Interference plus Noise Ratio.
- [[Free Space Path Loss]]: Signal loss over distance in open air (FSPL).
- [[Multipath]]: Signal arriving via several reflected paths.
- [[Fading]]: Variation of received signal strength over time or position.
- [[Fresnel Zone]]: Ellipsoid area around the line of sight that must stay mostly clear.
- [[Line of Sight]]: Unobstructed path between antennas (LOS).
- [[Absorption Reflection Refraction Scattering]]: How materials affect radio waves.
- [[EIRP]]: Effective Isotropic Radiated Power; regulated transmit power including antenna gain.
- [[Antenna]]: Device converting electrical signals into radio waves and back.
- [[Antenna Gain]]: Focusing of energy in a direction, in dBi.
- [[Omnidirectional Antenna]]: Radiates in all horizontal directions.
- [[Directional Antenna]]: Focuses energy in one direction (Yagi, patch, parabolic).
- [[Polarization]]: Orientation of the electric field of a radio wave.
- [[MIMO]]: Multiple Input Multiple Output; multiple antennas for spatial streams.
- [[Spatial Stream]]: Independent data stream sent over MIMO.
- [[MU-MIMO]]: Multi-User MIMO; AP serves several clients simultaneously.
- [[Beamforming]]: Steering signal energy toward a receiver.
- [[Duty Cycle]]: Share of time a transmitter is active.
- [[DFS]]: Dynamic Frequency Selection; 5 GHz channels must avoid radar.
- [[TPC]]: Transmit Power Control.
- [[Regulatory Domain]]: Country rules for channels and power (FCC, ETSI). ⏳
- [[Spectrum Analyzer]]: Tool showing RF energy across frequencies.

### 9.2 Wi-Fi standards (IEEE 802.11)
- [[Wi-Fi]]: Wireless LAN technology based on IEEE 802.11, branded by the Wi-Fi Alliance.
- [[IEEE 802.11]]: The WLAN standard family.
- [[802.11b]]: 11 Mbps at 2.4 GHz (1999).
- [[802.11a]]: 54 Mbps at 5 GHz using OFDM.
- [[802.11g]]: 54 Mbps at 2.4 GHz.
- [[Wi-Fi 4]]: 802.11n; MIMO, 40 MHz channels, up to 600 Mbps.
- [[Wi-Fi 5]]: 802.11ac; 5 GHz, 80 and 160 MHz, downlink MU-MIMO.
- [[Wi-Fi 6]]: 802.11ax; OFDMA, uplink MU-MIMO, Target Wake Time, 1024-QAM.
- [[Wi-Fi 6E]]: Wi-Fi 6 extended into the 6 GHz band; availability depends on country. ⏳
- [[Wi-Fi 7]]: 802.11be; 320 MHz channels, 4096-QAM, Multi-Link Operation. ⏳
- [[Wi-Fi 8]]: 802.11bn "Ultra High Reliability", in development, focused on reliability over peak speed. ⏳
- [[802.11ad and 802.11ay]]: WiGig in the 60 GHz band; very short range.
- [[802.11ah]]: Wi-Fi HaLow; sub-1 GHz for long-range IoT.
- [[802.11p]]: Vehicle-to-vehicle Wi-Fi variant (DSRC).
- [[802.11k v r]]: Amendments for radio measurement, network management and fast roaming.
- [[802.11w]]: Protected Management Frames (PMF).
- [[Multi-Link Operation]]: Wi-Fi 7 feature using several bands at once (MLO).
- [[Target Wake Time]]: Schedules client wake-ups to save battery (TWT).
- [[BSS Coloring]]: Wi-Fi 6 feature reducing interference from neighboring networks.
- [[Airtime Fairness]]: Gives each client equal transmit time instead of equal frames.
- [[Wi-Fi Alliance]]: Industry body certifying Wi-Fi interoperability and naming generations.

### 9.3 WLAN architecture and operation
- [[Access Point]]: Device bridging wireless clients to the wired network (AP).
- [[Wireless Router]]: Home device combining router, switch and AP.
- [[SSID]]: Service Set Identifier, the network name.
- [[BSSID]]: MAC address of an AP radio identifying a BSS.
- [[BSS]]: Basic Service Set, one AP and its clients.
- [[ESS]]: Extended Service Set; multiple APs sharing one SSID.
- [[IBSS]]: Independent BSS, ad hoc mode without an AP.
- [[Infrastructure Mode]]: Clients connect through an AP.
- [[Ad Hoc Mode]]: Devices connect directly to each other.
- [[Wi-Fi Direct]]: Peer-to-peer Wi-Fi without an AP.
- [[Beacon Frame]]: Periodic AP frame announcing the network.
- [[Probe Request and Response]]: Client actively searches for networks.
- [[Association]]: Client joining an AP after authentication.
- [[Management Frames]]: 802.11 frames for beacons, association and authentication.
- [[Control Frames]]: RTS, CTS and ACK frames coordinating access.
- [[RTS CTS]]: Request to Send / Clear to Send, mitigates hidden node problems.
- [[Hidden Node Problem]]: Two clients can't hear each other but both reach the AP.
- [[Exposed Node Problem]]: A node defers unnecessarily due to an unrelated transmission.
- [[Roaming]]: Client moving between APs while keeping its connection.
- [[Fast Roaming]]: 802.11r Fast BSS Transition and OKC reduce handoff time.
- [[Band Steering]]: Encourages dual-band clients onto 5 or 6 GHz.
- [[Client Steering]]: Pushing clients to better APs.
- [[Sticky Client]]: Device that stays connected to a distant AP.
- [[Wireless LAN Controller]]: Centrally manages lightweight APs (WLC).
- [[Lightweight Access Point]]: AP managed by a controller.
- [[Autonomous Access Point]]: Standalone configured AP.
- [[Cloud-Managed Wi-Fi]]: APs managed from a cloud dashboard.
- [[CAPWAP]]: Control and Provisioning of Wireless Access Points between AP and controller.
- [[Mesh Wi-Fi]]: APs connecting wirelessly to each other to extend coverage.
- [[Wireless Repeater]]: Re-transmits Wi-Fi signals; halves throughput on single radio.
- [[Wireless Bridge]]: Connects two wired networks over Wi-Fi.
- [[Point-to-Point Wireless Link]]: Directional radio link between buildings.
- [[Site Survey]]: Measuring RF coverage to plan or validate AP placement (passive, active, predictive).
- [[Heat Map]]: Visual RF coverage map from a site survey.
- [[Captive Portal]]: Web login page before network access (hotels, guest Wi-Fi).
- [[Guest Network]]: Isolated WLAN for visitors.
- [[Hotspot]]: Public Wi-Fi access point or phone tethering.
- [[Passpoint]]: Hotspot 2.0; automatic secure roaming onto public Wi-Fi.
- [[OpenRoaming]]: Federated Wi-Fi roaming framework built on Passpoint. ⏳
- [[eduroam]]: International roaming Wi-Fi service for education using 802.1X.

### 9.4 Wireless security
- [[WEP]]: Wired Equivalent Privacy; broken, must not be used.
- [[WPA]]: Wi-Fi Protected Access with TKIP; deprecated.
- [[WPA2]]: Uses AES-CCMP; still common but superseded.
- [[WPA3]]: Current standard with SAE, stronger protections and mandatory PMF. ⏳
- [[WPA Personal]]: Pre-shared key (PSK) authentication.
- [[WPA Enterprise]]: 802.1X and RADIUS authentication per user.
- [[PSK]]: Pre-Shared Key, a shared passphrase.
- [[SAE]]: Simultaneous Authentication of Equals (Dragonfly), WPA3 replacement for PSK handshake.
- [[TKIP]]: Temporal Key Integrity Protocol; deprecated.
- [[CCMP]]: AES-based encryption protocol of WPA2.
- [[GCMP]]: AES-GCM encryption used in WPA3 and Wi-Fi 7.
- [[Four-Way Handshake WPA]]: Derives encryption keys between client and AP.
- [[PMK and PTK]]: Pairwise Master Key and Pairwise Transient Key.
- [[OWE]]: Opportunistic Wireless Encryption ("Enhanced Open") for open networks.
- [[WPS]]: Wi-Fi Protected Setup; PIN method is insecure, disable it.
- [[EAP-TLS]]: Certificate-based EAP method, the strongest common option.
- [[PEAP]]: Protected EAP; tunnels password authentication in TLS.
- [[EAP-TTLS]]: Tunneled TLS EAP method.
- [[Evil Twin]]: Rogue AP imitating a legitimate SSID.
- [[Rogue Access Point]]: Unauthorized AP connected to the network.
- [[Deauthentication Attack]]: Forged management frames disconnect clients; PMF mitigates.
- [[KRACK]]: Key Reinstallation Attack against WPA2 (2017).
- [[War Driving]]: Searching for Wi-Fi networks from a moving vehicle.
- [[WIDS and WIPS]]: Wireless intrusion detection and prevention systems.
- [[MAC Filtering]]: Allow-listing client MACs; weak because MACs can be spoofed.
- [[Hidden SSID]]: Not broadcasting the SSID; provides no real security.

### 9.5 Cellular networks
- [[Cellular Network]]: Radio network divided into cells, each served by a base station.
- [[Cell]]: Geographic area served by one base station sector.
- [[Base Station]]: Radio site serving cells (BTS, NodeB, eNodeB, gNodeB).
- [[Handover]]: Moving an active connection from one cell to another.
- [[1G]]: Analog voice cellular (1980s).
- [[2G GSM]]: Digital voice and SMS; GSM standard.
- [[GPRS and EDGE]]: Packet data upgrades to GSM (2.5G).
- [[3G UMTS]]: Mobile data with W-CDMA; HSPA upgrades; largely shut down. ⏳
- [[4G LTE]]: Long Term Evolution; all-IP, OFDMA-based mobile broadband.
- [[LTE Advanced]]: LTE with carrier aggregation and more MIMO.
- [[VoLTE]]: Voice over LTE using IMS.
- [[5G]]: Fifth generation mobile; eMBB, URLLC and mMTC use cases.
- [[5G NR]]: 5G New Radio air interface.
- [[5G NSA and SA]]: Non-Standalone (LTE core anchor) vs Standalone (5G core).
- [[5G Core]]: Cloud-native service-based core (AMF, SMF, UPF).
- [[5G Advanced]]: 3GPP Release 18 onward enhancements. ⏳
- [[6G]]: Next generation under research and early standardization; commercial target around 2030. ⏳
- [[Sub-6 GHz]]: 5G frequency range 1 (FR1), good coverage.
- [[mmWave]]: Millimeter-wave 5G (FR2, 24 GHz and above); high speed, short range.
- [[Carrier Aggregation]]: Combining multiple frequency carriers for higher throughput.
- [[Network Slicing]]: Virtual end-to-end networks with different guarantees on shared 5G infrastructure.
- [[Small Cell]]: Low-power base station for dense areas (femto, pico, micro).
- [[DAS]]: Distributed Antenna System for indoor coverage.
- [[RAN]]: Radio Access Network.
- [[Open RAN]]: Disaggregated, interoperable RAN with open interfaces (O-RAN). ⏳
- [[EPC]]: Evolved Packet Core, the 4G core network.
- [[IMS]]: IP Multimedia Subsystem for voice and messaging services.
- [[SIM Card]]: Subscriber Identity Module.
- [[eSIM]]: Embedded, remotely provisioned SIM.
- [[IMSI]]: International Mobile Subscriber Identity.
- [[IMEI]]: International Mobile Equipment Identity, identifies the device.
- [[APN]]: Access Point Name defining the gateway to a data network.
- [[MVNO]]: Mobile Virtual Network Operator reselling another carrier's network.
- [[Private 5G]]: Enterprise-owned cellular networks (e.g. using CBRS or local licenses). ⏳
- [[CBRS]]: Citizens Broadband Radio Service, shared 3.5 GHz spectrum in the US.
- [[Fixed Wireless Access]]: Home or business broadband over cellular or radio (FWA).
- [[Tethering]]: Sharing a phone's mobile data with other devices.
- [[3GPP]]: Standards body for mobile networks (see section 22).

### 9.6 Short-range wireless
- [[Bluetooth]]: Short-range 2.4 GHz wireless for peripherals and audio (IEEE 802.15.1 originally).
- [[Bluetooth Low Energy]]: Low-power Bluetooth variant for sensors and wearables (BLE).
- [[Bluetooth Pairing]]: Establishing trusted keys between two devices.
- [[Piconet]]: Small Bluetooth network of one central and several peripherals.
- [[Bluetooth Mesh]]: Many-to-many BLE networking for lighting and building control.
- [[Bluetooth LE Audio]]: New audio architecture with LC3 codec and Auracast broadcast.
- [[NFC]]: Near Field Communication, a few centimetres, used for payments.
- [[RFID]]: Radio Frequency Identification tags for tracking.
- [[Zigbee]]: Low-power mesh protocol on IEEE 802.15.4 for home automation.
- [[Thread]]: IPv6-based low-power mesh on 802.15.4, used by Matter.
- [[Matter]]: Smart-home interoperability standard running over Wi-Fi, Thread and Ethernet. ⏳
- [[Z-Wave]]: Sub-GHz mesh protocol for home automation.
- [[IEEE 802.15.4]]: Low-rate wireless PAN physical and MAC standard.
- [[6LoWPAN]]: IPv6 over low-power wireless PANs.
- [[UWB]]: Ultra-Wideband for precise indoor positioning (AirTags, digital keys).
- [[Infrared]]: Line-of-sight light communication (IrDA, remotes).
- [[Li-Fi]]: Data transmission using visible light (IEEE 802.11bb). ⏳
- [[ANT Plus]]: Low-power protocol for fitness sensors.

### 9.7 Long-range and satellite
- [[LPWAN]]: Low-Power Wide-Area Network for battery IoT devices over kilometres.
- [[LoRa]]: Chirp spread spectrum radio modulation.
- [[LoRaWAN]]: MAC protocol and network architecture on top of LoRa.
- [[Sigfox]]: Ultra-narrowband LPWAN; operator changed hands after 2022 insolvency. ⏳
- [[NB-IoT]]: Narrowband IoT over cellular networks.
- [[LTE-M]]: LTE for machines; supports mobility and voice.
- [[RedCap]]: Reduced Capability 5G for mid-range IoT devices. ⏳
- [[Satellite Internet]]: Internet access via satellites.
- [[GEO Satellite]]: Geostationary orbit at 35,786 km; high latency (~600 ms RTT).
- [[MEO Satellite]]: Medium Earth Orbit (e.g. O3b mPOWER).
- [[LEO Satellite]]: Low Earth Orbit constellations (Starlink, OneWeb, Kuiper); latency around 20 to 50 ms. ⏳
- [[Direct to Cell]]: Satellites connecting directly to standard phones (NTN). ⏳
- [[NTN]]: Non-Terrestrial Networks integrated into 5G standards.
- [[VSAT]]: Very Small Aperture Terminal, satellite ground station.
- [[Microwave Link]]: Point-to-point radio links used for backhaul.
- [[Free-Space Optics]]: Laser links through air between buildings (FSO).
- [[Ham Radio Packet]]: Amateur packet radio and AX.25 networking.
- [[Mobile Ad Hoc Network]]: Self-configuring network of mobile devices without infrastructure (MANET).
- [[VANET]]: Vehicular ad hoc network.
- [[V2X]]: Vehicle-to-Everything communication (C-V2X, DSRC).

---

## 10. WAN, Access and Service Provider Networks

```mermaid
mindmap
  root((WAN and Access))
    Access technologies
      DSL VDSL
      Cable DOCSIS
      Fiber FTTH PON
      Fixed wireless
    Legacy WAN
      Leased lines T1 E1
      ISDN
      Frame Relay ATM
    Transport
      SONET SDH
      OTN
      DWDM
    Enterprise WAN
      MPLS VPN
      Metro Ethernet
      SD-WAN
      SASE
    VPN
      IPsec
      SSL VPN
      WireGuard
```

### 10.1 Provider and access concepts
- [[ISP]]: Internet Service Provider.
- [[Last Mile]]: Final segment connecting the customer to the provider network (access network).
- [[Local Loop]]: Copper pair from the telephone exchange to the customer.
- [[Central Office]]: Telephone exchange building housing provider equipment (CO).
- [[Point of Presence]]: Provider location where customers connect (PoP).
- [[Backhaul]]: Links carrying traffic from access sites to the core.
- [[Aggregation Network]]: Layer collecting many access links before the core.
- [[Core Network]]: High-capacity backbone of a provider.
- [[Backbone]]: Main high-speed network interconnecting other networks.
- [[CPE]]: Customer Premises Equipment such as modems and routers.
- [[Modem]]: Modulator-demodulator converting digital data to line signals.
- [[ONT]]: Optical Network Terminal at the customer end of a fiber network.
- [[CSU DSU]]: Channel Service Unit / Data Service Unit for digital leased lines.
- [[Bandwidth Asymmetry]]: Different download and upload speeds (e.g. ADSL, cable).
- [[Contention Ratio]]: Number of subscribers sharing upstream capacity.
- [[SLA]]: Service Level Agreement guaranteeing uptime, latency or repair times.
- [[CIR]]: Committed Information Rate guaranteed by the provider.
- [[Burst Rate]]: Rate allowed above CIR when capacity is available.
- [[Net Neutrality]]: Principle that ISPs treat all traffic equally; regulation varies by country. ⏳

### 10.2 Access technologies
- [[Dial-Up]]: Internet over analog phone lines, up to 56 kbps; historic.
- [[ISDN]]: Integrated Services Digital Network; digital telephone lines (BRI, PRI); largely retired. ⏳
- [[DSL]]: Digital Subscriber Line over telephone copper.
- [[ADSL]]: Asymmetric DSL.
- [[VDSL2]]: Very-high-bit-rate DSL; up to 100 Mbps and more on short loops.
- [[Vectoring]]: Cancels crosstalk between VDSL lines to increase speed.
- [[G.fast]]: DSL for very short copper loops; up to about 1 Gbps.
- [[SHDSL]]: Symmetric business DSL.
- [[DSLAM]]: DSL Access Multiplexer at the exchange or street cabinet.
- [[Splitter and Microfilter]]: Separate voice and DSL frequencies.
- [[Cable Internet]]: Broadband over coaxial cable TV networks.
- [[DOCSIS]]: Data Over Cable Service Interface Specification (3.0, 3.1, 4.0). ⏳
- [[CMTS]]: Cable Modem Termination System at the cable head-end.
- [[HFC]]: Hybrid Fiber-Coax network architecture.
- [[FTTx]]: Fiber to the X: Home, Building, Curb, Node, Premises.
- [[FTTH]]: Fiber to the Home.
- [[FTTC]]: Fiber to the Cabinet or Curb, copper for the last part.
- [[PON]]: Passive Optical Network; one fiber split to many homes without powered equipment.
- [[GPON]]: Gigabit PON, 2.5 Gbps down, 1.25 Gbps up.
- [[XGS-PON]]: 10 Gbps symmetrical PON.
- [[25G and 50G PON]]: Next-generation PON standards. ⏳
- [[EPON]]: Ethernet PON (IEEE).
- [[OLT]]: Optical Line Terminal at the provider side of a PON.
- [[Optical Splitter]]: Passive device dividing light between fibers (1:32, 1:64).
- [[Active Ethernet]]: Point-to-point fiber per customer.
- [[WISP]]: Wireless Internet Service Provider.
- [[Leased Line]]: Dedicated, symmetric private circuit rented from a carrier.
- [[T1 and E1]]: Digital circuits of 1.544 Mbps (North America) and 2.048 Mbps (Europe).
- [[T3 and E3]]: Higher-capacity circuits (44.736 and 34.368 Mbps).
- [[DS0]]: 64 kbps channel, the basic unit of digital telephony.
- [[Dedicated Internet Access]]: Business Internet with guaranteed symmetric bandwidth (DIA).

### 10.3 WAN transport and legacy technologies
- [[SONET]]: Synchronous Optical Networking (North America).
- [[SDH]]: Synchronous Digital Hierarchy (international equivalent of SONET).
- [[OC Levels]]: SONET optical carrier rates, OC-3 (155 Mbps) to OC-768 (40 Gbps).
- [[STM Levels]]: SDH rates, STM-1 (155 Mbps) upward.
- [[OTN]]: Optical Transport Network (ITU G.709) wrapping client signals for DWDM.
- [[ROADM]]: Reconfigurable Optical Add-Drop Multiplexer.
- [[Optical Amplifier]]: Boosts light without electrical conversion (EDFA).
- [[Coherent Optics]]: Phase and polarization modulation for 400G to 1.6T per wavelength. ⏳
- [[ZR and ZR Plus Optics]]: Pluggable coherent optics for data center interconnect (400ZR, 800ZR). ⏳
- [[Frame Relay]]: Legacy packet-switched WAN with DLCIs and PVCs.
- [[DLCI]]: Data Link Connection Identifier in Frame Relay.
- [[PVC and SVC]]: Permanent and Switched Virtual Circuits.
- [[ATM]]: Asynchronous Transfer Mode; fixed 53-byte cells; legacy.
- [[X.25]]: Early packet-switched WAN protocol; historic.
- [[NBMA]]: Non-Broadcast Multi-Access network (Frame Relay, DMVPN).
- [[Circuit]]: A provisioned connection between two points.

### 10.4 Enterprise WAN and SD-WAN
- [[MPLS VPN Service]]: Provider-managed private WAN based on MPLS L3VPN.
- [[Hybrid WAN]]: Mix of MPLS, Internet and LTE links.
- [[SD-WAN]]: Software-Defined WAN; centrally managed overlay choosing paths per application.
- [[Application-Aware Routing]]: Path choice based on application and measured link quality.
- [[Overlay Network]]: Virtual network built on top of another (tunnels).
- [[Underlay Network]]: Physical or transport network beneath an overlay.
- [[SASE]]: Secure Access Service Edge; converges SD-WAN and cloud security services. ⏳
- [[SSE]]: Security Service Edge; the security part of SASE (SWG, CASB, ZTNA).
- [[WAN Optimization]]: Compression, deduplication and protocol acceleration across WAN links.
- [[Branch Office]]: Remote site connected to headquarters via WAN.
- [[Data Center Interconnect]]: Links between data centers (DCI).
- [[Direct Cloud Connect]]: Private connection to cloud providers (see section 12).

### 10.5 VPN and tunneling
- [[VPN]]: Virtual Private Network; secure tunnel over an untrusted network.
- [[Site-to-Site VPN]]: Connects entire networks permanently.
- [[Remote Access VPN]]: Connects individual users to a network.
- [[Client-Based VPN]]: Requires installed software on the user device.
- [[Clientless VPN]]: Browser-based access to internal web apps.
- [[Split Tunneling]]: Only corporate traffic goes through the VPN.
- [[Full Tunnel]]: All traffic goes through the VPN.
- [[Always-On VPN]]: VPN connects automatically before or at login.
- [[IPsec]]: Suite for authenticating and encrypting IP packets (see section 11).
- [[SSL VPN]]: VPN using TLS, often on port 443.
- [[OpenVPN]]: Open-source TLS-based VPN.
- [[WireGuard]]: Modern, lean VPN protocol using Curve25519 and ChaCha20.
- [[L2TP]]: Layer 2 Tunneling Protocol, usually combined with IPsec.
- [[PPTP]]: Point-to-Point Tunneling Protocol; insecure and obsolete.
- [[GRE]]: Generic Routing Encapsulation; simple unencrypted tunnel for any protocol.
- [[mGRE]]: Multipoint GRE used by DMVPN.
- [[DMVPN]]: Dynamic Multipoint VPN (Cisco) with on-demand spoke-to-spoke tunnels.
- [[NHRP]]: Next Hop Resolution Protocol used by DMVPN.
- [[GETVPN]]: Group Encrypted Transport VPN (Cisco) for tunnel-less encryption over MPLS.
- [[IP-in-IP]]: Simple encapsulation of IP packets in IP.
- [[Mesh VPN]]: Peer-to-peer overlays like Tailscale, ZeroTier or Nebula. ⏳
- [[VPN Concentrator]]: Device terminating many VPN connections.

---

## 11. Network Security

```mermaid
mindmap
  root((Network Security))
    Principles
      CIA triad
      Defense in depth
      Least privilege
      Zero Trust
    Perimeter and filtering
      Firewalls
      ACLs
      DMZ
      Proxies and WAF
    Detection
      IDS IPS
      SIEM
      NDR
    Cryptography
      Symmetric and asymmetric
      Hashing
      PKI and certificates
      TLS IPsec
    Access control
      AAA
      NAC
      MFA
    Threats
      Malware
      DDoS
      Spoofing
      MITM
```

### 11.1 Principles and frameworks
- [[Network Security]]: Protecting the confidentiality, integrity and availability of networks and data.
- [[CIA Triad]]: Confidentiality, Integrity, Availability.
- [[Defense in Depth]]: Multiple layered security controls.
- [[Least Privilege]]: Give only the access that is strictly necessary.
- [[Zero Trust]]: "Never trust, always verify"; no implicit trust based on network location.
- [[ZTNA]]: Zero Trust Network Access; per-application access instead of network-wide VPN.
- [[Microsegmentation]]: Fine-grained policies between workloads, even within a subnet.
- [[Network Segmentation]]: Dividing a network into zones to limit spread of attacks.
- [[Security Zone]]: Group of interfaces or networks with the same trust level.
- [[Attack Surface]]: All points where an attacker could try to enter.
- [[Threat Model]]: Structured view of what to protect and from whom.
- [[Risk]]: Likelihood × impact of a threat exploiting a vulnerability.
- [[Vulnerability]]: Weakness that can be exploited.
- [[Exploit]]: Code or technique that takes advantage of a vulnerability.
- [[Zero-Day]]: Vulnerability unknown to the vendor or without a patch.
- [[CVE]]: Common Vulnerabilities and Exposures identifiers.
- [[CVSS]]: Common Vulnerability Scoring System (0 to 10).
- [[Security Baseline]]: Minimum secure configuration standard.
- [[Hardening]]: Reducing attack surface by disabling unneeded services and settings.
- [[AAA]]: Authentication, Authorization, Accounting.
- [[Authentication]]: Verifying identity.
- [[Authorization]]: Deciding what an identity may do.
- [[Accounting]]: Logging what was done.
- [[MFA]]: Multi-Factor Authentication.
- [[Non-Repudiation]]: Proof that a party performed an action.
- [[NIST Cybersecurity Framework]]: Govern, Identify, Protect, Detect, Respond, Recover (CSF 2.0). ⏳
- [[ISO 27001]]: International standard for information security management.
- [[MITRE ATTACK]]: Knowledge base of adversary tactics and techniques (ATT&CK).
- [[Cyber Kill Chain]]: Lockheed Martin model of attack stages.
- [[NIS2]]: EU directive on network and information security. ⏳

### 11.2 Firewalls and filtering
- [[Firewall]]: Device or software that permits or blocks traffic based on rules.
- [[Packet Filter]]: Stateless filtering on header fields.
- [[Stateful Firewall]]: Tracks connections and allows return traffic automatically.
- [[Stateless Firewall]]: Evaluates every packet independently.
- [[Next-Generation Firewall]]: Adds application awareness, IPS, user identity and TLS inspection (NGFW).
- [[Application Layer Firewall]]: Inspects application protocols.
- [[Host-Based Firewall]]: Firewall running on an endpoint (Windows Defender Firewall, iptables).
- [[Network-Based Firewall]]: Dedicated firewall protecting a network segment.
- [[WAF]]: Web Application Firewall, protects HTTP applications against attacks such as SQL injection.
- [[Cloud Firewall]]: Firewall delivered as a cloud service (FWaaS).
- [[ACL]]: Access Control List; ordered permit and deny rules.
- [[Standard ACL]]: Filters on source address only (Cisco).
- [[Extended ACL]]: Filters on source, destination, protocol and ports.
- [[Implicit Deny]]: Anything not explicitly permitted is denied.
- [[Firewall Rule]]: Match criteria plus action (allow, deny, reject).
- [[Connection Tracking]]: Kernel table of flow states (conntrack).
- [[DMZ]]: Demilitarized Zone; network segment for public-facing servers.
- [[Screened Subnet]]: Formal term for a DMZ between two firewalls.
- [[Deep Packet Inspection]]: Examining packet payloads, not just headers (DPI).
- [[TLS Inspection]]: Decrypting and re-encrypting TLS to inspect content (SSL inspection).
- [[Content Filtering]]: Blocking web content by category or keyword.
- [[URL Filtering]]: Allowing or blocking web addresses by category.
- [[Secure Web Gateway]]: Proxy enforcing web security policy (SWG).
- [[CASB]]: Cloud Access Security Broker for SaaS visibility and control.
- [[Egress Filtering]]: Controlling outbound traffic.
- [[Ingress Filtering]]: Controlling inbound traffic; blocking spoofed sources (BCP 38).
- [[iptables]]: Classic Linux packet filtering framework.
- [[nftables]]: Modern replacement for iptables in Linux.
- [[pf]]: Packet Filter firewall of OpenBSD and FreeBSD.
- [[Windows Filtering Platform]]: Windows API underlying its firewall (WFP).
- [[UTM]]: Unified Threat Management; firewall, IPS, antivirus and filtering in one box.

### 11.3 Detection and response
- [[IDS]]: Intrusion Detection System, alerts on suspicious traffic.
- [[IPS]]: Intrusion Prevention System, blocks suspicious traffic inline.
- [[NIDS]]: Network-based IDS.
- [[HIDS]]: Host-based IDS.
- [[Signature-Based Detection]]: Matches known attack patterns.
- [[Anomaly-Based Detection]]: Flags deviations from a learned baseline.
- [[Snort]]: Open-source IDS/IPS.
- [[Suricata]]: Multithreaded open-source IDS/IPS.
- [[Zeek]]: Network security monitoring framework (formerly Bro).
- [[False Positive]]: Alert for benign activity.
- [[False Negative]]: Missed real attack.
- [[SIEM]]: Security Information and Event Management; centralized log correlation.
- [[SOAR]]: Security Orchestration, Automation and Response.
- [[SOC]]: Security Operations Center.
- [[NDR]]: Network Detection and Response.
- [[EDR]]: Endpoint Detection and Response.
- [[XDR]]: Extended Detection and Response across endpoints, network and cloud.
- [[Honeypot]]: Decoy system attracting attackers.
- [[Honeynet]]: Network of honeypots.
- [[Threat Intelligence]]: Information about attackers, indicators and tactics.
- [[IOC]]: Indicator of Compromise.
- [[Threat Hunting]]: Proactive search for undetected attackers.
- [[Incident Response]]: Process for handling security incidents.
- [[Packet Capture Forensics]]: Analyzing recorded traffic after an incident.

### 11.4 Cryptography for networks
- [[Cryptography]]: Securing information with mathematical techniques.
- [[Encryption]]: Converting plaintext into ciphertext.
- [[Symmetric Encryption]]: Same key encrypts and decrypts (AES, ChaCha20).
- [[Asymmetric Encryption]]: Public and private key pair (RSA, ECC).
- [[AES]]: Advanced Encryption Standard, the dominant symmetric cipher.
- [[ChaCha20-Poly1305]]: Fast authenticated stream cipher used in TLS and WireGuard.
- [[RSA]]: Classic public-key algorithm for encryption and signatures.
- [[ECC]]: Elliptic Curve Cryptography; shorter keys than RSA.
- [[Diffie-Hellman]]: Key exchange establishing a shared secret over an insecure channel.
- [[ECDHE]]: Ephemeral elliptic-curve Diffie-Hellman; provides forward secrecy.
- [[Perfect Forward Secrecy]]: Past sessions stay safe even if long-term keys leak (PFS).
- [[Hash Function]]: One-way function producing a fixed-size digest (SHA-256).
- [[SHA-2 and SHA-3]]: Secure hash families; MD5 and SHA-1 are broken.
- [[HMAC]]: Hash-based Message Authentication Code.
- [[AEAD]]: Authenticated Encryption with Associated Data (AES-GCM, ChaCha20-Poly1305).
- [[Digital Signature]]: Proves origin and integrity using a private key.
- [[Cipher Suite]]: Combination of key exchange, cipher and hash used in TLS.
- [[Key Exchange]]: Process of agreeing on encryption keys.
- [[Key Management]]: Generating, storing, rotating and revoking keys.
- [[Post-Quantum Cryptography]]: Algorithms resistant to quantum computers (ML-KEM, ML-DSA); hybrid deployment in TLS is ongoing. ⏳
- [[ML-KEM]]: NIST-standardized post-quantum key encapsulation (formerly Kyber, FIPS 203).
- [[Quantum Key Distribution]]: Key exchange secured by quantum physics (QKD); niche. ⏳

### 11.5 PKI and certificates
- [[PKI]]: Public Key Infrastructure for issuing and managing certificates.
- [[Digital Certificate]]: Binds a public key to an identity, signed by a CA.
- [[X.509]]: Standard format for public-key certificates.
- [[Certificate Authority]]: Trusted entity issuing certificates (CA).
- [[Root CA]]: Top-level self-signed CA trusted by operating systems and browsers.
- [[Intermediate CA]]: CA signed by the root that issues end-entity certificates.
- [[Certificate Chain]]: Path from a server certificate to a trusted root.
- [[CSR]]: Certificate Signing Request.
- [[Self-Signed Certificate]]: Certificate signed by its own key; not trusted by default.
- [[Wildcard Certificate]]: Covers all first-level subdomains (*.example.com).
- [[SAN Certificate]]: Lists multiple names in the Subject Alternative Name field.
- [[DV OV EV Certificates]]: Domain, Organization and Extended Validation levels.
- [[CRL]]: Certificate Revocation List.
- [[OCSP]]: Online Certificate Status Protocol; some CAs are retiring it in favor of CRLs. ⏳
- [[OCSP Stapling]]: Server attaches the OCSP response to the handshake.
- [[Certificate Transparency]]: Public logs of all issued certificates (CT).
- [[ACME]]: Automated certificate issuance protocol used by Let's Encrypt.
- [[Lets Encrypt]]: Free, automated CA; certificate lifetimes are getting shorter industry-wide. ⏳
- [[Certificate Lifetime]]: CA/Browser Forum is reducing maximum validity stepwise toward 47 days by 2029. ⏳
- [[Certificate Pinning]]: App accepts only specific certificates or keys.
- [[mTLS]]: Mutual TLS; both client and server present certificates.
- [[HSM]]: Hardware Security Module protecting private keys.

### 11.6 Secure protocols
- [[TLS]]: Transport Layer Security; encrypts application traffic (successor to SSL).
- [[SSL]]: Secure Sockets Layer; obsolete predecessor of TLS, all versions insecure.
- [[TLS 1.2]]: Widely used, still acceptable with strong cipher suites.
- [[TLS 1.3]]: Current version; faster 1-RTT handshake, only forward-secret ciphers.
- [[TLS Handshake]]: Negotiation of version, ciphers, keys and authentication.
- [[ECH]]: Encrypted Client Hello; hides SNI from observers. ⏳
- [[DTLS]]: Datagram TLS for UDP applications.
- [[HSTS]]: HTTP Strict Transport Security forcing HTTPS.
- [[IPsec]]: Suite of AH, ESP and IKE for network-layer security.
- [[AH]]: Authentication Header; integrity without encryption, incompatible with NAT.
- [[ESP]]: Encapsulating Security Payload; encryption and integrity.
- [[IKE]]: Internet Key Exchange; negotiates IPsec security associations (IKEv1, IKEv2).
- [[Security Association]]: Agreed parameters for an IPsec connection (SA).
- [[Transport Mode]]: IPsec protects only the payload.
- [[Tunnel Mode]]: IPsec encapsulates the whole original packet.
- [[NAT-T]]: NAT Traversal for IPsec using UDP 4500.
- [[SSH]]: Encrypted and authenticated channels for remote administration (see section 8).
- [[SNMPv3]]: SNMP version with authentication and encryption.
- [[DNSSEC]]: Signs DNS records against spoofing (see section 8).
- [[S MIME]]: Signed and encrypted email using certificates (S/MIME).
- [[PGP]]: Pretty Good Privacy for encrypting and signing email and files.

### 11.7 Network access control
- [[NAC]]: Network Access Control; checks identity and device posture before granting access.
- [[Posture Assessment]]: Checking patch level, antivirus and configuration of a device.
- [[Quarantine Network]]: Restricted VLAN for non-compliant devices.
- [[Cisco ISE]]: Example of a commercial NAC and policy server.
- [[Device Profiling]]: Identifying device types from traffic patterns.
- [[BYOD]]: Bring Your Own Device policies.
- [[Identity-Based Networking]]: Access policies follow the user, not the port.
- [[Privileged Access Management]]: Controls and audits admin credentials (PAM).

### 11.8 Attacks and threats
- [[Malware]]: Malicious software (viruses, worms, trojans, ransomware).
- [[Worm]]: Self-replicating malware spreading over networks.
- [[Ransomware]]: Encrypts data and demands payment.
- [[Botnet]]: Network of compromised devices controlled by an attacker.
- [[Command and Control]]: Infrastructure attackers use to control compromised hosts (C2).
- [[DoS Attack]]: Denial of Service, overwhelming a target.
- [[DDoS Attack]]: Distributed DoS from many sources.
- [[Volumetric Attack]]: DDoS saturating bandwidth.
- [[Protocol Attack]]: DDoS exhausting state tables (SYN flood).
- [[Application Layer Attack]]: DDoS targeting layer 7 resources (HTTP flood).
- [[SYN Flood]]: Many half-open TCP connections exhaust server resources.
- [[SYN Cookies]]: Defense encoding state in the SYN-ACK sequence number.
- [[Amplification Attack]]: Small spoofed requests trigger large responses (DNS, NTP, memcached).
- [[Reflection Attack]]: Responses are reflected to a spoofed victim address.
- [[Smurf Attack]]: ICMP to a broadcast address with a spoofed source; historic.
- [[Ping of Death]]: Oversized ICMP packet crashing old systems; historic.
- [[Teardrop Attack]]: Overlapping fragments crashing old stacks; historic.
- [[Slowloris]]: Keeps many HTTP connections open with partial requests.
- [[DDoS Mitigation]]: Scrubbing centers, rate limiting, anycast absorption, RTBH.
- [[Scrubbing Center]]: Facility filtering attack traffic before forwarding clean traffic.
- [[Spoofing]]: Forging an identity (IP, MAC, DNS, email).
- [[IP Spoofing]]: Forged source IP addresses.
- [[MAC Spoofing]]: Forged MAC addresses.
- [[DNS Spoofing]]: Forged DNS responses.
- [[DNS Cache Poisoning]]: Injecting false records into a resolver cache.
- [[DNS Tunneling]]: Hiding data in DNS queries to bypass controls.
- [[DNS Amplification]]: Reflection attack using open resolvers.
- [[Domain Hijacking]]: Taking control of a domain registration.
- [[Typosquatting]]: Registering misspelled domains for phishing.
- [[Man-in-the-Middle]]: Attacker secretly intercepts and possibly alters communication (MITM, on-path attack).
- [[Session Hijacking]]: Taking over an authenticated session.
- [[Replay Attack]]: Re-sending captured valid messages.
- [[SSL Stripping]]: Downgrading HTTPS connections to HTTP.
- [[Downgrade Attack]]: Forcing weaker protocol versions.
- [[Sniffing]]: Capturing network traffic.
- [[Eavesdropping]]: Passive interception of communication.
- [[Port Scanning]]: Probing hosts for open ports.
- [[Reconnaissance]]: Information gathering before an attack.
- [[Phishing]]: Deceptive messages to steal credentials or deliver malware.
- [[Social Engineering]]: Manipulating people into revealing information.
- [[Brute Force Attack]]: Trying many passwords or keys.
- [[Credential Stuffing]]: Using leaked credentials on other services.
- [[Pass-the-Hash]]: Reusing captured password hashes for authentication.
- [[Lateral Movement]]: Attacker moves from one compromised host to others.
- [[Privilege Escalation]]: Gaining higher rights than granted.
- [[Data Exfiltration]]: Unauthorized transfer of data out of a network.
- [[Insider Threat]]: Risk from people within the organization.
- [[APT]]: Advanced Persistent Threat; long-term targeted intrusion.
- [[Supply Chain Attack]]: Compromising a product through its vendor or dependencies.
- [[VLAN Hopping]]: Escaping into other VLANs (see section 4).
- [[Rogue Device]]: Unauthorized device connected to the network.
- [[Side-Channel Attack]]: Leaking secrets through timing, power or emissions.
- [[BGP Hijacking]] and [[Route Leak]]: Routing-level attacks and mistakes (see section 6).

### 11.9 Penetration testing and assessment
- [[Penetration Testing]]: Authorized simulated attack to find weaknesses.
- [[Vulnerability Scanning]]: Automated search for known weaknesses (Nessus, OpenVAS).
- [[Red Team]]: Offensive security team emulating attackers.
- [[Blue Team]]: Defensive security team.
- [[Purple Team]]: Collaborative red and blue exercises.
- [[Security Audit]]: Formal review of controls against a standard.
- [[Bug Bounty]]: Rewards for responsibly reported vulnerabilities.

---

## 12. Virtualization, SDN, NFV and Cloud Networking

```mermaid
mindmap
  root((Virtual and Cloud Networking))
    Host virtualization
      Virtual switch
      vNIC
      SR-IOV
    Containers
      Bridge and overlay
      CNI
      Service mesh
    SDN
      Controller
      OpenFlow
      Intent-based
    NFV
      VNF CNF
      Service chaining
    Cloud
      VPC and subnets
      Security groups
      Load balancers
      Direct connect
    Overlay
      VXLAN
      Geneve
```

### 12.1 Network virtualization on hosts
- [[Network Virtualization]]: Abstracting network resources from physical hardware.
- [[Virtualization]] ✅: Running multiple virtual systems on shared hardware.
- [[Hypervisor]] ✅: Software layer that runs virtual machines.
- [[Hyper-V]] ✅: Microsoft hypervisor with its own virtual networking stack.
- [[Virtual Machine]] ✅: Software-defined computer with virtual network adapters.
- [[Virtual Switch]] ✅: Software layer 2 switch in the hypervisor.
- [[External Internal Private Switch]]: Hyper-V virtual switch types: bound to a NIC, host-and-VMs, or VMs only.
- [[vNIC]]: Virtual network interface card of a VM.
- [[Synthetic Network Adapter]]: Hyper-V paravirtualized NIC using [[VMBus]] ✅ and [[Integration Services]] ✅.
- [[Legacy Network Adapter]]: Emulated NIC (Intel 21140) for PXE in Generation 1 VMs.
- [[Paravirtualization]]: Guest uses virtualization-aware drivers instead of emulated hardware (virtio).
- [[virtio-net]]: Paravirtualized network device for KVM and QEMU.
- [[VMXNET3]]: VMware's paravirtualized NIC.
- [[SR-IOV]]: Single Root I/O Virtualization; a physical NIC exposes virtual functions directly to VMs (relates to [[Hardware-Assisted Virtualization]] ✅).
- [[Physical Function and Virtual Function]]: The full PCIe NIC function and its lightweight VM-assignable slices (PF, VF).
- [[VMQ]]: Virtual Machine Queue; NIC queues per VM to spread receive processing.
- [[RSS]]: Receive Side Scaling; distributes receive processing across CPU cores.
- [[vRSS]]: Virtual RSS inside VMs.
- [[Switch Embedded Teaming]]: Hyper-V NIC teaming integrated into the virtual switch (SET).
- [[VMware vSphere Distributed Switch]]: Centrally managed virtual switch across ESXi hosts (vDS).
- [[Open vSwitch]]: Open-source multilayer virtual switch (OVS).
- [[Linux Bridge]]: Kernel software bridge.
- [[macvlan and ipvlan]]: Linux drivers giving containers or VMs their own MAC or IP on the parent interface.
- [[veth Pair]]: Linux virtual Ethernet cable connecting namespaces.
- [[Network Namespace]]: Linux isolation of the network stack per container.
- [[TAP and TUN Devices]]: Virtual layer 2 (TAP) and layer 3 (TUN) kernel interfaces.
- [[DPDK]]: Data Plane Development Kit; user-space fast packet processing.
- [[eBPF]]: Programmable in-kernel hooks for networking, security and observability.
- [[XDP]]: eXpress Data Path; eBPF packet processing at the driver level.
- [[SmartNIC]]: NIC with onboard processors for offloading networking tasks.
- [[DPU]]: Data Processing Unit; SmartNIC running infrastructure services separately from the host CPU. ⏳
- [[Live Migration]] ✅: Moving running VMs between hosts; requires network continuity (same VLAN or overlay).
- [[Nested Virtualization]] ✅: VMs inside VMs; requires MAC spoofing for nested guest networking.
- [[MAC Address Spoofing Setting]]: Hyper-V vNIC option allowing guests to use other MACs.
- [[HNV]]: Hyper-V Network Virtualization; overlay networking in Windows Server SDN.
- [[NVGRE]]: Network Virtualization using GRE; superseded by VXLAN.
- [[Windows Server SDN]]: Microsoft software-defined networking stack with Network Controller.

### 12.2 Container networking
- [[Containers]] ✅: Lightweight isolated application environments sharing the host kernel.
- [[Container Networking]]: Connecting containers to each other and the outside world.
- [[Docker Networking]]: Docker network drivers: bridge, host, overlay, macvlan, none.
- [[Bridge Network]]: Default Docker network with NAT to the host.
- [[Host Network Mode]]: Container shares the host's network stack.
- [[CNI]]: Container Network Interface; plugin standard for Kubernetes networking.
- [[Kubernetes Networking]]: Every pod gets an IP; flat pod network; services and ingress on top.
- [[Pod Network]]: Network in which Kubernetes pods communicate.
- [[Kubernetes Service]]: Stable virtual IP and DNS name for a set of pods (ClusterIP, NodePort, LoadBalancer).
- [[kube-proxy]]: Implements Kubernetes service routing via iptables, IPVS or nftables.
- [[Ingress Controller]]: Layer 7 entry point routing external HTTP traffic to services.
- [[Gateway API]]: Successor to Kubernetes Ingress with richer routing. ⏳
- [[Network Policy]]: Kubernetes firewall rules between pods.
- [[Calico]]: CNI plugin with BGP routing and network policy.
- [[Cilium]]: eBPF-based CNI with networking, security and observability.
- [[Flannel]]: Simple overlay CNI.
- [[Service Mesh]]: Infrastructure layer handling service-to-service traffic, mTLS and telemetry.
- [[Sidecar Proxy]]: Proxy container alongside each app container (Envoy).
- [[Istio]]: Widely used service mesh; offers a sidecar-less ambient mode. ⏳
- [[Linkerd]]: Lightweight service mesh.
- [[Envoy Proxy]]: High-performance L7 proxy used in meshes and gateways.
- [[East-West Traffic]]: Traffic between services or servers inside a data center.
- [[North-South Traffic]]: Traffic entering or leaving the data center.

### 12.3 Software-defined networking
- [[SDN]]: Software-Defined Networking; separates control plane from data plane with central controllers.
- [[SDN Controller]]: Central software holding the network view and programming devices.
- [[Northbound API]]: Interface between controller and applications.
- [[Southbound API]]: Interface between controller and network devices.
- [[OpenFlow]]: Early southbound protocol programming switch flow tables.
- [[Flow Table]]: Match-action rules in an OpenFlow switch.
- [[P4]]: Language for programming packet-processing data planes.
- [[Intent-Based Networking]]: Admins declare desired outcomes; the system translates and verifies (IBN).
- [[Network Overlay Virtualization]]: Tenant networks as overlays over an IP fabric.
- [[VMware NSX]]: Commercial network virtualization and security platform.
- [[Cisco ACI]]: Application Centric Infrastructure, policy-driven data center SDN.
- [[OpenDaylight]]: Open-source SDN controller project.
- [[ONOS]]: Open Network Operating System for carrier SDN.
- [[White Box Switch]]: Generic switch hardware running third-party network OS.
- [[Network Disaggregation]]: Decoupling hardware and software in network devices.
- [[SONiC]]: Open-source network OS used by hyperscalers.
- [[Network Operating System]]: Operating system of a network device (Cisco IOS XE, Junos, EOS, SONiC).

### 12.4 NFV
- [[NFV]]: Network Functions Virtualization; running network functions as software.
- [[VNF]]: Virtual Network Function running in a VM.
- [[CNF]]: Cloud-native Network Function running in containers.
- [[Virtual Appliance]]: Prebuilt VM image of a firewall, router or load balancer.
- [[uCPE]]: Universal CPE hosting multiple VNFs at a branch.
- [[Service Function Chaining]]: Steering traffic through an ordered list of network functions (SFC).
- [[MANO]]: Management and Orchestration framework for NFV (ETSI).
- [[NFVI]]: NFV Infrastructure: compute, storage and network resources.

### 12.5 Cloud networking
- [[Cloud Networking]]: Networking services provided by public cloud platforms.
- [[VPC]]: Virtual Private Cloud; isolated virtual network in a public cloud (Azure: VNet).
- [[VNet]]: Azure Virtual Network.
- [[Cloud Subnet]]: Address range inside a VPC tied to an availability zone or region.
- [[Security Group]]: Stateful virtual firewall attached to instances or NICs.
- [[Network ACL Cloud]]: Stateless subnet-level filter in cloud networks.
- [[Route Table Cloud]]: Routing rules associated with cloud subnets.
- [[Internet Gateway]]: Gives a VPC Internet connectivity.
- [[NAT Gateway]]: Managed outbound NAT for private cloud subnets.
- [[Elastic IP]]: Static public IP in AWS (Azure: public IP resource).
- [[VPC Peering]]: Direct private connection between two VPCs.
- [[Transit Gateway]]: Hub connecting many VPCs and on-premises networks.
- [[Hub-and-Spoke Cloud Topology]]: Central shared-services network with spoke VNets or VPCs.
- [[Private Endpoint]]: Private IP access to a managed cloud service (PrivateLink).
- [[Service Endpoint]]: Route to a cloud service over the provider backbone.
- [[Direct Connect]]: Dedicated private link to AWS (Azure ExpressRoute, Google Cloud Interconnect).
- [[ExpressRoute]]: Azure private connectivity service.
- [[Cloud VPN]]: Managed IPsec VPN to a cloud network.
- [[Availability Zone]]: Isolated data center group within a region.
- [[Cloud Region]]: Geographic area containing availability zones.
- [[Cloud Load Balancer]]: Managed L4 or L7 load balancer.
- [[Multi-Cloud Networking]]: Connecting and managing networks across cloud providers.
- [[Hybrid Cloud]]: Combining on-premises and public cloud.
- [[Egress Cost]]: Cloud fees for outbound data transfer; a major design factor. ⏳
- [[Shared Responsibility Model]]: Split of security duties between cloud provider and customer.
- [[IaaS PaaS SaaS]]: Cloud service models.
- [[Infrastructure as Code]]: Defining infrastructure, including networks, in code (Terraform, Bicep).

---

## 13. Data Center and Storage Networking

```mermaid
mindmap
  root((Data Center))
    Topologies
      Three-tier
      Spine-leaf Clos
      Fat tree
    Fabric overlays
      VXLAN
      EVPN
      BGP unnumbered
    High performance
      RDMA RoCE
      InfiniBand
      AI fabrics
    Storage networks
      Fibre Channel
      iSCSI
      NVMe-oF
    Availability
      Clustering
      Load balancing
      Disaster recovery
    Facility
      Racks and ToR
      Power and cooling
```

### 13.1 Topologies and design
- [[Data Center]]: Facility housing servers, storage and network equipment.
- [[Three-Tier Network]]: Access, distribution (aggregation) and core layers.
- [[Access Layer]]: Where end devices or servers connect.
- [[Distribution Layer]]: Aggregates access switches and applies policy.
- [[Core Layer]]: High-speed backbone.
- [[Collapsed Core]]: Distribution and core combined in one layer.
- [[Spine-Leaf Architecture]]: Two-tier Clos fabric; every leaf connects to every spine.
- [[Clos Network]]: Multistage non-blocking switching topology.
- [[Fat Tree]]: Clos variant with increasing bandwidth toward the core.
- [[Super Spine]]: Third tier connecting multiple spine-leaf pods.
- [[Leaf Switch]]: Edge switch connecting servers (often top-of-rack).
- [[Spine Switch]]: Core switch interconnecting leaves.
- [[Top of Rack]]: Switch placed in each rack (ToR).
- [[End of Row]]: Switches placed at the end of a row of racks (EoR).
- [[Border Leaf]]: Leaf connecting the fabric to external networks.
- [[Pod Data Center]]: Repeatable building block of racks and switches.
- [[IP Fabric]]: Layer 3 routed data center underlay.
- [[BGP Unnumbered]]: eBGP sessions over IPv6 link-local addresses without per-link IPv4 subnets.
- [[RFC 7938]]: Design for using BGP as the sole data center routing protocol.
- [[Network Fabric]]: Interconnected switches acting as one high-bandwidth system.

### 13.2 Overlays
- [[VXLAN]]: Virtual Extensible LAN; layer 2 over UDP 4789 with 24-bit VNI (16 million segments).
- [[VNI]]: VXLAN Network Identifier.
- [[VTEP]]: VXLAN Tunnel Endpoint encapsulating and decapsulating traffic.
- [[EVPN]]: Ethernet VPN; BGP control plane for MAC and IP learning in overlays.
- [[EVPN Route Types]]: Type 2 (MAC/IP), Type 3 (multicast), Type 5 (IP prefix), among others.
- [[Symmetric IRB]]: EVPN inter-subnet routing where both ingress and egress VTEPs route.
- [[Asymmetric IRB]]: Ingress VTEP routes and bridges; egress only bridges.
- [[Ingress Replication]]: BUM traffic replicated as unicast to each VTEP.
- [[Geneve]]: Generic Network Virtualization Encapsulation; extensible overlay format.
- [[STT]]: Stateless Transport Tunneling; legacy overlay.
- [[OTV]]: Overlay Transport Virtualization (Cisco) for DCI; legacy.
- [[Layer 2 Extension]]: Stretching VLANs between data centers; use with caution.

### 13.3 High-performance and AI networking
- [[RDMA]]: Remote Direct Memory Access with low latency and CPU bypass.
- [[RoCE]]: RDMA over Converged Ethernet (RoCEv2 runs over UDP/IP).
- [[iWARP]]: RDMA over TCP.
- [[InfiniBand]]: High-performance interconnect for HPC and AI clusters.
- [[Lossless Ethernet]]: Ethernet tuned with PFC and ECN to avoid drops for RDMA.
- [[DCB]]: Data Center Bridging: PFC, ETS and DCBX for converged traffic.
- [[ETS]]: Enhanced Transmission Selection, bandwidth allocation per traffic class.
- [[DCQCN]]: Congestion control for RoCEv2.
- [[GPU Cluster Networking]]: Back-end fabrics for AI training (scale-out and scale-up). ⏳
- [[Ultra Ethernet]]: Consortium specification optimizing Ethernet for AI and HPC (UEC 1.0 released 2025). ⏳
- [[NVLink]]: NVIDIA GPU-to-GPU scale-up interconnect.
- [[UALink]]: Open scale-up accelerator interconnect standard. ⏳
- [[Rail-Optimized Topology]]: AI fabric design connecting same-rank GPUs to the same leaf.
- [[Collective Communication]]: All-reduce and similar operations that dominate AI traffic.
- [[Elephant and Mice Flows]]: Few large long-lived flows vs many small short flows.
- [[Packet Spraying]]: Spreading a flow's packets across paths to use all links.

### 13.4 Storage networking
- [[SAN]]: Storage Area Network providing block-level storage access.
- [[Block Storage]]: Raw volumes accessed as disks.
- [[File Storage]]: Shared file systems over NFS or SMB.
- [[Object Storage]]: Data stored as objects via HTTP APIs (S3).
- [[Fibre Channel]]: Lossless, dedicated storage network protocol (8, 16, 32, 64, 128 Gbps).
- [[WWN]]: World Wide Name identifying FC nodes and ports (WWNN, WWPN).
- [[Zoning]]: Restricts which FC devices can see each other.
- [[LUN]]: Logical Unit Number, a block volume presented to a host.
- [[LUN Masking]]: Hides LUNs from unauthorized hosts.
- [[HBA]]: Host Bus Adapter connecting a server to a SAN.
- [[FCoE]]: Fibre Channel over Ethernet; limited adoption.
- [[iSCSI]]: SCSI over TCP/IP (port 3260).
- [[iSCSI Initiator and Target]]: Client and storage endpoints in iSCSI.
- [[IQN]]: iSCSI Qualified Name identifying initiators and targets.
- [[NVMe-oF]]: NVMe over Fabrics (RDMA, TCP, FC) for low-latency flash storage.
- [[NVMe over TCP]]: NVMe-oF over standard TCP/IP networks.
- [[Multipath IO]]: Multiple paths between host and storage for redundancy (MPIO).
- [[Cluster Shared Volumes]] ✅: Shared storage accessible by all nodes of a Windows failover cluster.
- [[Storage Spaces Direct]]: Windows software-defined storage over SMB Direct networks (S2D).
- [[Hyperconverged Infrastructure]]: Compute, storage and networking in one clustered platform (HCI).
- [[Storage Replication]]: Copying data to another site synchronously or asynchronously.

### 13.5 Availability and load balancing
- [[High Availability]]: Design for minimal downtime through redundancy (HA).
- [[Redundancy]]: Duplicate components that take over on failure.
- [[Single Point of Failure]]: Component whose failure stops the whole system (SPOF).
- [[Failover]]: Switching to a standby component.
- [[Active-Active]]: All nodes handle traffic simultaneously.
- [[Active-Passive]]: Standby takes over only on failure.
- [[Failover Clustering]] ✅: Group of servers providing HA for workloads; relies on heartbeat and cluster networks.
- [[Cluster Heartbeat]]: Periodic messages checking node health.
- [[Split-Brain]]: Cluster partitions both believe they are active.
- [[Quorum]]: Majority voting to prevent split-brain.
- [[Load Balancer]]: Distributes traffic across multiple servers.
- [[Layer 4 Load Balancing]]: Decisions based on IP and port.
- [[Layer 7 Load Balancing]]: Decisions based on HTTP content (path, headers).
- [[Load Balancing Algorithms]]: Round robin, least connections, weighted, IP hash.
- [[Health Check]]: Probe verifying a backend is working.
- [[Session Persistence]]: Keeping a client on the same backend (sticky sessions).
- [[SSL Offloading]]: Load balancer terminates TLS to relieve servers.
- [[Global Server Load Balancing]]: DNS-based load balancing across sites (GSLB).
- [[Direct Server Return]]: Responses bypass the load balancer (DSR).
- [[ADC]]: Application Delivery Controller; advanced load balancer.
- [[HAProxy]]: Popular open-source load balancer.
- [[Disaster Recovery]]: Restoring service after a major outage (DR).
- [[RPO and RTO]]: Recovery Point Objective (data loss) and Recovery Time Objective (downtime).
- [[Hyper-V Replica]] ✅: Asynchronous VM replication to another host over the network.
- [[Geo-Redundancy]]: Replicating services across distant locations.

### 13.6 Facility
- [[Colocation]]: Renting rack space in a third-party data center.
- [[Meet-Me Room]]: Room where carriers and customers interconnect.
- [[Cross-Connect]]: Physical cable between two parties in a data center.
- [[Hot Aisle Cold Aisle]]: Rack layout separating hot exhaust and cool intake air.
- [[PUE]]: Power Usage Effectiveness; total facility power ÷ IT power.
- [[UPS]]: Uninterruptible Power Supply.
- [[PDU Power]]: Power Distribution Unit in racks.
- [[Data Center Tiers]]: Uptime Institute Tier I to IV availability classification.
- [[Liquid Cooling]]: Direct-to-chip or immersion cooling, growing with AI loads. ⏳

---

## 14. Quality of Service and Traffic Engineering

```mermaid
mindmap
  root((QoS))
    Models
      Best effort
      IntServ
      DiffServ
    Classification and marking
      DSCP
      CoS 802.1p
      Trust boundary
    Queuing
      FIFO
      Priority LLQ
      CBWFQ
    Rate control
      Policing
      Shaping
    Congestion avoidance
      RED WRED
      ECN
```

- [[QoS]]: Quality of Service; prioritizing traffic to meet latency, jitter and loss requirements.
- [[Best Effort Model]]: No QoS; all packets treated equally.
- [[IntServ]]: Integrated Services; per-flow resource reservation with RSVP.
- [[DiffServ]]: Differentiated Services; per-class treatment based on DSCP markings.
- [[RSVP]]: Resource Reservation Protocol.
- [[Classification]]: Identifying traffic types (by ACL, NBAR, DSCP).
- [[Marking]]: Setting QoS values in headers.
- [[CoS]]: Class of Service; 3-bit 802.1p priority in the VLAN tag (PCP).
- [[IEEE 802.1p]]: Priority field within the 802.1Q tag.
- [[IP Precedence]]: Old 3-bit QoS field replaced by DSCP.
- [[Per-Hop Behavior]]: Forwarding treatment for a DSCP class (PHB).
- [[Expedited Forwarding]]: DSCP EF (46) for low-latency voice.
- [[Assured Forwarding]]: DSCP AF classes with drop precedence (AF11 to AF43).
- [[Class Selector]]: DSCP values compatible with IP Precedence (CS0 to CS7).
- [[Trust Boundary]]: Point where the network starts trusting markings.
- [[NBAR]]: Network-Based Application Recognition (Cisco) for app classification.
- [[Queuing]]: Holding packets in buffers when an interface is busy.
- [[FIFO]]: First In, First Out queuing.
- [[Priority Queuing]]: Strict priority; can starve lower queues.
- [[Weighted Fair Queuing]]: Fair share between flows (WFQ).
- [[CBWFQ]]: Class-Based WFQ with guaranteed bandwidth per class.
- [[LLQ]]: Low Latency Queuing; CBWFQ plus a strict priority queue for voice.
- [[Round Robin Queuing]]: Serving queues in turn (WRR, DRR).
- [[Policing]]: Dropping or re-marking traffic over a rate limit.
- [[Shaping]]: Buffering excess traffic to smooth it to a rate.
- [[Token Bucket]]: Algorithm used for policing and shaping.
- [[Leaky Bucket]]: Algorithm producing a constant output rate.
- [[Committed Burst]]: Burst size allowed in a time interval (Bc).
- [[Tail Drop]]: Dropping arriving packets when a queue is full.
- [[Traffic Engineering]]: Steering traffic to use network capacity efficiently.
- [[Hierarchical QoS]]: Nested policies (e.g. shape per site, prioritize inside) (HQoS).
- [[MOS]]: Mean Opinion Score rating voice quality from 1 to 5.
- [[QoE]]: Quality of Experience as perceived by users.
- [[Rate Limiting]]: Capping the rate of traffic or requests.
- [[Bandwidth Management]]: Allocating and controlling link usage.
- [[Traffic Classes]]: Common classes: voice, video, signaling, critical data, best effort, scavenger.
- [[Scavenger Class]]: Lowest priority class for non-business traffic.
- [[Deterministic Networking]]: Bounded latency and zero congestion loss (DetNet, see TSN).

---

## 15. Network Management, Monitoring and Automation

```mermaid
mindmap
  root((Management and Automation))
    Monitoring
      SNMP
      Syslog
      Flow data
      Telemetry
    Observability
      Metrics logs traces
      Dashboards
      Alerting
    Configuration
      CLI
      NETCONF RESTCONF
      YANG
    Automation
      Ansible
      Python
      CI CD for networks
    Processes
      ITIL
      Change management
      Documentation
```

### 15.1 Monitoring and telemetry
- [[Network Management]]: Administering, operating and maintaining networks.
- [[FCAPS]]: Fault, Configuration, Accounting, Performance, Security management model.
- [[Network Monitoring]]: Continuous observation of device and link health.
- [[SNMP]]: Simple Network Management Protocol (UDP 161, traps 162).
- [[SNMPv1 and SNMPv2c]]: Older versions using cleartext community strings.
- [[Community String]]: SNMPv1/v2c password, sent unencrypted.
- [[MIB]]: Management Information Base defining manageable objects.
- [[OID]]: Object Identifier, a dotted path to a MIB object.
- [[SNMP Trap]]: Unsolicited alert from agent to manager.
- [[SNMP Inform]]: Acknowledged trap.
- [[SNMP Agent and Manager]]: Device-side software and central monitoring system.
- [[Polling Monitoring]]: Regularly querying devices for values.
- [[Streaming Telemetry]]: Devices push structured data continuously (gNMI, model-driven telemetry).
- [[gNMI]]: gRPC Network Management Interface for telemetry and configuration.
- [[NetFlow]]: Cisco flow export summarizing who talked to whom.
- [[IPFIX]]: IETF standard based on NetFlow v9.
- [[sFlow]]: Sampled flow and counter export.
- [[Flow Collector]]: System storing and analyzing flow records.
- [[Packet Broker]]: Aggregates, filters and distributes mirrored traffic to tools (NPB).
- [[Network TAP]]: Hardware device copying traffic passively from a link.
- [[Baseline]]: Normal performance profile used to detect anomalies.
- [[Threshold Alert]]: Notification when a metric crosses a limit.
- [[Uptime Monitoring]]: Checking reachability of hosts and services.
- [[Synthetic Monitoring]]: Simulated transactions measuring performance.
- [[Real User Monitoring]]: Measuring actual user experience (RUM).
- [[Observability]]: Understanding system state from metrics, logs and traces.
- [[Network Observability]]: Combining telemetry, flows and path data for deep insight.
- [[Log Management]]: Collecting, storing and searching logs.
- [[Syslog Severity Levels]]: 0 Emergency to 7 Debug.
- [[NMS]]: Network Management System.
- [[Zabbix]]: Open-source monitoring platform.
- [[PRTG]]: Commercial monitoring tool.
- [[Nagios and Icinga]]: Classic open-source monitoring systems.
- [[LibreNMS]]: Open-source SNMP-based NMS.
- [[Prometheus]]: Metrics database and monitoring system.
- [[Grafana]]: Dashboard and visualization platform.
- [[ELK Stack]]: Elasticsearch, Logstash and Kibana for log analysis.
- [[Network Map]]: Visual diagram of network topology.
- [[AIOps]]: AI-assisted operations for anomaly detection and root cause analysis. ⏳

### 15.2 Configuration and programmability
- [[CLI]]: Command-Line Interface of network devices.
- [[Running Config and Startup Config]]: Active configuration in RAM vs saved configuration.
- [[Configuration Management]]: Tracking and controlling device configurations.
- [[Configuration Backup]]: Regular copies of device configs (RANCID, Oxidized).
- [[Configuration Drift]]: Deviation of actual configuration from the intended state.
- [[Golden Config]]: Approved standard configuration.
- [[Firmware Upgrade]]: Updating device operating systems.
- [[NETCONF]]: XML-based protocol for configuration over SSH (port 830).
- [[RESTCONF]]: REST-style HTTP interface to YANG data.
- [[YANG]]: Data modeling language for network configuration and state.
- [[OpenConfig]]: Vendor-neutral YANG models from operators.
- [[Candidate Configuration]]: Staged changes committed atomically.
- [[Commit and Rollback]]: Applying or reverting configuration transactions.
- [[Network Automation]]: Using software to configure, test and operate networks.
- [[NetDevOps]]: DevOps practices applied to networks.
- [[Network as Code]]: Network configuration stored and reviewed like source code.
- [[Source of Truth]]: Authoritative database of intended network state (NetBox, Nautobot).
- [[NetBox]]: Open-source IPAM and DCIM source of truth.
- [[Ansible]]: Agentless automation tool widely used for network devices.
- [[Terraform]]: Infrastructure as Code tool for cloud and network resources.
- [[Python for Networking]]: Common scripting language with libraries like Netmiko, NAPALM, Nornir, Scapy.
- [[Netmiko]]: Python library for SSH to network devices.
- [[NAPALM]]: Multi-vendor Python abstraction for configuration and state.
- [[Nornir]]: Python automation framework.
- [[Jinja2 Templates]]: Template engine for generating configurations.
- [[CI CD Pipeline]]: Automated testing and deployment of changes.
- [[Network Testing]]: Pre- and post-change validation (Batfish, pyATS).
- [[Digital Twin Network]]: Simulated replica of the network for testing.
- [[GitOps]]: Managing infrastructure through Git workflows.
- [[Idempotency]]: Running the same automation repeatedly gives the same result.
- [[Declarative vs Imperative]]: Describing desired state vs listing steps.
- [[Controller-Based Management]]: Central controller manages devices (Cisco Catalyst Center, Meraki, Mist).
- [[Network Simulators]]: Packet Tracer, GNS3, EVE-NG, Containerlab for labs.

### 15.3 Processes and documentation
- [[ITIL]]: Framework for IT service management.
- [[Change Management]]: Controlled process for implementing changes.
- [[Maintenance Window]]: Planned time for disruptive changes.
- [[Incident Management]]: Restoring normal service quickly.
- [[Problem Management]]: Finding root causes of recurring incidents.
- [[Root Cause Analysis]]: Determining the underlying cause of a failure (RCA).
- [[Post-Mortem]]: Blameless review after an incident.
- [[Network Documentation]]: Diagrams, IP plans, configs and procedures.
- [[Physical Network Diagram]]: Shows devices, cables and ports.
- [[Logical Network Diagram]]: Shows subnets, VLANs and routing.
- [[Asset Management]]: Inventory of network hardware and software.
- [[DCIM]]: Data Center Infrastructure Management.
- [[Capacity Planning]]: Forecasting future bandwidth and resource needs.
- [[Lifecycle Management]]: Planning hardware and software from purchase to end of life.
- [[EoL and EoS]]: End of Life and End of Support dates for products. ⏳
- [[Runbook]]: Step-by-step operational procedures.

---

## 16. Troubleshooting Tools and Commands

```mermaid
mindmap
  root((Troubleshooting))
    Methodology
      Top-down
      Bottom-up
      Divide and conquer
    Connectivity
      ping
      traceroute
      mtr
    Configuration
      ipconfig ip
      arp
      route
    DNS
      nslookup
      dig
    Sockets and ports
      netstat ss
      nmap
      telnet nc
    Capture and analysis
      Wireshark
      tcpdump
    Performance
      iperf
      speed test
    Physical
      Cable tester
      OTDR
```

### 16.1 Methodology
- [[Troubleshooting Methodology]]: Identify the problem, theorize, test, plan, implement, verify, document (CompTIA model).
- [[Top-Down Approach]]: Start at the application layer and move down.
- [[Bottom-Up Approach]]: Start at the physical layer and move up.
- [[Divide and Conquer]]: Start in the middle layer and narrow down.
- [[Follow the Path]]: Trace traffic hop by hop.
- [[Half-Split Method]]: Repeatedly halve the suspected area.
- [[Swap Components]]: Replace parts to isolate faults.
- [[Common Network Problems]]: Duplex mismatch, wrong VLAN, IP conflict, DNS failure, MTU issues, loops, bad cables.
- [[IP Address Conflict]]: Two devices using the same IP.
- [[Asymmetric Path Issues]]: Stateful devices dropping return traffic seen on another path.

### 16.2 Command-line tools
- [[ping]]: Tests reachability and RTT using ICMP echo.
- [[traceroute]]: Shows the path to a destination using increasing TTL (Windows: tracert).
- [[tracert]]: Windows traceroute using ICMP.
- [[pathping]]: Windows tool combining ping and traceroute statistics.
- [[mtr]]: Continuous traceroute with per-hop loss and latency.
- [[ipconfig]]: Windows command showing and renewing IP configuration.
- [[ifconfig]]: Legacy Unix interface configuration tool.
- [[ip Command]]: Modern Linux iproute2 tool (ip addr, ip route, ip link, ip neigh).
- [[arp Command]]: Shows and edits the ARP cache.
- [[route Command]]: Shows and edits the routing table.
- [[netstat]]: Lists connections, listening ports and statistics.
- [[ss]]: Faster Linux replacement for netstat.
- [[nslookup]]: Queries DNS servers.
- [[dig]]: Flexible DNS query tool.
- [[host Command]]: Simple DNS lookup tool.
- [[Resolve-DnsName]]: PowerShell DNS query cmdlet.
- [[Test-NetConnection]]: PowerShell tool for ping, port tests and traceroute.
- [[curl]]: Command-line tool for HTTP and many other protocols.
- [[wget]]: Command-line downloader.
- [[netcat]]: Swiss-army tool for TCP and UDP connections (nc).
- [[telnet Client Test]]: Using telnet to test if a TCP port is open.
- [[nmap]]: Network scanner for hosts, ports, services and OS detection.
- [[hping3]]: Crafts custom TCP/IP packets for testing.
- [[Scapy]]: Python library for packet crafting and analysis.
- [[ethtool]]: Linux tool for NIC settings, speed, duplex and statistics.
- [[nmcli]]: NetworkManager command-line client.
- [[netsh]]: Windows network shell configuration tool.
- [[Get-NetAdapter]]: PowerShell cmdlet family for NIC information.
- [[whois Command]]: Queries registration data for domains and IP blocks.
- [[openssl s_client]]: Tests TLS connections and shows certificates.
- [[show Commands]]: Device CLI verification commands (show ip route, show interfaces, show mac address-table).
- [[debug Commands]]: Real-time device diagnostics; use carefully in production.

### 16.3 Capture and analysis
- [[Packet Capture]]: Recording network traffic for analysis (PCAP).
- [[PCAP]]: Packet capture file format (pcap, pcapng).
- [[Wireshark]]: Graphical packet analyzer.
- [[tcpdump]]: Command-line packet capture for Unix and Linux.
- [[tshark]]: Command-line version of Wireshark.
- [[Display Filter]]: Wireshark filter for viewing captured traffic (e.g. tcp.port == 443).
- [[Capture Filter]]: BPF filter applied during capture (e.g. host 10.0.0.1).
- [[BPF]]: Berkeley Packet Filter syntax and engine.
- [[Promiscuous Mode]]: NIC accepts all frames, not just those addressed to it.
- [[Monitor Mode]]: Wi-Fi card captures all 802.11 frames.
- [[Protocol Analyzer]]: Tool that decodes protocols in captured traffic.
- [[pktmon]]: Built-in Windows packet monitor.

### 16.4 Performance testing
- [[iperf3]]: Measures maximum TCP and UDP throughput between two hosts.
- [[Speed Test]]: Measures Internet bandwidth and latency.
- [[Bandwidth Test]]: Measuring achievable throughput on a link.
- [[Latency Test]]: Measuring delay over time.
- [[Load Testing]]: Generating traffic to test capacity.
- [[RFC 2544]]: Benchmarking methodology for network devices.
- [[Y.1564]]: Ethernet service activation test methodology.
- [[TWAMP]]: Two-Way Active Measurement Protocol.
- [[IP SLA]]: Cisco feature generating synthetic probes.

### 16.5 Physical-layer tools
- [[Cable Tester]]: Verifies wiring continuity and pinout.
- [[Cable Certifier]]: Certifies cables against category standards (e.g. Fluke DSX).
- [[Toner and Probe]]: Locates cables by tracing a tone.
- [[TDR]]: Time-Domain Reflectometer; finds breaks in copper cables.
- [[OTDR]]: Optical TDR; locates faults and losses in fiber.
- [[Optical Power Meter]]: Measures light levels on fiber.
- [[Visual Fault Locator]]: Red laser revealing fiber breaks.
- [[Fiber Inspection Scope]]: Checks connector end faces for dirt and damage.
- [[Loopback Plug]]: Connector that sends signals back for port testing.
- [[Multimeter]]: Measures voltage, current and resistance.
- [[Wi-Fi Analyzer]]: Tool showing SSIDs, channels and signal strength.
- [[Crimper]]: Tool attaching RJ45 connectors to cables.
- [[Punch Down Tool]]: Inserts wires into punch down blocks and jacks.
- [[Cable Stripper]]: Removes cable jacket.

---

## 17. Network Hardware and Devices

```mermaid
mindmap
  root((Hardware))
    Infrastructure
      Router
      Switch
      Access point
      Firewall
    Edge and access
      Modem
      ONT
      Gateway
    Server side
      NIC
      SmartNIC
      Load balancer
    Components
      ASIC
      TCAM
      Transceivers
      Buffers
    Facility
      Rack
      Patch panel
      UPS
```

### 17.1 Network devices
- [[Network Device]]: Hardware that forwards, filters or manages network traffic.
- [[Router]]: Connects networks and forwards packets by IP (see section 6).
- [[Network Switch]]: Forwards frames within a LAN (see section 4).
- [[Access Point]]: Provides Wi-Fi access (see section 9).
- [[Firewall]]: Filters traffic between security zones (see section 11).
- [[Network Gateway]]: Device translating between different protocols or networks.
- [[Home Gateway]]: Consumer device combining modem, router, switch, Wi-Fi and often telephony.
- [[Edge Router]]: Router at the boundary between a network and the outside.
- [[Core Router]]: High-capacity router in a backbone.
- [[Border Router]]: Router running eBGP with external networks.
- [[Branch Router]]: Router at a remote office.
- [[Customer Edge Router]]: Customer router connecting to a provider.
- [[BNG]]: Broadband Network Gateway terminating subscriber sessions (formerly BRAS).
- [[Proxy Server]]: Intermediary for client requests (see section 8).
- [[Load Balancer Appliance]]: Hardware or virtual device distributing traffic.
- [[WAN Optimizer]]: Appliance accelerating WAN traffic.
- [[VPN Gateway]]: Device terminating VPN tunnels.
- [[Wireless LAN Controller]]: Appliance or VM managing APs (see section 9).
- [[Range Extender]]: Consumer Wi-Fi repeater.
- [[Powerline Adapter]]: Extends networks over electrical wiring.
- [[KVM Switch]]: Shares keyboard, video and mouse between servers (not the hypervisor [[KVM]]).
- [[Print Server]]: Device sharing printers over the network.
- [[Terminal Server]]: Device providing console access to many devices.
- [[IP Camera]]: Network-connected surveillance camera, often PoE-powered.
- [[VoIP Phone]]: Telephone using IP networks.
- [[IoT Gateway]]: Connects IoT devices and protocols to IP networks.

### 17.2 Interfaces and components
- [[NIC]]: Network Interface Card.
- [[Onboard NIC]]: Network controller integrated on the motherboard (LOM).
- [[USB Network Adapter]]: External Ethernet or Wi-Fi adapter.
- [[Wireless NIC]]: Wi-Fi adapter.
- [[Port Density]]: Number of ports per rack unit.
- [[ASIC]]: Application-Specific Integrated Circuit for wire-speed forwarding.
- [[Merchant Silicon]]: Third-party switching chips (Broadcom Tomahawk and Jericho, NVIDIA Spectrum, etc.). ⏳
- [[Custom Silicon]]: Vendor-designed chips (e.g. Cisco Silicon One).
- [[NPU]]: Network Processing Unit; programmable packet processor.
- [[FPGA]]: Field-Programmable Gate Array used for custom packet processing.
- [[Packet Buffer]]: Memory holding packets during congestion.
- [[Shallow vs Deep Buffers]]: Small buffers reduce latency; large buffers absorb bursts.
- [[Line Card]]: Interface module in a chassis device.
- [[Supervisor Engine]]: Control-plane module in a chassis switch.
- [[Route Processor]]: CPU module running routing protocols.
- [[Redundant Power Supply]]: Second power supply for availability.
- [[Hot Swap]]: Replacing components while the device runs.
- [[Fan Tray]]: Replaceable cooling module.
- [[Airflow Direction]]: Front-to-back or back-to-front cooling; must match the rack design.
- [[Management Port]]: Dedicated out-of-band Ethernet port.
- [[USB Console]]: USB-based console access on modern devices.
- [[Breakout Cable]]: Splits one high-speed port into several lower-speed ports (e.g. 100G into 4 × 25G).
- [[Port Speed Licensing]]: Some vendors license port speeds or features. ⏳

### 17.3 Major vendors and platforms
- [[Cisco]]: Largest enterprise networking vendor (IOS XE, NX-OS, IOS XR, Meraki).
- [[Juniper Networks]]: Routing and switching vendor (Junos, Mist); acquired by HPE in 2025. ⏳
- [[Arista Networks]]: Data center and cloud switching (EOS).
- [[HPE Aruba Networking]]: Enterprise wireless and switching.
- [[Fortinet]]: Security appliances (FortiGate) and secure networking.
- [[Palo Alto Networks]]: Next-generation firewalls and SASE.
- [[Huawei]]: Large telecom and enterprise network vendor.
- [[Nokia Networks]]: Carrier routing, optical and mobile equipment.
- [[Ericsson]]: Mobile network equipment.
- [[Ubiquiti]]: SMB and prosumer networking (UniFi).
- [[MikroTik]]: Affordable routers and switches (RouterOS).
- [[Extreme Networks]]: Enterprise switching and wireless.
- [[NVIDIA Networking]]: Ethernet and InfiniBand for AI (formerly Mellanox).
- [[Broadcom]]: Dominant merchant switching silicon.
- [[Ciena]]: Optical networking equipment.
- [[pfSense and OPNsense]]: Open-source firewall distributions.
- [[OpenWrt]]: Open-source router firmware.
- [[VyOS]]: Open-source router OS.

---

## 18. Internet Infrastructure and Governance

```mermaid
mindmap
  root((Internet Infrastructure))
    Structure
      Autonomous systems
      Tier 1 2 3 ISPs
      Backbone
    Interconnection
      IXP
      Peering
      Transit
    Address governance
      IANA
      RIRs
      ICANN
    Content
      CDN
      Edge caching
      Anycast
    History
      ARPANET
      World Wide Web
```

- [[Internet Architecture]]: Network of networks connected by BGP and IXPs.
- [[Internet Backbone]]: High-capacity links between major networks.
- [[Tier 2 Network]]: Network that peers with some and buys transit from others.
- [[Tier 3 Network]]: Network that only buys transit, typically local ISPs.
- [[IXP]]: Internet Exchange Point where networks interconnect (e.g. DE-CIX, AMS-IX, LINX).
- [[Private Network Interconnect]]: Direct dedicated link between two networks (PNI).
- [[Settlement-Free Peering]]: Peering with no money exchanged.
- [[Paid Peering]]: Peering with payment, often to access eyeball networks.
- [[Eyeball Network]]: Network serving end users (access ISPs).
- [[Content Network]]: Network hosting content (e.g. large platforms).
- [[PeeringDB]]: Database of networks, IXPs and peering policies.
- [[Hyperscaler]]: Very large cloud provider with private global backbones.
- [[CDN Architecture]]: Edge servers cache content close to users; origin servers hold the master copy.
- [[Edge Server]]: CDN server near the end user.
- [[Origin Server]]: Authoritative source of content behind a CDN.
- [[Cache Hit Ratio]]: Share of requests answered from cache.
- [[Anycast DNS]]: DNS servers sharing one address across many locations.
- [[IANA]]: Internet Assigned Numbers Authority; manages root zone, IP and protocol number registries.
- [[ICANN]]: Coordinates domain names and the IANA functions.
- [[RIR]]: Regional Internet Registry allocating IPs and ASNs.
- [[ARIN RIPE NCC APNIC LACNIC AFRINIC]]: The five RIRs (North America, Europe/Middle East/Central Asia, Asia-Pacific, Latin America, Africa).
- [[LIR]]: Local Internet Registry, usually an ISP receiving space from an RIR.
- [[Provider-Aggregatable Address Space]]: Addresses belonging to an ISP (PA).
- [[Provider-Independent Address Space]]: Addresses owned by the organization, portable between ISPs (PI).
- [[IGF]]: Internet Governance Forum.
- [[Internet Governance]]: Policies and organizations shaping the Internet.
- [[ARPANET]]: US research network from 1969, ancestor of the Internet.
- [[NSFNET]]: 1980s US academic backbone succeeding ARPANET.
- [[World Wide Web]]: Hypertext system on top of the Internet (1989 to 1991, Tim Berners-Lee).
- [[Internet History]]: Key milestones: ARPANET 1969, TCP/IP switchover 1983, DNS 1983 to 1987, WWW 1991, commercial Internet mid-1990s.
- [[Internet Measurement]]: Studying Internet performance and topology (RIPE Atlas, CAIDA).
- [[Internet Outage]]: Large-scale loss of connectivity from cable cuts, BGP errors or shutdowns.
- [[Internet Shutdown]]: Government-ordered disconnection of networks.
- [[Censorship and Filtering]]: Blocking of content at network level (DNS, IP, SNI, DPI).
- [[Tor]]: Onion routing network for anonymous communication.
- [[Onion Routing]]: Layered encryption through multiple relays.
- [[Digital Divide]]: Unequal access to Internet connectivity.

---

## 19. Industrial, IoT and Specialized Networks

```mermaid
mindmap
  root((Specialized Networks))
    Industrial
      Fieldbus
      Industrial Ethernet
      TSN
      OT security
    IoT
      MQTT CoAP
      LPWAN
      Edge gateways
    Vehicles
      CAN bus
      Automotive Ethernet
    Building
      BACnet
      KNX
    Other
      SCADA
      HPC interconnects
      Space networks
```

### 19.1 Industrial and OT networking
- [[OT Network]]: Operational Technology network controlling physical processes.
- [[IT OT Convergence]]: Merging office IT and industrial OT networks.
- [[ICS]]: Industrial Control System.
- [[SCADA]]: Supervisory Control and Data Acquisition for distributed infrastructure.
- [[PLC]]: Programmable Logic Controller.
- [[HMI]]: Human-Machine Interface for operators.
- [[Purdue Model]]: Reference model dividing ICS networks into levels 0 to 5.
- [[IEC 62443]]: Security standard series for industrial automation.
- [[Fieldbus]]: Industrial digital network for sensors and actuators.
- [[Modbus]]: Simple serial and TCP industrial protocol (Modbus TCP port 502).
- [[PROFIBUS]]: Siemens-origin fieldbus.
- [[PROFINET]]: Industrial Ethernet protocol from PROFIBUS and PROFINET International.
- [[EtherNet IP]]: Industrial Ethernet using CIP (EtherNet/IP), common with Rockwell.
- [[EtherCAT]]: High-speed industrial Ethernet with on-the-fly processing.
- [[OPC UA]]: Platform-independent industrial interoperability and data exchange standard.
- [[DNP3]]: Distributed Network Protocol for utilities.
- [[IEC 61850]]: Communication standard for electrical substations.
- [[HART Protocol]]: Hybrid analog and digital field instrument protocol.
- [[IO-Link]]: Point-to-point sensor and actuator communication.
- [[TSN]]: Time-Sensitive Networking; IEEE 802.1 standards for deterministic Ethernet.
- [[Industrial Switch]]: Hardened switch for harsh environments (DIN rail, wide temperature).
- [[Ring Redundancy Protocols]]: Fast ring recovery protocols (MRP, ERPS G.8032, DLR).
- [[Data Diode]]: Hardware enforcing one-way data flow between networks.

### 19.2 IoT
- [[IoT]]: Internet of Things; networked sensors, actuators and devices.
- [[IIoT]]: Industrial IoT.
- [[IoT Protocols]]: MQTT, CoAP, AMQP, LwM2M, Zigbee, Thread, LoRaWAN, NB-IoT.
- [[LwM2M]]: Lightweight M2M device management protocol.
- [[M2M]]: Machine-to-Machine communication.
- [[Constrained Device]]: Device with limited power, memory and CPU.
- [[Device Provisioning]]: Securely onboarding devices onto a network or cloud.
- [[IoT Security]]: Challenges such as default passwords, missing updates and weak crypto.
- [[Digital Twin]]: Virtual model synchronized with a physical object.
- [[Smart Home Networking]]: Home automation with Wi-Fi, Thread, Zigbee and Matter.

### 19.3 Vehicle, building and other buses
- [[CAN Bus]]: Controller Area Network for vehicles and machines (not Campus Area Network).
- [[CAN FD and CAN XL]]: Faster successors of classic CAN.
- [[LIN Bus]]: Low-cost vehicle sub-bus.
- [[FlexRay]]: Deterministic automotive bus.
- [[MOST Bus]]: Media Oriented Systems Transport for in-car multimedia.
- [[BACnet]]: Building automation and control protocol.
- [[KNX]]: Building automation standard common in Europe.
- [[DALI]]: Digital Addressable Lighting Interface.
- [[RS-232]]: Classic serial interface used for consoles.
- [[RS-485]]: Multidrop serial bus used in industry.
- [[USB Networking]]: Network adapters and device-to-device links over USB.
- [[Thunderbolt Networking]]: High-speed IP over Thunderbolt cables.
- [[Avionics Networks]]: AFDX (ARINC 664) and other aircraft networks.
- [[Delay-Tolerant Networking]]: Store-and-forward networking for space and intermittent links (DTN, Bundle Protocol).
- [[Interplanetary Internet]]: DTN applied to deep space communication.

---

## 20. Voice, Video and Real-Time Communication

```mermaid
mindmap
  root((Real-Time Communication))
    VoIP
      SIP
      RTP RTCP
      Codecs
    Telephony
      PBX
      SIP trunk
      PSTN
    Video
      Conferencing
      Streaming
      Multicast IPTV
    Web real time
      WebRTC
      STUN TURN ICE
    Quality
      Jitter buffer
      MOS
      QoS
```

- [[VoIP]]: Voice over IP; telephony carried over packet networks.
- [[SIP]]: Session Initiation Protocol for setting up calls (5060, TLS 5061).
- [[SIP Trunk]]: Provider connection carrying SIP calls to the PSTN.
- [[SBC]]: Session Border Controller securing and normalizing VoIP at network edges.
- [[H.323]]: Older ITU suite for multimedia communication.
- [[MGCP]]: Media Gateway Control Protocol.
- [[RTCP]]: RTP Control Protocol reporting quality statistics.
- [[SRTP]]: Secure RTP with encryption.
- [[Codec]]: Algorithm encoding and compressing audio or video.
- [[G.711]]: Uncompressed 64 kbps voice codec.
- [[G.729]]: Compressed 8 kbps voice codec.
- [[Opus]]: Versatile open audio codec used in WebRTC.
- [[H.264]]: Widely used video codec (AVC).
- [[H.265]]: High Efficiency Video Coding (HEVC).
- [[AV1]]: Royalty-free video codec from the Alliance for Open Media.
- [[Jitter Buffer]]: Buffer smoothing packet arrival variation.
- [[Packetization Interval]]: Audio duration per packet, typically 20 ms.
- [[Echo Cancellation]]: Removing echo in voice calls.
- [[PBX]]: Private Branch Exchange, the company phone system.
- [[IP PBX]]: PBX operating over IP (e.g. Asterisk, 3CX).
- [[PSTN]]: Public Switched Telephone Network; many countries are retiring copper PSTN. ⏳
- [[POTS]]: Plain Old Telephone Service.
- [[SS7]]: Signaling System No. 7 for legacy telephony; known security weaknesses.
- [[Unified Communications]]: Integrated voice, video, chat and presence (UC).
- [[UCaaS]]: Unified Communications as a Service.
- [[Contact Center]]: Customer service platforms with call routing (ACD, IVR).
- [[E911]]: Enhanced emergency calling with location information.
- [[WebRTC]]: Browser-based real-time audio, video and data.
- [[STUN]]: Session Traversal Utilities for NAT; discovers a client's public address.
- [[TURN]]: Traversal Using Relays around NAT; relays media when direct paths fail.
- [[ICE]]: Interactive Connectivity Establishment; finds the best path using STUN and TURN.
- [[SFU]]: Selective Forwarding Unit; video conferencing server forwarding streams.
- [[MCU Conferencing]]: Multipoint Control Unit mixing streams centrally.
- [[Video Streaming]]: Delivering video over networks.
- [[Adaptive Bitrate Streaming]]: Switching quality based on bandwidth (HLS, MPEG-DASH).
- [[HLS]]: HTTP Live Streaming (Apple).
- [[MPEG-DASH]]: Dynamic Adaptive Streaming over HTTP.
- [[RTSP]]: Real Time Streaming Protocol, common for IP cameras.
- [[RTMP]]: Real-Time Messaging Protocol, used for stream ingest.
- [[SRT Protocol]]: Secure Reliable Transport for live video contribution.
- [[IPTV]]: Television delivered over IP networks, often multicast.
- [[Low-Latency Streaming]]: Techniques such as LL-HLS and WebRTC for near real-time delivery.
- [[Media over QUIC]]: IETF work on live media delivery over QUIC (MoQ). ⏳

---

## 21. Design, Architecture and Operations

```mermaid
mindmap
  root((Network Design))
    Methodology
      Requirements
      Top-down design
      PPDIOO
    Campus
      Hierarchical model
      Access distribution core
    Principles
      Redundancy
      Scalability
      Modularity
      Security by design
    Sizing
      Capacity planning
      Oversubscription
    Documentation
      Diagrams
      IP plan
```

- [[Network Design]]: Planning a network to meet business and technical requirements.
- [[Network Architecture]]: Overall structure and principles of a network.
- [[Hierarchical Network Design]]: Core, distribution and access layers for scalability.
- [[Campus Network]]: Enterprise LAN across buildings.
- [[Modular Network Design]]: Building blocks such as campus, data center, WAN edge, Internet edge.
- [[Top-Down Network Design]]: Start with business goals, then design layers downward.
- [[PPDIOO]]: Prepare, Plan, Design, Implement, Operate, Optimize lifecycle (Cisco).
- [[Requirements Analysis]]: Gathering users, applications, traffic and constraints.
- [[Scalability]]: Ability to grow without redesign.
- [[Resiliency]]: Ability to recover quickly from failures.
- [[Fault Tolerance]]: Continuing operation despite failures.
- [[Graceful Degradation]]: Reduced function rather than total failure.
- [[Simplicity Principle]]: Simpler designs fail less and are easier to operate.
- [[Network Convergence Design]]: Running voice, video and data on one network.
- [[Internet Edge]]: Network block connecting the organization to ISPs.
- [[WAN Edge]]: Block connecting branches and data centers.
- [[Enterprise Edge]]: All external connectivity modules combined.
- [[SD-Access]]: Fabric-based campus design with segmentation (Cisco).
- [[Campus Fabric]]: EVPN-VXLAN or LISP-based campus overlays.
- [[LISP]]: Locator/ID Separation Protocol separating identity and location.
- [[Traffic Flow Analysis]]: Understanding who talks to whom and how much.
- [[Bandwidth Planning]]: Sizing links for peak and growth.
- [[Oversubscription Ratio]]: Ratio of downstream to upstream capacity (e.g. 3:1 at access).
- [[Naming Convention Network]]: Consistent hostnames and labels for devices and ports.
- [[Network Baseline Design]]: Documented normal state used for later comparison.
- [[Green Networking]]: Reducing energy use in networks.
- [[Network Engineer]]: Role designing and building networks.
- [[Network Administrator]]: Role operating and maintaining networks.
- [[NOC]]: Network Operations Center monitoring networks around the clock.
- [[Network Certifications]]: CompTIA Network+, Cisco CCNA, CCNP, CCIE, Juniper JNCIA, and others. ⏳

---

## 22. Standards Bodies and Organizations

- [[IEEE]]: Institute of Electrical and Electronics Engineers; LAN and wireless standards (802).
- [[IEEE 802]]: LAN/MAN standards committee (802.1 bridging, 802.3 Ethernet, 802.11 Wi-Fi, 802.15 WPAN).
- [[IETF]]: Internet Engineering Task Force; develops Internet protocols as RFCs.
- [[RFC]]: Request for Comments; documents defining Internet standards and practices.
- [[BCP]]: Best Current Practice RFC series (e.g. BCP 38 for ingress filtering).
- [[Internet Draft]]: Work-in-progress IETF document.
- [[IAB]]: Internet Architecture Board.
- [[IRTF]]: Internet Research Task Force.
- [[ISOC]]: Internet Society, supporting IETF and Internet development.
- [[ISO]]: International Organization for Standardization (OSI model).
- [[ITU]]: International Telecommunication Union, UN agency for telecom standards.
- [[ITU-T]]: ITU telecommunication standardization sector (G.-series, H.-series, X.-series).
- [[ITU-R]]: ITU radiocommunication sector (spectrum, IMT-2020 for 5G).
- [[3GPP]]: Partnership developing mobile standards (LTE, 5G) in numbered releases. ⏳
- [[ETSI]]: European Telecommunications Standards Institute.
- [[TIA]]: Telecommunications Industry Association; cabling standards (TIA-568).
- [[ANSI]]: American National Standards Institute.
- [[W3C]]: World Wide Web Consortium; web standards.
- [[WHATWG]]: Group maintaining HTML and Fetch living standards.
- [[Wi-Fi Alliance]]: Certifies Wi-Fi products and names generations (see section 9).
- [[Bluetooth SIG]]: Special Interest Group managing Bluetooth.
- [[MEF]]: Forum defining Carrier Ethernet and network automation standards.
- [[ONF]]: Open Networking Foundation (SDN, OpenFlow).
- [[Linux Foundation Networking]]: Umbrella for open networking projects. ⏳
- [[OCP]]: Open Compute Project; open hardware designs including switches.
- [[NIST]]: US National Institute of Standards and Technology (security standards, PQC).
- [[FCC]]: US regulator for communications and spectrum.
- [[BNetzA]]: German Federal Network Agency regulating telecoms.
- [[BEREC]]: Body of European Regulators for Electronic Communications.
- [[CA Browser Forum]]: Sets rules for publicly trusted TLS certificates.
- [[UEC]]: Ultra Ethernet Consortium.

---

## 23. Emerging and Future Topics

All entries in this section are ⏳ time-sensitive (state as of December 2026).

```mermaid
mindmap
  root((Emerging))
    AI and networks
      Networks for AI
      AI for networks
    Next-gen wireless
      Wi-Fi 8
      6G
      Satellite to phone
    Security
      Post-quantum crypto
      SASE and Zero Trust
    Speed
      1.6T Ethernet
      Co-packaged optics
    Architecture
      IPv6-only
      Programmable data planes
    Research
      Quantum networking
      Semantic communication
```

- [[AI Networking]]: Back-end fabrics for GPU clusters with extreme bandwidth and low tail latency.
- [[AI for Network Operations]]: Using machine learning and LLM agents for troubleshooting and configuration.
- [[Agentic Network Operations]]: AI agents that act on network tasks under human oversight.
- [[Self-Driving Network]]: Vision of autonomous, closed-loop network operations.
- [[Intent-Based Networking Evolution]]: Combining intent with AI assurance.
- [[Quantum Networking]]: Networks distributing entanglement and quantum states.
- [[Quantum Internet]]: Long-term goal of interconnected quantum networks.
- [[Post-Quantum Migration]]: Moving TLS, VPN and PKI to quantum-safe algorithms.
- [[Hybrid Key Exchange]]: Combining classical and post-quantum key exchange (e.g. X25519MLKEM768 in TLS).
- [[Semantic Communication]]: 6G research on transmitting meaning instead of bits.
- [[Integrated Sensing and Communication]]: 6G concept using radio signals for both data and sensing (ISAC).
- [[Reconfigurable Intelligent Surface]]: Programmable surfaces that reflect radio waves (RIS).
- [[Terahertz Communication]]: Very high frequency bands researched for 6G.
- [[Linear Pluggable Optics]]: Optics without DSP to save power (LPO).
- [[Hollow-Core Fiber]]: Fiber guiding light through air for lower latency.
- [[Space-Based Networking]]: Satellite constellations as Internet backbones with laser inter-satellite links.
- [[In-Network Computing]]: Running computations inside switches (P4, SmartNICs).
- [[Network Digital Twin]]: Full simulation copy of production networks.
- [[Sustainable Networking]]: Energy-efficient equipment and protocols.
- [[Passkeys]]: Phishing-resistant FIDO2 credentials replacing passwords.
- [[IPv6 Adoption]]: Global IPv6 share of traffic is around half according to Google statistics, varying strongly by country.

---

## 24. Quick Reference Tables

### 24.1 Common ports

| Port | Protocol | Transport | Note |
|---|---|---|---|
| 20, 21 | [[FTP]] | TCP | Data, control |
| 22 | [[SSH]], [[SFTP]], [[SCP]] | TCP | Secure remote access |
| 23 | [[Telnet]] | TCP | Unencrypted, avoid |
| 25 | [[SMTP]] | TCP | Server-to-server mail |
| 53 | [[DNS]] | UDP and TCP | Name resolution |
| 67, 68 | [[DHCP]] | UDP | Server, client |
| 69 | [[TFTP]] | UDP | Boot and config files |
| 80 | [[HTTP]] | TCP | Web |
| 88 | [[Kerberos]] | TCP and UDP | Authentication |
| 110 | [[POP3]] | TCP | Mail retrieval |
| 123 | [[NTP]] | UDP | Time |
| 137 to 139 | [[NetBIOS Name Service]] | UDP and TCP | Legacy Windows |
| 143 | [[IMAP]] | TCP | Mail access |
| 161, 162 | [[SNMP]] | UDP | Polling, traps |
| 179 | [[BGP]] | TCP | Routing |
| 389 | [[LDAP]] | TCP | Directory |
| 443 | [[HTTPS]], [[QUIC]] | TCP, UDP | Secure web, HTTP 3 |
| 445 | [[SMB]] | TCP | File sharing |
| 500, 4500 | [[IKE]], [[NAT-T]] | UDP | IPsec VPN |
| 514 | [[Syslog]] | UDP | Logging |
| 587 | [[SMTP]] submission | TCP | Client mail sending |
| 636 | LDAPS | TCP | LDAP over TLS |
| 853 | [[DoT]] | TCP | DNS over TLS |
| 993, 995 | IMAPS, POP3S | TCP | Mail over TLS |
| 1812, 1813 | [[RADIUS]] | UDP | Authentication, accounting |
| 1883, 8883 | [[MQTT]] | TCP | IoT messaging |
| 3260 | [[iSCSI]] | TCP | Storage |
| 3389 | [[RDP]] | TCP and UDP | Remote desktop |
| 4789 | [[VXLAN]] | UDP | Overlay |
| 5060, 5061 | [[SIP]] | UDP and TCP | VoIP signaling |
| 51820 | [[WireGuard]] | UDP | Default port |

### 24.2 PDU per layer

| OSI layer | PDU | Address | Example device |
|---|---|---|---|
| 7 to 5 | Data, message | Application identifiers, URL | Proxy, WAF |
| 4 Transport | Segment or datagram | [[Port Number]] | Firewall, load balancer |
| 3 Network | [[Packet]] | [[IP Address]] | [[Router]], [[Layer 3 Switch]] |
| 2 Data link | [[Ethernet Frame]] | [[MAC Address]] | [[Network Switch]], [[Network Bridge]] |
| 1 Physical | [[Bit]] | none | [[Network Hub]], [[Repeater]], cables |

### 24.3 Routing protocol comparison

| Protocol | Type | Algorithm | Metric | Typical use |
|---|---|---|---|---|
| [[RIP]] | IGP | Distance vector | Hop count | Labs, legacy |
| [[OSPF]] | IGP | Link-state (Dijkstra) | Cost | Enterprise |
| [[IS-IS]] | IGP | Link-state (Dijkstra) | Metric | ISPs, large fabrics |
| [[EIGRP]] | IGP | Advanced distance vector (DUAL) | Bandwidth and delay | Cisco enterprise |
| [[BGP]] | EGP (also used inside data centers) | Path vector | Path attributes | Internet, large DCs |

### 24.4 Private and special IPv4 ranges

| Range | Purpose |
|---|---|
| 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 | [[Private IP Address]] ([[RFC 1918]]) |
| 100.64.0.0/10 | [[CGNAT]] shared address space |
| 127.0.0.0/8 | [[Loopback Address]] |
| 169.254.0.0/16 | [[APIPA]] and [[Link-Local Address]] |
| 224.0.0.0/4 | [[Multicast]] |
| 192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24 | [[Documentation Addresses]] |

---

## 25. Existing Notes Linked Here

These notes already exist in `Topics/IT Infrastructure/` and connect virtualization to networking:

| Note | Where it fits in networking |
|---|---|
| [[Virtual Switch]] | Layer 2 switching inside the hypervisor (sections 4 and 12) |
| [[Hyper-V]] | Hypervisor with its own virtual networking stack (section 12) |
| [[Hypervisor]] | Hosts virtual NICs and switches (section 12) |
| [[Virtualization]] | Foundation for network virtualization, SDN and NFV (section 12) |
| [[Virtual Machine]] | Endpoint with vNICs (section 12) |
| [[Containers]] | Container networking, CNI, service mesh (section 12) |
| [[VMBus]] | Channel carrying synthetic network traffic in Hyper-V (section 12) |
| [[Integration Services]] | Provides synthetic network drivers (section 12) |
| [[Hardware-Assisted Virtualization]] | Related to SR-IOV and I/O virtualization (section 12) |
| [[Nested Virtualization]] | Needs MAC spoofing for nested networking (section 12) |
| [[Live Migration]] | Moves VMs over the network; needs layer 2 or overlay continuity (sections 12 and 13) |
| [[Failover Clustering]] | Uses cluster networks and heartbeats (section 13) |
| [[Cluster Shared Volumes]] | Shared storage over SMB and the cluster network (section 13) |
| [[Hyper-V Replica]] | Replicates VMs across WAN links (section 13) |
| [[Generation 2 VM]] | Supports PXE boot over the synthetic adapter (section 8) |
| [[Enhanced Session Mode]] | Uses RDP over VMBus (section 8) |
| [[Virtualization-Based Security]] | Host security foundation; related to Zero Trust hardening (section 11) |
| [[Parent Partition]] | Hosts the virtual switch and physical NIC drivers (section 12) |

---

## Memorize the core
- **Memory hook:** Think of a letter in a set of envelopes. You write the message (application), put it in an envelope with a room number (port), then one with a street address (IP), then hand it to the local courier who knows only the house next door (MAC) and drives on a road (cable or radio). Every hop, a new courier takes over, but the street address stays the same.
- **Don't confuse with:** [[STP]] (Spanning Tree Protocol) vs [[STP Cable]] (shielded twisted pair); [[FTP]] (file transfer) vs [[FTP Cable]]; [[CAN Bus]] vs [[CAN Campus Area Network]]; [[SFTP]] (SSH-based) vs [[FTPS]] (FTP over TLS); [[KVM]] hypervisor vs [[KVM Switch]].

## Self-check
<details>
<summary>Q1: Which OSI layer does a router work at, and which address does it use?</summary>

Layer 3 (network layer); it forwards packets based on the destination IP address using longest prefix match.
</details>

<details>
<summary>Q2: A host can ping 8.8.8.8 but cannot open www.example.com. What is the most likely cause?</summary>

DNS: IP connectivity works, so name resolution is failing. Check the configured DNS server with nslookup or dig.
</details>

<details>
<summary>Q3: Why do switches need STP, and what happens without it?</summary>

Redundant layer 2 links create loops; Ethernet frames have no TTL, so broadcasts circulate forever and cause a broadcast storm. STP blocks redundant ports to form a loop-free tree.
</details>

## My notes
- [ ] Explained it to someone / out loud
- [ ] Used it in my own example
- 

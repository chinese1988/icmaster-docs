# UDP Unicast

[中文文档](./readme.md)

> A UDP unicast debugging tool for point-to-point UDP communication debugging in industrial control, IoT, and instrumentation scenarios.
> Supports local port listening, sending to a specified target, hex/text dual modes, and multiple character encodings.

---

## 1. Overview

**UDP Unicast** is the built-in UDP unicast debugging tool of Liangyou Industrial Control Assistant (ICMaster). It sends and receives UDP datagrams with a single specified target address (IP + port).

UDP (User Datagram Protocol) is a **connectionless** transport protocol: the sender does not establish a connection with the receiver, it simply throws datagrams onto the network. It has low overhead and good real-time behavior, and is widely used in industrial control and IoT — for example device status reporting, command delivery, and sensor data collection.

UDP unicast means **one-to-one** communication: one sender to one receiver. The UDP Unicast plugin is suitable for:

- UDP communication debugging with a single device/service;
- Verifying that a device's UDP port sends and receives correctly;
- Listening on a local port as a UDP server to observe data reported by devices.

### Feature Overview

| Feature | Description |
|---|---|
| Local listening | After opening, listens on a local port and receives UDP datagrams sent to it |
| Send to specified target | Specify target IP and port when sending (editable before each send) |
| Connectionless model | No handshake, ready to use, in line with UDP semantics |
| Dual-mode send/receive | Hex and Text modes switch independently |
| Multi-encoding | UTF-8, ASCII, Unicode, UTF-16BE, Latin-1, GBK, ANSI |
| Traceable source | Receive logs show the source address (`IP:port`) |

---

## 2. Core Features

### 1. Local Port Listening

- Fill in the local port and complete the target **IP address** and **target port**, then click **Listen** to listen on that port (the listener does not start if the target is empty or malformed);
- Listening binds to all local IPv4 addresses (`0.0.0.0`); any UDP datagram sent to that port is received and displayed;
- Receive logs carry the source address, e.g., `RX<-[sourceIP:port](N bytes):`.

### 2. Send to Specified Target

- Before sending, fill in the target **IP address** and **target port** (**they must be filled before the first click on Listen, otherwise listening cannot start**);
- Click **Send** to transmit a datagram to that target;
- The target can be changed before any single send, handy for testing against different devices one by one;
- Send and receive share one socket, so the source port of outgoing datagrams is the local listening port.

### 3. Independent Send/Receive Modes

- Send mode: Hex / Text radio buttons with the fixed label `Send as`;
- Receive mode: Hex / Text radio buttons; send and receive do not affect each other.

### 4. Multi-Encoding Support

Seven built-in encodings — UTF-8, ASCII, Unicode, UTF-16BE, Latin-1, GBK (CP936), ANSI. Text mode decodes and encodes text with the selected encoding.

### 5. State Visibility

- After listening starts, the button switches automatically (Listen ⇄ Stop), and the local port is locked while listening;
- The Send button is disabled when not listening; clicking it shows `Not Started`, preventing pointless operations.

---

## 3. Application Scenarios

### Scenario 1: Device UDP Communication Debugging

Many industrial devices, sensors, and instruments support UDP (e.g., Modbus UDP, NTP, proprietary protocols). UDP Unicast can:

- Listen on a local port and watch data a device reports on its own;
- Send commands to the device and check its response;
- Verify binary frames in Hex mode and read text protocols in Text mode.

### Scenario 2: IoT Device Integration

DTUs, edge gateways, cameras, and other IoT devices often report over UDP. During development or on-site debugging:

- Listen on the device's reporting port to verify payload and format;
- Send downlink commands to test device handling logic;
- Investigate "the device reported but the server received nothing" type issues (first confirm the device really emitted data).

### Scenario 3: UDP Service Development Support

If you are developing a UDP server:

- Use UDP Unicast to act as a client and send test data;
- Observe whether your server receives and responds correctly;
- Open multiple instances to simulate devices from different sources.

### Scenario 4: Instrument Communication Testing

Instruments that support UDP (some networked measurement devices) can be controlled and read with UDP Unicast: send control commands, receive measurement data.

### Scenario 5: Learning Network Protocols

UDP is connectionless, unacknowledged, best-effort delivery — UDP Unicast lets you feel these traits directly: there is no "connection" after sending; whether a response arrives depends entirely on the peer.

---

## 4. Quick Start

### Step 1: Open the Plugin

Find **UDP Unicast** in the plugin tree of the main window and create an instance.

### Step 2: Set the Listening Port

Fill in **Port** (local listening port), e.g., `4000`; also fill in the target **Dest IP** and **Dest Port** (see Step 5) — the target address must be complete, otherwise listening cannot start.

### Step 3: Open the Port

Click **Listen**; the log shows:

```
2026-08-04 10:00:00.000 Listening...
2026-08-04 10:00:00.000 Started
```

### Step 4: Receive Data

When a device or peer sends data to `localIP:4000`, the log area shows:

```
RX<-[192.168.1.50:40000](8 bytes):
01 03 00 00 00 02 c4 0b
```

### Step 5: Send Data

1. Fill in target **Dest IP** (e.g., `192.168.1.50`) and **Dest Port** (e.g., `40000`);
2. Enter content in the send area (Hex or Text);
3. Click **Send**; the log shows the outgoing record with the target address:

```
TX->[192.168.1.50:40000](8 bytes):
01 03 00 00 00 02 c4 0b
```

---

## 5. Feature Details

### Interface Layout

```
┌─────────────────────────────────────────────┐
│  Listen bar: Port / Listen / Stop            │
├───────────────┬─────────────────────────────┤
│  Send area     │  Log area                    │
│  Dest IP       │  RX<-[source](N bytes):      │
│  Dest Port     │  TX->[target](N bytes):      │
│  Send          │                              │
└───────────────┴─────────────────────────────┘
```

### Send and Receive Modes

- Send mode label: `Send as` with Hex / Text radio buttons;
- Receive mode label: `Receive as` with Hex / Text radio buttons;
- Hex mode ignores spaces in the input; Text mode converts text using the selected encoding.

### Log Format

- `TX->[targetIP:port](byte count):` — outgoing record followed by the data;
- `RX<-[sourceIP:port](byte count):` — incoming record with its source;
- Sent content is blue, received content green, errors red, status black.

---

## 6. Advanced Usage and Tips

1. **Fixed-port debugging**: the device's UDP target port is usually fixed (e.g., 4000). Listening on the same port locally receives all of its reports;
2. **Multiple instances for comparison**: open several UDP Unicast instances listening on different ports, one per device;
3. **Loopback self-test**: listen on local port A, set the target to `127.0.0.1:A`, and send — this verifies local UDP send/receive without a peer;
4. **Pair with multicast/broadcast**: if a device group receives some data by unicast and some by multicast/broadcast, open UDP Unicast together with UDP Multicast/Broadcast to observe both;
5. **Remember UDP has no replies**: no response after sending does not mean the send failed — UDP does not guarantee delivery; confirm with the peer's logs or a packet capture.

---

## 7. Technical Principles (for Engineers)

### Communication Model

Implemented on the Smart.Ports `UdpConfig.CreateUniCastConfig(address, port)` / `IUdpPort` abstraction:

```
UdpConfig.CreateUniCastConfig("0.0.0.0", port)  bind any local address + the given port
   │  PortFactory.CreatePort(config)
   │  port.Open()         bind and start listening
   │  OnReceive           datagram received, carries source endpoint (UdpDataEventArgs.Remote)
   │  OnSend              datagram sent, carries target endpoint
   ▼
event callbacks → log channel → UI
```

### Key Design Points

- **Target endpoint per send**: `port.Send(data, new PortEndPoint(remoteAddress, remotePort))` — each send names its target explicitly, matching UDP's connectionless semantics, so one socket can talk to any number of peers;
- **Datagram boundaries**: `UdpDataEventArgs.Data` is exactly one datagram. Unlike a TCP byte stream, UDP receive boundaries naturally match send boundaries, so no framing is needed;
- **Input validation**: before listening, only the local port (`1-65535`) is validated. Since the target can still be edited after the port opens, the target address and port are validated again **before every send** — empty gives `Destination Address Cannot Be Empty`, malformed gives `Invalid Destination Address: xxx` (`0.0.0.0` is not accepted as a unicast target), out-of-range port gives `Invalid Destination Port: n (1-65535)`;
- **Asynchronous log channel**: same as the TCP family, a bounded channel plus an async printer keeps the UI smooth under high datagram rates.

---

## 8. FAQ

**Q1: Opening the port fails?**
The port may already be taken by another program (common for established ports below 1024). Try another port.

**Q2: Clicking Listen does not start listening?**
First check whether the target **Dest IP** and **Dest Port** are filled. This plugin validates the target **before every send**: empty gives `Destination Address Cannot Be Empty`, malformed gives `Invalid Destination Address: xxx`, out-of-range port gives `Invalid Destination Port: n (1-65535)`; if validation fails, that send is skipped. Listening itself only validates the local port, so Listen may succeed while a send is still rejected because the target is missing.

**Q3: No data arrives from the device?**
Check: the local listening port matches the device's target port; the firewall allows UDP; the device and the PC are on the same subnet; the device really is sending (confirm with a packet capture first).

**Q4: Send succeeds but the device does not respond?**
UDP does not guarantee delivery, let alone a response. First confirm the device IP/port, then check whether its protocol expects a specific frame format (build it in Hex mode per the device manual).

**Q5: How is UDP different from TCP, and when to choose UDP?**
TCP is connection-oriented, reliable, and ordered; UDP is connectionless, low-overhead, real-time friendly, and supports broadcast/multicast. Many "periodic small data reports" and "low-latency commands" in industrial and IoT settings fit UDP better.

---

## 9. Collaboration with Other Plugins

| Plugin | How they work together |
|---|---|
| UDP Multicast | Debug when a device uses both unicast and multicast |
| UDP Broadcast | Discover devices by LAN broadcast, then talk to them by unicast |
| Modbus Master | Use together when Modbus runs over UDP (Modbus UDP) |
| TCP Forwarder | Verify both ends separately in UDP-to-TCP relay scenarios |

---

## 10. Target Audience

- **Industrial control engineers**: UDP debugging of PLCs, gateways, and sensors;
- **IoT developers**: device report/command integration;
- **Instrument engineers**: UDP control command and data reception tests;
- **Network / software developers**: UDP service development, protocol learning;
- **Technology enthusiasts**: experience connectionless UDP firsthand.

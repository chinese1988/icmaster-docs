# TCP Client

[中文文档](./readme.md)

> A TCP client debugging assistant for industrial control, IoT, and instrumentation scenarios.
> Supports establishing TCP connections, sending and receiving data, hex/text dual-mode display and sending, multiple concurrent instances, and multiple character encodings.

---

## 1. Overview

**TCP Client** is the built-in TCP client debugging tool of Liangyou Industrial Control Assistant (ICMaster). It connects to a remote TCP server and lets you debug data transmission and reception.

In industrial sites and R&D testing, TCP is one of the most basic network communication methods. PLC Ethernet ports, industrial gateway TCP services, instrument network interfaces, and IoT device uplinks are mostly built on TCP. The TCP Client plugin gives you a "what you see is what you get" debugging window:

- Enter the server IP and port, then establish a connection with one click;
- Send and receive data in **Hex** or **Text** mode;
- View send/receive logs in real time, with timestamps and color coding (send blue, receive green, status black, error red);
- Supports UTF-8 / ASCII / Unicode / UTF-16BE / Latin-1 / GBK / ANSI and other encodings;
- Supports **auto-reconnect**, continuously retrying in the background after a link interruption;
- The same plugin supports **multiple instances**, so you can debug several servers at once without interference.

In short: **it is the first tool you reach for when testing "can my program talk to this TCP service?"**

### Feature Overview

| Feature | Description |
|---|---|
| Quick connect | Enter IP + port to manually connect / disconnect a TCP connection |
| Auto-reconnect | After a disconnect, reconnect continuously in the background at a fixed interval and log the retry count |
| Dual-mode send/receive | Hex and Text modes switch independently (send and receive each have their own setting) |
| Multi-encoding | UTF-8, ASCII, Unicode, UTF-16BE, Latin-1, GBK, ANSI |
| Colored log | Send (blue), receive (green), error (red), status (black), with millisecond timestamps |
| Multiple instances | Each feature node is independent; several TCP clients can be open at once |
| Lightweight | No external runtime required; ready to use immediately |

---

## 2. Core Features

### 1. Connection Management

- Fill in the target **IP address** and **port**, then click **Connect** to start a connection;
- On success, the log area shows local client info and server info;
- Click **Disconnect** to close the connection; the log shows "Connection Closed";
- The button switches automatically with connection state (Connect ⇄ Disconnect) to prevent misclicks.

### 2. Auto-Reconnect

- When **auto-reconnect** is checked, the plugin keeps retrying in the background if the server closes the connection or the network drops;
- Reconnect uses a fixed interval with no retry limit; the log records `Reconnecting...`, reconnection success, and failure counts;
- Useful for observing how a device or link recovers from a disconnect, and for long-connection stability testing.

### 3. Dual-Mode Data Send/Receive

Send and receive each have an independent mode switch:

| Mode | Suitable for |
|---|---|
| **Hex** | Binary protocol debugging (e.g., Modbus TCP frames, proprietary messages); paste frames straight from device manuals |
| **Text** | Text protocol debugging (e.g., HTTP requests, JSON tests, AT commands), WYSIWYG |

In Hex mode, spaces are ignored automatically so you can paste frames that are split with spaces. If the data length is odd, an error is shown, preventing invalid byte construction.

### 4. Multi-Encoding Support

Built-in encodings: UTF-8, ASCII, Unicode (UTF-16 LE), UTF-16BE, Latin-1, GBK (CP936), ANSI. For Chinese protocols (text frames in GBK/GB2312), choose `GBK (CP936)` to decode correctly; `Latin-1` maps bytes one-to-one to characters and helps investigate unknown payloads; `UTF-16BE` handles big-endian wide strings.

### 5. Real-Time Colored Log

The log area colors entries by event type with `yyyy-MM-dd HH:mm:ss.fff` millisecond timestamps:

- **Black**: system status (connection established, closed, etc.);
- **Blue**: sent (TX) data;
- **Green**: received (RX) data;
- **Red**: error messages.

Each send/receive entry also shows the data length, e.g., `TX->[8 bytes]:`, making it easy to check frame integrity.

---

## 3. Application Scenarios

### Scenario 1: Industrial Device Ethernet Debugging

Modern PLCs, industrial gateways, and motion controllers usually provide an Ethernet port (Siemens S7, Modbus TCP, or proprietary TCP protocols). When a device fails to communicate, connect to its port directly with TCP Client:

- Manually send test commands from the device manual and see whether the device responds;
- Use Hex mode to compare frames byte by byte and locate format or byte-order problems;
- Check whether the device is online and the port is open.

### Scenario 2: IoT Device and Cloud Integration

IoT devices (DTUs, edge gateways, sensor nodes) usually connect to cloud platforms or private servers over TCP. During development or on-site debugging, TCP Client can simulate:

- The device end connecting to your test server to verify server logic;
- A connection to a real cloud platform, manually sending device uplink data to verify platform parsing;
- Capturing downlink commands to check device handling logic.

### Scenario 3: Instrument Communication Testing

Many instruments (oscilloscopes, power supplies, meters, spectrometers) support TCP remote control (e.g., SCPI). TCP Client can:

- Send SCPI commands (Text mode) to read instrument status and data;
- Test connectivity and command response latency of the instrument network interface.

### Scenario 4: TCP Server Development Support

If you develop a TCP server (or use the TCP Server plugin to run a test server):

- Use TCP Client as the client for loopback testing;
- Open several client instances to verify server concurrency.

### Scenario 5: Teaching and Protocol Learning

For learners interested in network programming and TCP, TCP Client makes it easy to observe:

- The data exchange after the TCP three-way handshake;
- How the server responds after data is sent;
- The difference between byte streams and text data.

---

## 4. Quick Start

### Step 1: Open the Plugin

In the plugin tree on the left of the Liangyou Industrial Control Assistant main window, find the **TCP Client** node and right-click or double-click to create an instance (multiple instances such as `TCP Client_0`, `TCP Client_1` are allowed).

### Step 2: Fill in Connection Parameters

| Parameter | Description | Example |
|---|---|---|
| IP Address | Target server IP address | `192.168.1.100` |
| Port | Target server port | `502` |

### Step 3: Connect

Click **Connect**. On success you will see logs like:

```
2026-08-04 10:00:00.000 Client Info [192.168.1.100:502]
2026-08-04 10:00:00.000 Server Info [192.168.1.88:502]
2026-08-04 10:00:00.000 Connected
```

### Step 4: Send and Receive

1. Enter the content in the send area (Hex mode by default; switch to Text if needed);
2. Click **Send**;
3. Watch the log area on the right: green is received data, blue is sent data.

### Step 5: Disconnect and Close

Click **Disconnect** to end the connection; closing the tab releases the instance.

---

## 5. Feature Details

### Interface Layout

```
┌─────────────────────────────────────────────────────────┐
│  Connection bar: IP / Port / Connect / Disconnect       │
├────────────────────────┬────────────────────────────────┤
│  Send area             │  Log area (receive + status)   │
│  [mode selection]      │  TX->[4 bytes]: 01 03 00 00    │
│  [content input]       │  RX<-[5 bytes]: 01 03 02 00 00 │
│  [Send button]         │                                │
└────────────────────────┴────────────────────────────────┘
```

### Send Area

- The **Send as** row holds Hex / Text radio buttons; the label is fixed and does not change with the mode;
- Hex mode: spaces are ignored; odd lengths raise an error;
- Text mode: text is converted to bytes using the selected Encoding before sending.

### Receive Area

- The **Receive as** row also holds Hex / Text radio buttons; send and receive do not affect each other;
- Received data is decoded with the selected encoding in Text mode; non-printable characters appear as garbled or special characters, which is normal — switch to Hex mode to inspect the raw bytes.

### Encoding Dropdown

Selects the character encoding used for sending and receiving text. Default is UTF-8. When talking to GBK/GB2312 devices, switch to `GBK (CP936)` manually (identical to `ANSI (CP936)` on Chinese Windows); otherwise Chinese text shows as garbled characters.

---

## 6. Advanced Usage and Tips

1. **Message templates**: keep frequently used test frames in a text file and paste them into the send box, resending quickly in Hex mode;
2. **Side-by-side comparison**: create two instances, one connected to device A and one to device B, and compare their responses to the same command;
3. **Check byte lengths**: the `[N bytes]` count in the log is an important clue — for example, an unexpected Modbus TCP response length often means the frame is misaligned;
4. **Combine with TCP Server**: run a local server with the TCP Server plugin, then connect TCP Client to `127.0.0.1` to rehearse the whole communication flow without real hardware;
5. **Combine with Network Scanner**: confirm the port is open with a port scan first, so "cannot connect" is not confused with "port closed";
6. **Observe device behavior with auto-reconnect**: check auto-reconnect, then force a disconnect on the device side (restart it, unplug the cable) and judge link recovery from the retry count and recovery time in the log.

---

## 7. Technical Principles (for Engineers)

### Communication Model

TCP Client is built on the .NET asynchronous Socket model (wrapped by the `TcpClientConfig` / `IPort` abstraction in the Smart.Ports library). Core flow:

```
TCP Client instance
   │  PortFactory.CreatePort(config)  create port
   │  port.Open()                     start TCP connection (async)
   │  OnOpen / OnReceive / OnSend / OnClose / OnError callbacks
   ▼
log channel (SmartBoundedChannel) → async printer thread → UI rendering
```

### Key Design Points

- **Event-driven**: send/receive completion is reported through callbacks (`OnReceive` / `OnSend`), never blocking the UI thread;
- **Asynchronous logging**: logs are posted through a bounded channel (`SmartBoundedChannel<DataLog>`) and the RichTextBox is refreshed thread-safely via `Invoke/BeginInvoke`, keeping the UI responsive under high throughput;
- **Pluggable encoding**: text/byte conversion goes through the `Encoding` abstraction and can be switched at runtime;
- **Hex parsing**: conversion from hex string to byte array (`SmartConvert.HexStringToByteArray`) requires an even length, a common convention in protocol debugging tools.

### Data Flow

```
[send box text] ──encoding/hex parse──> byte[] ──Socket.Send──> network
[network] ──Socket.Receive──> byte[] ──decode/hex format──> log area
```

---

## 8. FAQ

**Q1: The connection fails — what is the reason?**
A failure is shown in red in the log area. Common causes: unreachable target IP, port not open (confirm with Network Scanner first), firewall blocking, or the device not running.

**Q2: Data was sent but no response came back?**
First check whether the sent data is a complete frame (watch the length in Hex mode); then whether the device server actually replies to that command; some devices require a "subscribe" or "login" step before pushing data.

**Q3: Received Chinese text is garbled?**
In Text receive mode, display depends on the selected encoding. If the device uses GBK/GB2312, choose `GBK (CP936)` in Encoding.

**Q4: Hex mode reports Hex Length Error / Invalid Hex Character?**
`Hex Length Error: odd character count (n)` means the hex string has an odd number of characters (each byte needs 2 hex characters) — check for a missing or extra character. `Invalid Hex Character 'x' At Position n` points directly at the offending character.

**Q5: Does closing the tab disconnect automatically?**
Yes. Closing the feature tab releases the port resources and disconnects.

**Q6: How long does auto-reconnect keep retrying?**
Reconnection runs at a fixed interval with no retry limit until the connection recovers or you uncheck the option. The log records each attempt and the failure count so you can judge whether the link is back.

---

## 9. Collaboration with Other Plugins

| Plugin | How they work together |
|---|---|
| TCP Server | Run a local server and use TCP Client for a complete send/receive loop test |
| Modbus Master | TCP Client lets you hand-craft and inspect raw Modbus TCP frames, complementing the automatic polling of Modbus Master |
| Network Scanner | Scan first to confirm the target port is open, then connect |
| Serial Monitor | For serial-to-TCP gateway debugging: serial on one end, TCP on the other, verifying forwarding in both directions |

---

## 10. Target Audience

- **Industrial control engineers**: Ethernet debugging of PLCs, gateways, and HMIs;
- **IoT developers**: device-to-platform integration and protocol verification;
- **Instrument engineers**: SCPI command tests and instrument network interface checks;
- **Network / software developers**: TCP server development, network programming practice;
- **Technology enthusiasts**: experience TCP communication and its principles in the simplest possible way.

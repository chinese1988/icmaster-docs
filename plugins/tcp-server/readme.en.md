# TCP Server

[中文文档](./readme.md)

> A TCP server debugging assistant — run a TCP listening service on your machine to emulate a server, verify device connections, and test concurrent communication.
> Listens on IPv4 and IPv6 at the same time; supports multiple concurrent clients, single/broadcast sends, and per-connection management.

---

## 1. Overview

**TCP Server** is the built-in TCP server debugging tool of Liangyou Industrial Control Assistant (ICMaster). It turns your machine into a server, listens on a given port, accepts connections from clients (devices, hosts, debugging tools), and handles data exchange and connection management for every connected client.

In industrial control and IoT, "the device initiates a connection to the server" is a very common architecture: PLCs, gateways, DTUs act as TCP clients and connect to a host or platform server. Debugging such systems **requires a tool that can play the server**:

- Start TCP listening on the local machine with one click, on **IPv4 + IPv6** at once;
- Multiple clients stay **online concurrently**, each shown separately (connection ID, client IP, port);
- **Send to selected clients** individually, or **broadcast to all clients**;
- Disconnect selected clients with one click;
- Real-time send/receive logs with timestamps and colors.

### Feature Overview

| Feature | Description |
|---|---|
| Dual-stack listening | Listens on IPv4 (0.0.0.0) and IPv6 (::) on the same port |
| Concurrent clients | Each connection gets a unique connection ID and is managed independently |
| Single and broadcast send | Send to selected clients individually or to all clients at once |
| Client list | Shows online clients in real time (ConnId / IP / port), with disconnect |
| Dual-mode send/receive | Hex and Text modes switch independently |
| Multi-encoding | UTF-8, ASCII, Unicode, UTF-16BE, Latin-1, GBK, ANSI |

---

## 2. Core Features

### 1. Dual-Stack Listening (IPv4 + IPv6)

Two listeners are created on start:

- IPv4 listens on all IPv4 addresses (`0.0.0.0`);
- IPv6 listens on all IPv6 addresses (`::`).

Clients can connect over either IPv4 or IPv6 as long as the port matches; no manual stack selection is needed.

### 2. Concurrent Client Management

- Every connected client gets a **unique connection ID (ConnId)**;
- The client list shows `connection ID | IP:port` in real time;
- Disconnected clients are removed automatically, with the reason recorded (normal close / error code);
- Built-in maximum of 1000 concurrent connections (server preset, no configuration needed).

### 3. Flexible Data Sending

- **Single send**: select one or more clients in the list, then click **Send** (goes only to the selected clients; nothing is sent when nothing is selected);
- **Broadcast**: edit the payload and click **Broadcast** to send the same data to every online client — useful for broadcast test commands and bulk commands;
- A failed send (e.g., the client has disconnected) is recorded as an error log.

### 4. Connection Management

- A right-click menu or toolbar action disconnects **all selected clients** with one click;
- When a client drops abnormally, the log shows `ErrorCode` and `ErrorMessage` to help diagnose network issues.

### 5. Dual Modes and Multiple Encodings

As with TCP Client: Hex/Text modes and seven common encodings (UTF-8 / ASCII / Unicode / UTF-16BE / Latin-1 / GBK (CP936) / ANSI), switched independently for send and receive.

---

## 3. Application Scenarios

### Scenario 1: Device-to-Server Integration (Core Industrial Scenario)

On site, PLCs, gateways, and HMIs connect to a host (server) over TCP. Play the server locally with TCP Server:

- See whether devices connect successfully (new clients appear in the list);
- Manually push commands to a device (single send) and verify its response;
- Broadcast commands to all devices and test broadcast delivery logic;
- Simulate an abnormal server disconnect and observe device reconnect behavior.

### Scenario 2: IoT Platform Emulation

IoT devices (DTUs, edge gateways) connect to the cloud platform when powered on. During development, TCP Server can emulate the platform:

- Listen on the device port and verify uplink frames;
- Push platform commands and verify device handling;
- With several devices connected at once, test concurrency and connection management.

### Scenario 3: TCP Client Development Support

If you are developing a TCP client (device firmware, host software):

- Use TCP Server as the test peer and receive what the client sends;
- Inspect the raw bytes the client sends (Hex mode) and check frame format;
- Emulate server responses to verify the client's state machine and timeout handling.

### Scenario 4: Protocol Teaching and Demos

When demonstrating TCP communication to colleagues or students, TCP Server + TCP Client together provide a complete server-client demo environment without writing any code.

---

## 4. Quick Start

### Step 1: Open the Plugin

Find **TCP Server** in the plugin tree on the left of the main window and double-click or right-click to create an instance (multiple instances such as `TCP Server_0` are allowed).

### Step 2: Set the Listening Port

Enter the port to listen on (e.g., `502`).

### Step 3: Start the Service

Click **Listen**. On success the log shows:

```
2026-08-04 10:00:00.000 Service Started
```

The machine is now listening on port 502 over both IPv4 and IPv6.

### Step 4: Client Connects

Connect with another tool (e.g., the TCP Client plugin connecting to `127.0.0.1:502`). The client list gains a row:

```
0  127.0.0.1:52345
```

### Step 5: Send and Receive

- **Single send**: select the target client(s) in the list and click **Send** (goes only to the selected clients; multi-select sends the same data to each);
- **Broadcast**: enter content in the send area and click **Broadcast** (sends the same payload to every online client);
- The log area shows send/receive records per connection ID in real time.

### Step 6: Disconnect and Stop

- Disconnect a client: select it in the list and choose disconnect from the right-click menu;
- Stop the service: click **Stop**; the log shows `Service Closed`.

---

## 5. Feature Details

### Interface Layout

```
┌─────────────────────────────────────────────┐
│  Port bar: Port / Listen / Stop              │
├───────────────┬─────────────────────────────┤
│  Client list   │  Log area                    │
│  ConnId  IP    │  Client [192.168.1.5:50123]  │
│  0      ...    │   Connected                  │
│  1      ...    │  Connection ID [0] RX<-...   │
├───────────────┴─────────────────────────────┤
│  Send area: mode / content / Send            │
└─────────────────────────────────────────────┘
```

### Client List

| Column | Description |
|---|---|
| ConnId | Connection ID, the server's internal identifier for a client |
| Client | Client address in `IP:port` form |

After selecting one or more clients, sending applies only to the selection. The right-click menu provides "Disconnect selected clients".

### Send Area

- **Send**: sends only to clients selected in the list; multi-select sends once to each; nothing is sent if no client is selected;
- **Broadcast**: sends the same data to all online clients, useful for bulk delivery and broadcast-push tests;
- If a selected client has disconnected, data will not arrive — check the error messages in the log;
- Send/receive Hex/Text modes and encoding settings are identical to TCP Client.

### Log Area

Each record is tagged with its connection ID:

```
Connection ID [0] TX->[4 bytes]:
00 01 00 00
Connection ID [0] RX<-[8 bytes]:
00 01 00 00 00 06 01 03
```

On disconnect, normal and abnormal closes are distinguished:

- Normal: `Connection ID [0] Closed`
- Abnormal: `Connection ID [0] Closed,[ErrorCode:10054,ErrorMessage:...]`

---

## 6. Advanced Usage and Tips

1. **Local loopback test**: start TCP Server, connect TCP Client to `127.0.0.1:port`, and complete a full server-client test on one machine;
2. **Verify device auto-reconnect**: after a device connects, force a disconnect and see whether it reconnects as expected (a new connection appears in the list);
3. **Concurrency stress test**: open several TCP Client instances at once and watch the server's concurrency handling and log stability;
4. **Relay with TCP Forwarder**: receive external device data with TCP Server, then hand it to TCP Forwarder to reach another internal service;
5. **Protocol reverse engineering**: let the device connect to TCP Server first and capture its self-initiated frames in Hex mode — first-hand material for protocol analysis (with Modbus Parse).

---

## 7. Technical Principles (for Engineers)

### Communication Model

TCP Server is built on the asynchronous Socket server model (wrapped by `TcpServerConfig` / `IServerPort` in Smart.Ports):

```
IServerPort (IPv4) ──┐
                     ├── Open() start listening
IServerPort (IPv6) ──┘
   │ OnConnect    client connects; register ClientInfo, add to client list
   │ OnReceive    data received, source identified by ConnId
   │ OnSend       data sent, echoed to the log
   │ OnDisConnect client disconnected; normal/abnormal judged by ErrorCode
   │ OnError      error callback
```

### Key Design Points

- **Two listening instances**: `TcpServerConfig.CreateConfig("0.0.0.0", port, 1000)` and `CreateConfig("::", port, 1000)` create the IPv4/IPv6 listeners, distinguished by the `Tag` property (`"IPv4"` / `"IPv6"`), so the log shows which stack a client used;
- **Managed by connection ID**: each client is keyed by `ConnId` (a nint handle); business data (`ClientInfo`) is attached to the server port object with `SetClientData` / `GetClientData` for per-connection state tracking;
- **Client data model**: `ClientInfo` wraps `Send()` and `Disconnect()`; the UI acts through it rather than touching raw handles;
- **UI thread safety**: client list additions/removals are marshalled with `BeginInvoke`, so communication threads never touch controls directly;
- **Start/stop semantics**: `StartServer` calls `Open()` on both listeners (an IPv4 failure does not skip IPv6). **The service starts if either side succeeds**; only if both fail does it report `Service Failed to Start`. A single-side failure logs `IPv4 Listen Failed, IPv6 Only` / `IPv6 Listen Failed, IPv4 Only`. `StopServer` closes both in turn and reports based on whether any stack is still listening, keeping the dual-stack lifecycle consistent.

---

## 8. FAQ

**Q1: Clicking Listen shows Service Failed to Start?**
Usually the port is already in use. Check which local program holds it (Network Scanner in Liangyou Industrial Control Assistant, or the system `netstat` command), then pick another port or close the occupying program.

**Q2: The device can ping me but cannot connect to my service?**
Check: whether the local firewall allows the port; whether the device and the PC are on the same subnet; whether the service really started (look for Service Started in the log).

**Q3: Why is a disconnected device missing from the client list?**
Disconnected clients are removed automatically — this is normal. If a device connects and drops repeatedly, check the ErrorCode in the log; usually it is network instability or the device closing on its own.

**Q4: Selecting a client and sending does nothing?**
Confirm the selected client is still online (the selection does not automatically follow disconnects). Watch the error messages in the log when sending.

**Q5: Can IPv6 clients connect?**
Yes. The server listens on both IPv4 and IPv6; clients can use `::1` or any local IPv6 address.

---

## 9. Collaboration with Other Plugins

| Plugin | How they work together |
|---|---|
| TCP Client | Local loopback test of the full server-client path |
| TCP Forwarder | Relay received device data to another internal service |
| Modbus Slave | Verify that the port listens correctly before exposing data as a Modbus TCP slave |
| Network Scanner | Scan the local port to confirm the service is listening |

---

## 10. Target Audience

- **Industrial control engineers**: on-site device-to-server integration and server emulation;
- **IoT developers**: cloud platform emulation, uplink/downlink frame verification;
- **Host software / firmware developers**: a test peer while developing a TCP client;
- **Network operations staff**: verifying port listening and connection states;
- **Technology enthusiasts**: experience TCP server listening and concurrency with zero code.

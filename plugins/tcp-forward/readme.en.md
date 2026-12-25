# TCP Forwarder

[中文文档](./readme.md)

> A TCP port forwarding / port mapping tool — transparently forwards local port TCP traffic to a target server, with multi-mapping management, Socks5 proxy, connection monitoring, traffic statistics, and configuration import/export.

---

## 1. Overview

**TCP Forwarder** is the built-in TCP port forwarding tool of Liangyou Industrial Control Assistant (ICMaster). It listens on a local port and **transparently** forwards TCP connections arriving there to another target server — port mapping, port proxying, and traffic tunneling.

The value of port forwarding: **redirect traffic elsewhere without changing device configuration or network topology**.

Typical examples:

- A device is hard-coded to connect to `192.168.1.10:502`, but the real service has moved to another machine — a local forward solves it;
- An internal service must be reachable from outside without exposing its real port;
- The target service must be reached through a Socks5 proxy (e.g., cross-region integration).

### Feature Overview

| Feature | Description |
|---|---|
| Parallel mappings | Multiple forwarding rules at once, each enabled/disabled independently |
| IPv4 / IPv6 | Local bind address can be IPv4 or IPv6 |
| Socks5 proxy | Optional forwarding through a Socks5 proxy (username/password authentication supported) |
| Real-time monitoring | Each mapping shows its connection count; each client shows sent/received bytes |
| Config persistence | Save/load all mappings in one click (`.fwd` file, JSON format) |
| Port conflict detection | Port occupancy is checked when adding a mapping, preventing misconfiguration |
| High-performance core | Built on the HPSocket event-driven engine, supporting high-concurrency connections |

---

## 2. Core Features

### 1. Multiple Mapping Rules

- Maintain **multiple forwarding rules** at once; each row shows status (Enable/Disable), local bind address and port, target address and port, current connection count, and remark;
- Supports **add / edit / enable / disable / delete** from both toolbar buttons and the right-click menu; double-clicking a row edits it quickly;
- Adding a rule checks for port conflicts and warns if the local port is already used by an enabled mapping.

### 2. Flexible Network Binding

- Bind address supports **IPv4 / IPv6**, with quick selection from local adapter IPs (including `0.0.0.0` for any address and `127.0.0.1` for loopback);
- The target address must be a **valid IP address** (domain names / hostnames are not supported).

### 3. Socks5 Proxy Forwarding

Each mapping can optionally use a **Socks5 proxy**:

- Enter proxy host and port, with optional username/password authentication;
- When enabled, all forwarded traffic is relayed through the proxy — useful when an egress proxy is required.

### 4. Connection-Level Real-Time Monitoring

- **Mapping list**: each mapping shows its current connection count (Conn Count) live;
- **Client list**: selecting a mapping lists all its clients below: `client address | sent bytes | received bytes | connection time`;
- Disconnected clients are removed automatically; the traffic statistics are thread-safe and refreshed in real time.

### 5. Configuration Import/Export

- All mapping rules can be saved to a `.fwd` file (JSON) in one click and loaded back with one click;
- Loading several rules starts them one by one, handy for quickly restoring a whole forwarding setup on site.

---

## 3. Application Scenarios

### Scenario 1: Device Configuration Is Fixed but the Service Must Move (Classic Industrial Case)

A field device (PLC, gateway) has a hard-coded server address (e.g., `192.168.1.10:502`), but the real service has migrated elsewhere. Run port forwarding on a PC in the device's subnet:

```
device ──> this PC:502 ──forward──> new server:502
```

The device connects to the new service with no changes at all.

### Scenario 2: Publishing an Internal Service

An internal service (database, HMI web page, proprietary TCP service) needs to be reachable from an external network. Forward a port on the gateway host to map an external port onto the internal service, avoiding exposing the internal address directly.

### Scenario 3: Cross-Subnet / Cross-Region Integration

When two networks cannot reach each other directly, a relay host with port forwarding bridges their TCP services; combined with a **Socks5 proxy**, traffic can further reach services inside a target network through a proxy server.

### Scenario 4: Debugging Traffic with a Bypass

Insert a forwarding rule between a device and the real server and watch the sent/received byte counts in the client list: direction and volume become visible without interrupting communication. Pair with a packet capture for deeper analysis.

### Scenario 5: Temporary NAT Substitute

When router/firewall port mapping is inconvenient to change, software forwarding on an internal PC temporarily achieves the same effect as NAT.

---

## 4. Quick Start

### Step 1: Open the Plugin

Find **TCP Forwarder** in the plugin tree on the left of the main window and create an instance.

### Step 2: Add a Mapping

Click **Add** on the toolbar (or right-click the list → add) and fill in the dialog:

| Parameter | Description | Example |
|---|---|---|
| IP Type | IPv4 / IPv6 | IPv4 |
| Local Host | Local bind address (pick from local IPs or type) | `0.0.0.0` |
| Local Port | Local listening port | `502` |
| Remote Host | Target server address (must be a valid IP) | `192.168.1.100` |
| Remote Port | Target server port | `502` |
| Max Connection | Maximum connections (range 1–2000) | `1000` |
| Socks5 Proxy | Optional; when checked, configure proxy host/port/user/password | — |
| Remark | Note for managing multiple rules | Line 1 PLC |

### Step 3: Start Forwarding

The mapping starts automatically after being added (or select it and click Enable). The Status column shows green **Enable** and the connection count starts updating live.

### Step 4: Verify Forwarding

Initiate a connection from the device side and observe:

- Conn Count in the mapping list increases;
- A new client appears in the client list, with byte counts growing as traffic flows.

### Step 5: Save Configuration

Click **Save** to write a `.fwd` file; next time click **Load** to restore everything.

---

## 5. Feature Details

### Mapping List Columns

| Column | Description |
|---|---|
| No. | Row number (renumbered automatically) |
| Status | Enabled state: green Enable / red Disable |
| Local Host | Local bind address |
| Local Port | Local listening port |
| Remote Host | Target address |
| Remote Port | Target port |
| Conn Count | Current active connections |
| Remark | Note |

### Client List Columns

| Column | Description |
|---|---|
| No. | Row number |
| Client Host | Client address `IP:port` |
| Sent Bytes | Cumulative bytes sent on this connection (client → target) |
| Received Bytes | Cumulative bytes received on this connection (target → client) |
| Connection Time | Time the connection was established |

### Right-Click Menu

- **Edit**: edit the selected mapping (same as double-clicking the row);
- **Enable / Disable**: enable or disable the selected mapping;
- **Delete**: delete the selected mapping (with confirmation).

### Port Conflict Warnings

When adding a mapping, if the local bind address + port duplicates an already enabled mapping, a warning appears and the action is refused, so rules never fight over one port. Enabling an existing mapping does not run this check; if the port is occupied, the start failure is reported instead.

---

## 6. Advanced Usage and Tips

1. **Verify transparency**: forwarding is transparent — to the device it is just another TCP port; to the target server the traffic now comes from the forwarding host. Run TCP Server on the target machine to quickly verify the forwarding path;
2. **Socks5 proxy scenarios**: when the target server lives behind a reachable proxy, check Socks5 and fill in the proxy. Note: mappings with a proxy report traffic statistics the same way as plain forwarding;
3. **Configuration backup**: keep separate `.fwd` files for different forwarding setups and back them up; restore with one click during recovery;
4. **Batch enable/disable**: multi-select mappings to enable or disable them together — convenient when switching between test and production environments;
5. **Watch connection counts**: when devices reconnect periodically, fluctuations in Conn Count reflect link stability.

---

## 7. Technical Principles (for Engineers)

### Forwarding Engine

Built on the **HPSocket event-driven engine** `TcpPortForwarding` component:

```
TcpPortForwarding
   ├─ LocalBindAddress / LocalBindPort   local listening endpoint
   ├─ TargetAddress / TargetPort         target endpoint
   ├─ MaxConnectionCount                 maximum concurrent connections
   └─ ProxyList                          optional Socks5 proxy chain

Data flow:
Client ──> [Server listener] ──Agent forward──> Target
        <── [Server response] <──Agent forward── Target
```

### Key Design Points

- **Fully asynchronous callbacks**: four events — `OnServerAccept` (client connects), `OnServerReceive` (uplink), `OnAgentReceive` (downlink), `OnServerClose` (connection closed) — drive all forwarding and statistics, with no blocking synchronous IO;
- **Per-client traffic statistics**: `ForwardClient` accumulates sent/received bytes with `Interlocked` atomic operations (`AddSendByte` / `AddReceiveByte`) to stay accurate across threads; the UI coalesces refreshes (`_bytesRefreshPending`) so high traffic causes at most one repaint batch instead of constant redraws;
- **Immutable configuration**: `PortForwardConfig` is an immutable record; editing constructs a new config and applies it via `ApplyConfig`. If the mapping is running, it is stopped and restarted with the new config so configuration changes do not alter forwarding semantics;
- **ProxyList**: HPSocket supports a proxy chain (a single Socks5 hop here); `Socks5Proxy` holds host/port/username/password and is null for direct connections;
- **Lifecycle**: `Dispose` unbinds events, stops forwarding, and clears the client dictionary to prevent leaks.

---

## 8. FAQ

**Q1: A mapping fails to start with a message that the port may be occupied?**
The local port is already used by another program or another enabled mapping. Change the Local Port or disable the conflicting mapping first.

**Q2: Forwarding is established but the target server receives nothing?**
Check: target address/port are correct (must be a valid IP, no domain names); the Socks5 proxy is reachable; the target service is listening. The Sent/Received byte counts in the client list also show which leg the data is stuck on.

**Q3: Binding 0.0.0.0 versus a specific IP?**
`0.0.0.0` listens on all local IPv4 addresses (every adapter), reachable from any adapter. Binding a specific IP only accepts traffic on that adapter — more secure, but more restrictive.

**Q4: Connections fail after enabling the Socks5 proxy?**
Confirm the proxy host/port are reachable and credentials are correct; other proxy variants (such as Socks4) are not supported.

**Q5: Do the byte counts in the client list keep growing?**
Yes — they are cumulative sent/received bytes for that connection since it was established. The entry disappears when the connection closes.

---

## 9. Collaboration with Other Plugins

| Plugin | How they work together |
|---|---|
| TCP Server | Run TCP Server on the target machine to verify the forwarding path |
| TCP Client | Connect TCP Client to the local forwarded port to verify end-to-end forwarding |
| Network Scanner | Scan the local port to confirm the forwarding listener is active |
| Modbus Master | Read/write test a Modbus TCP service reached through the forward |

---

## 10. Target Audience

- **Industrial control engineers**: service migration when device addresses are fixed; cross-subnet integration;
- **Network operations staff**: port mapping, intranet penetration, proxy egress debugging;
- **IoT developers**: relays between devices and platforms; traffic bypass for debugging;
- **System integrators**: quickly building temporary port mapping setups on site;
- **Technology enthusiasts**: an intuitive tool for understanding TCP forwarding and proxying.

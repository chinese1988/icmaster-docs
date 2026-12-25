# UDP Multicast

[中文文档](./readme.md)

> A UDP multicast debugging tool for one-to-many multicast communication in industrial control and IoT scenarios.
> Supports joining a multicast group, dual channels for multicast send and unicast send, TTL control, multicast loopback switch, maximum datagram size, and dual-stack configuration.

---

## 1. Overview

**UDP Multicast** is the built-in UDP multicast debugging tool of Liangyou Industrial Control Assistant (ICMaster). It is used for one-to-many UDP communication debugging within a multicast group.

**Multicast** is "one-to-a-group" communication: the sender sends data to a **multicast group address** (a class D address between `224.0.0.0` and `239.255.255.255`), and every member that has joined that group — across subnets and routers — receives it. It is more graceful than broadcast: only hosts that are interested join the group, so network traffic is more controllable.

Typical multicast uses in industrial control and IoT:

- Multiple devices/hosts **subscribing to the same data source** (e.g., production-line status synchronization);
- Device **auto-discovery** and **multicast registration**;
- Audio/video streams and bulk data distribution.

UDP Multicast provides all of this in one window:

- **Multicast receive**: join a group and receive everything sent to it;
- **Multicast send**: send to the group (TTL controllable, local loopback supported);
- **Unicast send**: send to any given target on the same port, without opening another plugin;
- **Multiple instances**: join several multicast groups at once and simulate multiple subscribing nodes.

### Feature Overview

| Feature | Description |
|---|---|
| Join multicast group | Enter a class D address (224.0.0.0–239.255.255.255) to join |
| Multicast send | Send data to the multicast group (SendCast) |
| Unicast send | Send to a specified IP:port from the same instance (Send) |
| TTL control | Set the datagram's time-to-live (0–255, default 1) to control propagation scope |
| Multicast loop | Optionally receive your own multicast data |
| Datagram size | Configurable maximum datagram size (MaxDatagram) |
| Dual stack | Optionally enable dual stack (IsDualStack) |
| Dual-mode send/receive | Independent Hex / Text radio buttons for send and receive; seven encodings including UTF-8 and GBK (CP936) |
| Address validation | Automatically validates the multicast address to prevent mistyping |

---

## 2. Core Features

### 1. Joining a Multicast Group

- Enter a multicast group address (`224.0.0.0 ~ 239.255.255.255`) and a local port, then click **Listen** to join;
- Once joined, data sent by any member of the group is received;
- Invalid addresses or addresses outside the class D range produce a clear error message to prevent misconfiguration.

### 2. Multicast Send

- Click **Multicast Send** to send the content of the send box to the current multicast group;
- A TTL (time to live) can be configured to control how many routers the datagram may cross:
  - TTL=1: local subnet only;
  - Larger TTL: can propagate across routers.

### 3. Unicast Send (Built In)

- From the same instance, fill in the target IP and port and click **Unicast Send** to send unicast data to that target;
- Multicast and unicast share the same send input box, so switching targets costs nothing.

### 4. Loopback Control

- With **Multicast Loop** checked, the local machine also receives the multicast data it sends;
- Unchecked, locally sent data is not looped back, simulating a publisher that only sends.

### 5. Advanced Network Parameters

- **Max Datagram**: maximum datagram size; oversized data is truncated or fails to send. Configure it according to your protocol's needs;
- **Dual Stack**: enables dual-stack handling for IPv4/IPv6 scenarios.

---

## 3. Application Scenarios

### Scenario 1: Production-Line Status Synchronization (Core Scenario)

Several production-line devices join the same multicast group (e.g., `239.255.1.1:5000`); the host sends status commands to the group and all devices receive and act on them simultaneously. UDP Multicast can:

- Join the group as a debugging member and watch how devices interact over multicast;
- Act temporarily as the sender and push test commands to the whole group;
- Verify that multicast frames reach every member (membership validation).

### Scenario 2: Device Auto-Discovery

A device sends a "discovery request" to the multicast group when it comes online and the server replies. With UDP Multicast:

- Simulate the device's discovery frame and observe the server's response;
- Capture the server's discovery response and check its format.

### Scenario 3: Multimedia and Bulk Data Distribution Testing

Multicast is common for audio/video streams and bulk configuration distribution. UDP Multicast lets you watch whether multicast data arrives (checking integrity in Hex mode) and verify that multicast network settings (switch IGMP snooping, etc.) are effective.

### Scenario 4: Cross-Subnet Multicast Verification

In networks configured with multicast routing (e.g., PIM), use TTL control to verify whether multicast data can cross routers.

### Scenario 5: Protocol Teaching

Multicast is the best example of a "one-to-many" network model. UDP Multicast plus several UDP Unicast instances demonstrates visually "send once, each member gets a copy".

---

## 4. Quick Start

### Step 1: Open the Plugin

Find **UDP Multicast** in the plugin tree of the main window and create an instance.

### Step 2: Configure Multicast Parameters

The parameter area on the right has two tabs, **Multicast** and **Unicast**; multicast parameters live in the Multicast tab:

| Parameter | Description | Example |
|---|---|---|
| Multicast Group | Multicast group address (class D) | `239.255.1.1` |
| Port | Local port / multicast data port | `5000` |
| TTL | Time to live | `1` (local subnet) |
| Multicast Loop | Whether to receive your own data | Off by default |
| Max Datagram | Maximum datagram size | `1472` (typical Ethernet MTU value) |

### Step 3: Join the Group

Click **Listen**; the log shows:

```
2026-08-04 10:00:00.000 Listening...
2026-08-04 10:00:00.000 Started
```

### Step 4: Receive Multicast Data

When other members send data, the log shows:

```
RX<-[192.168.1.50:5000](8 bytes):
01 03 00 00 00 02 c4 0b
```

### Step 5: Send Multicast

Enter content in the send area and click **Multicast Send**. If Multicast Loop is checked, the local log receives your own data; otherwise only other members see it.

### Step 6: Send Unicast (Optional)

Switch to the **Unicast** tab, fill in **Dest IP / Dest Port**, and click **Unicast Send**.

---

## 5. Feature Details

### Parameter Reference

| Parameter | Details |
|---|---|
| Multicast Group | Multicast group address. Must be within `224.0.0.0 ~ 239.255.255.255` (class D). `224.0.0.x` is reserved for local link (not routed); debugging generally uses `239.x.x.x` (administratively scoped, most common) |
| Port | Multicast port, bound when joining; shared by send and receive |
| TTL | Datagram time-to-live, default 1 (local subnet). Increase for cross-subnet multicast according to router hops |
| Multicast Loop | When checked, locally sent multicast data loops back to this machine (for self-tests); unchecked, your own sends are not received |
| Max Datagram | Maximum bytes per UDP datagram. On Ethernet, stay within 1472 (IPv4) to avoid fragmentation |
| Dual Stack | Dual-stack mode, supports IPv4/IPv6 multicast |

### Send Buttons

- **Multicast Send**: send to the multicast group (all members receive);
- **Unicast Send**: send to a specified unicast target (one-to-one).

### Send/Receive Modes and Encoding

Send and receive each have a **Hex / Text** radio pair that do not affect each other:

- **Hex**: input is parsed as hexadecimal (spaces, line breaks, and `0x`, `,`, `-`, `:` separators are ignored automatically); illegal characters are reported with their exact position; the receive side shows hex bytes;
- **Text**: text is converted to bytes using the selected Encoding and sent, and decoded with the same encoding on receive — suitable for AT commands, text protocols, and Chinese frames (choose `GBK (CP936)` for GBK frames);
- When both sides are set to Hex, the **Encoding** dropdown is greyed out — encoding only applies to text.

> Tip: when hex frames look garbled, switch to Hex to inspect the raw bytes; when text protocols show question marks or boxes, first check whether the encoding matches the device.

### Log Format

- `TX->[multicast address or unicast target](N bytes):` — outgoing record;
- `RX<-[sourceIP:port](N bytes):` — incoming record with the member it came from;
- Logs carry millisecond timestamps and are colored by event: send blue, receive green, error red, status black.

### Runtime Constraints

- Once the group is joined, parameters such as port, multicast address, TTL, loopback, datagram size, and dual stack are locked;
- Before listening starts, both send buttons are disabled; clicking them shows `Not Started`.

---

## 6. Advanced Usage and Tips

1. **Loopback self-test**: check Multicast Loop and send a multicast; if the log shows your own data, local multicast send/receive works at the network level;
2. **Validate membership**: join several computers to the same group, send from A, receive on B/C — if only some receive, check switch IGMP snooping and router multicast routing;
3. **TTL debugging**: during cross-subnet tests, start from TTL=1 and raise it step by step to find why multicast stays inside the local subnet;
4. **Protocol compatibility**: some devices hard-code `239.x.x.x` group addresses; confirm against the device manual before configuring;
5. **Two instances side by side**: one with loopback on, one off, to see the effect of the setting and better understand multicast semantics.

---

## 7. Technical Principles (for Engineers)

### Communication Model

Built on Smart.Ports `UdpConfig.CreateMultiCastConfig(address, port, castAddress, ttl, isLoopback)` / `IUdpPort`:

```
UdpConfig.CreateMultiCastConfig("0.0.0.0", port, group, ttl, loop)
   │  with { MaxDatagramSize, IsDualStack }   append advanced options
   │  port.Open()      bind port + join group (JoinMulticastGroup)
   │  SendCast()       send to the multicast group
   │  Send()           send unicast to a specified endpoint
   ▼
event callbacks → logs
```

### Key Design Points

- **Address validation**: before opening, the multicast address must fall in `224.0.0.0 ~ 239.255.255.255` (first octet 224–239), ruling out "unicast address used as multicast" mistakes at the source;
- **Multicast send semantics**: `SendCast()` sends through the OS multicast socket, with TTL taken from the configuration; on receive, `JoinMulticastGroup` joins the group and the kernel handles multicast filtering;
- **Shared port for unicast/multicast**: one `IUdpPort` supports both `Send` (explicit endpoint) and `SendCast` (multicast group), so you can send unicast to a specific member while debugging multicast;
- **Loopback control**: `isLoopback` decides whether the host receives its own multicast packets (the IP_MULTICAST_LOOP socket option); off by default to emulate a pure publisher;
- **Datagram size**: `MaxDatagramSize` sets the receive buffer limit; oversized datagrams are dropped or truncated — for unfragmented Ethernet transport, stay below MTU minus IP/UDP headers (about 1472 bytes for IPv4).

---

## 8. FAQ

**Q1: Which multicast addresses are rejected?**
Any address that is not class D (first octet outside 224–239) is rejected. Unicast and broadcast addresses cannot be used for multicast.

**Q2: No multicast data is received?**
Check in order: ① the local port matches the multicast data port; ② the host has joined the group; ③ switch IGMP snooping is enabled and configured correctly (otherwise multicast may be treated as broadcast or dropped); ④ the sender's TTL is high enough (for cross-subnet traffic); ⑤ the firewall allows multicast (UDP 224/239 range).

**Q3: My own multicast sends are not visible locally?**
If Multicast Loop is unchecked, the host does not receive its own multicast data — this is expected behavior, not a fault.

**Q4: Multicast data is fragmented and arrives incomplete?**
Datagrams larger than the path MTU may be fragmented and lost. Adjust Max Datagram and the payload length so frames stay within the MTU.

**Q5: How is multicast different from broadcast?**
Broadcast goes to **all** hosts on the subnet (255.255.255.255 or the subnet broadcast address); multicast goes only to **members of the group**. Multicast can cross subnets, uses less bandwidth, and is the more controllable way to reach many receivers.

---

## 9. Collaboration with Other Plugins

| Plugin | How they work together |
|---|---|
| UDP Unicast | After discovering devices via multicast, talk to them one-to-one with unicast |
| UDP Broadcast | Compare the reach and membership behavior of multicast versus broadcast |
| Network Scanner | Confirm the relevant hosts are online before multicast tests |
| Modbus Master | Verify protocol frames in the rare Modbus-over-multicast scenario |

---

## 10. Target Audience

- **Industrial control engineers**: production-line multicast synchronization and discovery debugging;
- **IoT developers**: multicast reporting/commands and bulk configuration distribution;
- **Network engineers**: validating multicast networks (IGMP / multicast routing);
- **Audio/video and distribution developers**: multicast stream transport tests;
- **Technology enthusiasts**: understanding "one-to-many" multicast communication.

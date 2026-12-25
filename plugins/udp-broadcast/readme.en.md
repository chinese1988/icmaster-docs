# UDP Broadcast

[中文文档](./readme.md)

> A UDP broadcast debugging tool for LAN one-to-many broadcast communication in industrial control and IoT scenarios.
> Supports automatic or manual broadcast address configuration, dual channels for broadcast send and unicast send, maximum datagram size, and dual-stack configuration.

---

## 1. Overview

**UDP Broadcast** is the built-in UDP broadcast debugging tool of Liangyou Industrial Control Assistant (ICMaster). It broadcasts data to **all hosts** on the local network and receives broadcast data.

**Broadcast** is "one-to-all" communication: the sender sends data to a broadcast address (such as `255.255.255.255` or a subnet-directed broadcast address), and every receiving host on the subnet gets it. It needs **no multicast configuration and no group membership** — the simplest possible one-to-many mechanism.

Typical uses of broadcast:

- Device/service **auto-discovery** (the first step of many protocols is a broadcast probe);
- **Bulk delivery** of configuration and commands within a LAN;
- Periodic broadcasts such as time synchronization and status announcements.

UDP Broadcast provides:

- **Broadcast receive**: bind a port and receive broadcast data on the LAN;
- **Broadcast send**: send to a broadcast address (default `255.255.255.255`, or a specific broadcast address);
- **Unicast send**: send unicast to a given target from the same instance;
- **Multiple instances**: listen on several ports at once and simulate several receiving nodes.

### Feature Overview

| Feature | Description |
|---|---|
| Broadcast receive | Bind a local port and receive LAN broadcast data addressed to it |
| Broadcast send | Send data to a broadcast address (default 255.255.255.255) |
| Unicast send | Send unicast to a specified IP:port from the same instance |
| Optional broadcast address | Leave empty for the default broadcast address, or specify a subnet broadcast address |
| Datagram size | Configurable maximum datagram size (MaxDatagram) |
| Dual stack | Optionally enable dual stack (IsDualStack) |
| Dual-mode send/receive | Independent Hex / Text radio buttons for send and receive; seven encodings including UTF-8 and GBK (CP936) |
| Zero configuration | No group to join, no membership management — open and use |

---

## 2. Core Features

### 1. Broadcast Receive

- After binding a local port, all LAN data sent to **the broadcast address + that port** is received;
- Receive logs show the source host, e.g., `RX<-[sourceIP:port](N bytes):`;
- Good for observing devices' broadcast reports and broadcast probes.

### 2. Broadcast Send

- Click **Broadcast Send** to broadcast the send box content to every host on the LAN;
- Broadcast address:
  - Empty: uses the default `255.255.255.255` (limited broadcast, all hosts on the local subnet);
  - Manually entered: can specify a subnet-directed broadcast address (e.g., `192.168.1.255`), broadcasting only to that subnet.

### 3. Unicast Send (Built In)

- Fill in the target IP and port and click **Unicast Send** to send unicast to that target;
- Broadcast and unicast share the send box, so switching during debugging is effortless.

### 4. Datagram Size and Dual Stack

- **Max Datagram**: maximum datagram size; oversized datagrams may be dropped;
- **Dual Stack**: dual-stack mode for IPv4/IPv6 environments.

---

## 3. Application Scenarios

### Scenario 1: Device Auto-Discovery (Most Common in Industrial Control / IoT)

Devices on the LAN broadcast "who am I, where am I" at startup (e.g., `Who is server?`), and the host replies. UDP Broadcast lets you:

- Listen on the device broadcast port and watch devices announce themselves;
- Send a discovery broadcast and test whether the server responds;
- Verify the format and content of broadcast frames.

### Scenario 2: Bulk LAN Command Delivery

To deliver the same command to every device on the LAN (bulk time sync, bulk configuration):

- Broadcast once with UDP Broadcast; all devices receive it at the same time;
- Watch the responses and verify broadcast coverage.

### Scenario 3: Broadcast Protocol Debugging

Many industrial/IoT protocols rely on broadcast (e.g., DL/T 645 concentrator time sync, NTP broadcast, proprietary discovery protocols). Use UDP Broadcast to observe and simulate broadcast frames, and tools such as Modbus Parse to recover protocol meaning.

### Scenario 4: Network Connectivity Troubleshooting

Whether a broadcast is reachable quickly reflects the state of the Layer 2 network. Send broadcast test packets with UDP Broadcast and see which hosts receive them to locate network isolation, VLAN partitioning, and similar issues.

### Scenario 5: Protocol Teaching

Broadcast is the most intuitive "one-to-many" model. One broadcast plus several listening instances demonstrates "send once, the whole LAN receives".

---

## 4. Quick Start

### Step 1: Open the Plugin

Find **UDP Broadcast** in the plugin tree of the main window and create an instance.

### Step 2: Configure Parameters

The parameter area on the right has two tabs, **Broadcast** and **Unicast**; the broadcast address, maximum datagram length, and dual-stack mode are in the Broadcast tab:

| Parameter | Description | Example |
|---|---|---|
| Broadcast IP | Broadcast address; empty means 255.255.255.255 | Empty or `192.168.1.255` |
| Port | Local port / broadcast data port | `5000` |
| Max Datagram | Maximum datagram size | `1472` |

### Step 3: Open the Port

Click **Listen**; the log shows:

```
2026-08-04 10:00:00.000 Listening...
2026-08-04 10:00:00.000 Started
```

### Step 4: Receive Broadcasts

When a LAN host broadcasts to `Port 5000`, the log shows:

```
RX<-[192.168.1.50:40000](8 bytes):
01 03 00 00 00 02 c4 0b
```

### Step 5: Send Broadcast

Enter content and click **Broadcast Send**; every host on the LAN (listening on the same port) receives it.

### Step 6: Send Unicast (Optional)

Switch to the **Unicast** tab, fill in Dest IP / Dest Port, and click **Unicast Send**.

---

## 5. Feature Details

### Choosing the Broadcast Address

| Method | Broadcast address | Scope |
|---|---|---|
| Empty (default) | `255.255.255.255` | All hosts on the local subnet (limited broadcast) |
| Manual | e.g., `192.168.1.255` | Broadcast to the subnet of that IP only (directed broadcast) |

> Tip: most routers do not forward broadcasts (IPv4 broadcast does not cross subnets by default). Broadcast is generally for use **within one LAN**.

### Send Buttons

- **Broadcast Send**: send to the broadcast address (all hosts receive);
- **Unicast Send**: send unicast to a specified target.

### Send/Receive Modes and Encoding

Send and receive each have a **Hex / Text** radio pair that do not affect each other:

- **Hex**: input is parsed as hexadecimal (spaces, line breaks, and `0x`, `,`, `-`, `:` separators are ignored automatically); illegal characters are reported with their exact position; the receive side shows hex bytes;
- **Text**: text is converted to bytes using the selected Encoding and sent, then decoded with the same encoding on receive — suitable for AT commands, text protocols, and Chinese frames (choose `GBK (CP936)` for GBK frames);
- When both are set to Hex, the **Encoding** dropdown is greyed out — encoding only applies to text.

> Tip: when hex frames look garbled, switch to Hex to inspect raw bytes; when text protocols show question marks or boxes, first check whether the encoding matches the device.

### Log Format

- `TX->[broadcast address or unicast target](N bytes):` — outgoing record;
- `RX<-[sourceIP:port](N bytes):` — incoming record with its source;
- Logs carry millisecond timestamps and are colored: send blue, receive green, error red, status black.

### Runtime Constraints

- While listening, the broadcast address, maximum datagram length, dual-stack mode, and local port are locked; the Unicast tab's target address and port can still be changed at any time;
- Before listening starts, the send buttons are disabled; clicking them shows `Not Started`.

---

## 6. Advanced Usage and Tips

1. **Broadcast discovery + unicast communication**: discover devices by broadcast, then talk to the target by unicast — a classic two-step flow in many industrial protocols, covered by UDP Broadcast and UDP Unicast;
2. **Verify broadcast coverage**: listen on the same port on two LAN hosts, broadcast from A, and check whether B receives it. If not, check switch port isolation, VLANs, and firewalls;
3. **Directed broadcast tests**: on a multi-homed machine, use a subnet-directed broadcast address to scope the broadcast precisely;
4. **Beware broadcast storms**: broadcasts add processing load to every host on the LAN. Use them sparingly on production networks and stop as soon as debugging is done;
5. **Datagram size**: keep broadcast datagrams within the MTU (about 1472 bytes) to avoid fragmentation loss and incomplete frames at the receiver.

---

## 7. Technical Principles (for Engineers)

### Communication Model

Built on Smart.Ports `UdpConfig.CreateBroadcastConfig(address, port, broadcastAddress)` / `IUdpPort`:

```
UdpConfig.CreateBroadcastConfig("0.0.0.0", port, castAddress)
   │  castAddress empty → framework defaults to 255.255.255.255
   │  with { MaxDatagramSize, IsDualStack }
   │  port.Open()       bind port, enable broadcast send/receive
   │  SendCast()        send to the broadcast address
   │  Send()            send unicast to a specified endpoint
   ▼
event callbacks → logs
```

### Key Design Points

- **Broadcast address may be null**: `CreateBroadcastConfig` accepts a null broadcast address and falls back to `255.255.255.255`, balancing convenience and precision;
- **Broadcast socket option**: sending broadcast data requires the `SO_BROADCAST` socket option, handled inside the underlying `IUdpPort` — the key difference from ordinary UDP sending;
- **Directed broadcast**: when a subnet broadcast address (e.g., `192.168.1.255`) is given, the datagram is broadcast only within that subnet, useful in multi-subnet environments;
- **Receive semantics**: after binding `0.0.0.0` + port, both broadcast and unicast data arriving on that port raise `OnReceive`, with `UdpDataEventArgs.Remote` telling the source.

---

## 8. FAQ

**Q1: The broadcast is sent but other hosts do not receive it?**
Check: whether the other hosts are on the same subnet; whether they listen on the same port; whether the firewall allows it; whether the switch does port isolation or VLAN separation (broadcast does not cross VLANs); some wireless APs isolate clients by default (AP isolation), which also blocks broadcast.

**Q2: Can broadcast cross subnets?**
Not by default. IPv4 broadcast does not cross routers. For cross-subnet one-to-many, use multicast (UDP Multicast) or unicast.

**Q3: I do not receive my own broadcast?**
Whether the local host receives its own broadcast depends on the OS and socket configuration. To self-test, open a UDP Unicast instance listening on the same port.

**Q4: Broadcast or multicast?**
Need to notify everyone indiscriminately → broadcast; only some hosts (controllable membership) → multicast; cross-subnet → multicast (with multicast routing) or unicast.

**Q5: What if the broadcast address is wrong?**
If the format is invalid (not a valid IP), the tool rejects it before starting and reports the problem. If it is a valid IP that is not a broadcast address (e.g., a normal host IP), the data is simply sent to that host. Broadcast addresses look like `x.x.x.255` or `255.255.255.255`.

---

## 9. Collaboration with Other Plugins

| Plugin | How they work together |
|---|---|
| UDP Unicast | Discover devices by broadcast, then switch to unicast (the classic two-step flow) |
| UDP Multicast | Use instead of broadcast when membership must be controllable or traffic must cross subnets |
| Network Scanner | Confirm target hosts are online before broadcast tests |
| Modbus Parse | Decode Modbus-style frames received via broadcast |

---

## 10. Target Audience

- **Industrial control engineers**: device auto-discovery and bulk LAN command debugging;
- **IoT developers**: device online announcements and discovery protocol debugging;
- **Network operations staff**: broadcast coverage and network isolation troubleshooting;
- **Protocol developers**: observing and simulating broadcast-based protocols;
- **Technology enthusiasts**: understanding "one-to-all" broadcast communication.

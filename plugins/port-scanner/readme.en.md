# Network Scanner (Host Discovery / Port Scan / Network Diagnostics)

[中文文档](./readme.md)

> A network troubleshooting tool — quickly map online hosts and open ports on a LAN, and use continuous Ping / Traceroute to locate link jitter and where traffic stalls. Supports multiple IP target formats (single IP / IP range / CIDR), concurrent scanning, automatic port scanning, link diagnostics, result export, and configuration persistence.

---

## 1. Overview

**Network Scanner** is the built-in host discovery, port scanning, and network diagnostics tool of Liangyou Industrial Control Assistant (ICMaster). It combines three capabilities:

1. **Host discovery**: ICMP Ping probes over a list of target IPs to find which hosts are online, plus hostname (reverse DNS) and MAC address (ARP lookup);
2. **Port scan**: TCP Connect scans on specified hosts and ports to find which ports are open, with service names for common ports;
3. **Network diagnostics**: continuous Ping with a latency curve and loss statistics to judge link stability; Traceroute to find which hop is at fault.

These are the basic moves of network troubleshooting:

- **"The device will not connect"** — scan hosts first, see whether it is online;
- **"The port is unreachable"** — scan ports first, see whether it is actually open;
- **"What is on this network?"** — one scan tells you;
- **"Is the link stable, and where does it stall?"** — continuous Ping for jitter and loss, Traceroute for the path.

### Feature Overview

| Feature | Description |
|---|---|
| Multi-format targets | Single IP, IP range (192.168.1.1-100), CIDR (192.168.1.0/24); several rules can be combined |
| Local subnet quick fill | Detects local adapters and lists their CIDR subnets; add to targets in one click |
| Concurrent host discovery | Concurrent Ping + reverse DNS + ARP MAC lookup |
| Automatic port scan | Optionally scan specified ports on online hosts right after discovery |
| Single-host port scan | Scan a single port / port range / custom list on a chosen host |
| Service name lookup | Built-in port-service mapping; Common Ports takes its TCP-able subset; the View list link in the hint shows the full list (port number + service name) |
| Network diagnostics | Continuous Ping (latency curve + loss statistics) and Traceroute (per-hop path, loss, latency) without a packet capture tool |
| Result export | Export scan results to CSV with one click |
| Configuration persistence | Target rules and parameters saved to `.scf` files and loaded next time |

---

## 2. Core Features

### 1. Flexible Target Rules

Three target types; several rules can be combined in one scan:

| Type | Format | Example |
|---|---|---|
| Single IP | `192.168.1.100` | Scan one host |
| IP range | `192.168.1.1-254` or `192.168.1.1-192.168.1.254` | Scan a contiguous range |
| CIDR subnet | `192.168.1.0/24` | Standard subnet notation |

**Local subnet quick fill**: the button detects all local adapters and lists their CIDR subnets (e.g., `192.168.1.0/24`); tick one and add it as a target without typing.

### 2. Concurrent Host Discovery

- Each target IP is probed with **ICMP Ping**;
- Online hosts get a **MAC address** (ARP table lookup, one automatic retry on failure) and a **hostname** (reverse DNS);
- Offline hosts still listed if ARP cache retains their information (marked offline);
- Concurrency is configurable (10–300), default 100 — this is the number of concurrent probes, not OS threads; with async I/O, a measured 300 concurrent probes still ran in fewer than 60 process threads;
- Live progress: `已扫描数/总数，发现主机数，在线数` (scanned/total, discovered hosts, online hosts).

### 3. Automatic Port Scan

When "auto port scan" is checked, after host discovery completes, the specified ports are scanned on **all online hosts**:

- **Common Ports**: the ports in the built-in port-service table that are **reachable over TCP** (currently 320, including HTTP, FTP, SSH, Modbus 502, OPC-UA, databases, RDP, and industrial protocols); the count in the hint follows the mapping table automatically;
- The table holds 368 port entries; UDP-only ports (DHCP, SNMP, SSDP, mDNS, BACnet, PROFINET-RT, EtherCAT, etc.) are **excluded** from Common Ports — TCP probes to them always time out, so keeping them would only waste time. Scan them separately with a custom range when needed;
- **View the scan list**: click the blue View list link in the hint below the dropdown to open the full Common Ports list — port number and service name, filterable by port or service, with copy-selected and copy-all (tab-separated, ready to paste into a spreadsheet);
- Or enter a custom port list (e.g., `80,443,8000-9000`);
- Port scanning is TCP probing and does not include UDP ports;
- More ports take longer: time per host ≈ ceil(ports ÷ threads) × timeout; 320 ports at the default 100 threads takes about 4 seconds;
- Auto port scan is two-level parallelism ("hosts × ports"); peak sockets = online hosts × threads, so do not raise Threads above 100 (Windows offers about 14,000 ephemeral ports);
- Results are grouped by host, and the Ports column in the host list shows each host's open-port count.

### 4. Single-Host Port Scan (Right-Click)

Select a host in the host list, right-click → **Scan TCP Ports**:

- A port-range dialog opens; choose common ports or custom ports (the View list link in the hint shows the list too);
- Scans that host alone without affecting others;
- Results show port number + service name.

### 5. Convenient Operations and Export

Host list right-click menu:

- **Scan TCP Ports**: scan ports on the selected host;
- **Tools → Ping**: open a command-line continuous Ping to that host (`ping -t`);
- **Tools → Diagnostics**: open the **Diagnostics** page with that host's IP filled in, for continuous Ping and Traceroute;
- **Copy Value**: copy the selected row's information to the clipboard.

When the list has no result rows yet, right-clicking shows no menu — none of these actions applies, and the menu would be entirely greyed-out items.

The host list supports filtering by status and IP address and sorting by column. A scan can be stopped at any time; results already found are kept, not cleared.

Scan results can be exported to a **CSV file** (index, status, host name, IP, MAC, open ports).

### 6. Network Diagnostics

Answers two questions: **is the link stable** and **which hop stalls**. Ping and Traceroute share one target (IP or hostname), entered once. When the target is a hostname, IPv4 is preferred to avoid accidentally tracing an IPv6 path in dual-stack environments.

**Continuous Ping — judging stability**

Repeatedly probes the target to observe latency jitter and loss:

- **Latency curve**: plots round-trip latency of the latest 240 probes live, so the jitter trend is obvious; timed-out probes leave a red mark on the baseline and break the line, distinguishing "no reply at all" from "merely high latency";
- **Probe log**: each entry shows time, sequence, status, latency, TTL, and reply address; timeout rows are highlighted, making it easy to see which packets were lost;
- **Cumulative statistics**: `Sent / Received / Loss / Min / Avg / Max` — loss rate and latency floor, mean, ceiling at a glance;
- **Adjustable parameters**: probe interval (default 1000 ms), timeout (default 1000 ms), probe count (0 = forever), packet size (default 32 bytes). Defaults work out of the box; parameters apply only to the current run and reset on exit, never touching configuration files.

**Traceroute — locating the stall**

Traces the path to the target hop by hop to see where latency jumps or where hops stop replying; a trace can be stopped anytime, and hops already found are kept:

- Each hop lists address, loss rate, sent count, and last / average / minimum / maximum latency;
- The hop that reaches the target is highlighted green across the row; hops that never reply show as `*` without preventing later hops from being traced;
- **Early stop after consecutive unresponsive hops** (default 5, can be set to 0 to keep going to the hop limit) avoids waiting in front of an ICMP black hole;
- **No reverse DNS during tracing**: addresses without a PTR record take seconds each to look up, and 30 hops could drag one trace past a minute, so it is permanently disabled;
- **Adjustable parameters**: maximum hops (default 30), per-hop timeout (default 1000 ms), probes per hop (default 3), early-stop threshold for consecutive non-responses.

**Using the results**: right-click → **Copy All / Copy Selected**, or **Ctrl+C** (copies the selection if rows are selected, everything otherwise); copied as tab-separated text with the header row, ready to paste into a ticket or chat.

**Runtime protection**: while either side is probing, target and parameters are locked, so statistics and conclusions cannot drift apart mid-run. Switching to another page does not interrupt a running probe; if a background scan is still running, return to the View page to see progress and **Stop** at will.

---

## 3. Application Scenarios

### Scenario 1: Device Location and Troubleshooting (Core Industrial Case)

When a field device "cannot be found or reached":

1. Run host discovery on the local subnet (e.g., `192.168.1.0/24`) to list online devices and MAC addresses;
2. Identify devices by MAC prefix or hostname;
3. Scan ports on the target device to confirm service ports (502 Modbus, 80 web config) are open;
4. Verify further with Ping / TCP Client.

### Scenario 2: LAN Asset Management

Scan the intranet periodically to keep a list of online devices (IP, MAC, hostname, open ports) for asset inventory and spotting unauthorized devices.

### Scenario 3: Network Fault Troubleshooting

- Tell whether "cannot reach the server" is a host down or a closed port;
- Verify that ports are actually reachable after firewall rules are opened (local port scan);
- Detect IP conflicts (same IP with different MACs);
- On the **Diagnostics** page, run continuous Ping to watch loss and jitter, or Traceroute to see which hop stalls.

### Scenario 4: Security Audit and Self-Check

- Check the intranet for unauthorized high-risk open ports (Telnet 23, SMB 445, RDP 3389...);
- Verify externally exposed ranges match expectations;
- Use service-name lookup to spot risky ports quickly.

### Scenario 5: Operations Inspection

Periodically scan common ports (SSH, HTTP, databases) on server clusters to catch services that went offline.

---

## 4. Quick Start

### Step 1: Open the Plugin

Find **Network Scanner** in the plugin tree of the main window and create an instance.

### Step 2: Add Target Rules

On the **Config** page, add targets by:

- Clicking **Add Rule** and entering a single IP / IP range / CIDR in the dialog;
- Clicking **Quick Fill** and choosing from the subnet list built from local adapters (fastest).

Example: to scan the local subnet, use Quick Fill and choose `192.168.1.0/24`.

### Step 3: Configure Scan Parameters

| Parameter | Description | Default |
|---|---|---|
| Threads | Concurrent probes (10–300) | 100 |
| Timeout | Timeout (100–3000 ms) | 1000 |
| Auto Port Scan | Whether to scan ports after host discovery | optional |
| Auto Port Range | Common ports / custom | Common ports |

### Step 4: Start Scanning

Click **Start**; the view switches to the View page:

- The host list refreshes live (status: Online / Offline);
- Progress bar and status bar show progress;
- With auto port scan enabled, the Ports column shows open-port counts when done.

### Step 5: Deep Scan a Single Host

Select an online host, right-click → **Scan TCP Ports**, choose a port range, and scan; the port list below shows:

```
# | Port | Service
0 | 80   | HTTP
1 | 502  | Modbus
```

### Step 6: Export and Save

- Click **Export** to write host scan results to CSV;
- Click **Save** to store target rules and parameters in a `.scf` file; **Open** restores them next time.

### Step 7: Network Diagnostics (Optional)

1. Open the **Diagnostics** page (or right-click a host → **Tools → Diagnostics** to prefill its IP);
2. Enter the target (shared by Ping and Traceroute), click **Ping** for continuous probes: the curve shows jitter, the statistics show loss and Min / Avg / Max, **Stop** ends at will;
3. Click **Traceroute** to see the path: which hop latency jumps at and which hops show `*`;
4. Right-click results → **Copy All** and paste into a ticket.

---

## 5. Feature Details

### Page Structure

```
┌────────────────────────────────────────────────┐
│  Config page: target rules + scan parameters     │
│  View page:                                      │
│   ├─ Host list (# / Status / IP / Host Name /    │
│   │         MAC / Ports)                         │
│   └─ Port list (# / Port / Service)              │
│  Diagnostics page: network diagnostics           │
│   ├─ Target (shared by Ping and Traceroute)      │
│   ├─ Continuous Ping: latency curve + log + stats│
│   └─ Traceroute: per-hop latency and loss table  │
└────────────────────────────────────────────────┘
```

### Host List Columns

| Column | Description |
|---|---|
| # | Row number (centered) |
| Status | Online / Offline (centered) |
| IP Address | Host IP (left-aligned) |
| Host Name | Reverse-DNS hostname (right-aligned); when no PTR exists Windows echoes the IP as the name and it is shown as-is; if even the echo is absent (typically a routed host without PTR) it shows `-` |
| MAC Address | MAC from ARP (right-aligned); routed devices are not in the local ARP table and show `-` when unavailable |
| Ports | Open-port count for the host after auto port scan (centered) |

### Port List Columns

| Column | Description |
|---|---|
| # | Row number |
| Port | Port number |
| Service | Service name from the built-in table; empty for unknown ports |

### Progress and Status

- Host discovery: `已扫描/总数 IPs, 发现主机数, 在线数`;
- Auto port scan: `Port scanning 192.168.1.100 (1/5 hosts)`;
- Completion summary: `Scan complete. 5 hosts discovered (4 online, 1 offline), 2 with open ports.`

---

## 6. Advanced Usage and Tips

1. **Quick Fill first**: the fastest way to locate devices on your subnet is Quick Fill with the local subnet;
2. **Check the range before scanning**: a /24 (254 hosts) finishes in seconds at default threads; large ranges (e.g., /16) need patience or a narrower range;
3. **Verify services after port scan**: an open port does not mean a healthy service — follow up with TCP Client or Modbus Master;
4. **Offline hosts still inform**: if ARP cache still holds a record, the host is listed (marked offline), helping identify devices that were recently online;
5. **Export CSV for records**: opens directly in Excel for device inventories and inspection logs;
6. **Use responsibly**: port scanning is a routine network management and debugging practice; use it only on **networks you are authorized to test**, never on unauthorized targets.

---

## 7. Technical Principles (for Engineers)

### Scanning Engines

- **Host discovery** (`HostDiscoveryService`): concurrent ICMP Ping via `Parallel.ForEachAsync` (`SmartNetwork.PingAsync`), then `GetMacAddressAsync` (ARP table lookup) and `GetHostNameAsync` (reverse DNS) to enrich device info;
- **Port scan** (`PortScanService`): TCP Connect scanning (`SmartNetwork.DetectTcpPortAsync`) — a full three-way handshake determines whether a port is open; reliable and needs no privileges. Each port has a timeout (default 1000 ms, max 3000 ms; a closed port consumes the whole timeout, so time ≈ ceil(ports ÷ threads) × timeout).

### Diagnostic Engines

- **Continuous Ping** (`ContinuousPingService`): one `Ping` instance loops serially; the period is topped up with "target interval − elapsed in this round" so slow replies do not stretch the cadence; it returns immediately once the probe count is reached without waiting an extra tick; only `IPStatus.Success` counts as a reply;
- **Traceroute** (`TracerouteService`): probes hop by hop with TTL starting at 1 — a router returning **TTL expired** (`TtlExpired`) identifies the hop, and the target's **Echo Reply** (`Success`) means arrival; `0.0.0.0` replies count as no response and show `*`;
- **Early stop**: five consecutive completely unresponsive hops stop the trace (a black hole beyond); once the target is reached, no further probes are sent;
- **Reverse DNS** (permanently off): `TracerouteOptions.ResolveHostNames` defaults to and always stays `false`, and the UI no longer offers a switch — public addresses without PTR took 4–5 seconds each in testing, and 30 hops could drag a trace past a minute. The code path remains: `SmartNetwork.GetHostNameAsync` (with a 30-minute internal cache) would be called **after timing**, so DNS time never counts toward hop latency, wrapped in a `Task.WhenAny` hard timeout as a backstop.

### Key Design Points

- **No administrator privileges**: Traceroute uses Ping's `IcmpSendEcho2` path rather than raw sockets, so it runs on locked-down site machines and inside the Microsoft Store sandbox;
- **`TtlExpired` has `RoundtripTime` fixed at 0** (measured on Windows: 0 three times in a row while the real value was 6–22 ms), so each hop's latency is timed with `Stopwatch`, otherwise the whole table would read 0 ms;
- **IPv4 preferred for hostnames**: in dual-stack environments `Dns.GetHostAddresses` often puts IPv6 first (`www.baidu.com` returned `240e:...` first in testing); handing that to `Ping` can trace an IPv6 path that is "reachable but not the one you expected";
- **Atomic counters and concurrency safety**: completed/discovered/online counts use `Interlocked`/`Volatile`, the result list is protected by `lock`; progress is throttled to one report per 5%;
- **Cancellation semantics**: a `CancellationToken` flows through everything; cancelling **preserves already found results** and exits gracefully (no exception, no clearing);
- **IP range parser** (`IPRangeParser`): parses single IPs, IP ranges (including `192.168.1.1-254`), and CIDR (normalizes the network address, skips network and broadcast addresses; `/31` and `/32` keep all addresses per RFC 3021); a single scan is capped at **10,000 IPs** against misuse;
- **Port list parser** (`PortListParser`): text → port list, supporting `80,443,8000-9000`, deduplicated and sorted, validated to 1–65535;
- **Service mapping table** (`PortServiceMapper`): a static known-port-to-service map (1–1023 plus common high ports) and the **single source** of port knowledge — service names in results and the ports in Common Ports both come from it; adding one mapping extends service-name lookup automatically;
- **Transport annotation** (`PortTransport` / `PortInfo`): table values are "service name + transport layer". Transport is a `[Flags]` enum (`Tcp` / `Udp` / `All`) because many ports offer both TCP and UDP services (53 DNS, 111 RPCbind, 389 LDAP, 2049 NFS, 44818 EtherNet/IP, 3389 RDP...); a single-value enum would lose the dual-stack fact;
- **Common Ports = TCP-able set**: `CommonPorts` is computed in the static constructor by selecting `SupportsTcp` ports in ascending order, so UDP-only semantic ports are excluded automatically with no separate exclusion list. The criterion is "the transport layer actually usable in engineering practice", not a copy of the IANA registry (which registers both tcp and udp for most classic services out of historical habit; copying it would defeat filtering). The criterion and the easily misjudged entries are documented in the class remarks;
- **No hard-coded counts in hints**: port counts come from `PortServiceMapper.CommonPorts.Count`; dialogs share `PortHintText`, so hints follow the table automatically;
- **Configuration persistence**: `ScanConfigFile` + `ConfigManager` serialize rules and parameters to `.scf` (JSON); the form saves automatically on close if bound to a file, preventing lost configuration;
- **Local subnet detection** (`FrmLocalSubnetDialog`): walks local adapters, derives CIDR with the subnet mask, enabling "add my subnet in one click";
- **Diagnostics cancel/reset**: Ping and Traceroute each hold their own `CancellationTokenSource`, cancelled together when the panel is disposed; the running flag (`Interlocked`) must be reset unconditionally in `finally`, otherwise the second click would be blocked by "already running";
- **Toolbar hidden per page**: the Diagnostics page has its own probe and settings controls, so the top toolbar would only be noise there; `UpdateToolbarVisibility()` implements this with `tsMain.Visible = !ReferenceEquals(tabMain.SelectedTab, tpDiagnose)`, and layout fills in via `Dock`. Toolbar availability is page-independent: `Start` / `Stop` depend only on scan state, and switching pages has no effect on a running scan;
- **SunnyUI's `UITextBox.IntValue` setter is unreliable**: setting 400 and reading back still gives 1000 in testing; write parameters through `Text` and read through `IntValue`.

---

## 8. FAQ

**Q1: Scan results are empty — no hosts found?**
Check: at least one target rule was added; the subnet is correct; the local machine and targets are on the same network; the firewall does not block ICMP (some devices disable ping but remain online — port scanning helps there).

**Q2: Why do some online devices show no MAC?**
MAC comes from the local ARP cache. It may be missing right after a device comes online or when the cache entry expired; online hosts are retried once during the scan and left empty if still unavailable (routed devices generally cannot yield a MAC).

**Q3: Is "open" from a port scan always accurate?**
"Open" from a TCP Connect scan means a successful TCP handshake. In rare cases a firewall or proxy may forge responses; it is usually trustworthy, but confirm real communication (e.g., a TCP Client connection test).

**Q4: What thread count is appropriate?**
The default 100 suits 320 Common Ports; usually no change is needed. It is the number of concurrent probes, not OS threads: raising it barely increases CPU or memory — at 300 concurrent probes the process still had fewer than 60 threads, handle count was essentially unchanged, and a whole scan used 1–5% of one core.
The real constraint is the two-level parallelism of auto port scan: peak sockets ≈ online hosts × threads, while Windows offers about 14,000 ephemeral ports, so going above 100 is not advised.
Devices with small connection tables, such as PLCs, may struggle with 100 concurrent SYNs; on networks dense with industrial devices, lower it to 30–50.

**Q5: Why are some ports not found?**
Port scanning only finds **open** ports; ports filtered (DROP) by a firewall appear as "closed". Very large port lists (e.g., 1–65535) also take long — narrow the range as needed.

**Q6: Does scanning affect the network?**
Host discovery uses ICMP and port scanning opens TCP connections, so both generate traffic. Keep ranges and thread counts reasonable to avoid impacting production networks.

**Q7: Traceroute shows `*` hops — is the network down?**
No. `*` means that hop **did not reply to the ICMP time-exceeded message** — many routers and firewalls drop ICMP by default while still forwarding data. As long as later hops or the target reply, the path works. Only five consecutive `*` hops end the trace early with "target not responding (ICMP may be filtered)".

**Q8: Traceroute is sometimes slow, even tens of seconds?**
Each probe on each hop waits the full timeout (default 1000 ms). With several ICMP black holes, 30 hops × 3 probes can take up to 90 seconds in the worst case. To speed up, lower **max hops** or **per-hop timeout**, reduce **probes per hop** from 3 to 1, or lower **early-stop after consecutive non-responses** (default 5). Reverse DNS is permanently off, so there is no extra DNS waiting.

**Q9: Why is the continuous Ping curve broken into segments?**
The curve connects adjacent successful replies in probe order; timed-out probes break the line and draw a red tick on the baseline, distinguishing "no reply" from "high latency". Denser breaks mean a less stable link.

**Q10: The device answers Ping but Traceroute says "not responding"?**
The target may allow Echo Reply but not reply to TTL-expired probes, or the final hop crosses NAT without returning packets. Trust Ping and port scan results; Traceroute indicates the general path only.

---

## 9. Collaboration with Other Plugins

| Plugin | How they work together |
|---|---|
| TCP Client | After a port scan confirms a port is open, verify the service with TCP Client |
| TCP Server | Scan local ports to confirm the service is listening correctly |
| Modbus Master | After confirming port 502 is open, read/write with Modbus Master |
| UDP Unicast | Probe UDP services alongside (port scan focuses on TCP) |
| Serial Monitor | Combine network and serial troubleshooting to locate problems across the whole chain |
| Any communication plugin | Confirm link stability with continuous Ping before business communication; for occasional timeouts check jitter and loss in Diagnostics first |

---

## 10. Target Audience

- **Industrial control engineers**: device location, port and service verification;
- **Network operations staff**: subnet scanning, fault troubleshooting, asset management;
- **IoT developers**: verifying device online status and port availability;
- **Security staff**: intranet asset inventory, risk-port self-checks;
- **Technology enthusiasts**: understand ICMP probing and TCP port scanning.

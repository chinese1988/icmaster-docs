# Modbus Slave

[中文文档](./readme.md)

> A Modbus slave simulator — emulate one or several Modbus slave devices on a PC, supporting Modbus TCP / RTU / ASCII protocols, serial / TCP Server / UDP channels, parallel multi-slave multi-area simulation, and automatic data-change rules.
> An essential tool when debugging masters, learning the protocol, or integrating systems without real hardware.

---

## 1. Overview

**Modbus Slave** is the built-in Modbus slave simulation tool of Liangyou Industrial Control Assistant (ICMaster). It lets a PC act as one (or several) Modbus slave devices, answer master read/write requests, and serve data exactly as you configure.

The most common predicament when debugging Modbus systems: **the device has not arrived, is not on site, or you do not want to risk destructive tests on real hardware**. Modbus Slave exists for this:

- Simulates all **four data areas**: coils (0x), discrete inputs (1x), holding registers (4x), input registers (3x);
- Supports **Modbus TCP / RTU / ASCII** and three channels: serial / TCP Server / UDP;
- **Multiple slaves in parallel**: several data pages in one window can emulate different slave IDs and data areas independently;
- Live tabular display and **online editing** of values, effective immediately;
- Built-in **data simulation**: random values, increment, quick fill, automatic change rules — emulating "device data changing in real time";
- Full protocol behavior: broadcast writes, exception responses (illegal address / illegal value).

### Feature Overview

| Feature | Description |
|---|---|
| Three protocols, three channels | TCP Server / RTU / ASCII × serial / TCP / UDP |
| Four data areas | Coils / discrete inputs / holding registers / input registers |
| Multiple slaves in parallel | Tabs emulate different slaves and data areas |
| Online table editing | Change values directly, effective at once; multiple input formats |
| Data filling | Clear / random / increment / quick range fill |
| Automatic change rules | Auto toggle, auto increment, random change (triggered on read) |
| Master write handling | Answers 05/06/0F/10 write requests and updates the data area |
| Protocol compliance | Illegal address / illegal value return standard exception codes |
| Broadcast | Slave ID=0 broadcast write (no response) |
| One-click frame parsing | Right-click a selected log frame → Modbus Parse |
| Project config | Save/load data areas + auto rules (.mos) |
| Value formats | Decimal / hexadecimal / binary |

---

## 2. Core Features

### 1. Multi-Channel, Multi-Protocol Access

| Channel | Protocol | Description |
|---|---|---|
| TCP Server | Modbus TCP | Listen on a local port (502 recommended by default), wait for masters; multiple concurrent clients |
| Serial Port | Modbus RTU / ASCII | Access the RS-232/485 bus; the master polls on the same bus |
| UDP | Modbus TCP (over UDP) | Modbus carried over UDP |

The channel can be switched in the same window; the protocol suggestion follows the channel (TCP Server → Modbus TCP, serial → Modbus RTU).

### 2. Complete Simulation of Four Data Areas

| Data area | Address range | Function codes |
|---|---|---|
| Coils (0x) | 00001~ | 01 read / 05 write single / 0F write multiple |
| Discrete inputs (1x) | 10001~ | 02 read |
| Input registers (3x) | 30001~ | 04 read |
| Holding registers (4x) | 40001~ | 03 read / 06 write single / 10 write multiple |

Each data page configures slave ID, data type, start address (protocol address), and quantity. Several pages can cover different address areas of one slave or emulate different slave IDs.

### 3. Tabular View and Online Editing

- Three columns: **address | name | value**, refreshed live;
- **Editing a cell directly** writes into the data area immediately — the master sees the new value on its next read;
- Flexible input formats:
  - Booleans (coils / discrete inputs): `true/false`, `1/0`;
  - Registers: decimal (`123`), hexadecimal (`0x7B`), binary (`0b1111011`);
- Display switches among decimal / hexadecimal / binary;
- The name column is editable and can be hidden; the address column can be bold — the UI adapts to your needs.

### 4. Batch Data Operations

One-click operations on the current data page:

- **Clear**: reset all values (coils to 0, registers to 0);
- **Random**: generate random values for all (registers 0–65535);
- **Increment**: fill with an increasing sequence (registers counting up from a start value);
- **Quick Fill** (right-click): specify an **address range** and fill it as random / fixed / incrementing — handy for building large data ranges fast.

### 5. Automatic Change Rules (The Core of Data Simulation)

Any data point can have **automatic change rules** that make "device data" change in real time:

| Mode | Behavior | Suitable for |
|---|---|---|
| Auto Change | Coil/discrete input toggles 0/1 each time the master reads it | Emulating digital state changes |
| Auto Increment | Register increments by 1 on each read (wrapping) | Emulating counters and accumulators |
| Random | Register re-randomizes within a range on each read | Emulating sensor jitter |

Rules advance **when the master reads that address**; no extra threads are needed. Manually editing a value clears its rule, keeping behavior predictable.

### 6. Protocol Compliance and Exception Responses

- Master requests are validated strictly: illegal function codes or illegal data values (quantity over limit, address overflow) return standard Modbus exception responses (codes 01/02/03);
- Reading an address range that does not exist returns **illegal data address**;
- **Broadcast writes** (slave ID=0, no response) are supported and write to all slaves' data areas;
- Multiple concurrent clients over TCP, each connection send/receive handled independently;
- Master writes (05/06/0F/10) update the data area and refresh the UI in real time.

### 7. One-Click Parsing of Logged Frames

Every raw frame exchanged with the master is recorded on the **Message** log page. To inspect a frame:

1. **Select** the frame in the log;
2. Right-click → **Modbus Parse**;
3. The parse window opens and breaks the selected frame down field by field (protocol auto-detected; direction taken from the `RX<-` / `TX->` marker — frames received by the slave are requests, frames sent are responses).

No copy-paste, no manual direction switching: a direct help for learning the protocol and checking master frames.

---

## 3. Application Scenarios

### Scenario 1: Master Program Development (Core Scenario)

Developing host software, acquisition systems, or SCADA programs requires plenty of realistic slave data. With Modbus Slave:

- Emulate several slaves (different IDs) and data areas for the master to poll;
- Modify or inject specific values to verify the master's handling (alarms, boundary values, abnormal values);
- Use auto rules to simulate dynamic data and verify refresh and storage logic.

### Scenario 2: Learning the Protocol Without Hardware

Modbus Slave + Modbus Master form a complete lab environment:

- Let Modbus Slave play the slave and read/write it with Modbus Master;
- Read request/response frames in the log to understand what each frame means;
- Deliberately configure an illegal address and observe the exception response format.

### Scenario 3: On-Site Fallback (Device Unavailable or Faulty)

When the device has not arrived or has failed:

- Stand in for the device with Modbus Slave to verify master, gateway, and HMI configuration and wiring;
- Attach to a real bus via serial/TCP and emulate a device within the system;
- Run the whole flow on simulated data before go-live.

### Scenario 4: Gateway and System Testing

- Use Modbus Slave as "virtual slaves" behind a gateway to test address mapping and protocol conversion;
- Emulate several devices in multiple tabs to test the gateway's concurrent forwarding;
- Broadcast write tests: verify how broadcast commands propagate from the master.

### Scenario 5: Data Injection and Fault Drills

- Inject abnormal values into specific registers (e.g., temperature 9999, over-limit values) to verify exception handling;
- Use random rules to emulate sensor jitter and test filtering/alert thresholds;
- Simulate sudden data jumps and verify master alarm linkages.

---

## 4. Quick Start

### Step 1: Open the Plugin

Find **Modbus Slave** in the plugin tree of the main window and create an instance.

### Step 2: Configure Channel and Protocol

1. Choose **Port Type**: TCP Server (default) / Serial Port / UDP;
2. TCP Server: enter listen address (default `0.0.0.0`) and port (e.g., `502`);
3. Serial: select the port and configure baud rate and other parameters;
4. Choose the **Modbus protocol** (TCP / RTU / ASCII);
5. Click **Start**; the log confirms listening.

### Step 3: Create a Slave Data Page

Click **New** on the toolbar and configure the new tab:

| Parameter | Description | Example |
|---|---|---|
| Slave ID | Slave address (1–247; 0 = broadcast) | `1` |
| Data Type | Data type | `03 Holding Registers(4x)` |
| Address | Start address (protocol address) | `0` |
| Quantity | How many | `10` |
| Rows | Rows displayed per page | as needed |

Click **Apply** to generate the table (defaults: registers 0, coils 0).

### Step 4: Fill Data

Use Random to generate values or Quick Fill for a specific range. For example:

- Click **Random**: all registers become random;
- Right-click → Quick Fill: range `0~9`, fixed value `123`, filled immediately.

### Step 5: Connect With a Master

Connect with Modbus Master (or any Modbus master tool):

- TCP: connect to `127.0.0.1:502`, slave ID=1, read holding registers 0–9;
- The master should read back the values you filled.

### Step 6: Set an Automatic Change Rule

1. **Double-click** a register cell;
2. Enter a new value in the dialog and check "auto change";
3. Choose the mode (auto increment / random range);
4. Confirm; from then on every master read of that register returns the advanced value.

---

## 5. Feature Details

### Main Interface Layout

```
┌─────────────────────────────────────────────┐
│  Channel bar: port type / serial/TCP/UDP     │
│  Protocol: Modbus TCP / RTU / ASCII          │
│  Start / Stop                                │
├─────────────────────────────────────────────┤
│  Toolbar: New / Open / Save All / tabs       │
│  Tabs: [1-03 Holding Registers(4x)] ...      │
│   ├─ Config: Slave ID / Data Type / Address /│
│   │   Quantity / Rows / Apply                │
│   │   Clear / Random / Increment             │
│   └─ Data table: Address | Name | Value      │
├─────────────────────────────────────────────┤
│  Log tabs: Message / Error                   │
└─────────────────────────────────────────────┘
```

### Cell Operations (Right-Click Menu)

| Action | Description |
|---|---|
| Double-click value cell | Open the "set value" dialog: enter a new value + optional auto-change rule |
| Random value (right-click) | Open the random dialog, set min/max, generate random values and set the random rule |
| Quick Fill (right-click) | Open the fill dialog, specify an address range, fill as random/fixed/incrementing |
| Direct edit | Type true/false, decimal, 0x hex, 0b binary in the cell |

### Auto Rule Details

- **Auto Change**: for coils/discrete inputs; toggles between 0 and 1 on each master read;
- **Auto Increment**: for registers; +1 on each master read, wrapping from 65535 to 0;
- **Random**: for registers; re-randomized within the configured min–max range on each master read;
- Rules are saved with the project (.mos) and restored on reload;
- Manually editing an address's value clears its rule.

### Handling Write Requests

When a master write (05/06/0F/10) arrives:

- Address and quantity are validated;
- Data is written to the data area and the **table refreshes immediately** (overlapping ranges across pages refresh too);
- A standard write response is returned;
- Broadcast writes (slave ID=0) write to all slaves' data areas and return no response.

### Right-Click Parsing in the Message Log

Select a frame on the **Message** page and right-click **Modbus Parse**: the parser runs on the selected frame, with direction determined from the `RX<-` / `TX->` marker in the log.

---

## 6. Advanced Usage and Tips

1. **Master and slave on one machine**: start Modbus Slave (TCP 502) and Modbus Master, connect the master to `127.0.0.1:502`, and rehearse Modbus communication with no real hardware;
2. **Build large ranges fast**: Quick Fill with a range + increment mode creates thousands of registers in seconds (e.g., 0–99 filled with 1000–1099);
3. **Emulate alarm scenarios**: use the Random rule over a wide range (e.g., 0–100) to emulate sensor fluctuation; manually set a key register to an over-limit value to test master alarms;
4. **Emulate multiple slaves**: create tabs with different Slave IDs to emulate a whole line's worth of devices on one PC;
5. **Observe master behavior**: the log page shows every request from the master (RX) and your responses (TX); compare hex frames byte by byte with the protocol spec. Select a frame and right-click → **Modbus Parse** to break it down directly;
6. **Attach to a real serial bus**: after connecting the serial channel to an RS-485 bus, Modbus Slave can stand in for any real device on that bus;
7. **Multiple TCP clients**: the TCP Server channel allows several masters to connect at once, testing concurrent master access.

---

## 7. Technical Principles (for Engineers)

### Communication Architecture

```
master request ──> channel (serial/TCP/UDP)
   │  Port_OnReceive
   ▼
IModbusSlave.FetchData       cut frames at protocol boundaries
   ▼
ValidateRequest              validate frame format (CRC/LRC, length)
   ▼
DetectionSlaveId / DetectionFunctionCode
   ▼
SendResponse (dispatch by function code)
   ├─ 01/02/03/04 read: fetch from static data stores → build response
   ├─ 05/06/0F/10 write: write data area + refresh UI → build response
   ├─ broadcast (ID=0): write all slaves, no response
   └─ illegal: build standard exception response (codes 01/02/03)
   ▼
return response (TCP: directed by connection ID / UDP: by source endpoint)
```

### Key Design Points

- **Static data stores** (`_slaveDataStores`): a global store keyed by slave ID; several pages can share one slave's data area, and overlapping ranges refresh across pages (`RefreshSlaveForms` / `RefreshBroadcastSlaveForms`);
- **Range validation**: `HasDataRange` / `HasData` check whether read/write addresses fall inside configured data ranges; outside returns exception 02 (illegal data address); quantity/address overflow returns exception 03 (illegal data value);
- **Auto rule engine** (`AdvanceAutoRules`): rules advance synchronously **while handling a read request** (toggle/increment/random), with no background thread — semantically "the device value changes each time it is read". The rule table is globally registered under the key `SlaveId_DataType_Address`;
- **TCP transaction ID fix-up**: after building a response, **the first 2 bytes are overwritten with the request's transaction ID**, avoiding field races when the underlying slave instance handles requests concurrently and ensuring the master matches by transaction ID;
- **Exception response building**: exception frames are built per protocol with MBAP header (TCP), CRC16 (RTU), or LRC (ASCII), faithfully emulating protocol behavior;
- **Decoupled UI and communication**: communication threads never touch controls; all UI refreshes are posted asynchronously via `BeginInvoke` (`RunOnUiThread`), staying responsive under load.

---

## 8. FAQ

**Q1: The master cannot connect to the slave?**
Check: whether the listening port is occupied (502 is often taken; try 1502); whether the firewall allows it; whether the master's IP/port are right in TCP Server mode; whether serial parameters match in serial mode.

**Q2: The master reads all zeros?**
Data pages default to 0. Fill the data first (Random / Quick Fill) or edit in the table, then read again.

**Q3: The master reports illegal data address (exception 02)?**
The master read or wrote outside the configured range of this page. Extend this page's Address+Quantity range, or have the master access configured addresses.

**Q4: Why is the auto rule not taking effect?**
Rules are created by checking auto change in the "set value" dialog opened by double-clicking. Directly editing a cell clears that address's rule. Rules only advance when the master **reads** (no read, no change — that is the simulation semantics).

**Q5: Can I emulate several slaves?**
Yes. Create several tabs with different Slave IDs; in TCP Server mode the master accesses the same port with different slave IDs and reads/writes each slave separately.

**Q6: How do I attach a serial slave?**
Choose the Serial Port channel, connect an RS-232/485 adapter to the bus, and configure serial parameters matching the master. Note that only one slave can own a given ID on the bus at a time.

**Q7: How do I understand a frame the master sent?**
Select it on the Message log page and right-click → **Modbus Parse**; the parse window determines request or response automatically and breaks it down field by field — no copy-paste.

---

## 9. Collaboration with Other Plugins

| Plugin | How they work together |
|---|---|
| Modbus Master | Master-slave testing on one machine: Modbus Slave emulates devices, Modbus Master reads and writes |
| Serial Monitor | Watch raw Modbus RTU frames with Serial Monitor (frame capture on the serial side) |
| Modbus Parse | Right-click a selected log frame → Modbus Parse; paste exchanged frames for study as well |
| TCP Client / Server | Hand-build request frames to test slave boundary behavior |
| Network Scanner | Confirm the slave's TCP port is listening |

---

## 10. Target Audience

- **Industrial control engineers**: master/host program integration, system testing without hardware;
- **SCADA / acquisition developers**: validate acquisition, storage, and alarm logic on simulated data;
- **Modbus learners**: study the protocol and exception responses with zero hardware;
- **Gateway / protocol converter testers**: virtual slaves to verify gateway forwarding;
- **Technology enthusiasts**: build a virtual Modbus device with your own hands.

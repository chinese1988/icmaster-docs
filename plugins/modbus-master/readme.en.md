# Modbus Master

[中文文档](./readme.md)

> A Modbus master debugging tool — poll and read/write data on Modbus slaves, supporting Modbus TCP / RTU / ASCII protocols, serial / TCP / UDP channels, parallel multi-task tabs, and configuration import/export.
> Aimed at debugging and testing PLCs, meters, sensors, inverters, and other Modbus slave devices.

---

## 1. Overview

**Modbus Master** is the built-in Modbus master debugging tool of Liangyou Industrial Control Assistant (ICMaster). It actively polls Modbus slave devices and reads/writes registers and coils.

Modbus is one of the **most widely used** communication protocols in industry: almost every PLC, meter, sensor, inverter, and thermostat supports Modbus slave behavior. Modbus Master frees you from hand-building frames and checking bytes one by one:

- Choose a protocol (TCP / RTU / ASCII) and a channel (serial / TCP / UDP), fill in parameters, and start;
- Poll and display coils, discrete inputs, holding registers, and input registers in real time as tables;
- Supports all common read and write function codes (01/02/03/04/05/06/0F/10);
- **Multi-task, multi-instance**: several feature tabs can run in one plugin window, polling different slaves or data areas at the same time;
- Each tab configures its own scan rate and display format independently;
- Record selected points to a CSV file on each response and view the last 60 seconds as trend curves;
- Project configurations can be saved and loaded (`.mom` files) to restore a debugging setup quickly on site.

### Feature Overview

| Feature | Description |
|---|---|
| Three protocols | Modbus TCP / Modbus RTU / Modbus ASCII |
| Three channels | Serial / TCP client / UDP |
| Eight function codes | Read 01/02/03/04 + write 05/06/0F/10 |
| Parallel tasks | Multiple tabs poll different slaves in one window |
| Tabular display | Address / name / value columns, editable names, hideable columns, bold |
| Value formats | Decimal / hexadecimal / binary display switching |
| Scan rate | Per-task configuration (millisecond level); single read/write supported |
| Double-click to write | Double-clicking a cell opens a write dialog; single or batch writes |
| Request-response matching | TCP by transaction ID; RTU/ASCII by slave + function code |
| One-click frame parsing | Right-click a selected frame in the log → Modbus Parse |
| Data recording | Selected points written to a CSV file on each response (UTF-8 BOM, ready for Excel) |
| Trend curves | Non-modal trend window showing up to 6 curves over the last 60 seconds; pause display anytime |
| Project files | Save/load port + task configuration in one click (.mom) |

---

## 2. Core Features

### 1. Free Combination of Protocol and Channel

| Channel | Supported protocols | Use case |
|---|---|---|
| Serial | Modbus RTU / Modbus ASCII | Serial slaves (PLCs, meters, inverters on RS-232/485) |
| TCP Client | Modbus TCP | Ethernet slaves (PLC Ethernet ports, Modbus TCP gateways) |
| UDP | Modbus TCP (over UDP) | Devices using Modbus UDP |

After choosing a channel, the plugin suggests a protocol (serial → RTU, TCP → Modbus TCP); you can switch manually.

### 2. Tabular Data View

Polled data is shown in a table with one row per address:

| Column | Description |
|---|---|
| Address | Application address (e.g., `40001`); 5/6-digit display switchable |
| Name | Editable device point name (e.g., "Motor 1 current"); can be hidden |
| Value | Current value, refreshed live; decimal / hex / binary display |

The table generates the appropriate row count per function code (e.g., up to 125 holding registers, 2000 coils); row/column layout can be configured for display density.

### 3. Powerful Read and Write

**Read (function codes 01/02/03/04)**:

- Set slave ID, start address, quantity, and scan rate, then click **Read** to poll continuously;
- Values refresh live; errors (no response, checksum failure) appear in the log and on the Error page.

**Write (function codes 05/06/0F/10)**:

- Edit values directly in the table (booleans accept true/false/1/0; registers accept decimal, 0x hex, 0b binary);
- **Double-click a cell** to open the write dialog and write the new value in one step;
- Write single coil, single register, multiple coils, multiple registers;
- Check "Once RW" for a one-shot read/write, or write periodically.

### 4. Parallel Tasks (Multiple Tabs)

- Toolbar **New** creates a new feature tab (titled `slaveID-functionCode`, e.g., `1-03 Holding Registers`);
- Each tab configures its own slave ID / function code / address / quantity / scan rate;
- Tabs can **run at the same time**, polling different slaves or data areas in parallel;
- Tabs can be moved left/right, closed individually, or closed all at once.

### 5. Request-Response Matching

- **Modbus TCP**: each response is matched precisely by transaction ID, so concurrent polling of several slaves never gets mixed up;
- **Modbus RTU / ASCII**: matched by slave ID + function code, keeping request-response order on half-duplex channels consistent;
- Abnormal responses (CRC/LRC failure, length mismatch, slave exception codes) are recorded in detail in the error log for diagnosis.

### 6. Project Configuration Persistence

- **Save All**: saves port configuration plus all tab task configurations into a `.mom` file;
- **Open**: loads them back in one click, restoring port parameters and all polling tasks;
- When tabs already exist, loading intelligently skips duplicate tasks and keeps the current port settings to avoid overwriting by accident.

### 7. One-Click Parsing of Logged Frames

Every raw frame sent or received is recorded on the **Message** log page. To inspect a frame's structure:

1. **Select** the frame in the log;
2. Right-click → **Modbus Parse**;
3. The Modbus parse window opens and breaks the selected frame down field by field (protocol type auto-detected; request/response direction taken from the TX/RX marker in the log).

No copy-paste, no manual direction switching — from captured frame to understood frame in one step, especially useful for checksum failures, exception responses, and misaligned data.

### 8. Data Recording and Trend

**Recording & Trend entry (`Trend`)**: after connecting to a slave, click **Trend** on the toolbar. When no recording session is active, the **Record Data** dialog opens first; while recording, clicking **Trend** again just shows or reopens the trend window of the current session without interrupting recording.

**Recording (`Record`)**: choose the tabs and points to record in the **Record Data** dialog:

- Only read function tabs are listed (01 Read Coils / 02 Read Discrete Inputs / 03 Read Holding Registers / 04 Read Input Registers); write tabs are not included;
- Check tabs on the left and points on the right (`Select All` / `Select None`); point names come from the names configured in the tab's table;
- The dialog remembers the tab and point checks from the last **Start** (in memory only, never written to `.mom`): reopening restores that selection; the first open checks everything; tabs never recorded before default to all checked, while new addresses added to a previously recorded tab start unchecked;
- Set the output CSV path at the bottom (default: `ModbusRecord_yyyyMMdd_HHmmss.csv` under Documents); a hint line below updates with the selection: all selected points are recorded to CSV, while the trend window shows at most 6 curves (the selected count is highlighted when it exceeds 6);
- The file is a long table: one row per point per successful response, with timestamp, tab title, slave ID, function code, protocol address, PLC address, name, raw value (`Raw`) and the value in the tab's current display format (`Value`). All points in one response share a timestamp; failed or timed-out responses produce no rows;
- Clicking **Start** begins recording and opens the **Modbus Trend** window automatically. Clicking **Stop Record** at the top right of the trend window, disconnecting the port, or closing the main window flushes the file and logs the sample count, dropped count and file path;
- If a recorded tab is closed, its points are removed from the active session; when no points remain, recording stops automatically.

**Trend (`Trend`)**: the trend window opens automatically after recording starts; click **Trend** again while recording to show or bring it to front:

- The **Stop Record** button at the top right ends the current recording: flushes the file, changes the title to `Stopped`, and keeps the curves visible without adding new data — the window stays open. `Pause Display` only pauses UI refreshes; recording and CSV writing continue in the background;
- The legend lists all recorded points with their latest values; check a point to draw its curve, **up to 6 curves at a time** (a 7th attempt shows `Trend shows at most 6 curves`);
- The chart shows a rolling 60-second window with automatic Y-axis scaling; **hovering the mouse over the plot** shows a vertical reference line at that time, highlights each curve's point, and opens a value tooltip (time + value of each curve at that time);
- Closing the trend window **does not** stop recording; clicking **Trend** again while recording reopens it and replays the in-memory buffer (last 60 seconds per point);
- After stopping, clicking **Trend** opens the **Record Data** dialog again; when a new recording starts, a trend window left open from the previous recording is closed automatically and replaced by a new window bound to the new session (so it never keeps showing the previous point selection);
- Trend data lives in memory only (7,200 points per point) and is never written to disk; use the CSV for later analysis.

**Scope notes**: recording selection and output path apply to the current session only and are **not** saved into `.mom` project files; the tab/point checks are kept in memory for the most recent **Start** and reset to all-checked after the plugin window is closed. There is no on-disk history database, replay, or alarm feature — the CSV file is the history (open it in Excel or post-process with scripts), and the trend window only shows in-session data. Stopping recording ends the session; already-open curves stay visible but receive no new data.

---

## 3. Application Scenarios

### Scenario 1: PLC Data Monitoring and Debugging (Core Industrial Case)

A PLC acting as a Modbus slave (or Modbus TCP through a gateway):

- Connect to the PLC, choose holding registers (03), set address and quantity, poll continuously;
- Watch process values (temperature, pressure, speed) change in real time;
- Double-click to change setpoints and verify PLC logic;
- Open several tabs: one watching input registers (analog inputs), one watching holding registers (setpoints).

### Scenario 2: Meter / Instrument Data Collection Testing

Meters (DL/T 645 via a Modbus gateway, or Modbus directly), thermostats, inverters:

- Configure protocol (serial RTU or TCP gateway), slave ID, and register addresses per the manual;
- Read energy, temperature, frequency and check whether decoding is correct;
- Write control registers (start/stop, setpoint) and verify the device acts on them.

### Scenario 3: Modbus Gateway / Protocol Converter Validation

Serial-to-TCP gateways, Modbus-to-BACnet gateways:

- Connect Modbus Master to the gateway from the network side and verify forwarding;
- Run full read/write tests against slaves behind the gateway;
- Verify multi-slave address mapping.

### Scenario 4: Slave Development Integration (with Modbus Slave)

When developing a Modbus slave program, use Modbus Master as the test master:

- Verify the slave's responses to all eight function codes comply with the spec;
- Check exception handling (illegal address, illegal data value should return exception codes);
- Emulate the peer with the Modbus Slave plugin for a complete test setup.

### Scenario 5: Bulk Parameter Read/Write

Reading parameters from several devices of the same model (different slave IDs):

- Create one tab per slave ID;
- Start polling on all of them and compare values;
- Quickly spot the abnormal device.

---

## 4. Quick Start

### Step 1: Open the Plugin

Find **Modbus Master** in the plugin tree of the main window and create an instance.

### Step 2: Configure the Channel

1. Choose **Port Type**: Serial Port / TCP Client / UDP;
2. Serial: select the COM port and set baud rate (default 9600), data bits (8), parity, stop bits, handshake;
3. TCP: enter remote IP and port (e.g., `192.168.1.100:502`);
4. UDP: enter local port and remote IP/port;
5. Choose the **Modbus protocol** (TCP / RTU / ASCII); suggested automatically from the channel;
6. Click **Connect**; the log shows success and parameters.

### Step 3: Create a Polling Task

Click **New** on the toolbar and configure the new tab:

| Parameter | Description | Example |
|---|---|---|
| Slave ID | Slave address (1–247) | `1` |
| Function | Function code | `03 Holding Registers` |
| Address | Start address (protocol address) | `0` (application address 40001) |
| Quantity | How many | `10` |
| Scan Rate | Polling interval (ms) | `1000` |
| Rows | Rows displayed per page | as needed |

### Step 4: Start Polling

Click **Apply** to generate the table, then **Read** to start polling:

- Values refresh in real time;
- The log shows each request (TX, blue) and response (RX, green);
- Errors appear on the **Error** page.

### Step 5: Write Data

- **Registers**: double-click the value cell → enter the new value → write;
- **Coils**: double-click the value cell → choose ON/OFF → write;
- The write function code is matched automatically (single/multiple).

### Step 6: Save the Project

Click **Save All** to save a `.mom` file; load it directly next time.

### Step 7: Record Data and View Trend

1. Keep the connection open and let the tabs you want to record keep reading (or start recording first and click Read later);
2. Click **Trend** on the toolbar, check the tabs and points in the **Record Data** dialog, confirm the output path and click **Start**; the trend window opens automatically and starts drawing;
3. Click **Trend** again while recording to show or bring the trend window to front (closing the trend window does not stop recording);
4. Click **Stop Record** at the top right of the trend window (or disconnect the port / close the main window) to finish; the log shows the file path and statistics;
5. Open the generated CSV in Excel to query historical data by time.

---

## 5. Feature Details

### Main Interface Layout

```
┌─────────────────────────────────────────────┐
│  Connection bar: port type / serial params / │
│  TCP/UDP params                              │
│  Protocol: Modbus TCP / RTU / ASCII          │
│  Connect / Disconnect                        │
├─────────────────────────────────────────────┤
│  Toolbar: New / Open / Save All / tabs /      │
│           Trend (single entry for recording)  │
│  Tabs: [1-03 Holding Registers] [1-01 ...]   │
│   ├─ Config: Slave ID / Function / Address / │
│   │   Quantity / Scan Rate / Rows            │
│   │   Apply / Read/Write / Stop / Clear      │
│   └─ Data table: Address | Name | Value      │
├─────────────────────────────────────────────┤
│  Log tabs: Message / Error                   │
└─────────────────────────────────────────────┘
```

### Function Code Reference

| Code | Name | Data area | Max quantity |
|---|---|---|---|
| 01 | Read Coils | Coils | 2000 |
| 02 | Read Discrete Inputs | Discrete inputs | 2000 |
| 03 | Read Holding Registers | Holding registers | 125 |
| 04 | Read Input Registers | Input registers | 125 |
| 05 | Write Single Coil | Single coil | 1 |
| 06 | Write Single Register | Single register | 1 |
| 0F (15) | Write Multiple Coils | Multiple coils | 1968 |
| 10 (16) | Write Multiple Registers | Multiple registers | 123 |

### Address Input

- **Protocol address**: the address in the Modbus frame (0-based); entering `0` corresponds to holding register `40001`;
- After entering the protocol address, the **application address** (e.g., `40001`) is computed and shown; 5/6-digit display switchable;
- If address + quantity exceeds the Modbus range, the input is rejected.

### Value Display Formats

The value column switches between three formats:

- **Decimal**: default (0–65535);
- **Hex**: `0xXXXX`;
- **Binary**: `0bXXXXXXXXXXXXXXXX`.

### Right-Click Menu (Register Table)

Right-clicking the register table offers three actions:

- **Set Value**: set the register value at the selected address (same as double-clicking a cell);
- **Register Binary**: view the register's individual bits in binary;
- **Display Format**: switch decimal / hexadecimal / binary display.

### Right-Click Menu (Message Log)

Select a frame on the **Message** page and right-click **Modbus Parse**: the parser is invoked directly on the selected frame, with request/response direction determined automatically from the `TX->` / `RX<-` marker in the log — what the master sent is a request, what it received is a response.

### Error Log

- Timeout: `Response timeout.`
- Response validation failure: `Response validation failed:...`
- Request/response mismatch: `Unable to match request and response,...`
- Slave exception responses are decoded into exception codes.

---

## 6. Advanced Usage and Tips

1. **Confirm communication before polling**: after Connect succeeds, start with a small quantity (e.g., 2 registers) to confirm protocol and address, then widen the range;
2. **Split tabs by role**: one tab reads, another writes, so "write and verify by read" happens at the same time;
3. **One-shot read/write**: for a single action (writing one parameter), check Once RW; it stops after one execution;
4. **Match the scan rate**: on slow serial links (9600 baud), use a scan rate of 500 ms or more to avoid queuing requests; Modbus TCP can go faster;
5. **Compare with hex frames**: switch to the log page to see raw TX/RX frames and compare byte by byte with the manual; select a frame and right-click → **Modbus Parse** to break it down directly without copy-paste (copying into Modbus Parse also works);
6. **Monitor several devices at once**: Modbus Master runs multiple tabs in one plugin, so you do not need several plugin instances;
7. **Manage project files**: keep a `.mom` file per project and load it with one click when switching.

---

## 7. Technical Principles (for Engineers)

### Communication Architecture

```
feature tab (FrmModbusMasterFunction)
   │  CreateReadCommand / CreateWriteCommand   build Modbus frames
   ▼
command queue (SmartBoundedChannel, capacity 12)      ← produced by several tabs in parallel
   ▼
command execution thread (CommandTaskAsync)           ← consumed serially to preserve timing
   │  _modbusContext.Set(matchId, command)      register request
   │  send (dispatched by channel: serial/TCP/UDP)
   │  wait for response (non-TCP: semaphore 5 s timeout)
   ▼
receive callback (Port_OnReceive)
   │  FetchData frame assembly → ValidateResponse → match request → parse data
   ▼
UpdateCoilsValue / UpdateRegistersValue         refresh the table
```

### Key Design Points

- **Producer-consumer model**: each tab is a producer (generating commands on a timer); the command queue plus a single consumer thread guarantees that on one physical channel **requests are sent in order and responses processed in order**, preventing bus conflicts when several tabs send at once;
- **Request-response matching**:
  - Modbus TCP: matched by transaction ID (`ModbusUtils.ParseModbusTcpTransactionId`), supporting interleaved responses under concurrency;
  - RTU/ASCII: half-duplex synchronous model, using two `SmartAutoResetEvent`s (receive complete, process complete) to serialize "send → wait → process → send again", with 5 s / 1 s timeouts to keep going;
- **Frame parsing**: `FetchData` cuts complete frames from the byte stream by protocol boundary (RTU time gap / ASCII colon / TCP MBAP length); `ValidateResponse` checks slave ID, function code, CRC/LRC, and length;
- **Data update**: parsed register values are delivered to the table through the `IUpdateValue` interface (`SetRegistersValue` / `SetCoilsValue`), and the returned count is checked against the requested count to prevent misalignment;
- **Quantity limits**: enforced per function code (read coils 2000, read registers 125, write multiple coils 1968, write multiple registers 123); address overflow (Address+Quantity > 65536) is rejected;
- **Concurrent logging**: logs are delivered asynchronously through a bounded channel; the Error page scrolls independently and trims at 50k/10k lines to prevent unbounded memory growth;
- **Data recording**: `ProcessResponseData` hands parsed results to `RecordSession.OnResponse` after updating the table; the session uses a bounded queue (10,000) and a single background writer that flushes every 200 rows or 1 second; when the queue is full samples are dropped and counted, never blocking the receive thread. Each point keeps a 7,200-point ring buffer for trend replay, and the trend window refreshes at 250 ms intervals (≤ 4 fps). Write errors are reported through the `WriteError` event to the main log and never propagate back to the communication thread.

---

## 8. FAQ

**Q1: Connect succeeds but polling gets no response?**
Check in order: ① slave ID correct; ② address and quantity within the slave's data area; ③ protocol matches the device (do not poll a TCP device with RTU); ④ serial parameters (baud rate/parity) match the slave; ⑤ timeout/validation messages in the log.

**Q2: Response validation failed?**
The response frame failed checksum/format checks — usually misaligned data or an exception response from the slave. Select that frame in the log and right-click → **Modbus Parse** to inspect its structure (or copy it into Modbus Parse).

**Q3: Unable to match request and response?**
Under Modbus TCP the transaction ID did not match. Usually happens when a request times out while polling concurrently and a response arrives late. Increase the scan rate, or check whether a gateway rewrote the transaction ID.

**Q4: Write fails?**
Check that the function code matches the data type (coils use 05/0F, registers 06/10); that the address is writable on the slave (some registers are read-only); and that the quantity is within the limit.

**Q5: Serial polling is slow?**
Serial RTU is limited by baud rate: inter-frame gaps and response times are inherently long. Lower the polling frequency (increase Scan Rate), or switch to a TCP gateway for speed.

**Q6: Too many tabs to manage?**
Use the move-left/right buttons to reorder, Close to close the current tab, Close All to clear them. Save All backs up and restores every task.

**Q7: Why does the CSV have fewer rows than "responses × points"?**
Only successful read responses produce rows; failed or timed-out responses do not. Also, `Dropped` in the trend status bar and log counts samples discarded when the background write queue (capacity 10,000) is full, which normally never happens. Check the error log and the `Dropped` count to diagnose.

**Q8: Why can only 6 curves be shown in the trend window?**
To keep curves readable, the trend window shows at most 6 curves at a time. Uncheck one point to check another. The other points are still recorded to CSV. In the **Record Data** dialog, selecting more than 6 points shows a hint at the bottom ("N points selected: all are recorded to CSV; Trend shows at most 6 curves.") so you know upfront that the trend window starts with only the first 6 points checked.

**Q9: Does closing the trend window stop recording? How do I stop and restart?**
Closing the trend window does not stop recording; clicking **Trend** again during recording reopens it and replays the last 60 seconds from the buffer. Clicking **Stop Record** at the top right of the trend window ends the session, keeps the window open and changes the state to `Stopped`. Clicking **Trend** afterwards opens the **Record Data** dialog again; when you click **Start** to begin a new recording, the old trend window (even if still open) is closed automatically and replaced by a window bound to the new session, showing the new point selection.

**Q10: Are recording settings saved in the `.mom` project file?**
No. `.mom` stores only port and tab configuration and the output path is not saved; tab and point checks are remembered in memory from the last **Start**, so reopening the **Record Data** dialog restores them (first open, or after closing the plugin window, defaults to all checked) without writing them to disk. Clicking **Trend** when not recording checks that the port is connected first and lists only read function tabs.

**Q11: CSV shows garbled Chinese or shifted columns in Excel?**
The CSV is UTF-8 with BOM and CRLF newlines, so Excel opens it directly. Names containing commas, quotes or line breaks are quoted and escaped per RFC 4180; avoid reopening or re-saving with a different encoding that breaks quoting.

---

## 9. Collaboration with Other Plugins

| Plugin | How they work together |
|---|---|
| Modbus Slave | Use the slave simulator as test peer for master-slave debugging without real hardware |
| Serial Monitor | Watch raw Modbus RTU frames with Serial Monitor to understand frame structure |
| Modbus Parse | Right-click a selected log frame → Modbus Parse; paste abnormal frames to locate format problems quickly |
| TCP Client / TCP Server | Hand-build Modbus TCP frames to verify protocol-level behavior |
| Network Scanner | Confirm port 502 is open before connecting to the slave |

---

## 10. Target Audience

- **Industrial control engineers**: daily debugging of PLCs, inverters, instruments over Modbus;
- **Metering / power industry**: read/write testing of meters and energy data collection devices;
- **IoT / gateway developers**: validation of Modbus gateways and protocol converters;
- **Embedded developers**: Modbus slave firmware integration;
- **Technology enthusiasts**: the best entry point for learning Modbus and industrial communication.

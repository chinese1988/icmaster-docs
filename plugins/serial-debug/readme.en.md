# Serial Monitor

[中文文档](./readme.md)

> A serial debugging assistant for industrial control, instrumentation, and embedded scenarios.
> Supports serial parameter configuration, send/receive debugging, auto-send, automatic log saving, DTR/RTS control, and hex/text dual modes.

---

## 1. Overview

**Serial Monitor** is the built-in serial debugging tool of Liangyou Industrial Control Assistant (ICMaster). It sends and receives data with devices over serial ports (RS-232 / RS-485 / USB-to-serial).

Serial is the **most basic and most common** communication interface in industrial control and embedded work: PLC programming ports, inverters, meters, sensors, MCU boards, GPS modules all typically support serial. Serial Monitor provides complete serial debugging capabilities:

- One-stop configuration of serial parameters (port, baud rate, data bits, parity, stop bits, handshake);
- Hex / Text dual-mode send and receive;
- **Timed auto-send** to emulate periodic commands;
- **Automatic log saving** for a complete record of the debugging session;
- Manual **DTR / RTS** control lines for devices with special handshaking needs;
- Echoes the active parameters when the port opens, so everything is visible at a glance.

### Feature Overview

| Feature | Description |
|---|---|
| Full serial parameters | Port / baud rate / data bits / parity / stop bits / handshake |
| Dual-mode send/receive | Hex and Text switch independently; multiple encodings |
| Timed auto-send | Repeat sending at a set interval, start and stop at will |
| Automatic log saving | Send/receive logs are written to a file (.log) in real time |
| DTR / RTS control | Manually control serial handshake lines |
| Port list refresh | One-click refresh recognizes hot-plugged USB-to-serial devices |
| Parameter echo | Opening the port prints all parameters to the log, confirming configuration at zero doubt |

---

## 2. Core Features

### 1. Full Serial Parameter Configuration

| Parameter | Values |
|---|---|
| Port | All system-detected serial ports (COM1, COM3...), refreshable |
| Baud rate | Common rates in the dropdown (300 / 600 / 1200 / 2400 / 4800 / 7200 / 9600 / 14400 / 19200 / 38400 / 57600 / 115200 / 230400 / 460800 / 921600); **a custom value can also be typed directly** |
| Data bits | 5 / 6 / 7 / 8 |
| Parity | None / Odd / Even / Mark / Space |
| Stop bits | 1 / 1.5 / 2 |
| Handshake | None / XOnXOff / RequestToSend / RequestToSendXOnXOff |

After the port opens, the log echoes every parameter (including read/write timeouts), confirming the active configuration matches your intention.

### 2. Dual-Mode Data Send/Receive

- **Hex mode**: enter hex frames (spaces are ignored automatically), byte-exact control — suitable for Modbus RTU and proprietary binary protocols;
- **Text mode**: sends text using the selected encoding (UTF-8 / ASCII / Unicode / UTF-16BE / Latin-1 / GBK (CP936) / ANSI) — suitable for AT commands and text protocols;
- Send and receive modes switch independently.

### 3. Timed Auto-Send

- Check **Auto Send** to enable the timer, which repeats the content of the send box at the configured interval (milliseconds);
- The timer starts after the first Send click and stops when the option is unchecked or the port closes;
- Useful for periodic polling, stress tests, and heartbeat simulation.

### 4. Automatic Log Saving

- Check **Auto Save** and pick a path (.log file); from then on **all send/receive logs** are appended to that file;
- Timestamps are preserved, so the debugging record can be reviewed later;
- Appends continuously, suitable for long recordings.

### 5. DTR / RTS Control Lines

- DTR / RTS initial states can be checked before opening the port and take effect on open;
- After opening, toggling the checkboxes changes the DTR / RTS levels in real time;
- Useful for devices that need handshake signals to wake up or switch mode (some RS-485 converters, specific sensors).

### 6. Port Refresh

Click **Refresh** to re-enumerate system serial ports — hot-plugging a USB-to-serial adapter is recognized without restarting the software.

---

## 3. Application Scenarios

### Scenario 1: PLC Serial Communication Debugging (Core Industrial Case)

A PLC's programming port or serial expansion port (Siemens PPI, Mitsubishi FX programming port, Modbus RTU slave port):

- Talk to the PLC serial port directly, sending Modbus RTU frames in Hex mode;
- Observe PLC responses and verify frame format and slave address;
- Determine whether "the host cannot connect to the PLC" is wiring, parameters, or frames.

### Scenario 2: Instrument Data Collection

Meters (DL/T 645), water meters, thermostats, inverters often have RS-485 ports:

- Send reading commands (Text or Hex) and check returned data;
- Poll periodically with auto-send and watch data change;
- With auto-save enabled, capture a full day of data changes.

### Scenario 3: Embedded Development Debugging

Debug UARTs on MCUs and development boards (STM32, ESP32):

- View boot logs (Text mode);
- Send debug commands to trigger device functions;
- Verify serial drivers and baud-rate matching.

### Scenario 4: AT Command Debugging

4G modules, GPS modules, Bluetooth/WiFi modules use AT commands:

- Send `AT`, `AT+CSQ` and similar commands in Text mode;
- Observe echo and responses;
- Query module status periodically with auto-send.

### Scenario 5: Sensors and Acquisition Units

Sensors on an RS-485 bus (temperature/humidity, pressure, flow):

- Send query commands per protocol and parse the replies;
- Diagnose typical RS-485 issues: bus conflicts, duplicate addresses, mismatched baud rates.

---

## 4. Quick Start

### Step 1: Open the Plugin

Find **Serial Monitor** in the plugin tree of the main window and create an instance.

### Step 2: Select Port and Parameters

1. Click **Refresh** to refresh the port list (recommended after plugging/unplugging a USB-to-serial adapter);
2. Select the **port** (e.g., COM3);
3. Set **baud rate** (default 9600), **data bits** (default 8), **parity** (default None), **stop bits** (default 1), **handshake** (default None);
4. Check DTR / RTS as needed.

### Step 3: Open the Port

Click **Open**; the log echoes the active parameters:

```
2026-08-04 10:00:00.000 BaudRate:9600
2026-08-04 10:00:00.000 DataBits:8
2026-08-04 10:00:00.000 Parity:None
2026-08-04 10:00:00.000 StopBits:One
2026-08-04 10:00:00.000 Handshake:None
2026-08-04 10:00:00.000 ReadTimeout:500ms
2026-08-04 10:00:00.000 WriteTimeout:3000ms
2026-08-04 10:00:00.000 COM3 Opened
```

### Step 4: Send Data

1. Enter content in the send box (Hex mode by default; switch to Text if needed);
2. Click **Send**;
3. The log shows `TX->[N bytes]:` and the data (blue).

### Step 5: Receive Data

Data returned by the device appears in real time:

```
RX<-[7 bytes]:
01 03 02 00 2c b9 99
```

Green indicates received content.

### Step 6: Auto Send and Auto Save (Optional)

- Check **Auto Send** and set an interval; after clicking Send it repeats automatically;
- Check **Auto Save** and pick a .log file; logs are written automatically.

---

## 5. Feature Details

### Interface Layout

```
┌─────────────────────────────────────────────┐
│  Serial params: COM / baud / data bits /     │
│  parity / stop bits / handshake / DTR / RTS  │
│  Refresh / Open / Stop                       │
├───────────────┬─────────────────────────────┤
│  Send area     │  Log area (receive + status)│
│  Send as: Hex  │  TX->[N bytes]:             │
│  [content]     │  RX<-[N bytes]:             │
│  Send          │                              │
│  auto options  │                              │
└───────────────┴─────────────────────────────┘
```

### Auto Send

- Checking it enables the interval input below the send area (milliseconds);
- Clicking **Send** triggers the first send and starts the timer, which repeats at the interval;
- Unchecking it or closing the port stops the timer;
- Note: auto-send always sends the **current send box content**; edits take effect on the next send. After changing the interval, restart the timer (re-check or click Send again) for it to apply.

### Auto Save

- After checking, click the **…** button to choose the log file;
- Every log entry (with timestamp) is appended in real time;
- Hover over the button to see the current save path.

### DTR / RTS

- Checked before opening the port: used as the initial level on open;
- Toggled after opening: changes the level in real time;
- Most debugging does not need them; use them as required by the device manual.

---

## 6. Advanced Usage and Tips

1. **RS-485 half-duplex**: RS-485 is a half-duplex bus; send and receive take turns. Do not send and receive at once — follow a "send, then wait for reply" rhythm;
2. **Modbus RTU frames**: when pasting frames in Hex mode remember the CRC at the end (2 bytes for Modbus RTU); a wrong frame gets no reply. Modbus Master builds frames automatically, and Modbus Parse verifies frame structure;
3. **Stress with auto-send**: set 50–100 ms intervals and watch device stability under frequent requests;
4. **Log review**: with auto-save on, the whole session is on record; reading the log beats trying to remember what happened;
5. **Port occupied**: if opening fails saying the port is in use, close other programs holding it (vendor debug tools, etc.);
6. **Baud-rate mismatch symptoms**: garbled data and dropped bytes usually mean baud rate or parity does not match the device.

---

## 7. Technical Principles (for Engineers)

### Communication Model

Built on Smart.Ports `SerialPortConfig` / `IPort`:

```
SerialPortConfig.CreateConfig(port, baud, dataBits, parity, stopBits, handshake)
   │  PortFactory.CreatePort(config)
   │  SetDTR / SetRTS     set initial handshake line states
   │  port.Open()         open the serial port
   │  OnReceive / OnSend / OnOpen / OnClose / OnError callbacks
   ▼
log printing (synchronous Invoke marshalling to preserve order)
```

### Key Design Points

- **Parameter echo**: `SerialPortEventArgs` carries the effective baud rate, data bits, parity, stop bits, handshake, and read/write timeouts, printed item by item on open — helps confirm the real OS-side configuration (especially a default-enabled handshake);
- **Auto-send timer**: a WinForms `Timer` (UI thread) whose Tick reuses the send logic, so auto-send behaves exactly like manual send;
- **Log ordering**: serial throughput is usually low, so a synchronous `Invoke` is used rather than an async channel to keep logs in **exact occurrence order** (async channels are for high-volume TCP/UDP);
- **Log persistence**: `FileStreamOptions` append mode plus `FileShare.Read` lets other programs read the log file while it is being written (e.g., open it in Notepad);
- **Control lines**: `SetDTR` / `SetRTS` map directly to the underlying serial object's DtrEnable / RtsEnable and take effect immediately.

---

## 8. FAQ

**Q1: Opening the port fails?**
Common causes: ① the port is held by another program; ② the USB-to-serial driver is not installed (check Device Manager); ③ the port has been removed. Refresh and reselect, or replug the adapter and retry.

**Q2: No data or garbled data?**
Check first: baud rate matches the device (most common); parity/stop bits match; RS-485 wiring (A/B swapped? common ground?); handshake mistakenly enabled (some devices do not support hardware handshake — set None).

**Q3: The hex frame has the wrong byte count?**
A hex string must have an even number of characters. The log reports `Hex Length Error: odd character count (n)` — check for an extra or missing character; illegal characters report `Invalid Hex Character 'x' At Position n`.

**Q4: How to stop auto-send?**
Uncheck Auto Send or close the port; the timer stops. The timer only starts after a manual Send succeeds.

**Q5: Can the log file be read while writing?**
Yes. Logs are appended with shared read allowed, so you can open the file in another editor during debugging.

**Q6: The device is RS-485 — any special setting?**
RS-485 is half-duplex and usually needs no DTR/RTS control (modern USB-485 adapters switch direction automatically). If your adapter needs manual direction control, try DTR or RTS.

**Q7: Clicking Send does nothing?**
Invalid actions give explicit messages: sending before the port is open shows `Serial Port Not Open`; empty content shows `Send Data Cannot Be Empty`; an odd hex character count shows `Hex Length Error`.

---

## 9. Collaboration with Other Plugins

| Plugin | How they work together |
|---|---|
| Modbus Master | Serial Modbus RTU debugging: Serial Monitor shows raw frames, Modbus Master builds and parses them |
| Modbus Parse | Paste frames received on serial into Modbus Parse for frame-structure analysis |
| Modbus Slave | Emulate a serial slave with Modbus Slave for a full testing pair with Serial Monitor |
| TCP Forwarder | Serial-to-network gateway debugging: verify both the serial and network sides |

---

## 10. Target Audience

- **Industrial control engineers**: serial debugging of PLCs, inverters, instruments;
- **Embedded developers**: viewing debug UART output and sending commands on MCUs/boards;
- **Instrument engineers**: RS-232/RS-485 data collection and command tests;
- **IoT developers**: AT command debugging on 4G/GPS/WiFi modules;
- **Technology enthusiasts**: enjoy serial communication and device interaction.

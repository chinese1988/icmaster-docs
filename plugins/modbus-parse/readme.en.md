# Modbus Parse

[中文文档](./readme.md)

> A Modbus frame parser — turns raw Modbus frames (hex) into structured explanations, supporting TCP / RTU / ASCII, both request and response directions, XML/text output, and advanced value decoding for registers (Int/Float/Binary, etc.).

---

## 1. Overview

**Modbus Parse** is the built-in Modbus frame parsing tool of Liangyou Industrial Control Assistant (ICMaster). Its single job: **turn an unreadable Modbus hex frame into a readable structured explanation**.

Modbus frames are binary and hard to read directly:

```
Raw frame:
00 01 00 00 00 06 01 03 00 00 00 02

Parsed result (structured):
<ModbusTCP> TransactionID:0x0001 ... Slave:1 Function:03(Read Holding Registers) StartAddress:0 Quantity:2
```

Modbus Parse offers two levels of parsing:

1. **Frame structure parsing**: auto-detects protocol (TCP/RTU/ASCII) and direction (request/response) and breaks down every field — MBAP header, slave ID, function code, data field, CRC/LRC check;
2. **Value parsing**: advanced numeric decoding of register data — Int16/32/64, UInt16/32/64, Float, Double, binary (status words) — with **endianness / byte-order switching**.

It is the "interpreter" for understanding the protocol, checking frames, and reverse engineering.

### Feature Overview

| Feature | Description |
|---|---|
| Full protocol detection | Modbus TCP / RTU / ASCII recognized automatically |
| Bidirectional parsing | Direction selectable: Request / Response |
| Two output formats | Structured XML / plain text, with green comments |
| Register decoding | Int16/UInt16/Int32/UInt32/Int64/UInt64/Float/Double/binary |
| Byte order switching | Four combinations of endianness + byte swap (Word Order) |
| Called from logs | Right-click a frame selected in Modbus Master/Slave logs → Modbus Parse |
| Select-and-parse | Right-click any selected hex snippet to decode its value |
| Color coding | Comments highlighted green; checksum errors and exception info in red |
| Clear errors | Exception responses show the exception code; checksum failures and unrecognized frames state the reason |
| Multiple instances | Several parser instances can run at once on different frames |

---

## 2. Core Features

### 1. Full-Protocol Frame Parsing

Paste a complete frame (hex string; spaces and line breaks allowed) into the left input box and click **Parse**; the structured result appears on the right:

- **Modbus TCP**: MBAP header (transaction ID, protocol ID, length) + PDU (slave ID, function code, data);
- **Modbus RTU**: slave ID, function code, data, CRC16 (with the check value shown);
- **Modbus ASCII**: frame start (`:`), data, LRC check, frame end (CRLF).

### 2. Request/Response Direction

The frame direction (Request / Response) can be set manually; fields are then interpreted according to that direction — for example the "quantity" field in a response is explained as "byte count", and function-code meanings are shown per direction, removing ambiguity.

When a frame fails validation the reason is stated explicitly; slave exception responses show the exception code; unrecognized frames also produce a message. Results are color-coded: comments in green, checksum errors and exception info in red, so the problem is visible at a glance.

### 3. Two Output Formats

| Format | Characteristics |
|---|---|
| XML | Structured fields with clear hierarchy; good for checking and programmatic processing |
| Text | Compact and direct; good for quick reading |

Output carries **green comments** explaining each field.

### 4. Advanced Register Value Decoding (Right-Click Menu)

**Select any hex snippet** in the result pane and right-click to choose a decoding type:

| Type | Description |
|---|---|
| Int16 / UInt16 | 16-bit integer (2 bytes) |
| Int32 / UInt32 | 32-bit integer (4 bytes) |
| Int64 / UInt64 | 64-bit integer (8 bytes) |
| Float / Double | Floating point (IEEE 754) |
| Binary | Bits (status word, shown bit by bit) |

Multi-byte types support **four byte orders**:

| Word order | Description | Typical use |
|---|---|---|
| Big Endian | High byte first (default) | Standard Modbus convention |
| Little Endian | Low byte first | Some devices/PLCs |
| Big Endian + Byte Swap | Big-endian word order with byte swap | Some gateways/devices |
| Little Endian + Byte Swap | Little-endian word order with byte swap | Some gateways/devices |

Results appear in a separate value window, with raw bytes and decoded values side by side.

### 5. Select and Parse

No need to paste a whole frame: copy any hex snippet from a log or document (e.g., TX/RX data in Modbus Master logs), paste it, select it, right-click and decode. Spaces and line breaks are ignored automatically.

---

## 3. Application Scenarios

### Scenario 1: A Frame You Cannot Read (Daily Industrial Work)

A frame from Modbus Master logs, a packet capture, or a device manual:

```
01 03 02 02 58 B8 DE
```

Paste it and parse: slave 1, function 03 (Read Holding Registers response), 2 data bytes, value `0x0258=600`, CRC ok — the meaning is immediately clear.

### Scenario 2: Register Value Conversion

Register data returned by a slave is raw bytes (e.g., `00 02`), but may mean temperature, pressure, or a counter. Decode with the right-click menu:

- Decode 4 bytes as **Float** to get an engineering value;
- Decode as **Int32** / **UInt32** for 32-bit numbers;
- Use **Binary** to see every bit of a status word (alarm bit, running bit);
- If byte order is wrong, switch Word Order until the interpretation is right.

### Scenario 3: Protocol Learning and Teaching

When learning Modbus:

- Emulate a slave with Modbus Slave, read/write with Modbus Master, and paste the logged frames into Modbus Parse;
- Compare request and response structures frame by frame;
- Understand CRC/LRC checks, MBAP headers, byte order.

### Scenario 4: Reverse Engineering and Frame Verification

- Reverse an unknown device's Modbus map: capture master-device traffic and parse frames to recover register meanings;
- Check whether frame examples in the device manual match real captures;
- When a gateway misbehaves, compare source and destination frames to spot the difference.

### Scenario 5: Developer Self-Testing

When developing Modbus-related software, paste frames produced or received by your code to confirm framing/deframing logic quickly.

---

## 4. Quick Start

### Step 1: Open the Plugin

Find **Modbus Parse** in the plugin tree of the main window and create an instance.

### Step 2: Enter the Frame

Paste a complete frame (hex) into the left input box; these formats are accepted:

```
00 01 00 00 00 06 01 03 00 00 00 02     ← with spaces
000100000006010300000002                 ← without spaces
(multiple lines)                         ← line breaks ignored
```

### Step 3: Choose Direction and Format

| Option | Description |
|---|---|
| Direction | Request / Response |
| Format | XML / Text |

### Step 4: Parse

Click **Parse**; the structured result appears on the right (green comments):

```
01 03 00 00 00 02   ← original frame
01                  ← slave ID
03                  ← function 03 (Read Holding Registers)
00 00               ← start address
00 02               ← quantity
C4 0B               ← CRC16 check
```

### Step 5: Decode a Value

1. **Select** a hex snippet in the result pane (e.g., `02 58`);
2. Right-click and choose a type (e.g., **UInt16**);
3. The value window shows the decoded result: raw bytes, decoded value, and bit meanings (Binary);
4. For multi-byte types, choose Word Order from the submenu.

---

## 5. Feature Details

### Interface Layout

```
┌─────────────────────────────────────────────┐
│  Direction: Request / Response               │
│  Format: XML / Text                          │
│  Parse button                                │
├──────────────────┬──────────────────────────┤
│  Raw frame input  │  Parsed result output     │
│  (paste hex)      │  (structure + green notes)│
└──────────────────┴──────────────────────────┘
```

### Right-Click Decode Menu

```
Int16 / UInt16          ← 16-bit (2 bytes)
─────────────────────
Int32 / UInt32          ← 32-bit (4 bytes)
Int64 / UInt64          ← 64-bit (8 bytes)
─────────────────────
Float / Double          ← IEEE 754 floating point
(each multi-byte type has a submenu with four byte orders:
   BigEndian / LittleEndian / BigEndian+ByteSwap / LittleEndian+ByteSwap)
```

### Value Window (FrmValueView)

- Shows the raw bytes and the decoded value(s);
- Multi-byte types: shows **several consecutive values** decoded in the chosen byte order (e.g., 8 bytes as Int32 yields 2 values);
- Binary: expands bit by bit (`0110 0101`), ideal for status-word analysis.

---

## 6. Advanced Usage and Tips

1. **Take data from Modbus Master logs**: copy TX/RX frames from the Modbus Master log and parse them — the standard workflow for master-slave debugging;
2. **Float byte-order pitfalls**: PLCs/devices differ on 32-bit float byte order (four common variants). If the decoded value looks wrong, try each Word Order until the value is plausible — that is the device's real byte order;
3. **Decode several values at once**: select a multi-byte snippet; the parser groups values by type (e.g., 8 bytes as Int32 yields 2 values);
4. **Status-word analysis**: decode status registers as Binary and match bits against the manual (e.g., bit0=running, bit1=alarm);
5. **Checksum checking**: RTU CRC values are shown in the result — or corrupt one byte on purpose to see the error message and understand what the checksum does;
6. **Keep frame records**: save useful frames together with their parsed results as your own protocol reference.

---

## 7. Technical Principles (for Engineers)

### Parsing Flow

```
input hex string
   │  SmartConvert.HexStringToByteArray   to byte array
   │  (spaces/newlines ignored)
   ▼
ModbusUtils.Parse(frame, direction, format)
   │  auto-detect protocol:
   │    TCP   → MBAP (7 bytes) + PDU
   │    RTU   → address + function + data + CRC16
   │    ASCII → ':' frame + LRC + CRLF
   │  interpret field semantics by direction
   ▼
XML / Text output (with comments)
```

### Value Decoding (Right-Click Menu)

```
selected snippet → HexStringToByteArray → decode by type:
   BytesToShorts / BytesToUShorts         16-bit
   BytesToInt32s / BytesToUInt32s         32-bit (4 byte orders)
   BytesToInt64s / BytesToUInt64s         64-bit (4 byte orders)
   BytesToFloats / BytesToDoubles         IEEE 754 (4 byte orders)
   BytesToStatusWords                     binary status word
→ FrmValueView shows raw bytes and decoded values
```

### Key Design Points

- **Protocol auto-detection**: `ModbusUtils.Parse` distinguishes TCP (MBAP length field), RTU (CRC), and ASCII (`:` start) from frame header features, so the protocol never has to be chosen manually — the basis of "paste and parse";
- **Byte order enum**: `ModbusWordOrder` offers BigEndian / LittleEndian / BigEndian_ByteSwap / LittleEndian_ByteSwap, covering mainstream PLC byte-order differences (big-endian with byte swap, Siemens big-endian, little-endian on some domestic devices);
- **Comment rendering**: `<!-- ... -->` comment segments in the output are highlighted green in the UI (`OnAppendMessage` colors segments), keeping raw data visually separate from comments;
- **Robustness**: odd lengths, illegal characters, and empty input all produce clear error messages, never a crash.

---

## 8. FAQ

**Q1: "Length is not even" after pasting?**
Each byte is 2 hex characters, so the total length must be even. Check for missing characters or non-hex characters mixed in.

**Q2: The parsed result does not match expectations?**
First confirm the direction (request/response) is correct; then confirm the frame is complete (no extra or missing bytes). RTU frames must include the CRC.

**Q3: Float decodes to nonsense?**
Wrong byte order. Try the four Word Orders in the right-click menu and pick the plausible one — this is a device convention difference, not a parser error.

**Q4: Can frames without checksums be parsed?**
TCP frames have no CRC/LRC (bounded by MBAP length), so they parse directly. RTU/ASCII frames missing their checksum produce checksum-related errors — make sure the frame is complete.

**Q5: Can the parsed result be copied?**
Yes. The text in the right output pane can be selected and copied for archiving or sharing.

---

## 9. Collaboration with Other Plugins

| Plugin | How they work together |
|---|---|
| Modbus Master | Right-click a selected log frame → Modbus Parse, no copy-paste (copying here also works) |
| Modbus Slave | Right-click a selected frame in slave logs → Modbus Parse, direction detected automatically |
| Serial Monitor | Paste RTU frames captured on serial (CRC included) for parsing |
| TCP Client / Server | Parse hand-built frames to verify them |
| Data Hasher | A helper for computing CRC/check values alongside frame checks |

---

## 10. Target Audience

- **Industrial control engineers**: on-site frame analysis and fault location;
- **Protocol learners**: a bridge from frames to meaning;
- **Reverse engineers**: recover register meanings of unknown devices;
- **Gateway/device developers**: self-test framing and deframing logic;
- **Technology enthusiasts**: demystify Modbus frames.

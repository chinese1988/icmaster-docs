# Super Toolbox

[中文文档](./readme.md)

> An everyday encoding and conversion toolbox — gathers string, hex, number, timestamp, checksum / CRC, URL, Base64, JWT, JSON/XML and other common conversions into one place: select, convert, done.
> Aimed at the frequent "small conversions" in industrial debugging, protocol development, API integration, and daily development.

---

## 1. Overview

**Super Toolbox** is the built-in toolbox of Liangyou Industrial Control Assistant (ICMaster). It puts frequently used **encoding and format handling** into one window.

In industrial control and software development there are always small chores: turn a frame into hex to read it, turn hex back into a string, URL-encode Chinese, peek inside a token… Each time you would open an online tool, install another program, or write a script. Super Toolbox builds all of it in:

- **Text Tools tab**: 18 text and encoding conversions (including JSON / XML format and minify), chosen from a dropdown and run with one click;
- **Number Tools tab**: integer and floating-point values ↔ hex, with 9 numeric types and big/little endian;
- **Time Tools tab**: Unix timestamps (seconds / milliseconds) ↔ date-time strings, with local / UTC / fixed-offset zones;
- **CRC Tools tab**: 10 common checksums and CRCs (SUM8 / XOR8 / LRC / Internet Checksum, plus CRC-8 / CRC-8/MAXIM / CRC-16/MODBUS / CRC-16/CCITT-FALSE / CRC-16/XMODEM / CRC-32), with Text / Hex input and big-endian, little-endian and decimal results;
- Multiple **character encodings** (UTF-8 / ASCII / Unicode / UTF-16BE / Latin-1 / GBK / ANSI, where ANSI means the system code page);
- Colored result area (info black, result blue, warning orange, error red);
- Ready to use, no network, no extra tools.

### Feature Overview

| Feature | Description |
|---|---|
| Four tabs | Text Tools (text/encoding) + Number Tools (numbers) + Time Tools (timestamps) + CRC Tools (checksums and CRCs) |
| 18 conversions | String ↔ Hex, case, spaces, length, URL, Base64, JWT, JSON / XML format and minify |
| Number conversion | Hex ↔ number, 9 types + big/little endian |
| Timestamp conversion | Seconds / milliseconds ↔ date-time; Auto detects the unit; local / UTC / fixed-offset zones; results give seconds, milliseconds, UTC, and ISO 8601 |
| Checksum / CRC | 10 common algorithms: SUM8 / XOR8 (BCC) / LRC / Internet Checksum, CRC-8 / CRC-8/MAXIM / CRC-16/MODBUS / CRC-16/CCITT-FALSE / CRC-16/XMODEM / CRC-32; Hex (BE / LE) and decimal results |
| Multiple encodings | UTF-8 / ASCII / Unicode / UTF-16BE / Latin-1 / GBK (CP936) / ANSI (system code page, CP936 on Simplified Chinese Windows) |
| One-click run | Choose a conversion → enter input → run |
| Colored results | Info/result/error in distinct colors, easy to read |
| Immediate feedback | Invalid input shows an error instead of failing silently |
| Ready to use | Works offline; all conversion logic runs locally |
| Multiple instances | Several toolbox instances can run in parallel on unrelated conversions |

---

## 2. Core Features

### Conversion List

| Conversion | Description | Typical use |
|---|---|---|
| Hex → Text | Hex string → visible string | Restore a frame to text |
| Text → Hex | String → hex string | Turn text into a frame |
| Text → Base64 | Text → Base64 | Text encoding |
| Base64 → Text | Base64 → text | Base64 decoding |
| Hex → Base64 | Hex → Base64 | Byte data to Base64 |
| Base64 → Hex | Base64 → hex | Base64 back to bytes |
| To Upper Case | Uppercase | Normalize hex/letters to uppercase |
| To Lower Case | Lowercase | Normalize hex/letters to lowercase |
| Add Spaces | Space every 2 characters | Segment a hex frame for display |
| Remove Spaces | Remove all spaces/line breaks | Clean up pasted hex |
| Get Length | Get length | Character/hex length and half length |
| URL Encode | URL encoding | Escape Chinese/special characters |
| URL Decode | URL decoding | Restore URL encoding |
| JWT Decode | JWT decoding | View a token's Header and Payload |
| JSON Format | JSON formatting | Pretty-print API payloads with 2-space indentation |
| JSON Minify | JSON minify | Remove extra whitespace into one line |
| XML Format | XML formatting | Pretty-print config files/payloads with 2-space indentation |
| XML Minify | XML minify | Remove layout whitespace between elements into one line |

> Naming convention: **format conversions** are written `source → target` (the first six, grouped together so you can search by target format); **operations indexed by format name** are written "format + action" (`URL Encode` / `URL Decode` / `JWT Decode` / `JSON Format` / `XML Minify`…); **text operations** start with a verb (`To…` / `Add…` / `Remove…` / `Get…`). The text side is always called `Text`, matching `Data: Text / Hex` in Cipher Toolkit. The four JSON / XML items are appended at the end: they belong to the "by format name" group while not disturbing the numbering and positions of the original 14 items.

### 1. String ↔ Hex

The most common industrial conversion:

- **Hex → Text**: `01 03 00 00` → visible string (using the selected encoding);
- **Text → Hex**: `hello` → `68656c6c6f` (converted to bytes with the selected encoding, then hex).

> Note: when converting hex to text, unprintable control characters appear as invisible or special forms — that is normal.

### 2. Hex Formatting

- **Add Spaces**: normalizes away whitespace and separators first, then inserts a space every two characters, turning `01030000` into `01 03 00 00` — the standard way to make a frame readable or prep it for Modbus Parse. Running it again on already-spaced frames does not chop them up;
- **Remove Spaces**: removes whitespace only (half/full-width spaces, tabs, line breaks), collapsing a multi-line paste into one line for further processing; `0x` prefixes and separators like `,`, `-`, `:` are preserved and later conversions still ignore them.

### 3. URL Encode/Decode

- **URL Encode**: `温度 25℃` → `%E6%B8%A9%E5%BA%A6%2025%E2%84%83`;
- **URL Decode**: back to the original.
- Useful for HTTP API debugging, query-string building, and analyzing URLs in logs.

### 4. Base64

- Text ↔ Base64: `hello` ↔ `aGVsbG8=`;
- Hex ↔ Base64: byte data (e.g., a frame) straight to Base64 (for JSON fields);
- Useful for API data exchange, tokens, certificate text, image bytes.

### 5. JWT Decode

- Enter a JWT (`xxxxx.yyyyy.zzzzz`) and get the JSON of **Header** and **Payload** in one click;
- Quickly inspect the signing algorithm, expiration (`exp`), user claims;
- Note: JWT Decode only decodes (no signature verification); it is for viewing, not security validation.

### 6. Case and Length

- To Upper Case / To Lower Case: normalize hex or letter case;
- Get Length: for **valid hex**, reports length after normalization (digit count, X4 hex, half length = byte count, 16-bit word count) — very handy when filling protocol length fields; spaces and line breaks do not affect the result. For **other text** (e.g., a JWT), reports the character count including inner whitespace, ignoring only leading/trailing whitespace.

### 7. Number ↔ Hex (Number Tools Tab)

A very common need in industrial frames: decode a piece of hex into a real engineering value, or pack an engineering value back into a frame. The **Number Tools** tab is dedicated to this and independent of text conversions.

| Option | Description |
|---|---|
| Select | `Hex → Number` / `Number → Hex` |
| Type | `byte` / `short` / `ushort` / `int` / `uint` / `long` / `ulong` / `float` / `double` — 9 types |
| Endian | `Big-Endian` / `Little-Endian`, default Big-Endian; Type defaults to int |

- **Hex → Number**: decodes the hex string sequentially into a list of values by the selected type and byte order, comma-separated; spaces, tabs, and line breaks are ignored; trailing bytes that do not fill a full value are ignored with a notice;
- **Number → Hex**: packs a set of values into a space-separated hex string; multiple values may be separated by comma, semicolon, or space; integers also accept `0x` hex notation (e.g., `0x0064`);
- Empty input, odd character counts, illegal hex characters, too few bytes for the type, or values out of range all produce explicit errors, never silent failure.

Typical use: holding registers `43 66 00 00` read from Modbus decode as `float` + Big-Endian to `230.0`; conversely, entering `230.0, 25.5` as `float` gives frame bytes ready to send.

### 8. JSON / XML Format and Minify (Text Tools)

For the "one blob of JSON/XML I cannot read" moments in API integration, protocol configs, and log analysis:

- **JSON Format**: re-indents with 2 spaces; numeric literals (`1.0`, very large numbers) and duplicate keys are kept as-is; Chinese and symbols like `<`, `&` are not escaped to `\uXXXX`;
- **JSON Minify**: removes all unnecessary whitespace into a single line;
- **XML Format**: re-indents with 2 spaces; an existing `<?xml ...?>` declaration is preserved on the first line;
- **XML Minify**: removes layout whitespace and line breaks between elements into one line; the declaration, if present, stays first;
- All four **ignore Encoding**: the encoding dropdown is greyed out, output is always Unicode text;
- Empty input gives `Warning: input is empty`; illegal JSON/XML syntax (trailing commas, comments, single quotes, mismatched tags, multiple root elements) shows `Invalid JSON: …` / `Invalid XML: …` in red with the parser's line and column;
- **XML whitespace semantics**: only layout whitespace inside "pure element content" is removed — mixed content (e.g., `<p>Hello <b>a</b> !</p>`), pure-text nodes (including all-whitespace values like `<v>   </v>`), CDATA, and whitespace inside `xml:space="preserve"` scopes are preserved, so field values never change;
- **DTD prohibited**: input containing `<!DOCTYPE>` is rejected as invalid XML (guards against entity bombs / XXE); JSON nesting is capped at 256 levels (same on parse and output), beyond which it reports `Invalid JSON: … maximum configured depth of 256`.

> Implemented with the built-in `System.Text.Json` and `System.Xml.Linq` — no new NuGet packages; all computation is local.

### 9. Timestamp Conversion (Time Tools Tab)

Logs, JWT `exp` / `iat`, ISO 8601 timestamps from APIs, time fields reported by devices — the classic "numbers I cannot read, timestamps I cannot fill in". The **Time Tools** tab converts both ways between Unix timestamps (seconds / milliseconds) and readable date-times:

| Option | Description |
|---|---|
| Select | `Timestamp -> DateTime` / `DateTime -> Timestamp`, default the former |
| Unit | `Auto` / `Seconds` / `Milliseconds`, default `Auto`; greyed out for `DateTime -> Timestamp` (output always gives both seconds and milliseconds) |
| Zone | `Local` (machine time zone) / `UTC` / fixed offset `-12:00` to `+14:00` (including half-hour and 45-minute offsets such as `+05:30`, `+05:45`), default `Local` |

- **Timestamp -> DateTime**: input is optional sign + ASCII digits, supporting negative timestamps before 1970; `Auto` decides by significant digits — 1–11 digits seconds, 12–15 digits milliseconds, 16+ digits reported as out of range (microseconds/nanoseconds are not supported). Output gives the selected-zone time, UTC time (merged into one line when Zone is UTC), ISO 8601, and that moment's `Seconds` and `Milliseconds` — feed a 13-digit millisecond timestamp and get the 10-digit seconds immediately;
- **DateTime -> Timestamp**: accepts `yyyy-MM-dd HH:mm[:ss]`, `yyyy-MM-ddTHH:mm[:ss]`, `yyyy/MM/dd HH:mm[:ss]`, and date-only `yyyy-MM-dd` (midnight); optional 1–7 fractional-second digits (non-zero digits beyond milliseconds are truncated with a warning); year must be 4 digits, month/day/hour/minute/second must be 2 digits;
- **Time zone handling**: without an offset in the input, it is interpreted in the selected Zone; with `Z` / `±HH:mm` / `±HHmm` (space allowed) the **input wins**, Zone only affects the display time-zone line, with an orange notice. `Local` follows system DST — non-existent local times in a DST gap report an error; ambiguous repeated times convert as standard time with an ambiguity notice; fixed offsets never observe DST;
- **Result precision**: seconds input shows to the second; milliseconds input shows 3 decimals; DateTime input with fractional seconds also shows 3 milliseconds digits in the zone and ISO lines;
- **Representable range**: `0001-01-01 00:00:00 UTC` to `9999-12-31 23:59:59 UTC` (milliseconds to `.999`; seconds `-62135596800` to `253402300799`, milliseconds `-62135596800000` to `253402300799999`). Out of range reports `Timestamp out of range`. Parsing a millisecond value as `Seconds` adds the hint "looks like a millisecond timestamp; switch to Auto or Milliseconds". If the timestamp itself is valid but the wall clock overflows year 9999 in the chosen zone (e.g., `9999-12-31 23:59:59 UTC` at `+08:00`), the UTC and timestamp lines still print with a warning instead of a total failure;
- **Input validation**: illegal characters, fractional timestamps, unit suffixes, full-width digits, non-existent calendar dates (`2025-02-30`, `2025-02-29` in a non-leap year), out-of-range time (`24:00:00`, `12:60:00`), and illegal offsets (outside `-14:00` to `+14:00`) all produce an error line with the specific reason, never silent failure.

Typical result (`1735689600123`, `Auto`, `Local (UTC+08:00)`):

```
Local (UTC+08:00): 2025-01-01 08:00:00.123
UTC: 2025-01-01 00:00:00.123
ISO: 2025-01-01T08:00:00.123+08:00
Seconds: 1735689600
Milliseconds: 1735689600123
```

- **Clear**: empties input and results without resetting direction / unit / zone; the result area's right-click `Clear` clears only results, leaving input and options. Result text can be selected and copied with Ctrl+C; there is no separate copy button.

### 10. Checksum / CRC (CRC Tools Tab)

Checksum bytes at the end of a device frame, CRC on sensors and memory, IP/TCP/UDP header checksums — doing them by hand is error-prone, and online tools raise data-leak concerns. The **CRC Tools** tab packs the 10 most common algorithms for industrial and everyday debugging, computing them in one click and giving the byte-order results at the same time:

| Algorithm | Width | Rule / parameters (poly / init / reflected / xorout) | `"123456789"` check value | Typical use |
|---|---|---|---|---|
| `SUM8` | 8 | byte-wise sum mod 256 | `DD` | DL/T 645-2007 and similar frame checksums |
| `XOR8 (BCC)` | 8 | byte-wise XOR | `31` | Block check character on serial devices |
| `LRC` | 8 | `(256 − (Σ bytes mod 256)) mod 256` | `23` | Modbus ASCII frame trailer (enter the ASCII frame in `Hex` mode; computed over the decoded bytes) |
| `Internet Checksum` | 16 | RFC 1071 one's-complement sum of 16-bit words, odd length pads `0x00` | `F62A` (9 bytes) | IPv4 / TCP / UDP / ICMP header checksum |
| `CRC-8` | 8 | `0x07 / 0x00 / no / 0x00` | `F4` | Generic 8-bit CRC, sensors / EEPROM |
| `CRC-8/MAXIM` | 8 | `0x31 / 0x00 / yes / 0x00` | `A1` | 1-Wire devices (DS18B20 etc.) |
| `CRC-16/MODBUS` | 16 | `0x8005 / 0xFFFF / yes / 0x0000` | `4B37` | Modbus RTU frame trailer (low byte first on the wire) |
| `CRC-16/CCITT-FALSE` | 16 | `0x1021 / 0xFFFF / no / 0x0000` | `29B1` | Common variant on HMIs and meters |
| `CRC-16/XMODEM` | 16 | `0x1021 / 0x0000 / no / 0x0000` | `31C3` | Legacy meters, firmware, serial protocols |
| `CRC-32` | 32 | `0x04C11DB7 / 0xFFFFFFFF / yes / 0xFFFFFFFF` | `CBF43926` | Ethernet / ZIP / PNG, file checks (same algorithm as Data Hasher's CRC32) |

> Only the common ones are included: low-frequency or industry-specific algorithms such as `SUM16`, `Fletcher-16`, `Adler-32`, `CRC-16/ARC`, `CRC-16/KERMIT`, `CRC-16/X-25`, `CRC-16/DNP`, `CRC-8/SAE-J1850`, `CRC-32C` and `CRC-64` are not included.

| Option | Description |
|---|---|
| Algorithm | The 10 algorithms above, default `SUM8`; ordered checksum → CRC-8 → CRC-16 → CRC-32 |
| Input | `Text` (converts the input text to bytes with the selected encoding) / `Hex` (parses a hex byte string, ignoring spaces, `0x` prefixes and separators such as `,` `;` `-` `:`), default `Hex` |
| Encoding | `UTF-8 / ASCII / Unicode / UTF-16BE / Latin-1 / GBK (CP936) / ANSI`, available in `Text` mode only; greyed out in the default `Hex` mode |

- **Input rules**: `Text` mode **does not trim and does not strip line breaks** — spaces, tabs and newlines are part of the data being checked (whitespace-only input is valid; only a completely empty box counts as empty); `Hex` mode reuses the shared `HexText` normalization, any letter case is accepted, separators and `0x` prefixes are ignored, and whitespace-only input counts as empty; empty input gives `Warning: input is empty, nothing to compute`; invalid hex (odd digit count, non-hex characters) reports a red error with the reason; single input is capped at **10 MB**, beyond which a warning is shown and the calculation is refused (never silently truncated).
- **Result rules**: every `Calculate` click appends one block; history is never overwritten:
  ```
  CRC-16/MODBUS (16-bit), input 9 bytes
  Hex: 4B 37   (BE: 4B37, LE: 37 4B)   Dec: 19255
  Params: poly=0x8005 init=0xFFFF refin=true refout=true xorout=0x0000
  ```
  - First line: algorithm name, width and the number of bytes covered (`Text` mode uses the byte count after conversion with the selected encoding);
  - Second line (blue): `Hex` lists the bytes in big-endian order; `BE` is the complete word built big-endian and `LE` the bytes in on-the-wire little-endian order (`4B37` ↔ `37 4B`, ready to copy into a frame); `Dec` is the unsigned decimal value; 8-bit algorithms show only `Hex: DD   Dec: 221` without repeating BE/LE;
  - Third line: CRCs show Rocksoft parameters (`poly / init / refin / refout / xorout`), checksums show the rule text;
  - `Internet Checksum` with an odd byte count adds an orange notice: a trailing `0x00` byte is padded (RFC 1071), while the byte count reported is still the original length.
- **Clear semantics**: the red `Clear` below the input area **empties input and results in one click**, like the other three tabs; the result area's right-click `Clear` **clears results only**, keeping input and options. Changing the algorithm or input format does not run automatically; click `Calculate`.

---

## 3. Application Scenarios

### Scenario 1: Industrial Frame Handling (Core Scenario)

Switching between "text ↔ hex" during device debugging:

- Device returns hex: choose `Hex → Text` to read it;
- Send a text command: choose `Text → Hex` to build the frame;
- Add Spaces to format a frame → paste into Modbus Parse / send tools;
- Remove Spaces to clean multi-line hex copied from logs.

### Scenario 2: API Integration and Data Exchange

- Chinese parameters → URL Encode to build requests;
- URLs in logs → URL Decode to read them;
- Byte arrays (frames, images) → `Hex → Base64` for JSON transport;
- Base64 returned by a peer → `Base64 → Hex` to recover raw bytes.

### Scenario 3: JWT Debugging

With JWT-authenticated APIs:

- JWT Decode to inspect token contents, expiry, and claims;
- Quickly tell whether "invalid token" is a signature problem or a content problem (decoding shows content; signature checks need the public key).

### Scenario 4: Replacing Ad-hoc Online Tools

No more online conversion sites (and no worry about leaking data): Super Toolbox does case conversion, length calculation, Base64, URL encode/decode entirely locally.

### Scenario 5: Building Protocol Fields

Use **Get Length** to get the frame length (half length = byte count) for length fields; To Upper Case to keep case style consistent.

### Scenario 6: Register Value Conversion (Number Tools)

Temperatures, pressures, and flows returned by devices are often float/double or 32/64-bit integers split across registers:

- Paste the hex data segment into Number Tools and decode by float / double / int with big/little endian;
- Conversely, pack setpoints into a hex frame for Modbus Master writes or direct TCP/UDP/serial sending;
- Multi-register data decodes into several values at once, far faster than mental math, and quickly verifies a device's byte-order convention.

### Scenario 7: Timestamp Conversion (Time Tools)

- 10- or 13-digit numbers in logs, JWT `exp` / `iat`, and database fields: paste into Time Tools, `Timestamp -> DateTime` gives local time, UTC, and ISO 8601 immediately;
- To send a time to an API or device: `DateTime -> Timestamp` converts `2025-01-01 08:00:00` to seconds/milliseconds in the chosen zone;
- Input like `2025-01-01T00:00:00Z` with an offset: just paste — the input offset wins and any difference from the selected zone is flagged.

### Scenario 8: Frame Checksum and CRC (CRC Tools)

- To verify the trailer of a frame returned by a device: paste the bytes covered by the checksum into CRC Tools `Hex` mode (spaces, commas and `0x` prefixes paste fine), pick the algorithm, and compare the `BE` / `LE` output with the trailing bytes;
- To build a downlink frame: compute `CRC-16/MODBUS` on the payload in hex; the `LE` value in the result line (e.g., `37 4B`) is exactly the two bytes to put on the Modbus RTU wire (low byte first);
- Use `SUM8` for domestic meter / DL/T 645 frame sums, `XOR8 (BCC)` for serial block checks, `LRC` for Modbus ASCII, and `Internet Checksum` for IP/TCP/UDP headers — all on the same tab.

---

## 4. Quick Start

### Step 1: Open the Plugin

Find **Super Toolbox** in the plugin tree of the main window and create an instance.

### Step 2: Choose a Conversion

- Text/encoding conversions: pick from **Select** on the **Text Tools** tab (e.g., `Hex → Text`);
- Number conversions: on **Number Tools**, pick `Hex → Number` or `Number → Hex` in **Select**, then choose **Type** and **Endian**;
- Timestamp conversion: on **Time Tools**, pick `Timestamp -> DateTime` or `DateTime -> Timestamp`; for `Timestamp -> DateTime` optionally set **Unit** (Auto / Seconds / Milliseconds) and **Zone** (Local / UTC / fixed offset);
- Checksum / CRC: on **CRC Tools**, pick the algorithm in **Algorithm** (e.g., `CRC-16/MODBUS`), then choose the input type in **Input** (default `Hex` for message bytes; switch to `Text` to check text).

### Step 3: Enter Input

- Hex conversions: paste a hex string (spaces ignored automatically);
- Text conversions: type text;
- JWT decode: paste a complete JWT;
- Timestamp conversion: paste a timestamp (`1735689600`, `1735689600123`) or a date-time (`2025-01-01 08:00:00`, `2025-01-01T00:00:00Z`);
- Checksum / CRC: in the default `Hex` mode paste message bytes (e.g., `01 03 00 00 00 0A`); in `Text` mode type text directly (spaces and line breaks take part in the calculation as-is).

### Step 4: Choose Encoding (If Needed)

To interpret text in a specific encoding, pick it in **Encoding** (UTF-8 / ASCII / Unicode / UTF-16BE / Latin-1 / GBK (CP936) / ANSI; ANSI shows the real code page, e.g., `ANSI (CP936)`).

> Encoding is only selectable when the current conversion uses it: `Hex → Text`, `Text → Hex`, `Text → Base64`, `Base64 → Text`. All others (hex conversions, Base64 ↔ Hex, case, spaces, length, URL, JWT, JSON/XML format/minify) grey it out — they do not read it, so the choice does not affect results.
> **CRC Tools** decides by `Input`: with the default `Hex` the encoding is greyed out; switch to `Text` to enable it and convert the text to bytes with that encoding.

### Step 5: Run

Click the button (its text becomes the selected conversion name; on CRC Tools the button stays `Calculate`); the result area shows:

```
Hex → Text:
hello
```

### Step 6: Clear

Click **Clear** to empty input and results for the next conversion (the same on the CRC Tools tab).

The result area also has a right-click menu: **Clear** there clears only the result history, leaving input and options alone — no need to reselect type and encoding when trying sample after sample.

---

## 5. Feature Details

### Interface Layout

```
┌────────────────────────────────────────────────┐
│  Tabs: [Text Tools][Number Tools][Time Tools]   │
│        [CRC Tools]                              │
├────────────────────────────────────────────────┤
│  Text Tools:                                     │
│    Select (conversion type)                      │
│    Encoding (available when used)                │
│    Input: Source                                 │
│    [Run button]  [Clear]                         │
├────────────────────────────────────────────────┤
│  Number Tools:                                   │
│    Select (Hex → Number / Number → Hex)          │
│    Type (byte / short / … / double)              │
│    Endian (Big-Endian / Little-Endian)           │
│    Input: Source                                 │
│    [Run button]  [Clear]                         │
├────────────────────────────────────────────────┤
│  Time Tools:                                     │
│    Select (Timestamp ↔ DateTime)                 │
│    Unit (Auto / Seconds / Milliseconds)          │
│    Zone (Local / UTC / fixed offset)             │
│    Input: Source                                 │
│    [Run button]  [Clear]                         │
├────────────────────────────────────────────────┤
│  CRC Tools:                                      │
│    Algorithm (checksum / CRC, 10 algorithms)     │
│    Input (Text / Hex)                            │
│    Encoding (available in Text mode only)        │
│    Input: Source                                 │
│    [Calculate]  [Clear]                          │
├────────────────────────────────────────────────┤
│  Result area (colored)                           │
└────────────────────────────────────────────────┘
```

### Conversion Behavior Details

| Conversion | Input requirements | Notes |
|---|---|---|
| Hex → Text | Hex (even length) | Whitespace/newlines/`0x` prefix/common separators ignored; odd length or non-hex characters → **red error**; decoded control characters are additionally counted and noted |
| Text → Hex | Any text | Converted to bytes with the selected encoding; only leading/trailing whitespace is trimmed, inner spaces kept |
| Add Spaces | Hex | Normalizes first, then inserts a space every 2 characters, no leading/trailing spaces; odd length notes the incomplete last group |
| Remove Spaces | Any | Removes whitespace only (half/full-width spaces, tabs, newlines); keeps `0x` prefixes and separators |
| Get Length | Any | Checks hex validity first: if **yes**, reports `Length` (digits) / `HexLength` (X4) / `HalfLength` (bytes) / `HalfHexLength` / `Words` (16-bit words, shown only when digits are a multiple of 4) after normalization, plus `(text length n)` when the raw text length differs; if **not** valid hex, reports the character count (inner whitespace included, leading/trailing ignored) with a notice and no hex-specific fields |
| JWT Decode | Complete JWT | Outputs Header / Payload sections; wrong segment count is an error |
| JSON Format / JSON Minify | Valid JSON (object, array, string, number, `true` / `false` / `null` at top level) | Invalid JSON (trailing commas, comments, single quotes, `NaN`...) reports `Invalid JSON: …`; Format indents 2 spaces, Minify outputs one line; Chinese and numeric literals preserved |
| XML Format / XML Minify | Valid XML (single root) | Invalid XML, multiple roots, or `<!DOCTYPE>` reports `Invalid XML: …`; declaration preserved; Format indents 2 spaces, Minify one line; mixed content / whitespace-only text / CDATA / `xml:space="preserve"` preserved |
| Base64 conversions | Valid Base64 / text / hex | Invalid Base64 reports `Input is not a valid Base64 string` |
| Hex → Number | Even-length hex (whitespace/`0x`/separators ignored) | Decoded to a value list by Type and Endian; trailing bytes short of a full value ignored with a notice; more than 2000 values shows only the first 2000 |
| Number → Hex | Values separated by comma / semicolon / space | Integers accept `0x` prefix; output is space-separated hex; `NaN`/`Infinity` encode per IEEE 754 with a notice |
| Timestamp → DateTime | Optional sign + ASCII digits (no fractions or unit suffixes) | Auto detects by significant digits (1–11 digits seconds, 12–15 digits milliseconds); 16+ digits or outside years 0001–9999 reports `Timestamp out of range`; output gives zone time, UTC, ISO 8601, and seconds/milliseconds |
| DateTime → Timestamp | `yyyy-MM-dd[ HH:mm[:ss[.fffffff]]]`, `T`-separated, `/`-separated, date-only, optional `Z` / `±HH:mm` offset | No offset → interpreted in Zone; with offset → input wins, flagged; non-existent dates, out-of-range time, illegal offsets give specific reasons; output gives seconds, milliseconds, zone time, UTC, and ISO 8601 |
| CRC Tools (Text mode) | Any text (no trim, no newline removal, whitespace-only also takes part) | Converted to bytes with the selected encoding, then computed; spaces / line breaks / tabs all take part; result lines give byte count, Hex (BE / LE) and decimal value; over 10 MB warns and refuses |
| CRC Tools (Hex mode, default) | Hex (even length) | Reuses `HexText` normalization (whitespace, separators, `0x` prefix ignored), whitespace-only counts as empty; odd length or non-hex characters → red error; over 10 MB warns and refuses |

> Unified input convention: whitespace (including full-width spaces), newlines, tabs, `0x`/`0X` prefixes, and `,` `，` `;` `；` `-` `:` `：` separators are all treated as separators — paste straight from logs, packet captures, or manuals.
> The exception is `Get Length`: it also serves arbitrary text, so the convention applies only when the input is confirmed valid hex; otherwise it counts characters (see table and FAQ Q5).

### Encoding Selection

- Affects only the text ↔ byte conversions: Text Tools' Hex → Text / Text → Hex / Text → Base64 / Base64 → Text, plus the `Text` mode of CRC Tools; for all others (including JSON/XML format and minify and CRC Tools' `Hex` mode) the encoding dropdown is greyed out, avoiding the impression that it participates;
- **GBK (CP936)** is for Chinese environments (common with domestic devices/systems); this item used to be called GB2312;
- **Latin-1** maps each byte to one character, good for "seeing raw bytes first"; encoding Chinese as Latin-1 turns it into `?`;
- **UTF-16BE** is for big-endian wide strings (instruments and custom protocols sometimes send strings in network byte order); the existing `Unicode` is little-endian (UTF-16 LE);
- **ANSI** now means the system ANSI code page (`CP936` on Simplified Chinese Windows, equivalent to GBK); the item shows the actual code page, e.g., `ANSI (CP936)`. Previously it used `Encoding.Default`, which has been UTF-8 since .NET Core, making "ANSI" actually UTF-8. To process UTF-8 strictly, pick `UTF-8` explicitly.

---

## 6. Advanced Usage and Tips

1. **Frame formatting pipeline**: `Remove Spaces` (clean) → `To Upper Case` (normalize) → `Add Spaces` (segment) — three steps turn messy log hex into tidy form;
2. **Length field calculation**: Get Length's half length is the byte count for protocol length fields, no mental math;
3. **JWT expiry check**: the `exp` value in the Payload is a Unix timestamp — copy it into Time Tools' `Timestamp -> DateTime` (Auto detects seconds/milliseconds);
4. **Base64 frames**: when debugging JSON APIs, convert a binary frame Hex → Base64 into a field and back with Base64 → Hex on the other side — a common trick for pushing industrial data to the cloud;
5. **Chinese encoding pitfalls**: with GBK/GB2312 systems, switch the encoding to `GBK (CP936)` for text ↔ Hex/Base64 conversions, or Chinese turns to garbage;
6. **Value conversion pipeline**: frame hex → `Remove Spaces` → Number Tools by type and endian → engineering value; conversely pack setpoints into hex, `Add Spaces` to segment, and send — a complete read–calculate–write loop;
7. **Time zone checking**: switch the same timestamp between `Local` / `UTC` / the peer's offset to compare wall clocks; the Seconds and UTC lines never change. If the input carries `Z` or `±HH:mm`, the input wins and an orange notice explains that the selected zone is for display only.
8. **Frame checksum check**: copy a whole frame (with checksum) from a capture or log → on CRC Tools choose `Hex` and the matching algorithm, paste the bytes covered by the checksum (excluding the trailing check bytes) → compare the `LE` value in the result line with the last two frame bytes; after editing a data field just recompute — no hand-built lookup tables.

---

## 7. Technical Principles (for Engineers)

### Conversion Engine

All conversions are local and synchronous (wrapped in Smart.Helper's `SmartConvert` and the .NET standard library):

```
string ↔ bytes: Encoding (UTF-8/ASCII/Unicode/UTF-16BE/Latin-1/GBK/ANSI=system code page) encode/decode
Hex ↔ bytes: SmartConvert.HexStringToByteArray / ByteArrayToHexString
Base64: Convert.ToBase64String / FromBase64String
URL: WebUtility.UrlEncode / UrlDecode
JWT: SmartConvert.DecodeJwt (Base64Url decode of Header/Payload)
JSON format/minify: JsonDocument.Parse → JsonSerializer.Serialize(JsonElement)
                  WriteIndented = true/false, UnsafeRelaxedJsonEscaping keeps Chinese; max depth 256
XML format/minify: XmlReader (DtdProcessing.Prohibit) → XDocument(LoadOptions.PreserveWhitespace)
                  → strip layout whitespace between elements → XmlWriter indented / single-line output (2 spaces, declaration and text line breaks preserved)
Length: normalized digit count for valid hex, string Length for other text (both shown alongside X4 hex)
Number ↔ Hex: BinaryPrimitives reads/writes by Big-Endian / Little-Endian
             integers: Read/Write Int16/32/64 (Big/Little Endian)
             floats: SingleToInt32Bits / DoubleToInt64Bits, then read/write by byte order
Timestamp ↔ DateTime: DateTimeOffset.FromUnixTimeMilliseconds / ToUnixTimeSeconds / ToUnixTimeMilliseconds
            + TimeZoneInfo.Local (DST gaps and ambiguous times); date-time validated by regex then built from components
Checksum / CRC: ChecksumCatalog — 10 descriptors (name / width / polynomial / init / refin / refout / xorout / check value)
            → ChecksumCalculator: SUM8 / XOR8 / LRC / Internet Checksum computed directly;
              CRCs build a 256-entry lookup table per descriptor (reflected: reversed polynomial, LSB-first;
              non-reflected: polynomial, MSB-first), cached per algorithm instance; Refin ≠ Refout falls back to a bitwise generic loop
```

### Key Design Points

- **Hex tolerance**: all hex inputs (Hex → Text / Hex → Base64 / Add Spaces / Get Length / Number Tools) share one normalization entry, `HexText`, which cleans whitespace and separators before validating. **Illegal input always raises an error — never echoes the input back or silently returns an empty result** (`SmartConvert.HexStringToByteArray` returns a zero-length array instead of throwing, so an explicit empty check is required);
- **Get Length semantics**: since it also serves arbitrary text, it first checks whether the input is valid hex and uses the hex count only then; otherwise it falls back to character count with a notice, rather than treating `HexText.Normalize` output as the length (`-` is a hex separator but also a legal Base64Url character, so a JWT signature would silently lose 1);
- **Add Spaces algorithm**: after normalization, groups every 2 characters (1 byte) with a space between groups, no leading/trailing spaces; odd length leaves a 1-character last group and reports it;
- **Pluggable encoding**: all text ↔ byte conversions go through the `Encoding` abstraction; switching encoding switches the conversion semantics;
- **Result coloring**: info lines (conversion name) with timestamp are black, results blue, warnings orange, errors red — the DataLog palette used across the product;
- **Timestamp semantics**: seconds/milliseconds are first converted to a `DateTimeOffset` instant and then read in the other unit; negative timestamps (before 1970) floor toward negative infinity per Unix definition (`-500 ms` corresponds to `-1 s`). `Auto` decides only by significant digits (leading zeros and sign excluded) without guesswork; picking the wrong unit manually produces an out-of-range error that hints at the likely unit;
- **Time zone priority**: an offset in the input (`Z` / `±HH:mm`) wins; Zone only affects display lines with an orange notice. Without an offset, Zone interprets the input; `Local` errors on DST gaps and treats ambiguous times as standard time with a notice; fixed offsets ignore DST;
- **Partial success at boundaries**: when the timestamp is inside years 0001–9999 but adding the chosen zone offset overflows the wall clock, UTC and timestamp lines still print, only the zone line is omitted with a warning;
- **JWT decoding**: split by `.`, Base64Url-decode the Header/Payload segments to JSON, signature (third) segment is not verified — pure viewer semantics;
- **JSON / XML formatting**: validity is decided entirely by the framework parsers (`JsonDocument` / `XDocument`), no hand-written scanner; leading/trailing whitespace and a leading BOM are stripped before parsing; empty input gets an orange warning from the entry point, and parse failures become an `ArgumentException` with the reason on the red error line. XML is deliberately loaded with `LoadOptions.PreserveWhitespace` and then layout whitespace is cleaned semantically: default parsing would drop all-whitespace values like `<v>   </v>`; cleaning is done by `StructuredTextFormatter` and respects `xml:space`.
- **Checksum / CRC, data-driven**: the 10 algorithms are one descriptor each in `ChecksumCatalog` (width and Rocksoft parameters); computation, the parameter line and the harness self-check are all driven by the same descriptors, not re-coded per CRC in the calculator. Every descriptor carries its standard `"123456789"` check value, asserted one by one by the harness, so a mistyped parameter fails immediately. `Internet Checksum` follows RFC 1071 (one's-complement sum of 16-bit big-endian words), pads a trailing `0x00` for odd lengths and prints an orange notice. `ChecksumInput` alone handles Text / Hex to bytes and the 10 MB limit, so the harness can verify it without the UI.

---

## 8. FAQ

**Q1: Hex to text produces garbled output?**
Check that the selected encoding matches the data source (GBK/GB2312 data decoded as UTF-8 is always garbled) and that the input really is hex. Domestic devices mostly use GBK/GB2312; choosing `GBK (CP936)` or `ANSI (CP936)` usually works.
If the output looks blank rather than garbled, the decoded bytes are control characters (the tool notes the invisible character count below the result) — not a failure.

**Q2: Base64 decoding errors?**
A Base64 string must be a multiple of 4 in length and contain only Base64 characters. Check for mixed-in newlines or spaces (Remove Spaces can clean them first).

**Q3: JWT Decode shows garbled text or fails?**
Make sure you pasted a complete JWT (all three segments, the whole token) without quotes or extra characters; JWTs use Base64Url (`-`, `_`), which the tool handles.

**Q4: Length is wrong after Add Spaces?**
Add Spaces first cleans whitespace and separators, then groups by 2 characters, with no leading/trailing spaces; running it again on an already formatted frame does not chop it up. For odd-length input the last group has 1 character, and the tool shows `Warning: hex digit count is odd`.

**Q5: What is the half length in Get Length?**
`HalfLength` is the normalized hex digit count divided by 2 — the **number of bytes** the hex represents, exactly what you need for a protocol length field; `Words` is the number of 16-bit words (shown only when digits are a multiple of 4, so 3 bytes is not shown as "1 word").
This applies only to **valid hex**: spaces, newlines, `0x` prefixes, and common separators do not count; `(text length n)` is appended when the raw text length differs.
Non-hex input such as JWTs or plain text is counted by **characters** — inner whitespace is content, only leading/trailing ignored — with `Warning: input is not hex digits ...`. For example, a 368-character JWT reports `Length:368` and is not trimmed to 367 because its signature contains a `-` (a hex separator, but also a valid Base64Url character).

**Q6: Does the tool go online?**
No. All conversions run locally; sensitive data never leaves the machine.

**Q7: Number Tools decodes an implausible value (e.g., a huge float)?**
Try the other byte order in Endian first (Big-Endian / Little-Endian); if still implausible, check Type (a 32-bit value built from two 16-bit registers should use int/float; a single register uses short/ushort). This reflects device byte-order and type conventions, not a conversion error.

**Q8: Can several numbers be converted at once?**
Yes. Number → Hex packs values separated by comma, semicolon, or space; Hex → Number decodes the whole hex string sequentially into a value list by type.

**Q9: "Not enough bytes" or "length is not even"?**
For Hex → Number the byte count must be at least the selected type's length (byte 1, short/ushort 2, int/uint/float 4, long/ulong/double 8), and the total length must be even; trailing bytes short of a full group are ignored and noted in the result.

**Q10: JSON / XML formatting errors, or DOCTYPE rejected?**
Look at the line/column at the end of the red `Invalid JSON: …` / `Invalid XML: …` line. Common causes: JSON trailing commas, comments, single quotes, mixed quote styles; unclosed XML tags or multiple root elements. XML containing `<!DOCTYPE>` is rejected deliberately (DTD prohibited against entity-expansion attacks); if you really need to process such a document, remove the DTD declaration outside first. Leading/trailing whitespace and a leading BOM are stripped automatically.

**Q11: The converted time differs from expectations by 8 hours (or another offset)?**
Check the zone shown in the info line: the default Zone is `Local` (in China, `UTC+08:00`). Choose `UTC` to compare against UTC, or the peer's fixed offset. When the input carries `Z` / `±HH:mm`, that offset wins and switching Zone only changes the displayed zone line with an orange notice; remove the suffix from the input if you want Zone to interpret it.

**Q12: `Timestamp out of range`, or it looks like microseconds?**
Auto detects by significant digits: 1–11 digits seconds, 12–15 digits milliseconds; 16+ digits is usually microseconds/nanoseconds, which this tool does not convert. Choosing `Seconds` manually overrides for 12-digit second timestamps (maximum `253402300799`). A 13-digit millisecond timestamp parsed as `Seconds` overflows, and the error notes "looks like a millisecond timestamp"; switch back to `Auto` or `Milliseconds`. The range is `0001-01-01 00:00:00 UTC` to `9999-12-31 23:59:59 UTC` (milliseconds to `.999`).

**Q13: `Invalid datetime` / `Invalid timezone offset`?**
Check per the message: months 1–12; day not beyond the month's length (`2025-02-30`, `2025-02-29` in a non-leap year are invalid; `2024-02-29` is valid); hour 00–23, minute/second 00–59; year 4 digits, month/day 2 digits (`2025-1-1` is not recognized); offset `-14:00` to `+14:00`. With 1–7 fractional-second digits, non-zero digits beyond milliseconds are truncated with a warning. In the `Local` zone, local times inside a DST gap do not exist and raise an error.

**Q14: The CRC Tools value differs from the device or an online tool?**
Check three things in order: ① **algorithm variant** (e.g., `CRC-16/MODBUS` and `CRC-16/CCITT-FALSE` are both 16-bit but differ in parameters — the `Params` line, third line of the result, lists the `poly / init / refin / refout / xorout` in use); ② **byte range covered** (whether header / slave ID / function code / data are included; the trailing check bytes themselves are not); ③ **byte order**: `BE` is the complete word in big-endian, `LE` is the bytes in on-the-wire little-endian order (for a Modbus RTU trailer read `LE` — `4B37` corresponds to `37 4B` on the wire). Also note `Text` mode does not strip spaces or line breaks: one extra newline changes the result, so use `Hex` mode when checking a frame.

---

## 9. Collaboration with Other Plugins

| Plugin | How they work together |
|---|---|
| Modbus Parse | Add Spaces to format a frame before pasting it for parsing; register hex from the parser can be decoded in Number Tools |
| Modbus Master / Slave | Decode register values as float/int to verify, or pack setpoints into write frames; pick `CRC-16/MODBUS` in CRC Tools to compute / check the RTU trailing `LE` bytes |
| TCP/UDP family | Remove Spaces / To Upper Case tidies frames from logs for reuse |
| Data Hasher | Encoding conversion and hashing complement each other for a full data pipeline |
| Serial Monitor | Convert text commands ↔ hex frames before sending |
| JWT Decode (same plugin) | Copy `exp` / `iat` from the Payload into Time Tools `Timestamp -> DateTime` for a readable time |

---

## 10. Target Audience

- **Industrial control engineers**: tidying frame formats, text ↔ hex, device time fields;
- **API/backend developers**: daily URL, Base64, JWT handling; log and API timestamp checks;
- **Testers**: frame construction and recovery, format conversion;
- **Protocol developers**: length computation, byte-order formatting, frame checksum / CRC verification;
- **Anyone working with technology**: everyday "small conversions" in one toolbox.

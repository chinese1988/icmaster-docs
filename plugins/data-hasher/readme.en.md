# Data Hasher

[中文文档](./readme.md)

> A data, file, and HMAC hashing tool — computes hashes/checksums for text, hex data, and files, supports HMAC message authentication codes, and covers MD5, SHA256, SHA512, the Chinese national SM3 algorithm, CRC32, and file version info extraction.
> Aimed at software releases, firmware verification, data integrity checks, and security testing.

---

## 1. Overview

**Data Hasher** is the built-in hashing tool of Liangyou Industrial Control Assistant (ICMaster). It computes hash values and checksums for text, hex data, and files.

A hash maps arbitrary data to a fixed-length "fingerprint". It is used everywhere in engineering and development:

- **Software/firmware release**: publish installers together with checksums so users can verify the file is intact and untampered;
- **Data integrity**: compare hashes before and after transfer to confirm nothing was corrupted;
- **Secure storage**: store passwords and keys as hashes;
- **Communication checks**: CRC32 and similar checksums detect transmission errors.

Data Hasher brings the common algorithms into one window — no commands to memorize, no extra tools to install:

**Data Hash**: enter text or hex, compute MD5 / SHA256 / SHA512 / SM3 with one click;
**HMAC Hash**: enter data and a key, compute HMAC-MD5 / HMAC-SHA256 / HMAC-SHA512 / HMAC-SM3; the key accepts Text / Hex / Base64;
**File Hash**: select multiple files and batch-compute MD5 / SHA256 / SHA512 / SM3 / CRC32, optionally extracting **version info** and **modification time**.

### Feature Overview

| Feature | Description |
|---|---|
| Data hash | Text / Hex input; computes MD5, SHA256, SHA512, SM3 (no CRC32) |
| HMAC hash | Data + key; computes HMAC-MD5 / HMAC-SHA256 / HMAC-SHA512 / HMAC-SM3; key formats Text, Hex, Base64 |
| Optional uppercase output | All three tabs have an Uppercase checkbox (off by default): off → lowercase, on → uppercase |
| Selectable text encoding | Text input supports UTF-8 / ASCII / Unicode / UTF-16BE / Latin-1 / GBK / ANSI to match third-party tools that use GBK or ANSI |
| File hash | Batch MD5, SHA256, SHA512, SM3, CRC32 across multiple files |
| File metadata | Optionally extract File Version and last-modified Date |
| Selectable algorithms | Tick the algorithms you need; compute several hashes at once |
| SM3 support | Built-in SM3 (Chinese national standard) |
| Async computation | MD5 / SHA256 / SHA512 / SM3 use async APIs so large files do not freeze the UI (CRC32 reads in chunks on the main thread) |
| Progress display | The file-hash progress bar advances per "file × selected algorithm" |

---

## 2. Core Features

### 1. Data Hash (Text / Hex Input)

- **Text mode**: type a string (e.g., `hello world`); it is converted to bytes with the **Encoding** dropdown (default UTF-8) before hashing;
- **Hex mode**: enter a hex byte string (e.g., `01 03 00 00`) and hash the raw bytes — identical to hashing device/protocol data. Encoding is meaningless here and is greyed out;
- Tick the algorithms you need (MD5 / SHA256 / SHA512 / SM3) and click **Hash** to compute all at once; results appear on separate lines. This page offers **only these four algorithms**; CRC32 is available only on the File Hash page;
- Algorithm checkboxes, Input Format, Encoding, Uppercase, and the Hash / Clear buttons sit on **one row**. On the Data Hash page only MD5 is ticked by default; tick others as needed;
- **Uppercase** controls hex case: unchecked by default (lowercase); checked, all output is uppercase;
- Each **Hash** click **appends** to the result area (nothing is cleared automatically); click **Clear** to start over;
- If the input box is empty, nothing is computed and focus simply returns to the input box.

#### Encoding

Hashing operates on **bytes**, not characters. The same Chinese text has different bytes under different encodings, so the hashes differ. Seven encodings are offered:

| Option | Description |
|---|---|
| UTF-8 | Default; also the default for .NET, Python, Go, and most online tools |
| ASCII | Only 0x00–0x7F; non-ASCII characters become `?` |
| Unicode | UTF-16 LE (little-endian double byte) |
| UTF-16BE | UTF-16 BE (big-endian double byte). Instruments and custom protocols often transmit wide strings in network byte order (big-endian) |
| Latin-1 | ISO-8859-1 (CP28591): 1 byte = 1 character lossless mapping. Ideal for inspecting unknown payloads: bytes above 0x7F are not turned into `?` as ASCII would do |
| GBK (CP936) | Code page 936 GBK table (a superset of GB2312). Matches old Java `getBytes()` and legacy PHP handling of Chinese; formerly labeled GB2312, now named after the real table |
| ANSI (CP936) | The system's current ANSI code page, which is CP936 on Chinese Windows. The label is generated from the actual code page, e.g., `ANSI (CP936)`; on English systems it may show `ANSI (CP1252)` |

> On Chinese Windows, `GBK (CP936)` and `ANSI (CP936)` resolve to the same code page 936 (.NET caches the encoding instance, so they are the same object) and produce identical hashes; either is fine. They diverge only on non-Chinese systems.
>
> `Latin-1`'s "lossless" property holds only in the **bytes → characters** direction (for viewing raw bytes). Going the other way, encoding Chinese as Latin-1 yields `?` (0x3F), so it is not the choice for "hashing Chinese"; control characters (0x00–0x1F) also remain invisible — Hex mode is more direct if you need the bytes themselves.
>
> When results disagree with a third-party online tool, first check which encoding it uses. If it hashes GBK/GB2312, switch Encoding to GBK (CP936) here to reproduce the same result.

### 2. File Hash (Batch)

- Supports **multiple files** selected at once;
- Each file outputs: path, size (bytes), and the hash for each ticked algorithm, separated by a blank line;
- Selecting files with **Browse...** starts computation immediately and **first clears the previous results**;
- By default Version, Date, MD5, SHA256, CRC32 are ticked; SHA512 and SM3 must be ticked manually;
- **Uppercase** controls the hex case of MD5 / SHA256 / SHA512 / SM3 / CRC32: off by default (lowercase); on → uppercase (Version and Date are unaffected);
- With no algorithm ticked, selecting files does nothing (no progress bar appears); ticking only Uppercase does not count as a computation item either;
- MD5 / SHA256 / SHA512 / SM3 use **async APIs + internal chunked reading**, so computation does not block the UI; CRC32 reads in 4096-byte chunks on the main thread, so the UI briefly pauses while a single very large file is hashed;
- The progress bar shows only during computation; its maximum is files × ticked algorithms, advancing by 1 per item completed.

### 3. File Metadata

When ticked, file hash output includes:

- **Version**: the **File Version** field from the file's resources (only PE files such as EXE/DLL with version resources; plain text or files without version resources show `unknown`);
- **Date**: the file's last modification time (`yyyy-MM-dd HH:mm:ss`).

### 4. Algorithm Reference

| Algorithm | Output length | Description |
|---|---|---|
| MD5 | 128 bits (32 chars) | Classic checksum for quick integrity comparison |
| SHA256 | 256 bits (64 chars) | Secure hash; currently the most widely used checksum |
| SHA512 | 512 bits (128 chars) | Longer digest, higher security margin |
| SM3 | 256 bits (64 chars) | Chinese national standard hash (GB/T 32905) |
| CRC32 | 32 bits (8 chars) | Checksum for transmission error detection (File Hash page only) |

> MD5 / SHA256 / SHA512 / SM3 / CRC32 output is **lowercase** hex by default; ticking Uppercase outputs **uppercase** (CRC32 is 8 chars, zero-padded on the left).
> File-hash CRC32 is computed incrementally in chunks (4096-byte buffer), so large files finish quickly.

### 5. HMAC Hash (Message Authentication Code)

- Choose the algorithm in **Hash Algorithm**: MD5 / SHA256 / SHA512 / SM3;
- Choose the key format in **Key Format**: Text / Hex / Base64;
  - `Text`: the key is converted to bytes with the **Encoding** dropdown (default UTF-8); **Encoding is enabled**;
  - `Hex`: the key is parsed as hex bytes (spaces ignored; non-hex characters give `Invalid hex string.`); **Encoding is disabled**;
  - `Base64`: the key is decoded as Base64 text (invalid input gives `Invalid Base64 string.`); **Encoding is disabled**;
- **Uppercase** controls hex case: off by default (lowercase); on → uppercase;
- Uses `Smart.Security`'s `HmacMD5 / HmacSHA256 / HmacSHA512 / HmacSM3`; the key must be at least **16 bytes** (shorter keys produce a red error message);
- Empty data or empty key means no computation; focus returns to the relevant input box. Results are **appended**; **Clear** empties the data, key, and result area.

### 6. Results and Clearing

- Data Hash, HMAC Hash, and File Hash each have an independent result area;
- **Clear on Data Hash / HMAC Hash** empties inputs and results for continuous work;
- **Clear on File Hash** only empties the result area, leaving selected algorithms untouched.

---

## 3. Application Scenarios

### Scenario 1: Software/Firmware Release Verification

When publishing host installers or device firmware (.bin):

- Compute MD5 / SHA256 with File Hash and include them in the release notes;
- Users download and verify the file is intact and untampered;
- Using SHA256 (rather than MD5) for security is industry practice.

### Scenario 2: File Transfer Integrity

After moving large files by USB drive, email, or cloud storage:

- Record the hash before transfer, recompute after and compare;
- A mismatch means the file was corrupted or modified — transfer again.

### Scenario 3: Firmware Upgrade Safety

Before upgrading device firmware, compare the package's SHA256 / SM3 to avoid flashing corrupted or tampered firmware that could brick the device.

### Scenario 4: Data and Protocol Verification

- Compute MD5 / SHA256 / SM3 fingerprints of protocol data (Hex) when building integrity self-check logic;
- To get a CRC32 of a frame, save it as a file and use the **File Hash** page (Data Hash offers no CRC32 and neither page offers Modbus CRC16);
- Hash strings for password storage or signature verification tests;
- SM3 suits projects with Chinese cryptographic compliance requirements.

### Scenario 5: Everyday Fingerprint Comparison

Two files the same? Compute and compare hashes — even with identical names and sizes, different content gives different hashes (collision probability is negligible).

---

## 4. Quick Start

### Step 1: Open the Plugin

Find **Data Hasher** in the plugin tree of the main window and create an instance. Three tabs sit at the bottom: **File Hash** (opens by default), **Data Hash**, and **HMAC Hash**; each is an independent form.

### Step 2: Data Hash

1. Switch to the **Data Hash** tab and type content (watermark `Please enter the data to be processed...`):
   - Default text mode: type a string;
   - Choose an **Encoding** if needed (default UTF-8; pick GBK (CP936) to match tools that hash GBK);
   - Switch Input Format to Hex to enter hex bytes (Encoding greys out);
2. Tick the algorithms you need (only MD5 is ticked by default; tick SHA256 too, say);
3. Click **Hash**; the result area shows (for `hello world` in UTF-8):

```
MD5: 5eb63bbbe01eeed093cb22bb8f5acdc3
SHA256: b94d27b9934d3e08a52e52d7da7dabfac484efe37a5380ee9088f7ace2efcde9
```

### Step 3: File Hash

1. Switch to **File Hash** and click **Browse...** to pick files (multi-select allowed);
2. Tick algorithms (MD5 / SHA256 / SHA512 / SM3 / CRC32) and metadata (Version / Date); by default Version, Date, MD5, SHA256, CRC32 are ticked;
3. Computation starts as soon as files are selected (previous results are cleared first); the progress bar advances per "files × ticked algorithms";
4. Results are listed per file:

```
File: D:\release\setup.exe
Size: 12345678 bytes
Version: 1.2.3.4
Date: 2026-07-01 10:30:00
MD5: ...
SHA256: ...
```

### Step 4: HMAC Hash

1. Switch to the **HMAC Hash** tab; enter the data to hash in the top box and the key in **Key**;
2. Choose the algorithm in **Hash Algorithm** (MD5 / SHA256 / SHA512 / SM3);
3. Choose the key format in **Key Format** (Text / Hex / Base64): with Text, **Encoding** is available; with Hex or Base64 it is disabled;
4. Tick **Uppercase** if you want uppercase output (off by default, lowercase), then click **Hash**:

```
HMAC-SHA256: 0b1f...
```

### Step 5: Copy Results

Select the result text and copy it for comparison or publication.

---

## 5. Feature Details

### Interface Layout

```
┌─────────────────────────────────────────────────┐
│  File Hash (default tab)                         │
│   ├─ Option row (single line): Browse... / Clear │
│   │    + Version / Date / MD5 / SHA256 /         │
│   │      SHA512 / SM3 / CRC32 / Uppercase        │
│   ├─ Result area                                 │
│   └─ Progress bar (docked at the bottom of the   │
│        result area, visible only while computing)│
├─────────────────────────────────────────────────┤
│  Data Hash                                       │
│   ├─ Input box (multi-line, watermark Please     │
│   │    enter the data to be processed...)        │
│   ├─ Option row (single line): MD5 / SHA256 /    │
│   │      SHA512 / SM3 / Uppercase + Input Format │
│   │      dropdown + Encoding dropdown +          │
│   │      Hash / Clear buttons                    │
│   └─ Result area                                 │
├─────────────────────────────────────────────────┤
│  HMAC Hash                                       │
│   ├─ Data input box (multi-line)                 │
│   ├─ Key row: Key input + Key Format dropdown    │
│   ├─ Option row: Hash Algorithm + Encoding       │
│   │       dropdown + Uppercase + Hash / Clear    │
│   └─ Result area                                 │
├─────────────────────────────────────────────────┤
│  File Hash │ Data Hash │ HMAC Hash ← bottom tabs │
└─────────────────────────────────────────────────┘
```

> Options on the Data Hash and HMAC Hash pages each occupy **one row**; on the File Hash page the checkboxes and Browse/Clear also share one row.

### Input Formats (Data Hash)

| Format | Example | Computation |
|---|---|---|
| Text | `hello world` | converted to bytes with the selected Encoding (default UTF-8) |
| Hex | `01 03 00 00` | raw bytes hashed directly; spaces ignored |

Hex input accepts only `0-9`, `A-F`, `a-f`, and spaces: `01 03 00 00`, `01030000`, `0a0b` are fine; `0x` prefixes, commas, hyphens, or tabs (`0x01`, `01,03`, `01-03`) are not. An odd length or an illegal character makes the result empty, with `Invalid hex string.` in red — never a silent failure. The input box is multi-line, but **line breaks are not separators** — merge a multi-line pasted frame into one line first.

### File Hash Output Example

```
File: D:\fw\device_v2.1.bin
Size: 2097152 bytes
Date: 2026-08-01 09:15:22
MD5: 3f9a...
SHA256: 7e1b...
SM3: 9c2d...
CRC32: 1a2b3c4d
```

---

## 6. Advanced Usage and Tips

1. **Prefer SHA256**: for published checksums use SHA256 (MD5 is no longer adequate for security, only for quick integrity comparison);
2. **Fingerprints before firmware signing**: compute SM3/SHA256 of the final firmware before release and archive them for future traceability;
3. **Batch management**: select many files at once and tick the needed algorithms — ideal for verifying an entire release directory;
4. **Testing protocols in Hex mode**: when developing communication protocols, use Hex mode to compute MD5 / SHA256 / SM3 over frames as fingerprints; for CRC32 save the frame as a file and use the File Hash page (this plugin does not provide Modbus CRC16);
5. **Version info extraction**: tick Version when batch-processing EXE/DLL files to collect version numbers for release manifests;
6. **Combined checks**: tick MD5 + SHA256 together for both internal quick comparison and external security checks;
7. **Cross-system comparison**: when hashes of Chinese text disagree with another tool or legacy system, try UTF-8 / GBK (CP936) / ANSI in Encoding — a match means the only difference was encoding; if still different, the input itself differs (line breaks, full/half-width chars, invisible characters).

---

## 7. Technical Principles (for Engineers)

### Data Hash

Built on .NET's built-in hash algorithms plus SM3 (wrapped in Smart.Security):

```
text → selected encoding (default UTF-8) → byte[]
hex  → SmartConvert.HexStringToByteArray(text, " ") (spaces ignored) → byte[]
        │
        ▼
SmartHash.MD5Hash / SHA256Hash / SHA512Hash / SM3Hash
  ├─ (string, Encoding) overload      ← text mode
  └─ (ReadOnlySpan<byte>) overload    ← hex mode (bypasses encoding)
        ▼
digest → SmartConvert.ByteArrayToHexString(...) → lowercase by default
         (ToUpperInvariant when Uppercase is ticked) → hex string
```

Encodings come from `ICMaster.Common.EncodingEx`, shared with Super Toolbox, serial, and TCP/UDP plugins; its static constructor registers `CodePagesEncodingProvider`, so GBK and other code pages work out of the box. The labels for `GBK (CPxxx)` and `ANSI (CPxxx)` are built from the real `CodePage`: the former is fixed at 936, the latter uses `CultureInfo.CurrentCulture.TextInfo.ANSICodePage` (avoiding the .NET Core quirk where `Encoding.Default` is always UTF-8 and would duplicate the UTF-8 entry).

### File Hash

- **Async computation**: `SmartFileHash.MD5HashAsync` / `SHA256HashAsync` / `SHA512HashAsync` / `SM3HashAsync` run asynchronously without blocking the UI;
- **Chunked CRC32**: `System.IO.Hashing.Crc32` computes incrementally, reading the `FileStream` in 4096-byte chunks into `Append` to avoid loading large files at once; this step runs synchronously on the main thread and formats as lowercase `x8` zero-padded (`X8` when Uppercase is ticked);
- **Version info**: `FileVersionInfo.GetVersionInfo` reads the `FileVersion` field from file resources;
- **Progress model**: the progress bar maximum is files × ticked algorithms (`CaclHashCount`, not counting Uppercase), advancing by 1 per item — an accurate overall progress.

### HMAC Hash

```
data text → _encoding.GetBytes(data) → byte[]
key       → Text: _encoding.GetBytes(key)
            Hex: SmartConvert.HexStringToByteArray(key, " ")
            Base64: Convert.FromBase64String(key.Trim())
        │
        ▼
SmartHash.HmacMD5 / HmacSHA256 / HmacSHA512 / HmacSM3(dataBytes, keyBytes)
        │  (Smart.Security requires the key to be at least 16 bytes)
        ▼
digest → hex string (lowercase by default, uppercase when Uppercase is ticked)
```

- The key format determines how key bytes are parsed; in `Text` the Encoding dropdown is enabled and applies to both the data and the text key; in `Hex` / `Base64` it is disabled (the key is already bytes and is not encoded);
- The three tabs (File Hash / Data Hash / HMAC Hash) are independent `UIPage` forms created by `FrmDataHasher` on `Load` and hosted in their `TabPage`s; state is not shared. Adding a tab means adding one form, one empty `TabPage`, and one factory delegate.

---

## 8. FAQ

**Q1: Why does the same content hash differently from another tool?**
Hashes work on bytes, not characters. In Text mode the string is first converted with **Encoding** (default UTF-8): English letters and digits have the same bytes in UTF-8, GBK, ASCII, and Latin-1, so results agree; once Chinese or other non-ASCII characters appear they diverge. Most domestic online tools default to GBK/ANSI — switch Encoding to **GBK (CP936)** (or ANSI) to align, or use Hex mode to feed raw bytes and be independent of any tool. Also check for invisible input such as line breaks and spaces.

**Q2: Hex input reports Invalid hex string.?**
Check: the length must be even; only 0-9, A-F, a-f, and spaces are allowed; spaces are ignored (`01 03 00 00` equals `01030000`), but `0x` prefixes, commas, hyphens, tabs, and line breaks are not accepted. Once the error appears the computation stops, and the red message shows in the result area.

**Q3: File hashing is slow?**
Hashing multi-GB files means reading the whole file; the time is expected. MD5 / SHA256 / SHA512 / SM3 are async, so the rest of the UI remains usable; CRC32 reads in chunks on the main thread, so the UI briefly pauses while a single very large file is processed.

**Q4: Version shows unknown?**
The file has no version resources (plain text, or a PE file without version info). Only EXE/DLL files with version resources provide File Version.

**Q5: CRC32 versus MD5?**
CRC32 outputs 32 bits, mainly for transmission/storage error detection, and is available only on the **File Hash** page. MD5 outputs a 128-bit digest for integrity checks. For security use SHA256 or stronger.

**Q6: Why do results pile up after clicking Hash?**
Data Hash and HMAC Hash append results; consecutive computations do not clear automatically. **Clear** empties inputs and results together. File Hash, in contrast, clears old results automatically whenever files are selected via Browse.

**Q7: HMAC reports the key is shorter than 16 bytes or the key format is invalid?**
`Smart.Security` requires keys of at least 16 bytes. For Text, the byte count is after encoding (each Chinese character is 3 bytes in UTF-8); Hex counts 2 characters per byte; Base64 counts decoded bytes. Illegal hex gives `Invalid hex string.`, illegal Base64 gives `Invalid Base64 string.`. Lengthen the key or switch key format as needed.

---

## 9. Collaboration with Other Plugins

| Plugin | How they work together |
|---|---|
| Modbus Parse | Compute MD5 / SHA256 fingerprints of parsed frames in Hex mode for archiving and before/after comparison (CRC16 inside Modbus frames is handled by the protocol; this plugin does not compute CRC16) |
| Modbus Slave / Master | Compare fingerprints of the same frame in Hex mode to confirm both sides process the same byte stream |
| Super Toolbox | Base64 and other encodings complement hashing for a complete data-processing chain |

---

## 10. Target Audience

- **Industrial control engineers**: firmware verification, upgrade package validation;
- **Software release / ops staff**: publishing and checking installer hashes;
- **Security testers**: SM3 verification, data fingerprint comparison;
- **Embedded developers**: firmware integrity and checksum algorithm verification;
- **Technology enthusiasts**: understand hashes and checksums in practice.

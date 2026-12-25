# Cipher Toolkit

[中文文档](./readme.md)

> A cryptography and signature tool — RSA / AES / AES-GCM and the Chinese national SM2 / SM4 / SM4-GCM encryption, decryption, signing, verification, and key format conversion in one window.
> Aimed at protocol integration, key debugging, firmware signature checks, and SM-algorithm migration verification.

---

## 1. Overview

**Cipher Toolkit** is the built-in cryptography toolbox of Liangyou Industrial Control Assistant (ICMaster). It gathers the four families of algorithms most used in engineering integration into one window, with seven tabs: switch tabs to switch algorithm, no jumping between command lines, online tools, or scripts.

Cryptography shows up in three places in engineering:

- **Link encryption**: AES / SM4 encrypt frames between devices and platforms; RSA / SM2 exchange keys or sign;
- **Identity and integrity**: private-key signing, public-key verification — confirming data comes from a trusted party and is unmodified (firmware package verification is the classic case);
- **Protocol integration**: the peer SDK's ciphertext will not decrypt, or your signature will not verify, and each step must be compared separately.

Previously this meant scripts or online tools (with the risk of leaking keys). Cipher Toolkit does everything **locally offline**:

- **RSA Cipher**: public-key encrypt, private-key decrypt, 6 paddings, keys convertible among 4 wrapping formats;
- **RSA Sign**: private-key sign, public-key verify, 4 digest algorithms;
- **AES**: 128 / 192 / 256-bit keys, CBC / ECB / CFB8 / CFB128 / CTR / OFB, 4 paddings;
- **SM2 Cipher**: SM2 elliptic-curve encryption, three curves, two ciphertext layouts;
- **SM2 Sign**: SM2 signing and verification, custom user ID supported;
- **SM4**: SM4 block cipher, CBC / ECB / CTR / CFB128 / OFB, 4 paddings;
- **AES / SM4 GCM**: authenticated encryption (AEAD) producing an auth tag on encrypt, optional AAD, decrypt verifies the tag before releasing plaintext.

### Feature Overview

| Feature | Description |
|---|---|
| Algorithms | RSA encrypt/decrypt and sign/verify, AES, AES-GCM, SM2 encrypt/decrypt and sign/verify, SM4, SM4-GCM |
| Modes | AES six (CBC / ECB / CFB8 / CFB128 / CTR / OFB), SM4 five (CBC / ECB / CTR / CFB128 / OFB); CFB128 matches Java `AES/CFB` and OpenSSL `-aes-256-cfb` byte for byte |
| Input | Text (converted with the selected encoding) or Hex |
| Output | Ciphertext / signature as Base64 or lowercase Hex |
| Encodings | Text input supports UTF-8 / ASCII / Unicode / UTF-16BE / Latin-1 / GBK / ANSI — the same set as Data Hasher and Super Toolbox |
| Key generation | All four asymmetric-related pages generate key pairs in one click; RSA 1024 / 2048 / 3072 / 4096 |
| Key format conversion | RSA keys convert freely among Base64/PKCS#1, Base64/PKCS#8, PEM/PKCS#1, PEM/PKCS#8 |
| Key auto-detection | Paste an RSA key and go: PEM vs Base64, PKCS#8 vs PKCS#1 recognized automatically |
| Key files | Public and private keys can each be loaded from or saved to a file; a key pair can be saved to one file for backup and handover |
| Complete SM support | SM2 three curves (sm2p256v1 / wapi192v1 / wapip192v1), C1C2C3 and C1C3C2 layouts, SM2 user ID |
| AEAD | AES-GCM / SM4-GCM: 12-byte nonce, tag 12–16 bytes adjustable, AAD support, two tag layouts, reuse of the same nonce is warned against |
| Error messages | Illegal input (odd-length hex, illegal characters, invalid Base64, missing key) reported clearly, never silent |
| Result colors | Success green, error red; results append for continuous comparison |

---

## 2. Core Features

### 1. RSA Cipher

The standard use of asymmetric encryption: **encrypt with the public key, decrypt with the private key**. The public key can be distributed freely, the private key must be guarded — the basic model of "safely sending data to someone".

- **Where keys come from**: paste an existing key into Public Key / Private Key, generate one with **Generate** by Key Size, or use **Load…** / **Save…** beside each key box for files (see "Key File I/O");
- **Key size**: 1024 / 2048 / 3072 / 4096, default 2048. 1024 only for legacy compatibility; 2048 or above is recommended for new projects;
- **Padding**: six options, default `OAEP / SHA-256`:

| Option | Characteristics | Use |
|---|---|---|
| PKCS#1 v1.5 | Oldest, most compatible; ciphertext length = key size in bytes | Legacy devices and APIs |
| OAEP / SHA-1 | Standard OAEP with SHA-1 digest | Peers that only support SHA-1 |
| OAEP / SHA-256 | **Default**, balancing strength and compatibility | First choice for new projects |
| OAEP / SHA-384 | Longer digest | High security requirements |
| OAEP / SHA-512 | Longest digest | High security requirements |
| Raw (no padding) | Textbook RSA, no padding | Only for reproducing legacy protocols; input is read as an unsigned big-endian number no longer than the key size and smaller than the modulus; shorter input can encrypt, but **leading `00` bytes cannot be recovered on decrypt** |

> Encrypt and decrypt must use **the same padding**, otherwise the result is garbage or an error. When integrating, first confirm whether the peer uses PKCS#1 or OAEP — the most common RSA integration failure.

- **Plaintext length is limited**: because of padding overhead, a 2048-bit key with OAEP/SHA-256 takes about 190 bytes, PKCS#1 about 245 bytes, raw RSA is capped at **key size in bytes minus 1** (2048 bits = 255 bytes; BouncyCastle's raw RSA `GetInputBlockSize()` returns 255, not 256). Overflowing errors out — RSA is not meant for bulk data; the standard pattern is RSA-encrypting a symmetric key and AES/SM4-encrypting the payload;
- **Ciphertext length is fixed**: always equal to key size in bytes (256 for 2048-bit), regardless of plaintext length;
- **Decrypt gives two outputs**: the text decoded with the selected encoding and the raw Hex — when the text looks garbled, the Hex shows whether it decrypted correctly.

### 2. RSA Sign

**Sign with the private key, verify with the public key** — proving "this data came from the holder of the private key and was not altered".

- **Digest**: SHA-1 / SHA-256 (default) / SHA-384 / SHA-512;
- **Signature**: length equals key size in bytes (256 for 2048-bit), shown as Base64 or Hex; the signature is also written into the Signature box for copying to the peer;
- **Verify verdict**: `Signature valid.` (green) or `Signature INVALID.` (red), with data length, signature length, and algorithm;
- **Changing one byte makes verification fail** — normal signature behavior, and a way to tell whether "the peer's verification fails" is a data or an algorithm mismatch;
- No "raw RSA signature" here (private-key operation without a digest), since it is forgeable and rare in practice.

> Troubleshooting order: confirm the digest algorithm (SHA-256 vs SHA-1 always fails), confirm signature format (Base64 / Hex decoding correct), then whether the peer adds a timestamp, salt, or URL-encoding to the signed data.

### 3. AES (Symmetric)

Symmetric encryption: **one key for both directions**, fast, ideal for encrypting the payload itself.

- **Key size**: 128 / 192 / 256 bits, default 256. The key must be 16 / 24 / 32 bytes, represented in Base64;
- **Mode**:

| Mode | IV needed | Description |
|---|---|---|
| CBC | Yes | **Default**, most common block-chaining mode; same plaintext encrypts differently each time; safer than ECB |
| ECB | No | Identical plaintext blocks give identical ciphertext blocks, leaking structure; only for legacy protocols |
| CFB8 (8-bit feedback) | Yes | 8-bit feedback (.NET `CipherMode.CFB`), matching OpenSSL `-aes-256-cfb8` |
| CFB128 (Java default) | Yes | 128-bit feedback, matching Java `AES/CFB` and OpenSSL `-aes-256-cfb` — their default semantics; **try this first** when integrating |
| CTR | Yes | Counter mode, matching Java `AES/CTR/NoPadding` and OpenSSL `-aes-256-ctr`; IV is the initial counter block |
| OFB | Yes | Output feedback, matching OpenSSL `-aes-256-ofb` |

- **Stream modes (CFB8 / CFB128 / CTR / OFB) do not pad**: Padding is fixed to None and greyed out; ciphertext length equals plaintext length and plaintext need not be block-aligned. Switching back to CBC / ECB restores your previous padding;
- **Stream modes have no integrity check**: a wrong key or truncated ciphertext raises no error, it just produces meaningless data (block modes at least raise `Padding is invalid`). An orange `Note:` in the result explains this; verify by known plaintext or Hex comparison;
- **CFB8 and CFB128 are not interoperable**: only the first ciphertext byte matches; from the second byte on they diverge. For OpenSSL `-aes-256-cfb` or Java `AES/CFB` (128-bit feedback), choose **CFB128**; choose CFB8 only when the peer explicitly says CFB8. Choosing wrong still "succeeds" locally and only fails at integration — the parentheses in the dropdown exist to keep them apart;
- **CTR's IV is the initial counter block**: **never reuse** it under the same key, or the XOR of two plaintexts leaks. The counter increments as a full 128-bit big-endian integer (common to OpenSSL / Java / BouncyCastle); the RFC 3686 "32-bit counter + 96-bit nonce" variant is not supported;
- **Padding**: PKCS7 (default) / Zeros / ANSIX923 / None. Block modes (CBC, ECB) need padding when the plaintext is not a multiple of 16 bytes; choose None only if the peer also uses no padding and aligns manually;
- **Zeros padding is irreversible**: encryption pads `00` to the block; decryption **does not strip them**, so the decrypted Text ends in invisible NULs and its length is a multiple of 16. Use PKCS7 for binary data; an orange `Note:` explains this when Zeros is chosen;
- ISO10126 is not offered: since .NET Core it throws `PlatformNotSupportedException` on AES — offering it would only mislead;
- **IV**: CBC / CFB8 / CFB128 / CTR / OFB need a 16-byte IV (Base64); **use a fresh random IV for every encryption under the same key** and send it with the ciphertext. An IV is not a secret and may travel in plaintext. **ECB does not use an IV**; selecting ECB greys out the IV box with a hint (the algorithm ignores it; greying prevents "filled in but ineffective");
- **Generate Key** creates a matching Key and IV pair in one go, saving you from making random bytes yourself.

### 4. SM2 Cipher

SM2 is the elliptic-curve public-key algorithm published by China's State Cryptography Administration (GB/T 32918), replacing RSA in domestic migration projects in government, energy, and finance.

- **Curve**: `sm2p256v1` (default, recommended by the national standard), `wapi192v1`, `wapip192v1`. Follow the peer's declared curve; different curves cannot interoperate;
- **Key representation**: SM2 keys here are **Hex** (public/private keys are normally exchanged as Hex in the SM ecosystem). **Length depends on the curve**: with `sm2p256v1`, public key 65 bytes (`04` prefix + X + Y), private key 32 bytes; some domestic SDKs omit the `04` prefix and give 64 bytes — both accepted on import. For the two 192-bit curves (`wapi192v1` / `wapip192v1`), public key 49 bytes (or 48 bytes X‖Y), private key 24 bytes. **Public keys must match these lengths**; any other length errors out. 192-bit private keys also accept the 32-byte form (first 8 bytes `00`, exported by this tool before 6.0.0); newly generated keys are always written as 24 bytes;
- **Ciphertext layout**: `C1C2C3` (default, national standard) or `C1C3C2` (newer standard and some SDKs). They carry the same three parts in different order; must match the peer;
- **Ciphertext length** = plaintext length + C1 + 32 (C3 digest), where C1 = 1 + 2 × coordinate bytes. For `sm2p256v1`, coordinates are 32 bytes so C1 is 65 bytes and ciphertext is **97 bytes longer** than plaintext; for `wapi192v1` / `wapip192v1`, coordinates are 24 bytes, C1 is 49 bytes, and the overhead is **81 bytes**. On any curve SM2 ciphertext is much longer than plaintext — this is normal;
- **C1's `04` prefix is optional**: this tool outputs C1 with `04` (uncompressed point encoding); some devices/SDKs drop that byte. Decryption accepts both, so no manual patching is needed; only genuinely short ciphertexts (96 / 80 bytes without the point prefix) are rejected as too short;
- Ciphertext defaults to **Hex** (the common exchange format in SM integration); Base64 is selectable.

### 5. SM2 Sign

- **Curve**: same three choices; signing and verification must use the same curve;
- **User ID**: SM2 hashes the user ID together with the data; the standard default is `1234567812345678`, pre-filled. **Clearing it also falls back to the default**, so peers implementing only "private key + data" still match. If the peer uses a custom ID (some platforms use device serials or account names), enter it here;
- **Signature length is not fixed**: SM2 signatures are DER `SEQUENCE{r, s}`; when the top bit of r or s is 0, leading zero bytes are omitted, so `sm2p256v1` lengths vary between 70 and 72 bytes, and the 192-bit curves between 54 and 56 bytes. **Never validate or concatenate SM2 signatures by fixed length**;
- **Signature encoding**: this page **always emits DER**; verification additionally accepts the fixed-length `r‖s` concatenation used by some devices/SDKs (`sm2p256v1` 64 bytes, 192-bit curves 48 bytes), auto-detected by length — no manual conversion;
- **Output encoding** defaults to Hex, Base64 is selectable; verdicts match the RSA page (`Signature valid.` / `Signature INVALID.`).

> Troubleshooting order: curve → user ID → signature format. Any mismatch fails verification, and every error only says "invalid", so each item must be checked.

### 6. SM4

SM4 is the national block cipher standard (GB/T 32907), fixed at a 128-bit key and 128-bit block, the counterpart of AES.

- **Fixed 128 bits**: no key-size option; the key must be 16 bytes (Base64);
- **Mode**: CBC (default) / ECB / CTR / CFB128 / OFB, same semantics as AES; CBC and ECB are block modes, the last three are streaming uses; all but ECB need an IV;
- **Padding**: PKCS7 (default) / PKCS5 / Zero / NoPadding. PKCS5 and PKCS7 are equivalent for 16-byte blocks (PKCS5 originally defined 8-byte blocks); both are kept to align with peers naming PKCS5;
- **Stream modes (CTR / CFB128 / OFB) do not pad**: Padding is fixed to NoPadding and greyed; ciphertext equals plaintext length and plaintext need not be block-aligned. As with AES, these three have no integrity check — a wrong key or truncated ciphertext just yields meaningless data, noted by an orange `Note:`; CTR's IV is the initial counter block and must never be reused under the same key;
- **Zero padding eats trailing `00` bytes**: encryption pads with `00`, decryption strips **all trailing `00`** bytes, so length shrinks and data genuinely ending in `00` cannot be restored (the **opposite** of the AES page's `Zeros`, where .NET does not strip on decrypt). Use PKCS7 for binary data; an orange `Note:` explains this when Zero is chosen;
- NoPadding requires plaintext to be a multiple of 16 bytes (**only for block modes CBC / ECB**; stream modes work byte-wise and are not constrained), otherwise an error reports the length mismatch;
- **Generate Key** creates a matching Key and IV (16 bytes each, Base64).

### 7. GCM (AES-GCM / SM4-GCM, Authenticated Encryption)

GCM is "encryption + authentication" in one (AEAD): encryption produces an auth tag; decryption verifies the tag first, then releases plaintext. A single flipped byte in ciphertext or tag rejects the whole thing. CBC / ECB guarantee confidentiality only — with a wrong key or IV you just get garbage and cannot tell whether data was tampered with. That is why peers increasingly move to GCM (Java `AES/GCM/NoPadding`, SM4-GCM gateways).

AES-GCM and SM4-GCM share the same parameter model, so one page serves both via **Algorithm**:

- **Key**: AES 128 / 192 / 256 bits, SM4 fixed 128 bits (16 bytes), all Base64. When switching algorithm, if the entered key length no longer matches, the key box is cleared and the result area explains why — instead of failing later with a 32-byte AES key plugged into SM4;
- **Nonce (12 bytes, Base64)**: GCM's random value is called a nonce and is **fixed at 12 bytes** — not the 16-byte IV of CBC; a 16-byte value errors out. **Each message under one key must use a fresh nonce**: reuse leaks the XOR of two plaintexts and allows forging auth tags — far worse than CBC IV reuse. Hence the **New Nonce** button, which replaces only the nonce and keeps the key; pressing Encrypt twice with the same Key + Nonce shows an orange warning;
- **Tag size**: 12 / 13 / 14 / 15 / 16 bytes, **default 16** (128 bits). Both sides must agree, otherwise decryption always fails authentication;
- **AAD (additional authenticated data)**: optional. If present it is covered by the tag but not encrypted — ideal for device IDs, timestamps, or headers that travel in plaintext but must not be tampered with. On decrypt the AAD must match exactly (a single space counts). AAD is parsed per the **Data** dropdown: Text uses the current encoding, Hex uses hex bytes. The box is single-line, up to 32,767 characters (about 16 KB of bytes in Hex); typical AAD is a few dozen bytes — longer fits nothing useful and adds no security;
- **Payload layout**: `Cipher | Tag` (default, as in Java and OpenSSL) or `Tag | Cipher` (some .NET and domestic implementations). The wrong choice shows as authentication failure, not garbled text;
- **Data / Cipher / Encoding**: same as AES and SM4 — input Text or Hex, ciphertext and tag Base64 or Hex;
- **Generate Key** creates a matching Key and Nonce; the result area also echoes a separate `Tag:` line for scenarios needing only the tag; the algorithm name in log lines includes the bit length (e.g., `AES-256-GCM`).

> On authentication failure the result area only says `Authentication failed` and lists what to check: key, nonce, AAD, tag length, layout order. GCM will not tell you which one — an implementation that distinguishes "tag wrong" from "data wrong" is itself an attack surface.

### 8. Key File I/O (RSA / SM2)

Asymmetric keys usually live in files (OpenSSL PEM exports, vendor txt files). Copy-pasting every time is tedious and error-prone. The four asymmetric pages provide file I/O:

| Action | Location | Effect |
|---|---|---|
| **Load…** | In the Public Key / Private Key tab, above the key box | Load **that one key** from a file |
| **Save…** | In the Public Key / Private Key tab, above the key box | Save **that one key** to a file |
| **Load Pair…** | Left button column of the top key area | Load public + private key at once (single file with both) |
| **Save Pair…** | Left button column of the top key area | Save public + private key into one file for backup and handover |

- **Import ignores format**: whether the file is PEM or plain Base64, PKCS#1 or PKCS#8, it loads directly — then the key is written back into the box according to the current Key Format dropdown, so the displayed form always matches the dropdown;
- **Export follows the dropdown**: Save writes exactly what you see — `PEM / PKCS#8` writes `-----BEGIN PRIVATE KEY-----`, `Base64 / PKCS#1` writes plain Base64;
- **Save requires content**: an empty public or private key box produces an error, never an empty file;
- **Save Pair requires both boxes**: if only one side has a value, use the matching Save… instead;
- **Files are written as UTF-8 without BOM**: otherwise the BOM becomes the first key byte and reloading fails;
- On the SM2 pages keys are Hex: file content is Hex text, normalized to lowercase on load for character-by-character comparison elsewhere.

### 9. Results and Clearing

- Results **append**, keeping a history for comparing "did the result change after I altered a parameter"; click **Clear** to start fresh;
- To clear results only and keep inputs, right-click the result area → **Clear**: it clears only results, leaving inputs, Signature, keys, and options untouched;
- Success messages are green, errors red;
- **Clear does not wipe keys**: when encrypting several payloads in a row, the key is the last thing you want to re-paste. Clear on RSA Sign / SM2 Sign also clears the Signature box.

---

## 3. Application Scenarios

### Scenario 1: Encrypted API Integration

The platform documents give "an RSA public key + an AES key", yet your ciphertext will not decrypt on their side:

- Use RSA Cipher's **Convert** to move the platform's key into the wrapping format your project needs (e.g., PKCS#8 for Java);
- On the AES page, compare mode (CBC / ECB / CFB8 / CFB128 / CTR / OFB), padding (PKCS7 / Zeros), IV, and encoding one by one — any difference changes everything. If the doc only says "CFB", try CFB128 first (the Java / OpenSSL default); choose CFB8 only when it says CFB8;
- Use RSA Sign to reproduce the peer's signing algorithm and check whether the signature strings match.

### Scenario 2: Firmware / Update Package Signature Verification

- Before release, sign the firmware digest with the private key and ship the signature with the package;
- On site, verify with the public key to confirm the firmware was not replaced or corrupted;
- SM projects use SM2 Sign for the same flow, with user ID and curve matching the device.

### Scenario 3: SM Algorithm Migration Verification

When migrating a device from RSA/AES to SM2/SM4:

- Encrypt the same payload with AES and SM4 and compare ciphertext length and block alignment;
- Try all three SM2 curves to confirm which one the device uses;
- Compare C1C2C3 and C1C3C2 ciphertexts — mixing layouts shows as "same length but will not decrypt", the easiest thing to overlook.

### Scenario 4: Moving Keys Between Formats

The same RSA key has several notations across ecosystems: OpenSSL traditional (PEM/PKCS#1), PKCS#8 (Java, C#, most SDKs), and plain Base64 without headers. Convert handles it in one step; on import the format is auto-detected anyway.

### Scenario 5: Teaching and Protocol Study

- Change one byte and watch verification fail — understand digests and signatures;
- Compare ECB and CBC ciphertexts of identical plaintext blocks to see why ECB is unsafe;
- Run CFB128, CTR, and OFB with the same Key / IV: the first 16 ciphertext bytes are identical and diverge from the second block on — exactly why "I tried a short plaintext and thought I picked the right mode" goes wrong;
- Observe AES and SM4 ciphertext lengths and padding behavior.

---

## 4. Quick Start

### Step 1: Open the Plugin

Find **Cipher Toolkit** in the plugin tree of the main window and create an instance. Seven tabs sit at the bottom: `AES` / `SM4` / `AES / SM4 GCM` / `RSA Cipher` / `RSA Sign` / `SM2 Cipher` / `SM2 Sign` — three block ciphers first, asymmetric algorithms after, opening on **AES**.

### Step 2: Generate a Key Pair (RSA Example)

1. Key Size `2048`, Key Format `Base64 / PKCS#1`;
2. Click **Generate**; the public and private key boxes fill in within seconds (4096 bits takes a few seconds; the button is temporarily disabled);
3. For another format, switch Key Format and click **Convert**; both boxes are rewritten in the new format;
4. To archive, click **Save Pair…** to one file and **Load Pair…** next time; to back up only one side, use **Save…** beside that box.

### Step 3: Encrypt

1. Enter content in the upper input box (watermark `Plaintext (Text / Hex) to encrypt, or ciphertext (Base64 / Hex) to decrypt...`);
2. Data `Text`, Encoding `UTF-8`, Padding `OAEP / SHA-256`, Cipher `Base64`;
3. Click **Encrypt**; the result shows:

```
Encrypt OK — plaintext 16 bytes, ciphertext 256 bytes (RSA/OAEPPadding/SHA256).
o43ah... (Base64 ciphertext)
```

### Step 4: Decrypt to Verify

1. Paste the ciphertext back into the input box (Cipher still `Base64`);
2. Click **Decrypt**; the result gives the plaintext text and Hex:

```
Decrypt OK — ciphertext 256 bytes, plaintext 16 bytes (RSA/OAEPPadding/SHA256).
Text (utf-8): hello rsa 图传
Hex: 68656c6c6f2072736120e59bb4e4bca0
```

### Step 5: Sign and Verify

1. Switch to **RSA Sign**; the key boxes are not shared with the previous page, so generate or paste again;
2. Enter data, Digest `SHA-256`, click **Sign**; the signature goes into the Signature box;
3. Click **Verify**; green `Signature valid.` means pass; change one byte and it turns red `Signature INVALID.`.

### Step 6: SM Algorithms

Switch to **SM2 Cipher**: keep Curve `sm2p256v1`, click **Generate** for Hex keys, keep Cipher `Hex` and encrypt. The SM4 page works exactly like AES.

---

## 5. Feature Details

### Interface Layout

Symmetric and asymmetric pages share one skeleton; only the top key area differs.

```
Symmetric (AES / SM4)
  ┌ Top key bar    Key Size [▼]  [Generate Key]
  │                Key → IV → grey algorithm hint (key length · block · IV)
  └ Two panes below (divider draggable)
       left    parameter form: labels above, controls below
               Mode / Padding / Data / Cipher / Encoding
       right   Input → [Encrypt] [Decrypt] …… [Copy] [Clear] → Result

Asymmetric (RSA / SM2)
  ┌ Top key area
  │   left   [Generate] [Convert] [Load Pair…] [Save Pair…]
  │          Key Size [▼]  Key Format [▼] (SM2: Curve)
  │   right  Public Key / Private Key tabs, each with [Load…] [Save…] above the box
  └ Two panes below (divider draggable)
       left    parameter form: labels above, controls below
               Padding / Data / Cipher / Encoding
               sign pages use Digest / Data / Sign Fmt / Encoding (SM2 sign adds User ID)
       right   sign pages start with a Signature row, then
               Input → [Sign] [Verify] …… [Copy] [Clear] → Result
```

All seven tabs use one skeleton: **top key area → lower left parameters + lower right input/result**; switching tabs only changes the fields.

- **Top key area**: symmetric pages show one "Key Size + Generate Key" row plus Key and IV rows; asymmetric pages put key-making buttons and options on the left and split public/private keys into two tabs on the right, with each **Load… / Save…** right above its box — no hunting through long lists of buttons;
- **The divider between key area and lower panes is draggable**: drag up to see the whole key, drag down to give more room to parameters and results; when the window resizes, the key area keeps its height and the extra goes to the lower panes;
- **Left parameters**: all parameters as a vertical form, **label above, control below**, one row each — long labels never push controls right, and the column's left edges align. Row rhythm matches Modbus Master's serial parameter group (label 16 px + gap 5 + control 30);
- **The divider between the two panes is draggable**: drag right when typing long keys or labels; the left dropdowns widen (fixed-width mode) as the right pane shrinks; dragging is limited by the left pane's 240 px minimum width. A **left-pointing arrow** on the divider collapses the parameter pane entirely, giving all width to input and results; click again to expand;
- **Right pane**: sign pages add a Signature row above Input (Sign writes it, Verify reads it). Between Input and Result is the action bar: action buttons (Encrypt/Decrypt or Sign/Verify) on the left, result buttons (Copy/Clear) on the right, with **Clear always last and red**;
- A second draggable divider between Input and Result lets you enlarge the input for long payloads;
- When the result area is empty it shows a centered hint (e.g., `No result yet.`), hidden once content arrives.

### Controls per Page

| Tab | Key area (left / right) | Left parameters (label above) | Action bar |
|---|---|---|---|
| AES | One generate row: Key Size + Generate Key; below: Key, IV | Mode / Padding / Data / Cipher / Encoding | Encrypt, Decrypt, Copy, Clear |
| SM4 | One generate row: Generate Key; below: Key, IV | Mode / Padding / Data / Cipher / Encoding | Encrypt, Decrypt, Copy, Clear |
| AES / SM4 GCM | One generate row: Algorithm, Key Size, Generate Key, New Nonce; below: Key, Nonce | Tag Size / Payload / Data / Cipher / AAD / Encoding | Encrypt, Decrypt, Copy, Clear |
| RSA Cipher | Left: Generate, Convert, Load Pair…, Save Pair…, Key Size, Key Format<br>Right: Public Key / Private Key tabs | Padding / Data / Cipher / Encoding | Encrypt, Decrypt, Copy, Clear |
| RSA Sign | Same as above | Digest / Data / Sign Fmt / Encoding | Sign, Verify, Copy, Clear (Signature above Input) |
| SM2 Cipher | Left: Generate, Load Pair…, Save Pair…, Curve<br>Right: Public Key / Private Key tabs | Cipher Mode / Data / Cipher / Encoding | Encrypt, Decrypt, Copy, Clear |
| SM2 Sign | Same as above | User ID (prefilled with the standard default) / Data / Sign Fmt / Encoding | Sign, Verify, Copy, Clear (Signature above Input) |

**Clear sits at the far right in red** on all seven pages, so after a run you never hunt for it. **Load Pair… / Save Pair… appear only on the four asymmetric pages**; for symmetric keys and IVs, pasting is faster.

### Key Files

Import auto-detects; export follows Key Format or the current box format:

| Case | File content | Notes |
|---|---|---|
| Save (PEM) | `-----BEGIN PUBLIC KEY-----` style markers + wrapped Base64 | Ready for OpenSSL, Java, Go |
| Save (Base64) | Single line of plain Base64, no markers | For old APIs that accept only bare strings |
| Save Pair | Comment header + two section markers + two keys | See below |
| SM2 Save | Lowercase Hex text (default curve `sm2p256v1`: public 130 chars, private 64; 192-bit curves: 98 / 48) | Matches device manuals |

Key pair files use this plugin's own readable format:

```
# ICMaster Cipher Toolkit key pair
# --- public key ---
-----BEGIN PUBLIC KEY-----
MIIBIjANBgkq...
-----END PUBLIC KEY-----
# --- private key ---
-----BEGIN PRIVATE KEY-----
MIIEvQIBADANBgkq...
-----END PRIVATE KEY-----
```

Loading splits on `# --- xxx key ---` section markers; without markers it falls back to scanning `-----BEGIN/END xxx-----`, so two OpenSSL PEM exports simply concatenated end to end also work.

> **Storage warning**: keys written by Save / Save Pair are **plain text** (UTF-8 without BOM); this tool does not encrypt them or set file permissions. Keep them in a controlled directory, encrypt them or move them to a key store after export, and hand them over via a dedicated channel — never via logs or chat.

### Input and Output Formats

| Dropdown | Values | Notes |
|---|---|---|
| Data | Text / Hex | Data to encrypt or sign. Text uses Encoding; Hex uses raw bytes |
| Cipher | Base64 / Hex | How ciphertext is shown. RSA/AES/SM4 default Base64; SM2 default Hex |
| Sign Fmt | Base64 / Hex | How signatures are shown. RSA Sign default Base64; SM2 Sign default Hex |
| Encoding | seven encodings | Only effective when Data is Text; default UTF-8 |

**Hex input tolerance**: spaces, newlines, tabs, commas (including full-width `，`), semicolons (including `；`), hyphens, colons (including `：`), and `0x` prefixes are ignored. So `0x01, 03\n00-00` equals `01030000`, ready to paste from logs or manuals. Length must be even and characters valid:

| Message | Meaning | Action |
|---|---|---|
| `Hex input is empty.` | Nothing left after removing separators | Check whether only separators were pasted |
| `Hex Length Error: odd character count (n)` | Odd number of hex characters | Usually a missing digit or `0`/`O` confusion |
| `Invalid Hex Character 'x' At Position n` | Non-hex character at position n (**1-based**) | The message gives the position; check that character |

### Key Input and Detection

| Page | Public key | Private key |
|---|---|---|
| RSA Cipher / RSA Sign | Starts with `-----BEGIN` → parsed as PEM; otherwise Base64 | Same; for plain Base64, tries PKCS#8 first, then PKCS#1 |
| SM2 Cipher / SM2 Sign | Hex, length by curve: `sm2p256v1` 65 bytes (with `04` prefix) or 64 bytes (X‖Y); 192-bit curves 49 / 48 bytes | Hex, `sm2p256v1` 32 bytes; 192-bit curves 24 bytes (the legacy 32-byte export with eight leading `00` bytes is also accepted) |

RSA keys need **no format selection on paste**: PEM vs Base64 is recognized by the header line, PKCS#1 vs PKCS#8 by the parsed structure (the DER structures are mutually exclusive). Key Format matters only for Generate and Convert — it decides the **output** notation.

### Key Format Comparison

| Option | Private key first line | Typical source |
|---|---|---|
| Base64 / PKCS#1 | (no markers) | Older OpenSSL, some device firmware |
| Base64 / PKCS#8 | (no markers) | Java, C#, Go, most SDKs |
| PEM / PKCS#1 | `-----BEGIN RSA PRIVATE KEY-----` | OpenSSL traditional (`openssl genrsa`) |
| PEM / PKCS#8 | `-----BEGIN PRIVATE KEY-----` | New OpenSSL (`openssl genpkey`), major cloud platforms |

Public keys have only one output structure: X.509 SubjectPublicKeyInfo (`-----BEGIN PUBLIC KEY-----`, OpenSSL's default). Key Format therefore only chooses Base64 vs PEM, not the structure. Import is more permissive: SPKI and PKCS#1 bare public keys (`-----BEGIN RSA PUBLIC KEY-----`, from `openssl rsa -RSAPublicKey_out`) are both recognized, but export is always SPKI.

---

## 6. Advanced Usage and Tips

1. **Run defaults first, then align with the peer**: default combinations (RSA/OAEP-SHA256, AES-256/CBC/PKCS7, SM2/sm2p256v1/C1C2C3, SM4/CBC/PKCS7) cover most standard implementations; once it works, change one parameter at a time toward the peer's settings so each change maps to a result;
2. **Change one parameter at a time**: when AES fails, confirm key length → mode → padding → IV → encoding in turn; changing several at once removes all basis for judgment;
3. **Read the mode from ciphertext length**: AES ciphertext length equals plaintext length → likely CFB8 / CFB128 / CTR / OFB, or a block mode with NoPadding; a rounded-up multiple of 16 → block mode with padding. SM2 ciphertext = plaintext + 97 (`sm2p256v1`) or + 81 (192-bit curves);
4. **Convert is a format mover**: paste an RSA private key of unknown format, click Convert and choose the target — faster than OpenSSL commands, and no forgetting `-traditional` and exporting the wrong wrapper;
5. **Signature failure as a diagnostic**: flip one byte and watch valid turn INVALID to prove the pipeline works; then compare the same parameters against the peer's signature to isolate "data" vs "algorithm";
6. **Fresh IV every time**: for all modes but ECB, click Generate Key before each encryption (gives a new Key and IV) or replace the IV yourself. Reusing (Key, IV) leaks the XOR of two plaintexts — especially fatal for CTR / OFB;
7. **Never compare SM2 signatures by length**: 70–72 bytes for `sm2p256v1` and 54–56 for 192-bit curves are all valid. Compare decoded bytes, or verify directly under the same ID and curve;
8. **Keys never leave the machine**: all computation is local; no need to paste private keys into online tools.

---

## 7. Technical Principles (for Engineers)

### Where the Algorithms Come From

All seven pages' cryptography is provided by **Smart.Security 6.2.0** (built on BouncyCastle.Cryptography); the plugin only does three things: UI data marshalling, key text import/export, and colored result output.

| Page | Calls |
|---|---|
| RSA Cipher | `SmartRSACipher.GenerateRSAKeyPair` / `Encrypt` / `Decrypt` / `Import*` / `Export*` |
| RSA Sign | `SmartRSACipher.Sign` / `VerifySign` |
| AES | `SmartAESCipher.GenerateKey` / `Encrypt` / `Decrypt` |
| SM2 Cipher | `SmartSM2Cipher.GenerateSM2KeyPair` / `Encrypt` / `Decrypt` |
| SM2 Sign | `SmartSM2Cipher.Sign` / `VerifySign` |
| SM4 | `SmartSM4Cipher.GenerateKey` / `Encrypt` / `Decrypt` |
| AES / SM4 GCM | `SmartAESGcmCipher` / `SmartSM4GcmCipher` `GenerateKey` / `GenerateNonce` / `Encrypt` / `Decrypt` (byte[] overloads; this page concatenates ciphertext and tag per the Payload dropdown) |

### Parameter Mapping

- **RSA padding**: dropdown items map one-to-one to `RSAPadding` (`PKCS1Padding` / `OAEPSHA1Padding` / `OAEPSHA256Padding` / `OAEPSHA384Padding` / `OAEPSHA512Padding` / `None`);
- **RSA digest**: `SHA-1/256/384/512` map to `RSASignAlgorithm`;
- **AES modes and padding**: CBC / ECB / CFB8 use .NET `CipherMode` and `PaddingMode` directly (Windows CNG, AES-NI), hence naturally consistent with .NET implementations; ISO10126 is deliberately omitted because it throws `PlatformNotSupportedException` on AES since .NET Core;
- **AES CFB128 / CTR / OFB**: the BCL `CipherMode` has no usable implementation — on Windows `OFB` and `CTS` throw `Specified cipher mode is not valid for this algorithm`; CFB even with `FeedbackSize=128` requires input to be a multiple of 16 bytes and throws `The input data is not a complete block` for partial tails, so arbitrary-length streaming like OpenSSL / Java is impossible. These three are provided through BouncyCastle since Smart.Security 6.2 (`AesCipherMode`), byte-identical to OpenSSL; the plugin only maps dropdowns to enums;
- **Stream modes force no padding**: CFB8 / CFB128 / CTR / OFB are unpadded by standard. Keeping padding on CFB8 would make .NET actually append bytes (37-byte plaintext becomes 38 bytes), matching no unpadded implementation, and padding checks on decryption of peer data raise `Padding is invalid`; BouncyCastle would accept `AES/CTR/PKCS7Padding` and add a full block. Both library and UI force None;
- **SM2 ciphertext layout**: `C1C2C3` / `C1C3C2` map to BouncyCastle `SM2Engine.Mode`;
- **SM4 modes and padding**: mapped to Smart.Security `SM4CipherMode` (`ECB` / `CBC` / `CTR` / `CFB` / `OFB`) and `SM4PaddingMode` (`NoPadding` / `PKCS5Padding` / `PKCS7Padding` / `ZeroPadding`); stream modes accept only `NoPadding`; `CFB` in BouncyCastle is 128-bit feedback, byte-identical to OpenSSL `-sm4-cfb`;
- **GCM parameters**: Nonce 12 bytes, Tag 12–16 bytes (default 16), validated by `SmartAESGcmCipher` / `SmartSM4GcmCipher`; this page additionally checks key length and nonce length before calling, to give actionable messages (the library reports parameter names, hard to read on site);
- **GCM Payload layout**: with the byte[] overloads, `Cipher | Tag` is concatenated in order first, `Tag | Cipher` is split first — both align with peers;
- **GCM AAD**: parsed per the Data dropdown (Text uses the selected encoding, Hex uses hex), empty = no AAD. With zero-length AAD, passing `null` or an empty array yields an identical tag (verified: same key/nonce gives byte-identical tags), so this page normalizes empty input to `null` and peers passing an empty array also decrypt. Whitespace-only input is also treated as "no AAD", while non-empty AAD containing spaces counts them literally.

### Key Text Import Detection

```
public key text ── contains "-----BEGIN" ? ── yes ─→ ImportPublicKeyPem
                                            └── no  ─→ strip whitespace → ImportPublicKey (Base64/DER)
                                                       tries X.509 SubjectPublicKeyInfo
                                                       └─ throws ─→ tries PKCS#1 RSAPublicKey

private key text ── contains "-----BEGIN" ? ── yes ─→ ImportPrivateKeyPem (PEM marker picks #1/#8)
                                             └── no  ─→ strip whitespace ─→ ImportPrivateKeyPkcs8
                                                                             └─ throws ─→ ImportPrivateKey (PKCS#1)
```

"PKCS#8 first, fall back to PKCS#1" is safe because PKCS#1 DER fed to the PKCS#8 parser throws `ArgumentException` — the branches are mutually exclusive, so there is no "both parse, wrong one chosen" case. Same for public keys: SPKI carries an algorithm identifier (`SEQUENCE{ AlgorithmIdentifier, BIT STRING }`) while PKCS#1 is a bare `SEQUENCE{ modulus, exponent }` — mutually exclusive structures; `openssl rsa -RSAPublicKey_out` produces the latter, and both are accepted.

### Output Encoding

- **Hex**: `Convert.ToHexString(...).ToLowerInvariant()`, consistent with Data Hasher (lowercase, no spaces);
- **Base64**: `Convert.ToBase64String(...)`;
- **Hex input parsing**: normalize first (drop whitespace, Chinese/English commas and semicolons, hyphens, colons, and `0x` prefixes **at the start of the string or right after a separator**), then check even length and legal characters, then `Convert.FromHexString`. Failures are reported in three tiers — "empty / odd length / illegal character (with position)" — so nothing silent reaches the UI. `0x` is stripped only in those positions: `AA-BB` and `0x0A0B` work, while malformed input like `00x1` or `b0x1` reports an illegal hex character rather than quietly becoming another byte.

### Encodings Source

The text encoding dropdown comes from `ICMaster.Common.EncodingEx`, shared with Data Hasher, Super Toolbox, serial, and TCP/UDP plugins (UTF-8 / ASCII / Unicode / UTF-16BE / Latin-1 / GBK(CP936) / ANSI(current system code page)).

### Threading Model

RSA key generation (especially 4096-bit) can take seconds, so it runs on the thread pool (`Task.Run`); Generate is disabled during generation to prevent reentry. Other operations are typically milliseconds and run on the UI thread; however AES/SM4 on **multi-MB inputs** briefly freezes the UI (synchronous computation) — split large data into chunks.

---

## 8. FAQ

**Q1: Same key and plaintext, but my ciphertext differs from someone else's — is that normal?**
Yes. CBC / CFB8 with a random IV, and OAEP padding itself, introduce randomness, so the same input encrypts differently every time — that is the intended semantic security. To check compatibility, test whether it **decrypts** or whether signatures verify, not whether ciphertexts match.

**Q2: RSA decrypt errors, or yields garbage?**
Check four things in order: ① padding matches the encryptor (PKCS#1 vs OAEP always fails); ② ciphertext format (Base64 / Hex) is right; ③ ciphertext is not truncated or carrying extra newlines/quotes; ④ the public/private keys belong together. If all four hold, suspect the data was double-encoded.

**Q3: RSA encryption says plaintext is too long?**
RSA length is limited by padding: 2048-bit + OAEP/SHA-256 about 190 bytes, PKCS#1 about 245 bytes, raw RSA at most key bytes minus 1 (256-byte key → 255 bytes; raw RSA uses `GetInputBlockSize()`, one less than the key length). Beyond the limit, use the hybrid scheme "RSA encrypts a symmetric key + AES/SM4 encrypts the payload" — the industry standard.

**Q4: AES reports "CTR mode requires an explicit initialization vector"?**
All modes except ECB need a 16-byte IV (Base64): CBC / CFB8 / CFB128 / CTR / OFB. The full message reads `{Mode} mode requires an explicit initialization vector; falling back to an all-zero IV is not allowed` (on SM4: `SM4 {Mode} mode requires an initialization vector`); the tool never silently falls back to a zero IV. Click Generate Key for a matching Key and IV; ECB needs no IV and the message disappears when ECB is selected.

**Q5: Why is SM2 ciphertext so much longer than plaintext?**
SM2 ciphertext = C1 (curve point, 65 bytes for `sm2p256v1` / 49 for 192-bit curves) + C2 (same length as plaintext) + C3 (32-byte digest), i.e., 97 bytes longer for `sm2p256v1` or 81 for `wapi192v1` / `wapip192v1`. AES/SM4 are the block ciphers whose length stays nearly unchanged.

**Q6: SM2 verification keeps failing?**
Check three elements: **curve** (sm2p256v1 / wapi192v1 / wapip192v1), **user ID** (empty falls back to the standard `1234567812345678`; if the peer uses a custom ID it must match), and **signature format** (Hex / Base64). Any mismatch fails, and every error only says "invalid".

**Q7: SM2 signatures are sometimes 70, 71, or 72 bytes — is that a problem?**
No. SM2 signatures are DER `SEQUENCE{r, s}`; leading zero bytes of integers are omitted when their top bit is 0, so `sm2p256v1` varies between 70 and 72 bytes (192-bit curves 54–56). Never validate signatures by fixed length; to interoperate with devices using fixed `r‖s` concatenation, paste those 64 (or 48) bytes into the verify box — the tool detects them.

**Q8: SM4 with NoPadding reports a length error?**
NoPadding requires plaintext to be a multiple of 16 bytes. Either align it yourself or use PKCS7 / PKCS5 (auto-pads and strips).

**Q9: Convert does nothing?**
Both key boxes are empty. Convert only processes keys that are present; with only a public key, the private box stays unchanged.

**Q10: Why does Clear not wipe the key?**
By design. When encrypting several payloads in a row, keys are the last thing to re-paste; Clear only empties inputs and results. To change keys, edit the key box or click Generate again.

**Q11: Pasting a private key reports a parse failure?**
Common causes: line breaks lost when copying from a web page or document (so the PEM markers merge with other text), surrounding quotes or backticks included, or a public key pasted into the private box. PEM must keep both `-----BEGIN ...-----` and `-----END ...-----` lines; plain Base64 can be pasted directly, spaces and newlines are ignored.

**Q12: A key loaded from a file looks different from the file content?**
That is deliberate normalization: Load parses the key into an internal representation, then rewrites the box according to the **current Key Format dropdown**. A PKCS#8 file with the dropdown set to `Base64 / PKCS#1` shows PKCS#1 Base64 — the same key in another notation. To keep the file's notation, select the matching Key Format before loading.

**Q13: Can a Save Pair file be used directly by OpenSSL?**
Not as a single key file — it contains two keys plus `#` comments and section markers. To give another tool a key, use **Save…** beside the relevant box to export a clean PEM or plain Base64. Save Pair is for this tool's own archiving and handover, read back via the `# --- xxx key ---` markers.

**Q14: GCM decryption keeps reporting Authentication failed — what to check?**
Check five things in order: ① **Nonce** is 12 bytes and identical to the encryptor's; ② **Tag Size** matches (12–16, default 16); ③ **Payload** layout is right (`Cipher | Tag` or `Tag | Cipher` — wrong order is always an auth failure); ④ **AAD** matches exactly, including spaces and newlines; ⑤ key bit length matches. GCM only says "does not match", never which item — deliberately: an implementation that distinguishes reasons is called an oracle and is avoided in cryptography.

**Q15: After selecting CFB8 / CFB128 / CTR / OFB on the AES page, the padding dropdown is greyed out?**
By design. These four are streaming uses; the standards require no padding, and OpenSSL, Java, and BouncyCastle never pad them. .NET with padding in CFB would append a byte and make decrypting peer ciphertext raise `Padding is invalid and cannot be removed.`. So padding is fixed to None (NoPadding on SM4); switching back to CBC / ECB restores your previous choice.

**Q16: CTR / OFB decryption yields garbage yet reports Decrypt OK?**
Stream modes have no padding and therefore no padding check: a wrong key, wrong IV, or truncated ciphertext raises nothing and returns meaningless data of the right length (block modes at least throw `Padding is invalid`). This is an inherent property of these modes — confidentiality only, no integrity — and the result area adds an orange `Note:`. To diagnose, encrypt known plaintext with the same Key / IV and compare the first 16 ciphertext bytes; if you need "wrong means error", use the GCM page (AES-GCM / SM4-GCM).

---

## 9. Collaboration with Other Plugins

| Plugin | How they work together |
|---|---|
| Data Hasher | Hash-then-sign is the standard flow: compute SHA256/SM3 (or another hash) with Data Hasher, then sign the digest; this plugin does encryption and signing, not hashing |
| Super Toolbox | Moving between Base64 / Hex / URL goes to Super Toolbox (e.g., URL-escaping ciphertext for a GET request); this plugin's hex parsing handles frames processed by Add Spaces |
| TCP Client / TCP Server / UDP family | When encrypted frames arrive on a link, copy the Hex here to decrypt, or encrypt and paste back to the send box for end-to-end validation |
| Modbus Parse | After decoding register data that must be uploaded encrypted, take the Hex from the frame, encrypt here, and compare with the platform's result |

---

## 10. Target Audience

- **Host software / embedded engineers**: parameter comparison and integration with encrypted platform and device APIs;
- **Industrial security and compliance engineers**: SM2 / SM4 migration verification, signing flow checks;
- **Test engineers**: crafting encrypted frames, tampering tests, verifying signature policies;
- **Operations and support**: quickly deciding on site whether "ciphertext will not decrypt" is a parameter or a data problem;
- **Information security learners**: see the effects of padding, mode, IV, and digest in a real tool and understand the textbook concepts.

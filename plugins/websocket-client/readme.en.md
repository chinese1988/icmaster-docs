# WebSocket Client

[中文文档](./readme.md)

> A WebSocket client debugging assistant for industrial control, IoT, web backend and instrumentation scenarios.
> Supports `ws://` / `wss://` connections, text and binary frame send/receive, per-frame type and length logging, handshake status and response headers, JSON validation and formatting, subprotocols and custom request headers, and skipping TLS certificate validation (current session only).

---

## 1. Overview

**WebSocket Client** is the built-in WebSocket client debugging tool of Liangyou Industrial Control Assistant (ICMaster). It actively connects to a remote WebSocket server and lets you view and send messages frame by frame.

In industrial sites and R&D testing, more and more gateways, cloud platforms, SCADA systems and IoT devices push data or deliver commands over WebSocket: devices report telemetry upstream, platforms push control commands downstream, and web front ends talk to back ends over long-lived WebSocket connections. The WebSocket Client plugin provides a "what you see is what you get" debugging window:

- Enter a full URL (`ws://host:port/path` or `wss://…`) and connect with one click;
- Send messages as **Text** frames or **Binary (Hex)** frames; the receive area distinguishes frame types automatically; text frames use UTF-8 strictly per RFC 6455;
- **JSON format**: when the `Send format` dropdown is set to `JSON`, messages are sent as UTF-8 Text frames, JSON syntax is validated before sending (errors report line and column), and JSON text in the log is pretty-printed with regular indentation (the bytes actually sent stay unchanged);
- Real-time send/receive log: the same **two-line layout** as TCP Client — header line `TX->[Text 12 bytes]:` / `RX<-[Binary 6 bytes]:` (millisecond timestamp, direction, frame type and byte count), followed by a colored data line (blue for sent, green for received);
- Show the **handshake response status line and response headers** (e.g. `HTTP 101 Switching Protocols`, custom server headers); rejected handshakes (e.g. 403) are logged as well, which makes authentication and path problems easy to diagnose;
- Support **subprotocols**, **custom request headers** and **TLS certificate validation skip** (current session only, never written to disk);
- Show the close status code and reason when the server closes the connection;
- The same plugin supports **multiple instances**: one connection per instance, so several servers can be debugged side by side.

In short: **it is the handy tool for answering "can my device / platform really send and receive a frame over WebSocket?"**

### Feature Overview

| Feature | Description |
|---|---|
| Quick connect | Enter a full URL and connect; when the port is omitted, `ws` assumes 80 and `wss` assumes 443 |
| Frame-level send/receive | Text frames are always sent, received and displayed as UTF-8; Binary frames are shown as continuous uppercase Hex (no separators, same as the TCP / UDP plugins); the `Send format` dropdown offers `Hex` (Binary frame), `Text` (UTF-8 Text frame) or `JSON` (UTF-8 Text frame + JSON validation and formatting) |
| Handshake response | Both successful and rejected connections log the status line (`Handshake: HTTP 101 Switching Protocols`) and every response header |
| JSON format | Active when `Send format` is `JSON`: JSON is validated before sending (errors give line and column); JSON text in the log is indented automatically, while the sent content is not modified |
| Legacy encodings | To send GBK or other legacy-encoded bytes, convert the text to bytes first and send it in `Hex` mode (Text frames can only be UTF-8 by the standard) |
| Connection config | Subprotocol, custom request headers (one `Key: Value` per line), skip TLS certificate validation (`wss://` only, current session only) |
| Readable errors | Connection refused, DNS failure, TLS handshake failure, timeout and server close all produce clear English reasons |
| Per-frame log | Header line `TX->[Text 12 bytes]:` / `RX<-[Binary 6 bytes]:` + colored data line; a single message over 500 KB is truncated with the total byte count noted |
| Receive protection | Single message upper limit 64 MB; if the accumulated fragmented message exceeds it, the connection is aborted with `Message Too Large`, so a misbehaving server cannot exhaust memory |
| Multiple instances | Every feature node is independent; several WebSocket clients can be open at once |
| Lightweight, no dependencies | Uses only the built-in .NET WebSocket client and needs no external runtime |

---

## 2. Core Features

### 1. Connection Management

- Fill in the full **URL** (e.g. `ws://192.168.1.100:8080/ws` or `wss://iot.example.com/path`) and click **Connect**;
- When URL validation fails (empty, missing scheme, not `ws://` / `wss://`, empty host, invalid port), the log area shows a red reason and no connection is attempted;
- While connecting, the button turns into **Cancel**; clicking it cancels the pending connection immediately (the log shows `Connection Canceled`);
- On connection failure, a readable reason is given (connection refused, DNS failure, TLS handshake failure, 10-second timeout, etc.) and the state resets to disconnected;
- On success, the log area first records the handshake status line and response headers (`Handshake: HTTP 101 Switching Protocols`, then `Response header: Key: Value` lines), then `Connected`; the `Send` button becomes available and the URL and settings button are locked so they cannot be changed while connected;
- When the handshake is rejected (e.g. 403 / 404), the log area also records the status line (e.g. `Handshake: HTTP 403 Forbidden`) and response headers (e.g. `Response header: X-Reject-Reason: harness`), followed by a red `Connect Failed: <reason>`, so "host reachable but rejected by server" is distinct from "network unreachable";
- Clicking **Disconnect** closes actively: a WebSocket Close frame is sent first and the server is given up to 2 seconds to respond, then the underlying connection is released; the log shows `Connection Closed`;
- When the server closes first, the log records `Server closed: <status name> (<status code>) <reason>` (e.g. `Server closed: NormalClosure (1000) bye`), the state resets to disconnected and you can connect again;
- This plugin **does not reconnect automatically**; after a disconnect, click Connect manually (consistent with TCP Client's manual reconnect default).

### 2. Text Frames and Binary Frames

The WebSocket protocol transfers messages as **frames**; the plugin displays and sends according to frame type:

| Direction | Text frame | Binary frame |
|---|---|---|
| Receive | Decoded as **UTF-8** (RFC 6455 requires text frame payloads to be valid UTF-8) | Shown as **continuous uppercase Hex** (e.g. `010300000001`, same as the TCP / UDP plugins) |
| Send (`Hex`) | — | Input Hex is cleaned and validated, then sent as a Binary frame |
| Send (`Text`) | Input text is encoded as **UTF-8** and sent as a Text frame | — |

> **Why there is no Encoding dropdown**: RFC 6455 requires the payload of a Text frame to be valid UTF-8; a server receiving a Text frame with invalid UTF-8 normally disconnects with protocol error 1007, so Text frames cannot switch encoding. Byte-stream plugins such as TCP / UDP / Serial have no frame type constraints, so an Encoding option in Text mode makes sense there; keeping an encoding dropdown in WebSocket would only make people think Text can change encoding. To send Chinese to an old device that interprets binary frames as GBK / ANSI, convert the text to bytes in that encoding first and send it in `Hex` mode (for example, the GBK bytes of "你好" are `C4 E3 BA C3`).

Example log lines:

```
2026-12-31 12:03:45.221 RX<-[Text 27 bytes]:
{"type":"heartbeat"}
2026-12-31 12:03:46.010 TX->[Binary 6 bytes]:
010300000001
```

- Every send/receive record uses the **same convention as TCP Client**: the first line is the header `TX->[<frame type> N bytes]:` or `RX<-[<frame type> N bytes]:` (full timestamp, black), the second line is the payload without timestamp (blue for sent, green for received); TCP Client has no frame type, while WebSocket adds `Text` or `Binary` inside the brackets;
- The header line and data line are **written consecutively and cannot be interleaved by the other direction** (easy to read; which of the send/receive pairs appears first depends on server echo speed);
- `N` is the **total message size in bytes** (fragments arriving across several frames are assembled into one complete message before logging; a Chinese character in UTF-8 usually takes 3 bytes);
- An empty message produces only the header line, with no empty data line;
- A single message over **500 KB** shows only the first 500 KB and appends `... (truncated, N bytes total)` to the data line;
- The log area keeps at most 500,000 characters and trims from the top when exceeded, so long sessions never grow memory without bound;
- Handshake log entries are also recorded as info (black), for example:

```
2026-12-31 12:03:44.050 Handshake: HTTP 101 Switching Protocols
2026-12-31 12:03:44.050 Response header: Upgrade: websocket
2026-12-31 12:03:44.050 Response header: Connection: Upgrade
2026-12-31 12:03:44.050 Response header: Sec-WebSocket-Accept: …
2026-12-31 12:03:44.052 Connected
```

### 2.1 JSON Mode (`Send format` → `JSON`)

The `Send format` dropdown has three items: `Hex` / `Text` / `JSON`. Choosing `JSON` still sends messages as UTF-8 Text frames, and enables pre-send JSON validation plus log formatting — equivalent to merging `Text` with the JSON helpers into one option, with no extra checkbox to tick.

- **Pre-send validation**: clicking `Send` first checks the input against JSON syntax; if invalid, nothing is sent and the log area shows a red hint, e.g. `Invalid JSON at line 1, column 7: '}' is an invalid start of a value.` (line and column both start from 1, making errors in multi-line messages easy to locate); an empty input still shows `Send Data Cannot Be Empty`;
- **Sent content unchanged**: after validation passes, **the original text you entered** is sent as UTF-8, without minifying or re-formatting; the byte count matches your input;
- **Log formatting**: JSON text frames in the send/receive log (the data line of `TX->` / `RX<-`) are shown with two-space indentation, one field per line and Chinese characters unescaped, so business fields and nested structures stand out at a glance; received non-JSON text is untouched and shown as-is; the data line keeps its blue/green color and the header line stays black;
- The right-side hint and the input watermark change with the option: with `JSON`, the hint reads `UTF-8 Text frame; JSON is validated and formatted in the log` (wrapped over three lines) and the watermark reads `Please enter JSON data, e.g. {"type":"ping"}`.

When JSON text contains line breaks, the log shows multiple lines: only the header line carries the timestamp and `[Text N bytes]`, and the formatted JSON block is displayed continuously inside the data line — this is expected.

### 3. Log Coloring

| Color | Content |
|---|---|
| Black | System status (`Connected`, `Handshake: …`, `Response header: …`, `Connection Closed`, `Connection Canceled`, `Server closed: …`) and send/receive header lines (`TX->[Text 12 bytes]:` / `RX<-[Binary 6 bytes]:`) |
| Blue | Sent data line (the `TX->` payload below the header line) |
| Green | Received data line (the `RX<-` payload below the header line) |
| Orange (DarkOrange) | Warning (e.g. the notice that TLS certificate validation is skipped) |
| Red | Errors (invalid URL, connect failed, send failed, protocol parse error, etc.) |

### 4. Connection Config

Click the **gear** button next to the URL to open the **WebSocket Settings** dialog:

| Option | Description |
|---|---|
| **Subprotocol** | Optional. When filled, requests the subprotocol via `Sec-WebSocket-Protocol` (e.g. `mqtt`, `graphql-ws`); invalid characters are reported right in the dialog |
| **Headers** | One custom request header per line in `Key: Value` form (e.g. `Authorization: Bearer xxx`, `test: nihao`); a missing colon or empty key reports the offending line number; headers restricted by the runtime are reported with a specific reason; headers are sent with the handshake (names are case-insensitive), each is logged as `Request header (custom): Key: Value` on connect, and they can also be verified in server logs or packet captures |
| **Skip TLS certificate validation** | Off by default. Only applies to `wss://`, and is **valid for the current run only — never saved to config**; when the URL is `ws://` the option is greyed out with a "not applicable" hint (while greyed, the value previously ticked for `wss://` is preserved and takes effect again when switching back to `wss://`) |

After ticking skip TLS validation and connecting successfully, an orange warning `Warning: TLS certificate validation is disabled for this session` appears at the top of the log area, reminding you that the certificate of this connection is not verified.

---

## 3. Application Scenarios

### Scenario 1: IoT Device and Cloud Platform Integration

When devices (DTUs, edge gateways, acquisition modules) connect to a cloud platform over WebSocket, this plugin can act as the client or as the server-side observer:

- Connect manually to the platform access address to verify that `Subprotocol` and authentication headers are filled in correctly;
- Paste the JSON messages a device would report upstream (Text frames) and see whether the platform pushes data back;
- Observe whether control frames from the platform are Text or Binary, and check their frame size and content.

### Scenario 2: WebSocket API Debugging on Industrial Gateways / SCADA Systems

Some SCADA software, SCADA gateways, vision cameras and robot controllers expose WebSocket APIs (JSON text frames or custom binary frames):

- Use Hex mode to verify binary frame layout and byte order byte by byte;
- Use Text mode to test JSON commands, topic subscriptions and heartbeat messages;
- Compare "the frame format required by the device manual" with "the frame actually captured" to locate format or encoding differences quickly.

### Scenario 3: Web Backend / Push Service Development

When developing chat, live push, market data or collaborative editing services over WebSocket:

- Use this tool to imitate a browser client and isolate handshake, subprotocol and message format issues;
- Open several instances to different addresses at once and verify that server broadcasts reach every connection;
- Pass a token or custom identity header via `Headers` to test authentication logic.

### Scenario 4: On-Site Debugging of Devices with Self-Signed TLS Certificates

On-site devices often use self-signed certificates for `wss://` services. Trusting the certificate in the browser or OS is the most reliable approach; for temporary debugging, tick `Skip TLS certificate validation` in Config to quickly confirm whether the problem is certificate validation — the orange warning in the log keeps reminding you that validation is off.

### Scenario 5: Teaching and Protocol Learning

When learning the WebSocket protocol, this plugin lets you observe directly:

- The difference between text frames and binary frames once connected;
- The status code (e.g. `1000 NormalClosure`) and reason when the server closes;
- Truncation notices and frame length annotations for large messages.

---

## 4. Quick Start

### Step 1: Open the Plugin

In the plugin tree on the left of the Liangyou Industrial Control Assistant main window, find the **WebSocket Client** node and double-click it or right-click to create a new function instance (multiple instances allowed, e.g. `WebSocket Client_1`, `WebSocket Client_2`).

### Step 2: Fill in the URL

Enter the full address in the **URL** box at the top, for example:

| Example | Description |
|---|---|
| `ws://127.0.0.1:8080/ws` | Local plain-text WebSocket service |
| `ws://192.168.1.100:9000/stream` | LAN device / gateway |
| `wss://iot.example.com:8443/path` | Encrypted WebSocket service |

When the port is omitted, `ws://` defaults to 80 and `wss://` defaults to 443.

### Step 3: Connect

Click the green **Connect** button:

- On success, the log area shows `Connected` and the `Send` button becomes available;
- On failure, the log area shows a red `Connect Failed: <reason>` and the button returns to `Connect`;
- To abort a connection in progress, click the red **Cancel**.

Example log on a successful handshake:

```
2026-12-31 12:03:44.050 Handshake: HTTP 101 Switching Protocols
2026-12-31 12:03:44.050 Response header: Upgrade: websocket
2026-12-31 12:03:44.050 Response header: Connection: Upgrade
2026-12-31 12:03:44.052 Connected
```

When the handshake is rejected (for example, a wrong path returns 404, or an invalid token returns 403), the log likewise shows the status line and response headers returned by the server, followed by `Connect Failed:`:

```
2026-12-31 12:03:44.310 Handshake: HTTP 403 Forbidden
2026-12-31 12:03:44.310 Response header: X-Reject-Reason: harness
2026-12-31 12:03:44.312 Connect Failed: The server returned status code '403' when status code '101' was expected.
```

### Step 4: Send and Receive

1. Choose the send format in the **Send format** dropdown on the right:
   - `Hex` (default): treat the input as hex bytes and send as a Binary frame;
   - `Text`: send as a Text frame whose payload is always UTF-8;
   - `JSON`: send as a UTF-8 Text frame, validate JSON before sending and format it in the log;
2. Type the content in the multi-line input on the left (the watermark changes with the format);
3. Click **Send** in the lower right;
4. The log area shows records in pairs: the black header line `TX->[Binary 6 bytes]:` followed by the blue data line `010300000001`, then the peer's green received record.

Example (both `Hex` and `Text` sends with echo):

```
2026-12-31 12:03:46.010 TX->[Binary 6 bytes]:
010300000001
2026-12-31 12:03:46.212 RX<-[Binary 6 bytes]:
010300000001
2026-12-31 12:03:48.377 TX->[Text 12 bytes]:
hello 世界
2026-12-31 12:03:48.508 RX<-[Text 12 bytes]:
hello 世界
```

> The header format matches TCP Client's `TX->[N bytes]:` / `RX<-[N bytes]:`, except the frame type `Text` / `Binary` is added inside the brackets; `N` is the total message size in bytes ("hello 世界" is exactly 12 bytes in UTF-8).

### Step 5: Disconnect and Close

Click the red **Disconnect** button to close the connection; closing the tab or deleting the function node sends a Close frame first (waiting up to 2 seconds) and then releases the connection.

---

## 5. Feature Details

### Interface Layout

```
┌───────────────────────────────────────────────────────────┐
│  URL [ws://host:port/path or wss://...          ] [⚙] [Connect] │
├───────────────────────────────────────────────────────────┤
│  Log area (frames, handshake and status)                    │
│  2026-12-31 12:03:44.050 Handshake: HTTP 101 Switching…     │
│  2026-12-31 12:03:44.052 Connected                          │
│  2026-12-31 12:03:46.010 TX->[Binary 6 bytes]:              │
│  010300000001                                               │
│  2026-12-31 12:03:46.212 RX<-[Binary 6 bytes]:              │
│  010300000001                                               │
├───────────────────────────────────┬───────────────────────┤
│ Please enter hex data, e.g. ...   │  Send format          │
│                                   │  [ Hex            ▼ ] │
│        Left: multi-line send area  │  Hex data:            │
│        (watermark changes)         │  spaces, commas and   │
│                                   │  0x prefixes are …    │
│                                   │  ┌─────────────────┐  │
│                                   │  │      Send       │  │
│                                   │  └─────────────────┘  │
└───────────────────────────────────┴───────────────────────┘
```

The send area follows the **same layout as TCP Client**: on the left is the multi-line input panel filling the remaining width (`panelInput` / `txtSend`, `Dock = Fill`, with a watermark), on the right is a fixed 229 px send panel (`panelSend`, `Dock = Right`, same rounded corners and border as TCP Client), containing from top to bottom the `Send format` label, dropdown, grey hint text and a wide `Send` button (200×35) at the bottom.

### Send Area

- **Send format dropdown** (at the top of the right panel, where TCP Client's Encoding dropdown sits): `Hex` (default) / `Text` / `JSON`; switching updates the left input watermark and the grey hint below the dropdown in sync:
  - `Hex` → send as Binary frame; watermark `Please enter hex data, e.g. 01 03 00 00`; hint `Hex data: spaces, commas and 0x prefixes are ignored`;
  - `Text` → send as Text frame with UTF-8 payload; watermark `Please enter the text to send`; hint `UTF-8 Text frame (RFC 6455)`;
  - `JSON` → also a UTF-8 Text frame, but JSON is validated before sending and formatted in the log; watermark `Please enter JSON data, e.g. {"type":"ping"}`; hint `UTF-8 Text frame; JSON is validated and formatted in the log`;
- **Hex cleaning rules**: spaces, tabs, line breaks, commas, `-`, `:` and the `0x` prefix are ignored automatically, so frames can be pasted directly; if the cleaned character count is odd, `Hex Length Error: odd character count (N)` is reported; a non-hex character reports `Invalid Hex Character 'x' At Position N` (positions start from 1);
- **Text / JSON modes**: text is encoded as UTF-8 and sent as a Text frame; the data line is decoded and displayed as UTF-8; in `JSON` mode JSON syntax is validated before sending (errors give line and column), JSON text in the send/receive log is indented automatically, and the sent text itself remains unchanged;
- When disconnected, `Send` is disabled; clicking `Send` with an empty input sends nothing and reports no error;
- Send failures (connection already closed, etc.) log `Send Failed: <reason>`;
- This plugin **has no Encoding dropdown** (see §2 and FAQ Q11): Text frames can only be UTF-8 by the standard; to send GBK or other legacy-encoded bytes, convert the text to bytes and send in `Hex` mode.

### Handshake Response Log

After every handshake completes (whether successful or rejected), the log area inserts the following before `Connected` or `Connect Failed`:

- `Handshake: <status line>`: common status codes come with the standard reason phrase, e.g. `Handshake: HTTP 101 Switching Protocols`, `Handshake: HTTP 403 Forbidden`, `Handshake: HTTP 404 Not Found`; uncommon codes are shown as `HTTP <code>`;
- `Response header: <name>: <value>`: one response header per line (e.g. `Upgrade`, `Connection`, `Sec-WebSocket-Accept`, `Sec-WebSocket-Protocol`, custom server headers and `Set-Cookie`).

This information comes from `ClientWebSocket.Options.CollectHttpResponseDetails`; after a successful handshake the response header reference is released and not held for the lifetime of the connection. The status line and headers are equally valid when the handshake fails (e.g. 403), making them the first evidence when diagnosing "wrong path / token / subprotocol".

Before connecting, the **custom** request headers sent with the handshake are also logged: `Request header (custom): <Key>: <Value>` (one line per custom header, only those configured under Config → Headers). Standard handshake headers such as Host, Upgrade, Connection, Sec-WebSocket-Key and Sec-WebSocket-Version are generated by the `ClientWebSocket` runtime and not exposed, so they never appear in the log — seeing a single line when only one custom header is configured is expected. `Request header (custom):` lines are **request headers** sent by the client, while `Response header:` lines are **response headers** returned by the server; custom request headers do not appear under response headers unless the server echoes them back. The subprotocol is not logged separately; after a successful handshake the negotiated result can be checked in `Response header: Sec-WebSocket-Protocol`.

### Log Area

- Every send/receive record consists of a **header line + data line**: the header starts with `yyyy-MM-dd HH:mm:ss.fff` in the form `TX->[Text 12 bytes]:` or `RX<-[Binary 6 bytes]:` (same style as TCP Client's `TX->[N bytes]:` / `RX<-[N bytes]:`, with a frame type added in the brackets); the data line starts on a new line without a timestamp and is blue for sent, green for received;
- Direction: `TX->` is sent, `RX<-` is received;
- Type and length: `[Text N bytes]` / `[Binary N bytes]`, where N is the **total message size in bytes** (a Chinese character usually takes 3 bytes in UTF-8);
- Messages with empty content output only the header line;
- When the payload itself contains line breaks, it wraps as-is (only the header line carries the timestamp);
- The log area uses the same font and size as TCP Client (Microsoft YaHei UI 10.5 pt) and, like the TCP / UDP plugins, supports selecting and copying text as well as `Ctrl+A` then `Delete` to clear it (new logs keep appending afterwards); select log text and press `Ctrl+C` to copy it into a ticket or chat window.

---

## 6. Advanced Usage and Tips

1. **Scan ports before connecting**: use Network Scanner to confirm the target device port is actually open, so "port closed" is not mistaken for "wrong WebSocket path";
2. **Write the full path and query string**: WebSocket servers often distinguish services by path (e.g. `/ws/device`, `/v1/stream?token=…`); entering only `ws://host:port` easily yields 403 / 404;
3. **Match the subprotocol with the server**: some servers require the client to declare `Sec-WebSocket-Protocol` (e.g. `mqtt`, `graphql-transport-ws`) and reject the handshake otherwise; fill it in under `Subprotocol` in Config;
4. **Use Config Headers for authentication**: clients outside the browser can carry arbitrary request headers (e.g. `Authorization: Bearer xxx`, `X-Device-Id: 001`); note that headers live in memory only and must be re-entered after closing the instance;
5. **Check the byte count**: `N bytes` in the header is the first clue for encoding issues — in `Text` mode "你好" always shows `[Text 6 bytes]` (UTF-8); sending GBK bytes `C4 E3 BA C3` in `Hex` mode shows `[Binary 4 bytes]`. If the peer receives garbled Chinese, first check whether the frame type and byte count match its expectation;
6. **Read the handshake response first**: when a connection fails, do not look only at the final `Connect Failed:` line; the `Handshake: HTTP 403` / `Response header: …` lines above it often point straight at the cause (for example, the server requires `Sec-WebSocket-Protocol`, or a gateway gives the reason in a header);
7. **JSON debugging tip**: set `Send format` to `JSON` and the log expands echoed JSON field by field with indentation; if `Invalid JSON at line x, column y` appears before sending, check that line and column (typical issues: trailing commas, single quotes, unquoted keys);
8. **Truncation on large messages is normal**: a single message over 500 KB displays `... (truncated, N bytes total)`, where `N` is the true total byte count — the message itself was sent and received completely, only the log preview is truncated;
9. **Multi-instance comparison**: open two instances to the same server, one subscribing and one publishing (or two clients watching each other's broadcasts) to verify server push logic;
10. **Troubleshoot TLS issues**: when a `wss://` connection reports `TLS handshake failed`, suspect the certificate chain or hostname mismatch first; if temporarily ticking `Skip TLS certificate validation` makes it connect, the problem is certificate validation (for diagnosis only — not recommended for long-term use).

---

## 7. Technical Principles (for Engineers)

### Communication Model

The plugin is built on .NET's built-in `System.Net.WebSockets.ClientWebSocket` (zero new third-party packages). `Helpers/WebSocketSession` wraps connection, receive loop, closing and disposal into a thin layer, leaving only the state machine and UI to the form:

```
FrmWebSocketClient (state machine / send area / log area)
   │  Connect(url, options)
   ▼
WebSocketSession (wraps ClientWebSocket)
   │  ├─ ConnectAsync: 10 s timeout + cancellation token; captures handshake response into Handshake
   │  ├─ ReceiveLoopAsync: 8 KB buffer loop over ReceiveAsync until EndOfMessage
   │  └─ SendAsync: semaphore-serialized SendAsync (EndOfMessage=true)
   ▼
Events: FrameReceived / ClosedByServer / ErrorOccurred
   ▼
Log channel SmartBoundedChannel<DataLog> → LogChannelPump (60 ms batching) → UIRichTextBoxLogWriter
```

### Key Design Points

- **Receive loop and fragmented messages**: one WebSocket message may arrive as several fragments; the receive loop repeatedly calls `ReceiveAsync` with an 8 KB buffer and only outputs the complete message as one log record when `EndOfMessage` is `true`;
- **Timeout and cancellation**: connection uses `CancellationTokenSource.CancelAfter(10s)` as a backstop; timeout raises `TimeoutException` with `timed out after 10 s`; clicking Cancel while connecting calls `Abort()` to abort the underlying socket so `ConnectAsync` fails immediately;
- **Keep-alive**: `KeepAliveInterval = 30s`; `ClientWebSocket` automatically sends/receives PING/PONG without log noise;
- **Closing order**: active disconnection always follows "send Close frame (`CloseOutputAsync`, up to 2 s) → wait for the receive loop to exit → `Dispose`", avoiding a race with a concurrent `ReceiveAsync` sharing `CloseAsync`; closing or disposing the form likewise calls `CloseAsync` then `Dispose`; `Dispose` is idempotent and guarded both from `FormClosing` and `Disposed`;
- **Readable error mapping**: connection exceptions are traced down the `InnerException` chain to roots such as `SocketException` / `AuthenticationException` and mapped to:
  - `Connect Failed: connection refused (host:port)`
  - `Connect Failed: DNS resolution failed for host`
  - `Connect Failed: TLS handshake failed (...)`
  - `Connect Failed: timed out after 10 s`
  - `Connect Failed: network unreachable` / `connection blocked by firewall or policy` / `connection reset by remote host`
  - Rejected handshake (e.g. server returns 403): `Connect Failed: The server returned status code '403' when status code '101' was expected.`
- **Handshake response capture**: `Options.CollectHttpResponseDetails = true` is set before connecting; after connecting (on both success and failure paths) `HttpStatusCode` and `HttpResponseHeaders` are snapshotted into `HandshakeInfo`. At runtime, `ConnectAsync` captures the response before throwing even on failure, and `Dispose` does not clear these two properties, so rejected handshakes such as 403 still show the status line and response headers; after a successful connection `HttpResponseHeaders` is set to null immediately so the header collection is not held during the long connection;
- **Settings validation**: subprotocol and request headers are first probed in the dialog with a temporary `ClientWebSocket` using `AddSubProtocol` / `SetRequestHeader`, turning runtime restrictions (invalid characters, restricted headers) into readable errors in the dialog instead of failures at connect time;
- **Send format semantics**: the `Send format` dropdown's `Hex` / `Text` / `JSON` items correspond to a field snapshot `_sendFormat` (`SendFormat` enum); both `Text` and `JSON` send Text frames with fixed UTF-8, `JSON` additionally enables `JsonText.TryValidate` (blocking invalid JSON) and log formatting, while `Hex` cleans input to bytes and sends a Binary frame; no Encoding dropdown is provided (WebSocket Text frames have no encoding choice, legacy-encoded bytes can only go through Binary frames sent manually in Hex mode);
- **Send area layout (aligned with TCP Client)**: `splitContainer2.Panel2` has `panelInput` on the left (Dock Fill, containing `txtSend` with Dock Fill and a watermark switching by format between `Please enter hex data…` / `Please enter the text to send` / `Please enter JSON data…`) and `panelSend` on the right (Dock Right, 229×220, `RadiusSides = RightTop|RightBottom`, `RectSides = Top|Right|Bottom`, containing the `Send format` label, `UIComboBox` `comSendMode` (199×29), wrapped hint `lblSendHint` and a 200×35 `Send` button); dropdown items are filled in `Load` and changes sync `_sendFormat`, the watermark and the hint;
- **JSON validation and formatting (`Helpers/JsonText`)**: based on `System.Text.Json`; `TryValidate` uses `JsonDocument.Parse` and catches `JsonException`, converting `LineNumber` / `BytePositionInLine` to 1-based line and column and stripping the location suffix from the exception message; `TryFormat` uses `Utf8JsonWriter` (`Indented = true`, `JavaScriptEncoder.UnsafeRelaxedJsonEscaping`) to produce two-space indented, non-escaped Chinese output for log display only, while the sent payload is always the user's original text. `JSON` is no longer controlled by a separate checkbox but is the third item of the `Send format` dropdown, selecting it means "Text frame + JSON validation/formatting";
- **Two-line log structure and batched enqueue**: `EnqueueFrame` first writes the black header `TX->[Text 12 bytes]:` / `RX<-[Binary 6 bytes]:` (same convention as TCP Client's `TX->[N bytes]:`, only with a frame type added), then the blue/green data line (`DataLog.ToSendLog` / `ToReceLog`). Send completion callbacks and receive events run on different threads, so the two `TryWrite` calls could be interleaved by the other direction; therefore the header and data line are enqueued consecutively under `lock (_logGate)` to keep pairs adjacent; between the send and receive pairs, `RX<-` may still appear first if the echo is very fast; Binary data lines are rendered as continuous uppercase Hex (e.g. `010300000001`), matching the `SmartConvert.ByteArrayToHexString` output used by TCP / UDP;
- **Asynchronous logging**: logs go through a bounded channel (`SmartBoundedChannel<DataLog>`); an async print task flushes `UIRichTextBox` every 60 ms; the log area holds at most 500,000 characters and a single message displays at most 500 KB. A single received message is capped at 64 MB (over the limit the connection is aborted with `Message Too Large`); JSON log formatting only handles payloads up to 64 KB, and larger text frames are shown as-is. When the form closes or the app exits, the socket is aborted and released directly without waiting on the UI thread for a close handshake (graceful close is only used for an explicit Disconnect).

### Data Flow

```
[send box text] ──Hex cleaning / Text: UTF-8──> byte[] ──SendAsync(Binary|Text)──> network
[network] ──ReceiveAsync until EndOfMessage──> byte[] ──Text: UTF-8 (optional JSON format) / Binary: Hex──> header TX->/RX<- + data line
```

---

## 8. FAQ

**Q1: Which reasons can a connection failure show?**
The red hint in the log area gives a readable reason, for example:

| Log | Meaning |
|---|---|
| `Connect Failed: connection refused (host:port)` | Port not listening or connection refused |
| `Connect Failed: DNS resolution failed for host` | DNS resolution failed (check spelling / network / DNS) |
| `Connect Failed: TLS handshake failed (...)` | `wss://` certificate validation failed (expired certificate, hostname mismatch, untrusted self-signed) |
| `Connect Failed: timed out after 10 s` | Connection not completed within 10 seconds (network unreachable, server not answering the handshake) |
| `Connect Failed: The server returned status code '403' ...` | Server rejected the upgrade handshake (wrong path, token or subprotocol) |
| `Unsupported URL Scheme: http (expected ws:// or wss://)` | URL scheme is not `ws://` / `wss://` |
| `Invalid URL: missing scheme (use ws:// or wss://)` | URL has no scheme |

When the handshake is rejected (e.g. 403 / 404), `Handshake: HTTP 403 Forbidden` and `Response header: …` also appear above the red error line, which helps tell whether the path, token or subprotocol is wrong.

**Q2: Why does the log show only a `TX->` header with no `RX<-` after sending?**
`TX->[Text 12 bytes]:` only means the client handed the message to the underlying connection; whether it echoes depends on the server. Some servers push data only after a subscription, authentication or on specific paths. Verify your send/receive path with a public echo service or a self-hosted echo server first.

**Q3: Received Chinese looks garbled — which encoding should I pick to send Chinese?**
Received text frames are always decoded as UTF-8 (required by the WebSocket standard), and text frames themselves can only be UTF-8. If a server puts GBK/GB18030 bytes into a text frame, Chinese will be garbled — ask the server to send text frames as UTF-8, or use binary frames (shown as Hex here). For sending: `Text` is always UTF-8; if the peer interprets **binary frames** using legacy encodings such as GBK, convert the text to GBK bytes first (e.g. "你好" is `C4 E3 BA C3`) and send in `Hex` mode; the log will show `TX->[Binary 4 bytes]:` with the corresponding hex bytes.

**Q4: Why does Hex mode report `Hex Length Error` or `Invalid Hex Character`?**
`Hex Length Error: odd character count (N)` means the number of hex characters after removing separators such as spaces is odd (each byte needs 2 hex characters); `Invalid Hex Character 'x' At Position N` means the N-th cleaned character is not `0-9`, `a-f` or `A-F`. Spaces, commas, `-`, `:`, the `0x` prefix and line breaks are ignored automatically — no need to delete them manually.

**Q5: Why does a message end with `... (truncated, N bytes total)`?**
A single message over 500 KB shows only the first 500 KB in the log to keep the UI responsive; `N` is the real total byte count (meaning the reassembly itself is complete). Similarly, when the log area exceeds 500,000 characters in total, the oldest entries are trimmed automatically.

**Q6: Are Config settings saved?**
No. Subprotocol, custom request headers and skip TLS validation are kept in memory only and must be re-entered after closing the plugin tab or restarting the app; skip TLS validation only affects the current connection and does not change the system certificate trust settings.

**Q7: Why is skip TLS validation greyed out for `ws://`?**
Plain `ws://` has no TLS handshake, so skipping certificate validation is meaningless; the option is greyed out with the hint `Not applicable to ws:// connections`. It can only be ticked when the URL is `wss://`; clicking OK under `ws://` does not clear the value previously ticked for `wss://`, which takes effect again when switching back to `wss://`.

**Q8: Does it reconnect automatically after a disconnect?**
This version has no automatic reconnect. After the server closes or the network drops, the state resets to disconnected and the log shows `Server closed: …` or `Connection Lost: …`; click Connect again to reconnect. Connection settings stay in memory, so no need to re-enter them.

**Q9: Does it support compression extension (permessage-deflate) or a dedicated MQTT over WebSocket interface?**
No. This plugin is a generic RFC 6455 client: compression extensions are not enabled, and no dedicated UI is provided for upper-layer protocols (MQTT, STOMP, Socket.IO, etc.); those can be debugged manually with Text / Hex frames (filling in the matching `Subprotocol` in Config when needed).

**Q10: Can one instance connect to several addresses at once?**
No. One function instance corresponds to one connection; to connect to several servers at once, create several `WebSocket Client` instances in the plugin tree — they are fully independent.

**Q11: Why is there no Encoding dropdown? I want to send text in GBK.**
RFC 6455 requires Text frame payloads to be valid UTF-8; a server receiving a non-UTF-8 Text frame usually disconnects with protocol error 1007, so Text frames have no encoding option and are always sent as UTF-8; keeping an encoding dropdown would only mislead people into thinking Text can change encoding. Byte-stream plugins such as TCP / UDP / Serial have an Encoding dropdown because raw byte streams have no frame type constraints — WebSocket is different. If the peer (usually an old device or gateway) expects GBK / ANSI bytes, convert the text to the corresponding encoded bytes first and send in `Hex` mode (e.g. the GBK bytes of "你好" are `C4 E3 BA C3` → log shows `TX->[Binary 4 bytes]:`).

**Q12: Does the JSON option modify what I send? Does it validate received JSON?**
It does not modify anything. `JSON` is the third item of the `Send format` dropdown; selecting it is equivalent to "send as UTF-8 Text frame + enable JSON helpers" and does two things: ① before sending, `System.Text.Json` validates whether the input is valid JSON; if invalid, nothing is sent and `Invalid JSON at line x, column y: …` is reported; if valid, the **original input** is sent as UTF-8 (no minifying, no re-formatting). ② when displaying the log, text frames on either side that parse as JSON are formatted with two-space indentation and unescaped Chinese; content that fails to parse (e.g. an incomplete fragment) is shown as-is.

**Q13: Why is the response header in the handshake log not the complete raw HTTP response?**
`ClientWebSocket` only exposes the status code and headers through `HttpStatusCode` and `HttpResponseHeaders`, not the raw HTTP response bytes, so the log shows `Handshake: <status line>` and `Response header: <name>: <value>` entries without the HTTP version or original header order. Common status codes are shown with the standard reason phrase (101 / 200 / 301 / 302 / 307 / 308 / 400 / 401 / 403 / 404 / 405 / 408 / 426 / 429 / 500 / 502 / 503 / 504); others show `HTTP <code>`.

**Q14: Why does a `TX->` group sometimes appear after its `RX<-` group?**
`TX->` is written to the log only after the underlying send completes; if the server echoes extremely fast, the `RX<-` group may be flushed by the log channel first. This does not mean the send order was wrong — trust what the server actually received; a failed send never leaves a fake `TX->`. Header and data lines are always adjacent pairs (a log lock guarantees consecutive enqueue), so a "TX header followed by RX data" mix-up never happens.

**Q15: Why does each send/receive record take two lines instead of one?**
Consistent with TCP Client, UDP and Serial plugins: the header line (`TX->[Text 12 bytes]:` / `RX<-[Binary 6 bytes]:`) shows time, direction, frame type and byte count in black, while the data line is colored separately (blue for sent, green for received), so long payloads or formatted JSON never crowd the header line and are easier to read and copy.

---

## 9. Collaboration with Other Plugins

| Plugin | How to combine |
|---|---|
| Network Scanner | Confirm the target host and port are open first, then connect with WebSocket Client, avoiding mistaking network issues for protocol issues |
| TCP Client | Compare raw TCP with WebSocket handshakes and traffic to diagnose gateway / proxy differences (both logs use a `TX->[N bytes]:` header + data line) |
| Modbus Master | When a device also exposes a WebSocket API, read registers with Modbus Master and receive platform pushes with WebSocket Client for cross-checking |
| Serial Monitor | Serial-to-WebSocket gateway integration: Serial on one side, WebSocket on the other, verifying the forwarding logic in both directions |

---

## 10. Target Audience

- **IoT engineers**: WebSocket upstream / downstream integration between devices and cloud platforms;
- **Industrial control engineers**: debugging WebSocket APIs of SCADA gateways, vision cameras and robot controllers;
- **Web / backend developers**: debugging WebSocket server handshakes, subprotocols, message formats and broadcast logic;
- **Testers and field operations**: quickly confirming port, path, auth header and certificate validation issues;
- **Technology enthusiasts**: observing WebSocket frames and close status codes in the most intuitive way.

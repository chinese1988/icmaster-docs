# MQTT Client

[中文文档](./readme.md)

> An MQTT client debugging assistant — an MQTT protocol debugging tool for industrial IoT, device-to-cloud and data acquisition scenarios.
> Supports MQTT 3.1.1 / 5.0, four transports (TCP / TLS / WebSocket / WebSocket + TLS), multi-topic subscription (`+` / `#` wildcards and `$share` shared subscriptions), QoS 0/1/2 and Retain publishing, Text / Hex / JSON payload views, auto-reconnect with subscription recovery, and connection and operation logs.

---

## 1. Overview

**MQTT Client** is the built-in MQTT client debugging tool of Liangyou Industrial Control Assistant (ICMaster). It connects to MQTT brokers (such as EMQX, Mosquitto, HiveMQ or IoT cloud platform endpoints) for topic subscription, message publishing and send/receive verification.

In industrial IoT, device-to-cloud and data acquisition scenarios, gateways, DTUs, PLCs and acquisition modules usually report telemetry to the platform over MQTT and receive control commands from it. The protocol itself is not complex, but the time on site is really spent on: "can it connect at all, did the subscription succeed, what did the other side actually send, and are the bytes I sent correct?". The MQTT Client plugin brings these steps into one window:

- Fill in **Host** and **Port** at the top and connect, ticking **TLS** when encryption is needed; transport (TCP / TLS / WebSocket / WebSocket + TLS), protocol version (3.1.1 / 5.0), Client ID, username and password, KeepAlive, Clean Start and auto-reconnect live in **MQTT Settings**;
- The **subscription area** on the left subscribes by topic filter with QoS (supports `+` / `#` wildcards and `$share` shared subscriptions), and the subscription list shows the matched message count of each filter in real time;
- The **message list** on the right lists each message: time, direction (`RX` / `TX`), topic, QoS, Retain, byte count and payload preview (up to 5,000 rows; the oldest rows are discarded and logged when exceeded);
- Selecting a message shows the full payload under the **Message** tab in **Text / Hex / JSON** views (large payloads are truncated with the total byte count noted);
- The **publish area** at the bottom sends a topic, QoS, Retain and Text / Hex payload; the last 10 published topics of the session are remembered automatically;
- The **Log** tab records connections, subscriptions, publish confirmations, reconnects and errors; with auto-reconnect enabled, unintentional disconnects are retried every 5 seconds and the previous subscriptions are restored automatically after a successful reconnect;
- **Multiple instances** are supported: one instance maps to one broker connection, so several brokers or client identities on the same broker can run side by side.

In short: **it is the handy tool for verifying "whether the device can connect to the broker, whether the subscription took effect, and what the upstream / downstream messages look like".**

### Feature Overview

| Feature | Description |
|---|---|
| Four transports | `TCP` (default port 1883), `TLS` (8883), `WebSocket` (8083, default path `/mqtt`, subprotocol `mqtt`), `WebSocket + TLS` (8084); the top-bar `TLS` checkbox switches quickly between plaintext and TLS, while WebSocket can be chosen separately in the settings |
| Protocol version | MQTT 3.1.1 by default; MQTT 5.0 can be selected in the settings (connects with that protocol version and presents the reason code returned by the broker) |
| Subscription management | Multi-topic subscriptions with `+` / `#` wildcards and `$share/{group}/{filter}` shared subscriptions; re-subscribing the same filter updates its QoS; right-click offers `Unsubscribe` / `Clear Subscriptions` / `Copy Topic` |
| Publishing | QoS 0 / 1 / 2, Retain, Text (UTF-8) or Hex payload, 0-byte empty payload allowed; recent publish topics remembered automatically |
| Message list | Time, direction `RX` / `TX`, topic, QoS, Retain, byte count and 80-byte single-line preview; up to 5,000 rows; `Pause` suspends appending and `Clear` empties the list |
| Payload details | Text (UTF-8, invalid bytes replaced and noted), Hex (space-separated uppercase), JSON (two-space indentation, Chinese not escaped, parse failures explained with the original kept); truncated over 256 KB |
| Auto-reconnect | Off by default; when enabled, unintentional disconnects are retried every 5 seconds, and after a successful reconnect the previous filters are re-subscribed with `Re-subscribed N topic filter(s)`; unrecoverable errors such as authentication failure stop reconnecting |
| Local validation | Topic filters / publish topics / Hex payloads are validated locally first, with a concrete reason instead of waiting for the broker to reject them |
| Readable errors | Connect result codes (authentication failure, Client ID not accepted, etc.) and network exceptions (connection refused, DNS failure, TLS handshake failure, timeout, WebSocket handshake failure) are all translated into readable English reasons |
| Logging | The `Log` tab records system events and operation results, coloured by info (black) / warning (orange) / error (red), with a 500,000-character auto-trim limit |
| Multiple instances | Each function node is independent, so several MQTT clients can be opened at once |
| Settings not persisted | Client ID, credentials, transport and other settings live in memory only and must be re-entered after closing the instance |

---

## 2. Core Features

### 1. Connection Management

- Fill in **Host** (e.g. `127.0.0.1` or `broker.emqx.io`) and **Port** (default `1883`) at the top, tick **TLS** if needed, and click the green **Connect**;
- Pre-connect validation: an empty Host shows `Broker Host Cannot Be Empty`; a port that is not an integer in 1–65535 shows `Invalid Port: <input> (1-65535)`;
- While connecting: the button turns into a red **Cancel**, and clicking it immediately cancels the pending connection (logged as `Connection Canceled`); Host / Port / TLS and the settings button are locked;
- Connected: the log records `Connected`, and the `Subscribe` and `Publish` buttons become available;
- Connection failed: a red message states the reason, the state returns to disconnected, and the parameters can be adjusted and retried;
- Manual disconnect: while connected, click the red **Disconnect** to send a normal disconnect and release the connection (logged as `Connection Closed`); while waiting to reconnect, the button is **Stop**, and clicking it ends the retries (logged as `Reconnect Stopped`);
- With auto-reconnect disabled, a broker-initiated disconnect or network interruption logs `Connection Lost: <reason>` and returns to disconnected, clearing the subscription list; with auto-reconnect enabled, the reconnect flow starts (see §7 Auto-Reconnect).

### 2. Transports and Ports

| Transport | Default port | Description |
|---|---|---|
| `TCP` | 1883 | Plain TCP connection (default) |
| `TLS` | 8883 | TLS-encrypted connection over TCP |
| `WebSocket` | 8083 | Connection over WebSocket, default path `/mqtt`, subprotocol `mqtt` during the handshake |
| `WebSocket + TLS` | 8084 | WebSocket connection over TLS (`wss://`), also default path `/mqtt` and subprotocol `mqtt` |

- The top-bar **TLS** checkbox only switches between "plaintext / TLS": `TCP` ↔ `TLS`, `WebSocket` ↔ `WebSocket + TLS`; to use the WebSocket transport, pick it in the `Transport` dropdown under **MQTT Settings**;
- When switching transport (ticking TLS or changing Transport in the settings), the port is switched to the new default **only if it is still the old transport's default port**; a custom port entered manually is never overwritten;
- The WebSocket path is configured in the settings and must start with `/` (e.g. `/mqtt`, `/ws`); empty means `/mqtt`.

### 3. Connection Settings (MQTT Settings)

Click the gear icon next to **Host / Port** at the top to open the **MQTT Settings** dialog:

| Option | Default | Description |
|---|---|---|
| **Client ID** | `ICMaster-` + 6 random hex digits (e.g. `ICMaster-A1B2C3`) | Must not be empty; when two connections on the same broker use the same Client ID, the session is taken over by the later one — **the earlier connection is disconnected by the broker** (logged as `Connection Lost`) while the later one stays connected; use different Client IDs for multiple instances, and do not enable auto-reconnect on instances sharing a Client ID (otherwise they kick each other off and reconnect in a loop). If the broker does not accept the Client ID format, the log shows `Client ID not accepted by broker: <id>` |
| **Username** | empty | Optional; sent in the CONNECT packet when filled (no credentials sent when cleared) |
| **Password** | empty | Optional; the input is masked with `*`, kept in memory only, never logged and never saved to disk |
| **Transport** | `TCP` | One of `TCP` / `TLS` / `WebSocket` / `WebSocket + TLS` |
| **Protocol version** | `3.1.1` | `3.1.1` or `5.0` |
| **WebSocket path** | `/mqtt` | Only available for WebSocket / WebSocket + TLS, greyed out for other transports; must start with `/` |
| **KeepAlive (seconds)** | `60` | 5–3600 seconds; non-integer or out-of-range values are reported right in the dialog |
| **Clean start** | checked | Corresponds to the CONNECT Clean Start / Clean Session flag; when **unchecked**, MQTT 3.1.1 sends Clean Session = false and MQTT 5.0 additionally sets Session Expiry Interval to `4294967295` (never expires, equivalent to a 3.1.1 persistent session); when checked, Session Expiry Interval stays at the default 0 (session discarded when the connection ends) |
| **Auto reconnect** | unchecked | When checked, unintentional disconnects are retried every 5 seconds and subscriptions are restored automatically after success |
| **Skip TLS certificate validation** | unchecked | Only available for TLS / WebSocket + TLS, greyed out for other transports with `Not applicable (transport does not use TLS)`; current session only |

- In the settings dialog, `Skip TLS certificate validation` keeps the checked state it had before being greyed out for non-TLS transports, and takes effect again when switched back to TLS;
- All settings live in memory only; clicking **OK** makes them effective for the next connection immediately, and they are not retained after closing the plugin instance;
- When TLS certificate validation is skipped and the TLS connection succeeds, an orange warning `Warning: TLS certificate validation is disabled for this session` appears at the top of the log.

### 4. Subscriptions and Wildcards

- Enter a topic filter in the **Topic filter** box on the left, choose **QoS** (`QoS 0` / `QoS 1` / `QoS 2`) and click **Subscribe**;
- The topic filter is validated locally before subscribing; invalid input shows a red error immediately and no SUBSCRIBE packet is sent:

| Case | Message |
|---|---|
| Empty filter | `Topic filter cannot be empty` |
| Contains `\0` | `Topic filter cannot contain null characters` |
| Contains control characters (`U+0001`–`U+001F`, `U+007F`–`U+009F`, e.g. Tab, DEL) | `Topic filter cannot contain control characters` |
| Contains an unpaired UTF-16 surrogate (valid pairs such as emoji are allowed) | `Topic filter contains invalid UTF-16 surrogate characters` |
| `#` is not the last level or not an entire level (e.g. `a/#/b`, `a#`) | `Invalid topic filter: '#' must occupy the last level only (e.g. sensors/#)` |
| `+` is not an entire level (e.g. `a+`, `a/b+`) | `Invalid topic filter: '+' must occupy an entire level (e.g. sensors/+/temp)` |
| Malformed shared subscription (missing group name / missing inner filter, e.g. `$share//a`, `$share/grp/`, `$share/grp`) | `Invalid topic filter: shared subscription must be in the form $share/{group}/{filter}` |
| Shared subscription group name contains `+` or `#` (e.g. `$share/gr+oup/a`) | `Invalid topic filter: share name cannot contain wildcards ('+' or '#')` |
| UTF-8 length over 65535 bytes | `Topic filter exceeds 65535 bytes` |

- Shared subscription filters `$share/{group}/{filter}` (e.g. `$share/grp/sensors/+/temp`) are supported: the part after `$share/{group}/` is still validated by the wildcard rules above; incoming messages are matched against the actual topic and the filter with the shared prefix stripped, and the subscription count accumulates accordingly (`$` system topic protection applies to the actual filter as well);
- Subscription succeeded: the log records `Subscribed: <filter> (QoS <n>)` and a row is added to the subscription list on the left (columns: `Topic Filter` / `QoS` / `Messages`);
- Re-subscribing the same filter: re-subscribes with the new QoS, logs `Updated subscription: <filter> (QoS <old> -> <new>)`, and updates that row in place;
- Broker rejects the subscription (e.g. not authorized, wildcards unsupported): the log records `Subscribe failed: <reason> (<filter>)`;
- If the connection is disconnected or replaced when the SUBACK arrives, the subscription is discarded with `Subscribe failed: not connected (<filter>)` and never written back into the subscription table already cleared by the disconnect flow;
- For every `RX` message, all subscription filters of the connection are matched using the MQTT wildcard rules and the matching rows increment their `Messages` count (a topic matching several filters counts for each);
- Right-click the subscription list for **Unsubscribe** (cancel the selection, logged as `Unsubscribed: <filter>`), **Clear Subscriptions** (cancel all one by one) and **Copy Topic** (copy the selected filter);
- A manual disconnect or connection loss clears the local subscription list (unless Clean Start is off, broker-side subscriptions are released with the connection and old session subscriptions are not reused on reconnect; with auto-reconnect enabled the plugin re-subscribes; with Clean Start off and a broker that keeps the session, broker-side subscriptions may still exist).

### 5. Publishing

- First row of the bottom publish area: **Topic** (editable dropdown remembering the last 10 published topics of the session), **QoS** (`QoS 0` / `QoS 1` / `QoS 2`), the **Retain** checkbox, and the **Text / Hex** radio (default `Text`);
- Second row: a multi-line **Payload** box and the green **Publish** button on the right (flush with the bottom-right of the publish area), with the hint `Payload (UTF-8 text) or hex bytes` above the box; the box is about 4–5 lines high by default and can be resized by dragging the splitter above it;
- The publish topic is validated locally before publishing; invalid input is not sent:

| Case | Message |
|---|---|
| Empty topic | `Publish topic cannot be empty` |
| Contains `\0` | `Publish topic cannot contain null characters` |
| Contains control characters (`U+0001`–`U+001F`, `U+007F`–`U+009F`) | `Publish topic cannot contain control characters` |
| Contains an unpaired UTF-16 surrogate (valid pairs such as emoji are allowed) | `Publish topic contains invalid UTF-16 surrogate characters` |
| Contains `+` or `#` | `Publish topic cannot contain wildcards ('+' or '#')` |
| UTF-8 length over 65535 bytes | `Publish topic exceeds 65535 bytes` |

- **Text** mode: the payload is sent as-is in **UTF-8** (empty is allowed and yields a 0-byte payload);
- **Hex** mode: enter hex bytes; spaces, tabs, line breaks, commas, `-`, `:` and a `0x` prefix at the start or after a separator (e.g. `0x0A,0x0B`) are ignored automatically; empty input yields a 0-byte payload; a bare `0x` with no hex digits reports `Invalid Hex input: '0x' prefix must be followed by hex digits`, an odd number of characters after removing separators reports `Hex Length Error: odd character count (N)`, and a non-hex character reports `Invalid Hex Character 'x' At Position N` (positions start at 1);
- Publish succeeded: the log records `Published: <topic> (QoS <n>, retain true|false, <N> bytes)` and a `TX` row (`Dir=TX`) is appended to the message list, after which echoes or peer responses are received by the normal subscription rules (if the topic is subscribed, the `RX` echo also appears in the list and counts towards the subscription);
- Publish failed (broker rejected or connection already closed): the log shows `Publish failed: <reason>` and no fake `TX` row is left behind;
- Business topics (e.g. `sensors/temp`) are recommended; `$SYS/...` system topics are treated as ordinary topics without special filtering.

### 6. Message List and Details

The upper-right area is the message list (Details view, full-row selection) with these columns:

| Column | Description |
|---|---|
| `Time` | Time of reception or sending (`HH:mm:ss.fff`) |
| `Dir` | `RX` (received) / `TX` (published successfully from this client) |
| `Topic` | Message topic |
| `QoS` | Message QoS (0 / 1 / 2) |
| `Retain` | `true` / `false` |
| `Size` | Payload byte count |
| `Payload` | Single-line preview: first 80 bytes decoded as UTF-8; line breaks / tabs shown as `.`, other control characters as `\xNN`; `...` appended when longer than 80 bytes; empty payload shown as `(empty)` |

- The message list is appended in batches by a 100 ms timer (at most 1,000 rows per tick), so high-frequency messages never touch the UI directly from the MQTTnet callback thread;
- The pending receive queue is limited to **10,000 messages**: when the timer cannot keep up, incoming messages beyond the limit are dropped and counted into the `Buffer full` overflow warning (shared with the list-overflow throttled log, at most one per second);
- The list keeps at most **5,000 rows**; beyond that the oldest rows are discarded and a `Buffer full: oldest messages discarded (N)` warning is logged (throttled: at most one per second);
- The **Pause** checkbox: when checked, appending to the list is paused and messages arriving meanwhile are dropped (not backfilled); when unchecked, if messages were dropped, a `Paused: N message(s) discarded` warning is logged;
- The **Clear** button: clears the message list, the current selection and the pending message queue not yet flushed by the timer (old messages will not reappear afterwards), and returns the details area to the unselected state (subscriptions and logs are unaffected);
- With a row selected, the **Text / Hex / JSON** radio buttons under the **Message** tab switch the view (the selected message is kept and the view refreshes immediately):
  - **Text**: decoded as UTF-8; invalid UTF-8 bytes are shown as replacement characters with `(invalid UTF-8 bytes were replaced)` appended at the end;
  - **Hex**: bytes shown as space-separated uppercase hex (e.g. `7B 22 61 22 3A 31 7D`);
  - **JSON**: parsed with `System.Text.Json` and formatted with two-space indentation and unescaped Chinese; on parse failure it shows `Not valid JSON: <reason>` followed by the original text on the next line;
  - With no message selected, the details area shows the grey hint `Select a message to view its payload`;
  - The details view handles at most 256 KB at a time; larger payloads are truncated with `... (truncated, N bytes total)` appended (empty payload shows `(empty)`).

### 7. Auto-Reconnect

After ticking `Auto reconnect` in **MQTT Settings**:

- After a connection is established, an **unintentional disconnect** (broker restart, network outage, keepalive timeout, etc.) logs `Connection Lost: <reason>` and enters the `Reconnecting` state;
- While reconnecting, the red button at the top becomes **Stop**; clicking it ends the retries and returns to disconnected (logged as `Reconnect Stopped`);
- A reconnect is attempted every **5 seconds**, logging `Reconnecting... (attempt N)` on each attempt; on failure `Reconnect failed: <reason>` is logged and the next wait begins;
- On an unrecoverable error (bad username or password, not authorized, banned, Client ID not accepted by the broker, unsupported authentication method / protocol version, protocol error, malformed packet) retries stop: `Reconnect failed: <reason>` and `Reconnect stopped: <reason>` are logged, the state returns to disconnected and the subscription list is cleared;
- The 10-second connection timeout covers TCP / TLS / WebSocket connection setup and waiting for CONNACK; on timeout `Connect failed: timed out` (or `Reconnect failed: timed out` while reconnecting) is logged and the next retry follows;
- Reconnect succeeded: `Reconnected` is logged, the topic filters recorded before the disconnect are re-subscribed one by one, and when all are done `Re-subscribed N topic filter(s)` is logged; a single failing filter logs `Re-subscribe failed: ...` without affecting the others; if the connection drops again during re-subscription the current round stops immediately instead of subscribing on a dead connection;
- Disconnect log `Connection Lost: NormalDisconnection (broker closed the connection; check for a duplicate Client ID, broker restart or keepalive timeout)`: under MQTT 3.1.1, a broker kick, broker restart and same-Client-ID takeover all look like `NormalDisconnection`; check for a duplicate Client ID first;
- New messages arriving during reconnection are not buffered (whether offline messages are kept depends on the broker session setting and Clean Start);
- With auto-reconnect unchecked, a disconnect only logs `Connection Lost: <reason>` and returns to disconnected, waiting for a manual Connect;
- If the connection drops during the handshake phase (CONNACK succeeded but `Connected` has not been reported yet), `Connect failed: connection closed by broker (...)` is logged and the state stays disconnected, with no false connected state;
- Persistent session: MQTT 3.1.1 keeps broker-side sessions with Clean Session = false; under MQTT 5.0, unchecking Clean start makes the plugin set Session Expiry Interval to never expire (`4294967295`), otherwise the MQTT 5.0 default of 0 applies and the session expires as soon as the connection closes (some brokers limit or rewrite this value; the broker's actual behaviour prevails).

### 8. Log Coloring

Logs in the **Log** tab are coloured by level:

| Colour | Content |
|---|---|
| Black | System states and operation results (`Connected`, `Connection Closed`, `Connection Canceled`, `Reconnect Stopped`, `Reconnecting... (attempt N)`, `Reconnected`, `Re-subscribed N topic filter(s)`, `Subscribed: ...`, `Updated subscription: ...`, `Unsubscribed: ...`, `Published: ...`) |
| Orange (DarkOrange) | Warnings (`Warning: TLS certificate validation is disabled for this session`, `Paused: N message(s) discarded`, `Buffer full: oldest messages discarded (N)`) |
| Red | Errors (Host / port / topic / Hex validation failures, `Connect failed: ...`, `Authentication failed: bad username or password`, `Connection Lost: ...`, `Reconnect failed: ...`, `Reconnect stopped: ...`, `Subscribe failed: ...`, `Re-subscribe failed: ...`, `Unsubscribe failed: ...`, `Publish failed: ...`) |

The log font and size match TCP Client (Microsoft YaHei UI 10.5 pt); text can be selected and copied; once over 500,000 characters it is trimmed from the head automatically.

---

## 3. Application Scenarios

### Scenario 1: Industrial IoT Device-to-Cloud Integration

When a DTU, edge gateway or acquisition module connects to a cloud platform over MQTT, use this plugin to simulate either the platform side or the device side:

- Connect to the same broker with the device's Client ID, username and password to confirm the authentication parameters are provisioned;
- Subscribe to the device's reporting topics (e.g. `devices/001/telemetry` or `sensors/+/temp`) and observe the reporting rate, QoS and Retain flag;
- Publish control commands to the downstream topic the device subscribes to and verify the device responds and acknowledges correctly.

### Scenario 2: Acceptance of MQTT Platforms / Self-Hosted Brokers

For self-hosted Mosquitto, EMQX, HiveMQ or IoT platform endpoints:

- Subscribe to `#` to browse which topics are active on the broker;
- Use single-level wildcards such as `sensors/+/temp` to subscribe only to the layer you care about;
- Connect over each of TCP, TLS, WebSocket and WebSocket + TLS to confirm the endpoints and ports opened by the platform;
- Check payload bytes, field formats and UTF-8 correctness with the Text / Hex / JSON views.

### Scenario 3: Troubleshooting TLS / Self-Signed Certificates and WebSocket Endpoints

- When a cloud platform or on-site broker only exposes `8883` (TLS) or `8083 / 8084` (WebSocket / WSS), switch Transport and port to verify, without falling back to WebSocket Client and hand-crafting MQTT frames;
- If a TLS connection reports `TLS handshake failed`, temporarily tick `Skip TLS certificate validation` to confirm whether certificate validation is the cause (for diagnosis only, not recommended long term, current session only).

### Scenario 4: Verifying Reconnect and Subscription Recovery

- With auto-reconnect enabled, stop the broker or pull the network cable and observe the full sequence `Connection Lost` → `Reconnecting... (attempt N)` → `Reconnected` → `Re-subscribed N topic filter(s)`;
- Verify that publishing / subscribing still works after reconnecting, and evaluate the device's reconnect behaviour on weak networks.

### Scenario 5: Teaching and Protocol Learning

- Observe the matching results of `+` and `#` wildcards directly (the `Messages` count in the subscription list);
- Compare the logs and timing of QoS 0 / 1 / 2 publishing, and how retained messages are delivered on re-subscription;
- Observe the authentication results and reason-code logs when connecting with MQTT 3.1.1 versus 5.0.

---

## 4. Quick Start

### Step 1: Open the Plugin

In the plugin tree on the left of the Liangyou Industrial Control Assistant main window, find the **MQTT Client** node and create a function instance (several instances may be created, e.g. `MQTT Client_1`, `MQTT Client_2`).

### Step 2: Fill in the Connection Address

Enter the broker address in the **Host** box at the top (e.g. `127.0.0.1`, `broker.emqx.io` or the platform endpoint domain), confirm the **Port** (default `1883`), and tick **TLS** when TLS is needed (the port switches to `8883` automatically).

> Public brokers are for connectivity testing only — do not send sensitive data; for real debugging use an on-site broker or a self-hosted Mosquitto / EMQX.

### Step 3: Open the Settings as Needed

When you need username/password, a custom Client ID, WebSocket transport, MQTT 5.0, auto-reconnect or skipping TLS validation, click the **gear icon** next to Host / Port to open **MQTT Settings**:

| Scenario | Setting |
|---|---|
| Broker requires authentication | Fill in `Username` / `Password` |
| Client ID must be fixed (e.g. the platform binds devices by Client ID) | Change `Client ID` |
| Only WebSocket access is available (ws / wss) | Choose `WebSocket` or `WebSocket + TLS` in `Transport` and fill in `WebSocket path` |
| The platform requires MQTT 5.0 | Choose `5.0` in `Protocol version` |
| Auto-reconnect for weak networks | Tick `Auto reconnect` |
| Devices with self-signed certificates | Tick `Skip TLS certificate validation` (TLS transports only) |

### Step 4: Connect, Subscribe and Publish

1. Click the green **Connect**; after `Connected` appears in the log, `Subscribe` / `Publish` become available;
2. Enter a topic filter on the left (e.g. `sensors/#`), choose a QoS and click **Subscribe**; `Subscribed: sensors/# (QoS 0)` appears in the log and a row is added to the subscription list;
3. Enter a publish topic in **Topic** at the bottom (e.g. `sensors/room1/temp`), choose QoS and Retain, enter the payload (`Text` or `Hex`) and click **Publish**; `Published: ...` appears in the log and a `TX` row appears in the message list (an `RX` echo also appears if the topic is subscribed);
4. Click any row in the message list and switch **Text / Hex / JSON** under the **Message** tab below to view the full payload.

Typical log after a successful connection:

```
2026-12-31 10:22:05.120 Connected
2026-12-31 10:22:12.480 Subscribed: sensors/# (QoS 0)
2026-12-31 10:22:20.015 Published: sensors/room1/temp (QoS 0, retain false, 4 bytes)
```

### Step 5: Disconnect and Close

Click the red **Disconnect** for a normal disconnect (logged as `Connection Closed`); while waiting to reconnect, click **Stop** to end the retries. Closing the tab, deleting the function node or exiting the program closes the current connection and releases resources.

---

## 5. Feature Details

### Interface Layout

```
┌──────────────────────────────────────────────────────────────────────────┐
│ Host [127.0.0.1        ] Port [1883] [ ] TLS  [⚙] [ Connect ]            │
├──────────────────────┬───────────────────────────────────────────────────┤
│ Topic filter         │  [ ] Pause  [Clear]                               │
│ [sensors/+/temp    ] │  Time      Dir Topic        QoS Retain Size Payload│
│ [QoS 0 ▼] [Subscribe]│  10:22:20  TX  sensors/…/temp 0   false  4  23.5  │
│ ┌──────────────────┐ │  10:22:20  RX  sensors/…/temp 0   false  4  23.5  │
│ │ Topic Filter  QoS│ │  …                                                │
│ │ sensors/#      0 │ ├───────────────────────────────────────────────────┤
│ │ sensors/+/temp 0 │ │ ┌ Message ┬ Log ────────────────────────────────┐ │
│ │                  │ │ │ (•) Text ( ) Hex ( ) JSON                     │ │
│ └──────────────────┘ │ │ ┌───────────────────────────────────────────┐ │ │
│                      │ │ │ 23.5 / 7B 32 33 2E 35 / JSON formatted result │ │ │
│                      │ │ └───────────────────────────────────────────┘ │ │
│                      │ │ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ │ │
│                      │ │ Topic [sensors/room1/temp ▼] [QoS 0 ▼] [ ] Retain │ │
│                      │ │ (•) Text ( ) Hex    Payload (UTF-8 text) or hex bytes │ │
│                      │ │ [ 23.5                       ] [ Publish ]     │ │
│                      │ └───────────────────────────────────────────────┘ │
└──────────────────────┴───────────────────────────────────────────────────┘
```

- Top action bar (55 high): `Host`, `Port`, the `TLS` checkbox, the settings gear, and `Connect` / `Disconnect` (switching in place: `Cancel` while connecting, `Stop` while reconnecting);
- Main area split left/right: the subscription area on the left is fixed at about 260 px; the right side is split top/bottom (message list above, `Message` / `Log` tabs and the publish area below); there is a splitter between the message list and the lower half, and another between `Message / Log` and the publish area, both draggable to adjust heights (publish area 170 px by default, minimum 120 px; tab area minimum 90 px; extra height on window resize goes to the tab area).

### Subscription Area

- The `Topic filter` box shows the placeholder `Topic filter, e.g. sensors/+/temp`; the `QoS` dropdown offers `QoS 0` / `QoS 1` / `QoS 2`, default `QoS 0`;
- `Subscribe` is disabled while disconnected;
- Subscription list columns: `Topic Filter` (the filter as entered), `QoS` (current subscription QoS), `Messages` (number of `RX` messages matching the filter since the connection was established);
- Right-click menu:
  - `Unsubscribe`: cancel the selected filter (requires a connection and a selected row);
  - `Clear Subscriptions`: cancel all current subscriptions one by one (requires a connection and at least one subscription);
  - `Copy Topic`: copy the selected filter to the clipboard (independent of connection state).

### Message List

- Appending is timer-driven so the UI stays responsive under high-frequency traffic; clicking a column does not pause receiving;
- `TX` rows come from successful local publishes (time taken at publish success); `RX` rows come from broker deliveries;
- The payload preview is **single-line**, at most 80 bytes; for binary or non-UTF-8 data select the row and use the `Hex` view for the full bytes;
- `Pause` means "discard", not "buffer": messages received and publish confirmations during the pause are not listed, and on resuming only the discarded count is reported.

### Details and Log Area

- `Message` tab: `Text` / `Hex` / `JSON` radio buttons, `Text` selected by default; the details box is a read-only monospaced `UIRichTextBox` that supports selection and copy; large payloads (> 256 KB) show only the first 256 KB with `... (truncated, N bytes total)`;
- `Log` tab: records connect / disconnect / subscribe / unsubscribe / publish / reconnect / errors, coloured by level; separate from the message list so connection events never mix into it;
- The log can be selected and copied, or fully selected and deleted with `Delete` (new logs keep appending afterwards).

### Publish Area

- The `Topic` dropdown accepts any typed topic and also offers the last 10 published topics (per-session memory, ordered by recent use);
- `Text` mode sends as UTF-8; `Hex` mode sends the cleaned bytes; switching modes does not convert the payload text already entered;
- Empty payloads are allowed (`0 bytes`) and can be used to trigger empty-message notifications on the subscriber side;
- `Publish` is disabled while disconnected;
- Adjustable height: drag the splitter between the `Message / Log` tabs and the publish area up or down to resize the payload box, which scales with the publish area (anchored on all four sides); dragging the outer "message list / lower half" splitter keeps the publish area height unchanged and lets the tab area absorb the change.

---

## 6. Advanced Usage and Tips

1. **Confirm the port with Network Scanner first**: when a connection fails, check whether the broker's 1883 / 8883 / 8083 / 8084 are open before blaming the credentials.
2. **Two instances against each other**: open two MQTT Client instances (with different Client IDs), subscribe with A and publish with B to verify topics and payload formats; on the same broker, two instances sharing a Client ID cause a session takeover — the earlier connection is kicked off (`Connection Lost`), so give each instance its own Client ID.
3. **Take stock of a broker with `#`**: subscribe to `#` and publish a test message to see whether it echoes back and how the broker downgrades QoS (e.g. when the broker only grants `QoS 0`, the log shows `Subscribed: ... (QoS 0)` or reports a rejection).
4. **Tell "sent" apart from "received"**: `Published:` only means the broker confirmed the publish; whether a subscriber got it has to be seen from the `RX` row or the peer's log. Under QoS 1 / 2 a broker rejection appears directly as `Publish failed:`.
5. **Use Hex for binary frames**: choose `Hex` to publish private protocol payloads, and check received messages byte by byte in the `Hex` view; invalid characters and odd lengths are reported with positions.
6. **Use the JSON view for JSON payloads**: platform JSON messages are often single-line and hard to read; selecting one and switching to `JSON` expands it with two-space indentation; parse failures state the reason and keep the original text, helping locate truncation or escaping issues.
7. **Check truncation notes on large messages**: the `N` in `... (truncated, N bytes total)` is the real total byte count, meaning the payload was sent / received in full and only the details view was truncated.
8. **Troubleshoot TLS**: when a TLS connection reports `TLS handshake failed: ...`, suspect the certificate chain, hostname mismatch or a broker without an open TLS port; if temporarily ticking `Skip TLS certificate validation` connects, certificate validation is the cause.
9. **Troubleshoot the WebSocket endpoint**: if `WebSocket` / `WebSocket + TLS` reports `WebSocket handshake failed: ...`, first check the path (e.g. `/mqtt`, `/ws`) against the broker's WebSocket listener port.
10. **Weak-network stability testing**: with auto-reconnect enabled, stop and restart the broker and watch the reconnect and re-subscribe logs; during reconnection, `N` in `Reconnecting... (attempt N)` is the retry index after this disconnect.
11. **Diagnose identity issues from the log**: `Authentication failed: bad username or password` means wrong credentials; `Not authorized by broker` means insufficient permissions; `Client ID not accepted by broker: <id>` means the broker rejects that Client ID format — pick another one; `Connection Lost: NormalDisconnection (broker closed the connection; ...)` usually means the same Client ID logged in elsewhere (session takeover), a broker restart or a KeepAlive timeout.
12. **Compare versions side by side**: open a `3.1.1` and a `5.0` instance against the same broker and compare connection results, reason codes and send/receive behaviour on the same topic.
13. **Adjust the payload box height**: when the payload spans multiple lines, drag the splitter between the `Message / Log` tabs and the publish area upwards to enlarge the payload box (the publish area has a 120 px minimum and never disappears); if the whole lower half is too small or too large, drag the splitter below the message list instead.

---

## 7. Technical Principles (for Engineers)

### Communication Model

This plugin is built on **MQTTnet 5.2.0.1603** (MIT licence, no extra dependencies, built-in `net10.0` target) for the MQTT protocol stack and TCP / TLS / WebSocket / WSS transports; `Helpers/MqttClientService` gathers connection, subscription, publishing, auto-reconnect and error mapping into one wrapper layer, and the view never references MQTTnet types directly:

```
FrmMqttClient (state machine / subscription area / message list / details / publish / log)
   │  Connect / Disconnect / Subscribe / Unsubscribe / Publish / events
   ▼
MqttClientService (wraps IMqttClient)
   │  ├─ MqttClientFactory.CreateMqttClient()
   │  ├─ MqttClientOptionsBuilder: TCP / TLS / WebSocket / WebSocket+TLS, protocol version, credentials, KeepAlive, CleanStart (MQTT 5.0 adds Session Expiry Interval = never expire when CleanStart is off)
   │  ├─ events ApplicationMessageReceivedAsync / DisconnectedAsync (MQTTnet background threads)
   │  └─ auto-reconnect loop (5 s interval, re-subscribe)
   ▼
Events: Log / StateChanged / MessageReceived
   ▼
Log channel SmartBoundedChannel<DataLog> → LogChannelPump (60 ms merge) → UIRichTextBoxLogWriter(500,000 chars)
Message queue ConcurrentQueue<MqttMessage> → 100 ms timer batch-appends to ListView (≤1000 rows per tick)
```

### Key Design Points

- **Protocol and transport mapping**: `MqttConnectionSettings` (`Host` / `Port` / `Transport` / `WebSocketPath` / `ProtocolVersion` etc.) is mapped to MQTTnet connection options in the service's `BuildOptions` — `TCP` uses `WithTcpServer(host, port)`; `WebSocket` / `WebSocket + TLS` use `WithWebSocketServer(o => o.WithUri(ws(s)://host:port/path).WithSubProtocols(["mqtt"]))`; `TLS` / `WebSocket + TLS` add `WithTlsOptions(UseTls + optional skip certificate validation)`; the protocol version maps to `MqttProtocolVersion.V311` (3.1.1) or `V500` (5.0).
- **Connection and cancellation**: connecting uses a 10-second timeout (`WithTimeout`) and an independent `CancellationTokenSource`; clicking `Cancel` while connecting cancels the token, disposes the current client, returns to `Disconnected` and logs `Connection Canceled`; the pending connect task cleans up afterwards without duplicate logs. The service protects state transitions with a lock (`Disconnected → Connecting → Connected / Disconnected`) and notifies state changes by event; the view reads the service's `State` on the UI thread as the source of truth, so out-of-order events cannot drag the UI back to an old state.
- **Auto-reconnect**: the `DisconnectedAsync` callback triggers the reconnect flow only for "current client + connected + not a manual disconnect"; with auto-reconnect enabled the state becomes `Reconnecting` and the reconnect loop starts, re-running `ConnectAsync` with the same `MqttConnectionSettings` every 5 seconds, then re-subscribing the filters in `_subscriptions` and logging `Re-subscribed N topic filter(s)`; a manual disconnect (`DisconnectAsync`) sets `_manualDisconnect` and cancels the reconnect token.
- **Subscription table and wildcard matching**: the service layer keeps the current subscription filter list (`TopicFilter + QoS`), which the view's `Messages` counts and `Clear Subscriptions` are based on; `MqttTopicFilter` implements `+` (single level) and `#` (multi level, matching zero levels) rules, following the MQTT spec — system topics starting with `$` are not matched by a leading wildcard (`#`, `+`).
- **Result-code and exception mapping**: connect result codes are translated by `DescribeConnectFailure` (authentication failure, not authorized, Client ID rejected, unsupported protocol version, etc., preserving the original enum name and broker reason string); exceptions are unwrapped along the `InnerException` chain to the root cause, `SocketException` is classified as connection refused / DNS resolution failure / network unreachable / host unreachable / timeout / connection reset, `AuthenticationException` → `TLS handshake failed`, `TimeoutException` / `MqttCommunicationTimedOutException` → `timed out`, `WebSocketException` → `WebSocket handshake failed`; subscribe, unsubscribe and publish result codes are translated into readable reasons as well.
- **Threading model**: MQTTnet's message-receive and disconnect callbacks run on its background threads, and service events are raised there too; the view switches back to the UI thread via `PostToUi` (checks `CanTouchControls()` first, then `InvokeRequired`, catching `InvalidOperationException`); received messages are only enqueued and a timer appends them to the `ListView` in batches on the UI thread, avoiding a cross-thread refresh per message.
- **Log and message separation**: connection, subscription, publish and reconnect events go to the `Log` tab (through a `Smart.Channel` bounded channel merged by `LogChannelPump`); sent and received messages go to the message list (`Time / Dir / Topic / QoS / Retain / Size / Payload` preview). This keeps high-rate log refreshes from slowing message appends, and keeps system events from flooding the message list.
- **Payload formatting (`Helpers/MqttPayloadFormatter`)**: the preview takes the first 80 bytes, decodes them as UTF-8 and escapes control characters as `\xNN`; `FormatText` decodes strictly as UTF-8 and replaces invalid bytes with a suffix note; `FormatHex` outputs space-separated uppercase bytes; `FormatJson` uses `JsonDocument` + `Utf8JsonWriter` (`Indented = true`, `UnsafeRelaxedJsonEscaping`) for two-space indentation without escaping Chinese; `TryParseHex` strips whitespace, `,`, `-`, `:` and then only a `0x` prefix at the start or after a separator (a bare `0x` reports an error), then validates parity and the character set.
- **Resource release**: the idempotent `ReleaseResources()` is called from both `FormClosing` and `Disposed`: unsubscribes service events, calls `_service.Dispose()` (cancels connect / reconnect tokens, releases the client), stops and disposes the message timer, cancels the log token and waits for the consumer task to exit before disposing the `CancellationTokenSource`; once the form is disposed, `PostToUi` and log enqueueing are silently ignored and never throw `ObjectDisposedException`.
- **Settings not persisted**: all connection settings live only in the `FrmMqttClient` fields, passed into the settings dialog at construction and written back on confirm; the password is never logged.

### Data Flow

```
[Host/Port/TLS + Settings] ──BuildOptions──> IMqttClient.ConnectAsync ──> Broker
[Topic filter + QoS] ──ValidateFilter──> SubscribeAsync ──> Broker ──> Subscribed/Updated subscription
[Topic + QoS + Retain + Payload(Text/Hex)] ──ValidateTopic / TryParseHex──> PublishAsync ──> Broker
Broker ──ApplicationMessageReceivedAsync──> MqttMessage ──> message queue ──> ListView(Preview)
                                                         └─> subscription count (MqttTopicFilter.Matches)
Selected message + Text/Hex/JSON ──MqttPayloadFormatter──> details area
```

---

## 8. FAQ

**Q1: What failure reasons can a connection show?**

| Log | Meaning |
|---|---|
| `Connect failed: connection refused (host:port)` | Port not listening, firewall block or wrong address |
| `Connect failed: DNS resolution failed for <host>` | Domain resolution failed (check spelling, network and DNS) |
| `Connect failed: TLS handshake failed: ...` | TLS handshake failure (broker has no TLS port, expired certificate, untrusted self-signed certificate, hostname mismatch) |
| `Connect failed: timed out` | Connection not completed within 10 seconds (network unreachable or broker not responding) |
| `Connect failed: WebSocket handshake failed: ...` | WebSocket handshake failure (wrong path, port is not a WebSocket endpoint, server not configured for MQTT over WebSocket) |
| `Authentication failed: bad username or password` | Wrong credentials (check Username / Password in `MQTT Settings`) |
| `Not authorized by broker` | Broker refuses this client (ACL / permissions) |
| `Client ID not accepted by broker: <id>` | Broker does not accept this Client ID (format or length not allowed); change `Client ID` and retry |
| `Connection Lost: NormalDisconnection (broker closed the connection; check for a duplicate Client ID, broker restart or keepalive timeout)` | Broker closed the connection: usually another connection with the same Client ID logged in (session takeover, the earlier connection is kicked), a broker restart or a KeepAlive timeout |
| `Connect failed: unsupported protocol version (UnsupportedProtocolVersion)` | Broker does not support the selected protocol version; switch between 3.1.1 / 5.0 |

**Q2: Why is the port still 1883 after ticking TLS?**
The port switches automatically only while it is still the old transport's default (TCP `1883` ↔ TLS `8883`, WebSocket `8083` ↔ WebSocket + TLS `8084`). If the port was changed manually, the plugin does not overwrite the custom port; check that it matches the TLS endpoint.

**Q3: Why is there only one TLS checkbox in the top bar when WebSocket was chosen in the settings?**
The top-bar `TLS` checkbox only switches "plaintext / TLS"; the full transport (TCP / TLS / WebSocket / WebSocket + TLS) is chosen in the `Transport` dropdown under **MQTT Settings**; with the WebSocket transport selected, ticking the top-bar `TLS` means `WebSocket + TLS`.

**Q4: Why does a successful subscription receive no messages?**
First confirm that the published topic actually matches the filter: `sensors/#` matches `sensors/room1/temp`, whereas `sensors/+` only matches `sensors/room1` and not deeper levels; then confirm someone is actually publishing on that topic (temporarily subscribe to `#` to see). Also, `$SYS/...` system topics are not matched by a leading `#` or `+`; subscribe to `$SYS/#` explicitly.

**Q5: `Published:` appeared in the log, but no `RX` in the message list?**
`Published:` means the broker confirmed the publish; whether it echoes back depends on whether the publish topic is subscribed and whether the broker delivers messages back to the same connection. If a matching topic is subscribed, the `RX` row appears with the echo.

**Q6: Why are messages received during `Pause` not backfilled when unchecking it?**
`Pause` means "discard, not buffer": messages arriving during the pause are never replayed; on resuming, if any were discarded, a `Paused: N message(s) discarded` warning is logged. Disable `Pause` when you need a complete record.

**Q7: How many messages are shown at most? Does discarding affect receiving?**
The list keeps up to 5,000 rows; beyond that the oldest rows are discarded with a `Buffer full: oldest messages discarded (N)` warning (at most once per second), while new messages keep being received and appended — the discarded oldest records simply cannot be scrolled back to.

**Q8: Why does the payload details show `... (truncated, N bytes total)` or `(invalid UTF-8 bytes were replaced)`?**
The former means the payload exceeds 256 KB and the details view shows only the first 256 KB, with `N` the real total byte count; the latter means the Text view met invalid bytes while decoding as UTF-8, which were replaced with replacement characters and noted at the end. For binary data switch to the `Hex` view for the full bytes.

**Q9: What to do when Hex mode reports `Hex Length Error` or `Invalid Hex Character`?**
After removing separators such as spaces, the number of hex characters must be even (2 characters per byte), otherwise `Hex Length Error: odd character count (N)` appears; characters outside `0-9`, `a-f`, `A-F` give `Invalid Hex Character 'x' At Position N` (positions start at 1). Spaces, commas, `-`, `:`, line breaks and a `0x` prefix at the start or after a separator (e.g. `0x0A`) are ignored automatically — no manual cleanup needed; a bare `0x` with no digits reports `Invalid Hex input: '0x' prefix must be followed by hex digits`.

**Q10: Why is there no auto-reconnect after a disconnect?**
Auto-reconnect is off by default and has to be enabled by ticking `Auto reconnect` in **MQTT Settings**. Once enabled, disconnects are retried every 5 seconds and the previous filters are re-subscribed after success; clicking `Stop` or `Disconnect` stops reconnecting. When disabled, a disconnect only logs `Connection Lost: ...` and resets the state, waiting for a manual Connect.

**Q11: Why does the subscription list come back after a successful reconnect?**
With auto-reconnect enabled and a successful reconnect, the plugin re-subscribes the filters recorded before the disconnect (logged as `Re-subscribed N topic filter(s)`); when auto-reconnect is off or the disconnect was manual, the broker session ends with the connection and the subscription list is cleared, so you need to subscribe again.

**Q12: Are the settings saved? Is the password written to the log?**
No. Client ID, username, password, transport, path, protocol version, KeepAlive, Clean Start, auto-reconnect and skip TLS validation are kept only in the memory of the current instance and must be re-entered after closing the instance or restarting the program; the password box is masked and never written to any log.

**Q13: Which MQTT 5.0 capabilities are supported?**
Connecting with MQTT 5.0 is supported (the CONNECT protocol version, result codes and reason strings follow 5.0 semantics), and shared subscription filters `$share/{group}/{filter}` can be entered directly as a subscription filter with local counting by the actual filter; however, there is no dedicated UI for advanced properties such as User Properties, Topic Alias, Subscription Identifiers, Will messages, shared subscription management, or independent Session Expiry Interval configuration (set to never expire automatically when Clean start is off); those capabilities are outside this version's scope.

**Q14: Should `Clean start` be ticked?**
It is ticked by default, i.e. every connection creates a brand-new session and does not keep subscriptions or session state while offline — suitable for general debugging. When the broker needs to keep the session (e.g. buffering QoS 1 / 2 messages during a disconnect), untick it and make sure the broker supports session retention and the Client ID is set properly (only the same Client ID resumes the same session); when unticked, MQTT 5.0 connections automatically set Session Expiry Interval = `4294967295` (never expire) and MQTT 3.1.1 connections send Clean Session = false. Note that some brokers limit or rewrite the session expiry interval; whether the session is actually kept depends on the broker's configuration and behaviour.

**Q15: Why must the WebSocket path be `/mqtt`?**
The path is determined by the broker's WebSocket listener: EMQX and others default to `/mqtt`, while some platforms or gateways use `/ws`, `/mqtt/ws` and so on. The plugin defaults to `/mqtt` and lets you change it in the settings; it must match the broker configuration and start with `/`, otherwise `WebSocket handshake failed` is reported.

**Q16: Can one instance connect to several brokers at once?**
No. One function instance corresponds to one broker connection; to connect to several brokers, or several client identities on the same broker, create several `MQTT Client` instances in the plugin tree — they are fully independent.

---

## 9. Collaboration with Other Plugins

| Plugin | How to combine |
|---|---|
| Network Scanner | Confirm that the broker's 1883 / 8883 / 8083 / 8084 ports are open before connecting with MQTT Client, so network issues are not mistaken for protocol or credential issues |
| WebSocket Client | Cross-check the broker's WebSocket handshake behaviour (subprotocol `mqtt`, upgrade response headers) against the `WebSocket` transport of MQTT Client |
| TcpClient | Compare raw TCP connections with the MQTT CONNECT packet exchange to diagnose gateway / proxy / firewall effects on long connections |
| Serial Monitor | Serial-to-MQTT gateway integration: Serial exchanges device messages on one end, MQTT subscribes / publishes platform messages on the other, verifying the gateway's forwarding logic in both directions |
| Super Toolbox | Hex / Base64 / JSON payloads reported by devices can be inspected in the Hex / JSON views of MQTT Client and further converted with the toolbox (e.g. Base64 → Hex, timestamp conversion) |
| Modbus Master | When a gateway offers both Modbus and MQTT interfaces, read registers with Modbus Master and observe platform-side data with MQTT Client for cross-checking |

---

## 10. Target Audience

- **IoT / embedded engineers**: MQTT upstream / downstream integration between devices and cloud platforms, topic design verification;
- **Industrial control engineers**: on-site troubleshooting when gateways, DTUs and PLC acquisition modules connect to an MQTT broker;
- **Platform / backend developers**: verifying MQTT endpoint authentication, subscription delivery, QoS and Retain behaviour;
- **Testers and field operations**: quickly confirming ports, transport endpoints, account permissions and certificate validation;
- **Technology learners**: observing MQTT topic wildcards, QoS, Retain and reconnect / re-subscribe behaviour in an intuitive way.

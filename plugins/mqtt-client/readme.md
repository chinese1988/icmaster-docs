# MQTT Client（MQTT 客户端）

[English](./readme.en.md)

> MQTT 客户端调试助手 —— 面向工业物联网、设备上云与数据采集场景的 MQTT 协议调试工具。
> 支持 MQTT 3.1.1 / 5.0、TCP / TLS / WebSocket / WebSocket + TLS 四种传输方式、多主题订阅（`+` / `#` 通配符）、QoS 0/1/2 与 Retain 发布、消息列表与 Payload 的 Text / Hex / JSON 视图、自动重连并恢复订阅，以及连接与操作日志。

---

## 一、总体概览

**MQTT Client** 是良友工控助手（ICMaster）内置的 MQTT 客户端调试工具，用于连接 MQTT Broker（如 EMQX、Mosquitto、HiveMQ、云平台 IoT 接入点），完成主题订阅、消息发布与收发核对。

在工业物联网、设备上云与数据采集场景中，网关、DTU、PLC、采集模块通常以 MQTT 把遥测数据上报到平台，并接收平台下发的控制指令。协议本身不复杂，但现场真正耗时的是"能不能连上、订阅有没有成功、对方到底发了什么、我发出去的字节对不对"。MQTT Client 插件把这些环节收进一个窗口：

- 顶部填写 **Host** 与 **Port**，勾选 **TLS** 即可连接；传输方式（TCP / TLS / WebSocket / WebSocket + TLS）、协议版本（3.1.1 / 5.0）、Client ID、用户名密码、KeepAlive、Clean Start、自动重连等收进 **MQTT Settings**；
- 左侧**订阅区**按主题过滤器订阅（支持 `+` / `#` 通配符）与 QoS 选择，订阅列表实时显示每个过滤器收到的匹配消息数；
- 右侧**消息列表**逐条列出收发消息：时间、方向（`RX` / `TX`）、主题、QoS、Retain、字节数与 Payload 预览（最多 5,000 行，超出丢弃最旧并记录日志）；
- 选中任意消息，在下方 **Message** 页签以 **Text / Hex / JSON** 三种视图查看完整 Payload（大消息截断显示并标注总字节数）；
- 底部**发布区**填写主题、QoS、Retain 与文本 / Hex 负载即可发布，最近的发布主题在本次会话内自动记忆（最多 10 个）；
- **Log** 页签记录连接、订阅、发布确认、重连与错误日志；开启自动重连后断线每 5 秒重试一次，成功后**自动恢复原有订阅**；
- 同一插件可**多开实例**，一个实例对应一条 Broker 连接，可同时连接多个 Broker 或同一 Broker 的多个客户端身份互不干扰。

简单说：**它是你验证"设备能不能正常连上 Broker、订阅有没有生效、上行 / 下行报文长什么样"时顺手可用的工具。**

### 特性速览

| 特性 | 说明 |
|---|---|
| 四种传输 | `TCP`（默认端口 1883）、`TLS`（8883）、`WebSocket`（8083，默认路径 `/mqtt`，子协议 `mqtt`）、`WebSocket + TLS`（8084）；顶栏的 `TLS` 复选框在"明文 / TLS"之间快速切换，设置中可单独选 WebSocket |
| 协议版本 | 默认 MQTT 3.1.1，可在设置中切到 MQTT 5.0（按协议版本连接并呈现 Broker 返回的原因码） |
| 订阅管理 | 支持多主题订阅与 `+` / `#` 通配符；重复订阅同一过滤器时更新 QoS；右键可 `Unsubscribe` / `Clear Subscriptions` / `Copy Topic` |
| 发布 | QoS 0 / 1 / 2、Retain、Text（UTF-8）或 Hex 负载，允许 0 字节空负载；最近的发布主题自动记忆 |
| 消息列表 | 时间、方向 `RX` / `TX`、主题、QoS、Retain、字节数、80 字节单行预览；上限 5,000 行；可 `Pause` 暂停追加与 `Clear` 清空 |
| Payload 详情 | Text（UTF-8，非法字节替换并提示）、Hex（空格分隔大写）、JSON（两空格缩进、中文不转义，解析失败给出原因并保留原文）；超 256 KB 截断 |
| 自动重连 | 默认关；开启后非主动断开每 5 秒重试，连接成功后自动重新订阅原有过滤器并记 `Re-subscribed N topic filter(s)`；遇到鉴权失败等不可恢复错误会停止重连 |
| 本地校验 | 主题过滤器 / 发布主题 / Hex 负载都在本地先校验，错误给出具体原因而不是等 Broker 拒绝 |
| 可读错误 | 连接结果码（鉴权失败、Client ID 冲突等）与网络异常（拒绝连接、DNS 失败、TLS 握手失败、超时、WebSocket 握手失败）均翻译为可读英文原因 |
| 日志 | `Log` 页签记录系统事件与操作结果，按信息（黑）/ 告警（橙）/ 错误（红）着色，上限 500,000 字符自动裁剪 |
| 多开实例 | 每个功能节点独立，可同时打开多个 MQTT 客户端 |
| 配置不落盘 | Client ID、账号密码、传输方式等配置只保存在本次内存，关闭实例后需重新填写 |

---

## 二、核心特性

### 1. 连接管理

- 在顶部填写 **Host**（如 `127.0.0.1` 或 `broker.emqx.io`）与 **Port**（默认 `1883`），按需勾选 **TLS**，点击绿色 **Connect**；
- 连接前校验：Host 为空提示 `Broker Host Cannot Be Empty`；端口不是 1–65535 的整数提示 `Invalid Port: <输入> (1-65535)`；
- 连接进行中：按钮变为红色 **Cancel**，点击可立即取消这次挂起的连接（日志提示 `Connection Canceled`），Host / Port / TLS 与设置按钮锁定；
- 连接成功：日志记录 `Connected`，`Subscribe` 与 `Publish` 按钮变为可用；
- 连接失败：按原因给出红色提示，状态复位为未连接，可修改参数后重试；
- 主动断开：已连接时点击红色 **Disconnect**，正常发送断开并释放连接，日志记录 `Connection Closed`；重连等待中按钮为 **Stop**，点击后终止重试，日志记录 `Reconnect Stopped`；
- 未开启自动重连时，Broker 主动断开或网络中断会记录 `Connection Lost: <原因>` 并复位为未连接，订阅列表清空；开启自动重连时进入重连流程（见 §7 自动重连）。

### 2. 传输方式与端口

| 传输方式 | 默认端口 | 说明 |
|---|---|---|
| `TCP` | 1883 | 明文 TCP 连接（默认） |
| `TLS` | 8883 | 基于 TCP 的 TLS 加密连接 |
| `WebSocket` | 8083 | 经 WebSocket 连接，默认路径 `/mqtt`，握手时携带子协议 `mqtt` |
| `WebSocket + TLS` | 8084 | 经 TLS 的 WebSocket 连接（`wss://`），同样默认路径 `/mqtt` 与子协议 `mqtt` |

- 顶栏的 **TLS** 复选框只在"明文 / TLS"之间切换：`TCP` ↔ `TLS`、`WebSocket` ↔ `WebSocket + TLS`；想使用 WebSocket 传输请到 **MQTT Settings** 的 `Transport` 下拉中选择；
- 切换传输方式（勾选 TLS 或在设置中修改 Transport）时，**仅当端口仍是旧传输方式的默认端口**才自动改为新默认端口，手动填写的自定义端口不会被覆盖；
- WebSocket 路径在设置中配置，必须以 `/` 开头（如 `/mqtt`、`/ws`）；留空按 `/mqtt` 处理。

### 3. 连接配置（MQTT Settings）

点击顶部 **Host / Port** 右侧的小齿轮打开 **MQTT Settings** 对话框：

| 选项 | 默认值 | 说明 |
|---|---|---|
| **Client ID** | `ICMaster-` + 6 位随机十六进制（如 `ICMaster-A1B2C3`） | 不可为空；同一 Broker 上两个连接使用相同 Client ID 时会话会被后来者接管——**先建立的连接会被 Broker 断开**（日志记录 `Connection Lost`），后连入者保持连接；多个实例请使用不同 Client ID，且不要在相同 Client ID 的实例上同时开启自动重连（否则会互相踢下线循环重连）。Broker 不接受该 Client ID 格式时日志提示 `Client ID not accepted by broker: <id>` |
| **Username** | 空 | 可空；填写后随 CONNECT 报文发送（清空则不发送凭据） |
| **Password** | 空 | 可空；输入框以 `*` 掩码显示，仅保存在内存中，不写入日志、不落盘 |
| **Transport** | `TCP` | `TCP` / `TLS` / `WebSocket` / `WebSocket + TLS` 四选一 |
| **Protocol version** | `3.1.1` | `3.1.1` 或 `5.0` |
| **WebSocket path** | `/mqtt` | 仅 WebSocket / WebSocket + TLS 时可用，其他传输方式置灰；必须以 `/` 开头 |
| **KeepAlive (seconds)** | `60` | 可填 5–3600 秒；非整数或越界在对话框内直接提示 |
| **Clean start** | 勾选 | 对应 CONNECT 的 Clean Start / Clean Session 标志；**取消勾选**时 MQTT 3.1.1 发送 Clean Session = false，MQTT 5.0 额外将 Session Expiry Interval 设为 `4294967295`（永不过期，等效 3.1.1 持久会话）；勾选时 Session Expiry Interval 保持默认 0（连接结束即丢弃会话） |
| **Auto reconnect** | 不勾选 | 勾选后非主动断开每 5 秒重试，成功后自动重新订阅 |
| **Skip TLS certificate validation** | 不勾选 | 仅 TLS / WebSocket + TLS 可用，其他传输方式置灰并提示 `Not applicable (transport does not use TLS)`；仅本次会话有效 |

- 设置对话框中 `Skip TLS certificate validation` 在非 TLS 传输下置灰时**保留进入前的勾选状态**，切回 TLS 传输后仍然生效；
- 所有设置只保存在内存中，点击 **OK** 后立即对下一次连接生效，关闭插件实例后不保留；
- 勾选跳过 TLS 校验并以 TLS 传输连接成功时，日志顶部会出现橙色告警 `Warning: TLS certificate validation is disabled for this session`。

### 4. 订阅与通配符

- 在左侧 **Topic filter** 输入框填写主题过滤器，选择 **QoS**（`QoS 0` / `QoS 1` / `QoS 2`），点击 **Subscribe**；
- 订阅前本地校验主题过滤器，不合法时直接提示红色错误，不发送 SUBSCRIBE 报文：

| 情况 | 提示 |
|---|---|
| 过滤器为空 | `Topic filter cannot be empty` |
| 含 `\0` 字符 | `Topic filter cannot contain null characters` |
| 含控制字符（`U+0001`–`U+001F`、`U+007F`–`U+009F`，如 Tab、DEL） | `Topic filter cannot contain control characters` |
| 含未配对的 UTF-16 代理项（合法的代理项对如 emoji 允许） | `Topic filter contains invalid UTF-16 surrogate characters` |
| `#` 不是最后一级或不是独占一级（如 `a/#/b`、`a#`） | `Invalid topic filter: '#' must occupy the last level only (e.g. sensors/#)` |
| `+` 不是独占一级（如 `a+`、`a/b+`） | `Invalid topic filter: '+' must occupy an entire level (e.g. sensors/+/temp)` |
| 共享订阅格式非法（缺组名 / 缺后续过滤器，如 `$share//a`、`$share/grp/`、`$share/grp`） | `Invalid topic filter: shared subscription must be in the form $share/{group}/{filter}` |
| 共享订阅组名含 `+` 或 `#`（如 `$share/gr+oup/a`） | `Invalid topic filter: share name cannot contain wildcards ('+' or '#')` |
| UTF-8 长度超过 65535 字节 | `Topic filter exceeds 65535 bytes` |

- 支持共享订阅过滤器 `$share/{group}/{filter}`（如 `$share/grp/sensors/+/temp`）：去掉 `$share/{group}/` 后的部分仍按上面的通配符规则校验；消息按实际主题与去掉共享前缀后的过滤器匹配并累加订阅计数（`$` 系统主题保护同样按实际过滤器生效）；
- 订阅成功：日志记录 `Subscribed: <filter> (QoS <n>)`，左侧订阅列表新增一行（列：`Topic Filter` / `QoS` / `Messages`）；
- 重复订阅同一过滤器：以新的 QoS 重新订阅，日志记录 `Updated subscription: <filter> (QoS <old> -> <new>)`，订阅列表中该行就地更新；
- Broker 拒绝订阅（如未授权、不支持通配符）：日志记录 `Subscribe failed: <原因> (<filter>)`；
- 订阅应答返回时如果连接已断开或切换，本次订阅作废并记录 `Subscribe failed: not connected (<filter>)`，不会写回已被断线流程清空的订阅表；
- 每收到一条 `RX` 消息，会按 MQTT 通配符规则与该连接的全部订阅过滤器匹配，命中的行在 `Messages` 列累加计数（同一个主题命中多个过滤器时各自计数）；
- 右键订阅列表可 **Unsubscribe**（取消所选，日志 `Unsubscribed: <filter>`）、**Clear Subscriptions**（逐个取消全部）与 **Copy Topic**（复制所选过滤器）；
- 主动断开或连接丢失后本地订阅列表会清空（未关闭 Clean Start 时 Broker 侧订阅随连接释放，重连时不复用旧会话订阅；开启自动重连时由插件重新订阅；关闭 Clean Start 且 Broker 保留会话时，Broker 侧订阅可能仍然存在）。

### 5. 发布

- 底部发布区第一行：**Topic**（可编辑下拉框，自动记忆本次会话最近 10 个发布主题）、**QoS**（`QoS 0` / `QoS 1` / `QoS 2`）、**Retain** 复选框、**Text / Hex** 单选（默认 `Text`）；
- 第二行：多行 **Payload** 输入框与右侧的绿色 **Publish** 按钮（贴发布区右下角），输入框上方提示 `Payload (UTF-8 text) or hex bytes`；输入框默认约 4–5 行高，可拖动上方分隔条调整；
- 发布前本地校验发布主题，不合法时不发送：

| 情况 | 提示 |
|---|---|
| 主题为空 | `Publish topic cannot be empty` |
| 含 `\0` 字符 | `Publish topic cannot contain null characters` |
| 含控制字符（`U+0001`–`U+001F`、`U+007F`–`U+009F`） | `Publish topic cannot contain control characters` |
| 含未配对的 UTF-16 代理项（合法的代理项对如 emoji 允许） | `Publish topic contains invalid UTF-16 surrogate characters` |
| 含 `+` 或 `#` | `Publish topic cannot contain wildcards ('+' or '#')` |
| UTF-8 长度超过 65535 字节 | `Publish topic exceeds 65535 bytes` |

- **Text** 模式：Payload 按 **UTF-8** 原样编码发送（允许为空，得到 0 字节负载）；
- **Hex** 模式：输入十六进制字节，空格、制表符、换行、逗号、`-`、`:` 与位于开头或分隔符之后的 `0x` 前缀（如 `0x0A,0x0B`）自动忽略；空输入得到 0 字节负载；只有 `0x` 没有十六进制数字时提示 `Invalid Hex input: '0x' prefix must be followed by hex digits`，去分隔符后字符个数为奇数时提示 `Hex Length Error: odd character count (N)`，出现非十六进制字符时提示 `Invalid Hex Character 'x' At Position N`（位置从 1 开始）；
- 发布成功：日志记录 `Published: <topic> (QoS <n>, retain true|false, <N> bytes)`，并在右侧消息列表追加一条 `TX` 记录（`Dir=TX`），随后按正常订阅规则接收回显或对端响应（若已订阅该主题，`RX` 回显也会出现在列表并计入订阅计数）；
- 发布失败（Broker 拒绝或连接已断开）：日志给出 `Publish failed: <原因>`，不会留下虚假的 `TX` 记录；
- 主题建议直接使用业务主题（如 `sensors/temp`）；`$SYS/...` 系统主题按普通主题处理，不做特殊过滤。

### 6. 消息列表与详情

右侧上方为消息列表（Details 视图，整行选中），列为：

| 列 | 说明 |
|---|---|
| `Time` | 接收或发送时刻（`HH:mm:ss.fff`） |
| `Dir` | `RX`（接收）/ `TX`（本机发布成功） |
| `Topic` | 消息主题 |
| `QoS` | 消息 QoS（0 / 1 / 2） |
| `Retain` | `true` / `false` |
| `Size` | Payload 字节数 |
| `Payload` | 单行预览：UTF-8 解码前 80 字节；换行 / 制表符显示为 `.`，其他控制字符显示为 `\xNN`；超过 80 字节末尾加 `...`；空负载显示 `(empty)` |

- 消息列表由 100 ms 定时器批量追加（每 tick 最多 1,000 条），高频消息不会在 MQTTnet 回调线程直接操作界面；
- 待处理接收队列上限 **10,000 条**：定时器来不及追加时，超过上限的新消息直接丢弃并计入 `Buffer full` 溢出告警（与列表超限共用同一条节流日志，每秒最多一条）；
- 列表最多保留 **5,000 行**，超出时丢弃最旧的行并记录一条 `Buffer full: oldest messages discarded (N)` 告警（节流：每秒最多一条）；
- **Pause** 复选框：勾选后暂停向列表追加，期间到达的消息直接丢弃（不补历史）；取消勾选时若丢弃过消息，日志记录一笔 `Paused: N message(s) discarded` 告警；
- **Clear** 按钮：清空消息列表、当前选中项与尚未被定时器刷新的待处理消息队列（清空后旧消息不会再冒出来），详情区回到未选中状态（不影响订阅与日志）；
- 选中一行后，下方 **Message** 页签以 **Text / Hex / JSON** 单选切换视图（保持当前选中消息，切换即刷新）：
  - **Text**：按 UTF-8 解码；包含非法 UTF-8 字节时以替换字符显示，并在末尾追加 `(invalid UTF-8 bytes were replaced)`；
  - **Hex**：字节以空格分隔的大写十六进制显示（如 `7B 22 61 22 3A 31 7D`）；
  - **JSON**：用 `System.Text.Json` 解析并以两空格缩进、中文不转义地格式化；解析失败时显示 `Not valid JSON: <原因>` 并在下一行保留原始文本；
  - 未选中消息时详情区显示灰色提示 `Select a message to view its payload`；
  - 详情视图单次最多处理 256 KB，超出时截断并追加 `... (truncated, N bytes total)`（空负载显示 `(empty)`）。

### 7. 自动重连

在 **MQTT Settings** 中勾选 `Auto reconnect` 后：

- 连接建立后若发生**非主动断开**（Broker 重启、网络中断、心跳超时等），记录 `Connection Lost: <原因>` 并进入 `Reconnecting` 状态；
- 重连期间顶部红色按钮变为 **Stop**，点击即终止重连并回到未连接（日志 `Reconnect Stopped`）；
- 每 **5 秒** 尝试一次重连，每次尝试记录 `Reconnecting... (attempt N)`；失败时记录 `Reconnect failed: <原因>` 并继续等待下一次；
- 遇到不可恢复错误（账号密码错误、未授权、被封禁、Client ID 不被 Broker 接受、认证方式 / 协议版本不支持、协议错误、报文格式错误）时不再重试：记录 `Reconnect failed: <原因>` 与 `Reconnect stopped: <原因>`，状态复位为未连接并清空订阅列表；
- 连接超时（10 秒）同时约束 TCP / TLS / WebSocket 建连与等待 CONNACK，超时后记录 `Connect failed: timed out`（重连时记录 `Reconnect failed: timed out`）并继续下一次重试；
- 重连成功：记录 `Reconnected`，把断线前的订阅过滤器逐个重新订阅，全部完成后记录 `Re-subscribed N topic filter(s)`；重新订阅过程中某个过滤器失败会单独记录 `Re-subscribe failed: ...`，不影响其余过滤器；重订阅期间若再次断线会立即中止本轮重订阅，不会对已断开的连接继续逐条订阅；
- 断开连接日志 `Connection Lost: NormalDisconnection (broker closed the connection; check for a duplicate Client ID, broker restart or keepalive timeout)`：MQTT 3.1.1 下 Broker 主动踢出、重启或同 Client ID 接管都表现为 `NormalDisconnection`，请优先核对是否有重复 Client ID；
- 重连期间收到的新消息不会被缓存（离线消息是否保留取决于 Broker 的会话设置与 Clean Start）；
- 未勾选自动重连时断线只记录 `Connection Lost: <原因>` 并复位为未连接，由你手动重新 Connect；
- 连接握手阶段（CONNACK 已成功但还未对外报告 `Connected`）若连接随即断开，会记录 `Connect failed: connection closed by broker (...)` 并保持未连接，不会出现虚假的已连接状态；
- 持久会话：MQTT 3.1.1 由 Clean Session = false 保留 Broker 侧会话；MQTT 5.0 下取消勾选 Clean start 时插件会自动把 Session Expiry Interval 设为永不过期（`4294967295`），否则按 MQTT 5.0 默认值 0，会话会在连接断开时立即过期（部分 Broker 会限制或改写该值，以 Broker 实际行为为准）。

### 8. 日志着色

**Log** 页签中的日志按级别着色：

| 颜色 | 内容 |
|---|---|
| 黑色 | 系统状态与操作结果（`Connected`、`Connection Closed`、`Connection Canceled`、`Reconnect Stopped`、`Reconnecting... (attempt N)`、`Reconnected`、`Re-subscribed N topic filter(s)`、`Subscribed: ...`、`Updated subscription: ...`、`Unsubscribed: ...`、`Published: ...`） |
| 橙色（DarkOrange） | 告警（`Warning: TLS certificate validation is disabled for this session`、`Paused: N message(s) discarded`、`Buffer full: oldest messages discarded (N)`） |
| 红色 | 错误（Host / 端口 / 主题 / Hex 校验失败、`Connect failed: ...`、`Authentication failed: bad username or password`、`Connection Lost: ...`、`Reconnect failed: ...`、`Reconnect stopped: ...`、`Subscribe failed: ...`、`Re-subscribe failed: ...`、`Unsubscribe failed: ...`、`Publish failed: ...`） |

日志区字体、字号与 TCP Client 一致（Microsoft YaHei UI 10.5 pt），可选中复制；累计超过 500,000 字符时从头部自动裁剪。

---

## 三、应用场景

### 场景一：工业物联网设备上云联调

DTU、边缘网关、采集模块通过 MQTT 连接云平台时，可用本插件模拟平台侧或设备侧：

- 用设备相同的 Client ID、用户名密码连接同一个 Broker，确认鉴权参数是否开通；
- 订阅设备上报主题（如 `devices/001/telemetry` 或 `sensors/+/temp`），观察上报频率、QoS 与 Retain 标记；
- 向设备订阅的下行主题发布控制指令，验证设备是否正确响应与回执。

### 场景二：MQTT 平台 / 自建 Broker 验收

自建 Mosquitto、EMQX、HiveMQ 或物联网平台接入点时：

- 用 `#` 订阅整棵主题树，快速浏览 Broker 上都有哪些主题在活动；
- 用 `sensors/+/temp` 这类单级通配符只订阅关心的那一层数据；
- 分别以 TCP、TLS、WebSocket、WebSocket + TLS 四种方式连接，确认平台开放的入口与端口是否可用；
- 用 Text / Hex / JSON 视图核对 Payload 的字节内容、字段格式与 UTF-8 编码是否正确。

### 场景三：TLS / 自签证书与 WebSocket 入口排查

- 云平台或现场 Broker 只开放 `8883`（TLS）或 `8083 / 8084`（WebSocket / WSS）时，切换 Transport 与端口即可验证，无需绕回 WebSocket Client 手工拼 MQTT 帧；
- TLS 连接报 `TLS handshake failed` 时，可临时勾选 `Skip TLS certificate validation` 确认问题是否出在证书校验（仅用于定位，不建议长期开启，且仅本次会话有效）。

### 场景四：断线重连与订阅恢复验证

- 开启自动重连后停掉 Broker 或拔掉网络，观察 `Connection Lost` → `Reconnecting... (attempt N)` → `Reconnected` → `Re-subscribed N topic filter(s)` 的完整过程；
- 验证重连后继续发布 / 订阅是否正常，评估设备在弱网环境下的重连行为。

### 场景五：教学与协议学习

- 直观观察 `+` 与 `#` 通配符的匹配结果（订阅列表 `Messages` 计数）；
- 对比 QoS 0 / 1 / 2 发布的日志与耗时差异、Retain 消息在重新订阅时的下发行为；
- 观察 MQTT 3.1.1 与 5.0 连接时的鉴权结果与原因码日志。

---

## 四、快速上手

### 第一步：打开插件

在良友工控助手主界面的左侧插件树中，找到 **MQTT Client** 节点，新建功能实例（可创建多个实例，如 `MQTT Client_1`、`MQTT Client_2`）。

### 第二步：填写连接地址

在顶部 **Host** 输入框填写 Broker 地址（如 `127.0.0.1`、`broker.emqx.io` 或平台接入域名），确认 **Port**（默认 `1883`），需要 TLS 时勾选 **TLS**（端口自动切到 `8883`）。

> 公共 Broker 仅用于连通性测试，请勿发送敏感数据；正式调试建议使用现场 Broker 或自建 Mosquitto / EMQX。

### 第三步：按需打开设置

需要用户名密码、自定义 Client ID、WebSocket 传输、MQTT 5.0、自动重连或跳过 TLS 校验时，点击 Host / Port 右侧的**小齿轮**打开 **MQTT Settings**：

| 场景 | 设置项 |
|---|---|
| Broker 开启鉴权 | 填写 `Username` / `Password` |
| Client ID 需固定（如平台按 Client ID 绑定设备） | 修改 `Client ID` |
| 只能通过 WebSocket 接入（ws / wss） | `Transport` 选 `WebSocket` 或 `WebSocket + TLS`，填写 `WebSocket path` |
| 平台要求 MQTT 5.0 | `Protocol version` 选 `5.0` |
| 弱网需要自动重连 | 勾选 `Auto reconnect` |
| 自签证书设备 | 勾选 `Skip TLS certificate validation`（仅 TLS 传输可用） |

### 第四步：连接、订阅与发布

1. 点击绿色 **Connect**；日志区出现 `Connected` 后 `Subscribe` / `Publish` 变为可用；
2. 左侧填写主题过滤器（如 `sensors/#`），选择 QoS，点击 **Subscribe**；日志出现 `Subscribed: sensors/# (QoS 0)`，订阅列表新增一行；
3. 在底部 **Topic** 填写发布主题（如 `sensors/room1/temp`），选择 QoS 与 Retain，输入负载（`Text` 或 `Hex`），点击 **Publish**；日志出现 `Published: ...`，消息列表出现 `TX` 行（若已订阅该主题，还会出现 `RX` 回显）；
4. 在消息列表中点击任意一行，下方 **Message** 页签切换 **Text / Hex / JSON** 查看 Payload 完整内容。

连接成功后的典型日志：

```
2026-12-31 10:22:05.120 Connected
2026-12-31 10:22:12.480 Subscribed: sensors/# (QoS 0)
2026-12-31 10:22:20.015 Published: sensors/room1/temp (QoS 0, retain false, 4 bytes)
```

### 第五步：断开与关闭

点击红色 **Disconnect** 正常断开（日志 `Connection Closed`）；重连等待中点击 **Stop** 终止重连。关闭页签、删除功能节点或退出程序时，插件会关闭当前连接并释放资源。

---

## 五、功能详解

### 界面布局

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
│                      │ │ │ 23.5 / 7B 32 33 2E 35 / JSON 格式化结果     │ │ │
│                      │ │ └───────────────────────────────────────────┘ │ │
│                      │ │ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ │ │
│                      │ │ Topic [sensors/room1/temp ▼] [QoS 0 ▼] [ ] Retain │ │
│                      │ │ (•) Text ( ) Hex    Payload (UTF-8 text) or hex bytes │ │
│                      │ │ [ 23.5                       ] [ Publish ]     │ │
│                      │ └───────────────────────────────────────────────┘ │
└──────────────────────┴───────────────────────────────────────────────────┘
```

- 顶部操作条（高 55）：`Host`、`Port`、`TLS` 复选框、设置齿轮、`Connect` / `Disconnect`（同位置切换，连接中为 `Cancel`、重连中为 `Stop`）；
- 主体左右分栏：左侧订阅区固定约 260 px，右侧上下分栏（上方消息列表、下方 `Message` / `Log` 页签与底部发布区）；消息列表与下半区之间、`Message / Log` 页签与底部发布区之间各有一条分隔条，均可鼠标拖动调整高度（发布区默认 170 px、最小 120 px；页签区最小 90 px；窗体变高时由页签区吸收）。

### 订阅区说明

- `Topic filter` 输入框占位提示 `Topic filter, e.g. sensors/+/temp`；`QoS` 下拉提供 `QoS 0` / `QoS 1` / `QoS 2`，默认 `QoS 0`；
- 未连接时 `Subscribe` 按钮不可用；
- 订阅列表列：`Topic Filter`（过滤器原文）、`QoS`（当前订阅 QoS）、`Messages`（连接建立后命中该过滤器的 `RX` 消息条数）；
- 右键菜单：
  - `Unsubscribe`：取消所选过滤器（需已连接且选中一行）；
  - `Clear Subscriptions`：逐个取消当前全部订阅（需已连接且存在订阅）；
  - `Copy Topic`：把所选过滤器复制到剪贴板（不依赖连接状态）。

### 消息列表说明

- 追加由定时器驱动，高频收发时界面仍可操作；点击列不会暂停接收；
- `TX` 行由本机发布成功产生（时间取发布成功时刻），`RX` 行由 Broker 下发产生；
- Payload 预览为**单行**文本，最多 80 字节；二进制或非 UTF-8 数据请选中后在 `Hex` 视图查看完整字节；
- `Pause` 是"丢弃"而非"缓存"：暂停期间的接收消息与发布成功记录不入列表，恢复时只提示丢弃数量。

### 详情区与日志区说明

- `Message` 页签：`Text` / `Hex` / `JSON` 单选默认选中 `Text`；详情框为只读等宽 `UIRichTextBox`，可选中复制；大负载（> 256 KB）只显示前 256 KB 并标注 `... (truncated, N bytes total)`；
- `Log` 页签：记录连接 / 断开 / 订阅 / 取消订阅 / 发布 / 重连 / 错误，按级别着色；与消息列表分离，连接类事件不会混进消息列表；
- 日志区可选中复制，也可全选后按 `Delete` 删除（之后新日志仍正常追加）。

### 发布区说明

- `Topic` 下拉框可手动输入任意主题，也可从历史下拉中选择最近发布过的 10 个主题（本次会话内存，按最近使用排序）；
- `Text` 模式按 UTF-8 发送，`Hex` 模式按清洗后的字节发送；模式切换不会自动转换已输入的负载文本；
- 空负载允许发布（`0 bytes`），可用于触发订阅端的空消息通知；
- 未连接时 `Publish` 按钮不可用；
- 高度可调：抓住 `Message / Log` 页签与发布区之间的分隔条上下拖动即可调整负载输入框高度，输入框随发布区同步伸缩（四边锚定）；拖动外层"消息列表 / 下半区"分隔条时发布区高度保持不变，由页签区吸收。

---

## 六、进阶用法与技巧

1. **先用 Network Scanner 确认端口**：连不上时先确认 Broker 的 1883 / 8883 / 8083 / 8084 是否开放，避免把"端口没开"误判成"账号不对"。
2. **两个实例互测**：开两个 MQTT Client 实例（Client ID 不同），A 订阅、B 发布，验证主题与 Payload 格式；同一 Broker 上两个实例使用相同 Client ID 时会话接管，先建立的连接会被踢下线（日志 `Connection Lost`），请为各实例使用不同 Client ID。
3. **用 `#` 摸底 Broker**：订阅 `#` 后发布一条测试消息，看是否收到回显以及 Broker 返回的 QoS 降级情况（例如 Broker 只授予 `QoS 0` 时日志为 `Subscribed: ... (QoS 0)` 或提示拒绝）。
4. **区分"发出去"与"被收到"**：`Published:` 只代表 Broker 确认了这次发布；是否被订阅端收到要看 `RX` 行或对端日志。QoS 1 / 2 下若 Broker 拒绝会直接出现 `Publish failed:`。
5. **二进制报文用 Hex**：设备私有协议负载选 `Hex` 发布，选中接收消息后用 `Hex` 视图逐字节核对；非法字符与奇数长度提示会给出位置。
6. **JSON 报文用 JSON 视图**：平台下发的 JSON 字段多、单行难以阅读，选中后切到 `JSON` 视图即两空格缩进展开；解析失败会列出原因并保留原文，便于定位截断或转义问题。
7. **大消息看截断标注**：`... (truncated, N bytes total)` 中的 `N` 是真实总字节数，说明负载完整收发，只是详情视图被截断。
8. **排查 TLS 问题**：TLS 连接报 `TLS handshake failed: ...` 时先怀疑证书链、域名不匹配或 Broker 未开 TLS 端口；临时勾选 `Skip TLS certificate validation` 若能连上，即可确认是证书校验问题。
9. **排查 WebSocket 入口**：选 `WebSocket` / `WebSocket + TLS` 后若报 `WebSocket handshake failed: ...`，优先核对路径（如 `/mqtt`、`/ws`）与 Broker 的 WebSocket 监听端口是否一致。
10. **弱网稳定性验证**：勾选自动重连后停掉 Broker 再启动，观察重连与重订阅日志；重连期间 `Reconnecting... (attempt N)` 的 `N` 为本次断线后的重试序号。
11. **看日志定位身份问题**：`Authentication failed: bad username or password` 对应账号密码错误；`Not authorized by broker` 对应权限不足；`Client ID not accepted by broker: <id>` 表示 Broker 不接受该 Client ID 格式，更换一个即可；若出现 `Connection Lost: NormalDisconnection (broker closed the connection; ...)`，通常是同一 Client ID 在别处登录（会话接管）、Broker 重启或 KeepAlive 超时。
12. **多开对比**：同一 Broker 同时开 `3.1.1` 与 `5.0` 两个实例，对比连接结果、原因码与同一主题的收发行为差异。
13. **调整输入框高度**：负载内容多行时，拖动 `Message / Log` 页签与发布区之间的分隔条向上即可拉高 Payload 输入框（发布区最小 120 px，不会拖没）；整体下半区太小或太大时再拖消息列表下方的分隔条。

---

## 七、技术原理（面向专业技术人员）

### 通信模型

本插件基于 **MQTTnet 5.2.0.1603**（MIT 许可、无额外依赖、内置 `net10.0` 目标）实现 MQTT 协议栈与 TCP / TLS / WebSocket / WSS 传输，`Helpers/MqttClientService` 把连接、订阅、发布、自动重连与错误映射收拢到一个封装层，视图不直接引用 MQTTnet 类型：

```
FrmMqttClient（状态机 / 订阅区 / 消息列表 / 详情 / 发布 / 日志）
   │  Connect / Disconnect / Subscribe / Unsubscribe / Publish / 事件
   ▼
MqttClientService（封装 IMqttClient）
   │  ├─ MqttClientFactory.CreateMqttClient()
   │  ├─ MqttClientOptionsBuilder：TCP / TLS / WebSocket / WebSocket+TLS、协议版本、凭据、KeepAlive、CleanStart（MQTT 5.0 取消 CleanStart 时附带 Session Expiry Interval = 永不过期）
   │  ├─ 事件 ApplicationMessageReceivedAsync / DisconnectedAsync（MQTTnet 后台线程）
   │  └─ 自动重连循环（5 s 间隔、重新订阅）
   ▼
事件：Log / StateChanged / MessageReceived
   ▼
日志通道 SmartBoundedChannel<DataLog> → LogChannelPump（60 ms 合并）→ UIRichTextBoxLogWriter(500,000 字符)
消息队列 ConcurrentQueue<MqttMessage> → 100 ms 定时器批量追加到 ListView（每 tick ≤1000 条）
```

### 关键设计点

- **协议与传输映射**：`MqttConnectionSettings`（`Host` / `Port` / `Transport` / `WebSocketPath` / `ProtocolVersion` 等）在服务层 `BuildOptions` 中映射为 MQTTnet 连接选项——`TCP` 用 `WithTcpServer(host, port)`；`WebSocket` / `WebSocket + TLS` 用 `WithWebSocketServer(o => o.WithUri(ws(s)://host:port/path).WithSubProtocols(["mqtt"]))`；`TLS` / `WebSocket + TLS` 追加 `WithTlsOptions(UseTls + 可选跳过证书校验)`；协议版本映射为 `MqttProtocolVersion.V311`（3.1.1）或 `V500`（5.0）。
- **连接与取消**：连接使用 10 秒超时（`WithTimeout`）与独立 `CancellationTokenSource`；连接中点击 `Cancel` 会取消令牌、释放当前客户端、置回 `Disconnected` 并记 `Connection Canceled`，挂起的连接任务随后清理且不重复写日志。服务内部用锁保护状态迁移（`Disconnected → Connecting → Connected / Disconnected`），所有状态变化通过事件通知视图，视图在 UI 线程读取服务的 `State` 作为准绳，避免乱序事件把界面带回旧状态。
- **自动重连**：`DisconnectedAsync` 回调只在"当前客户端 + 已连接 + 非主动断开"时触发重连流程；开启自动重连时状态置为 `Reconnecting` 并启动重连循环，每 5 秒用同一份 `MqttConnectionSettings` 重新 `ConnectAsync`，成功后把 `_subscriptions` 里的过滤器逐个重新订阅并记 `Re-subscribed N topic filter(s)`；主动断开（`DisconnectAsync`）会置 `_manualDisconnect` 并取消重连令牌。
- **订阅表与通配符匹配**：服务层维护当前订阅过滤器列表（`TopicFilter + QoS`），视图层的 `Messages` 计数与 `Clear Subscriptions` 均以此为准；`MqttTopicFilter` 实现 `+`（单级）与 `#`（多级、可匹配零级）匹配规则，并遵循 MQTT 规范——以 `$` 开头的系统主题不会被首级通配符（`#`、`+`）匹配。
- **结果码与异常映射**：连接结果码由 `DescribeConnectFailure` 翻译（鉴权失败、未授权、Client ID 被拒、协议版本不支持等，保留原始枚举名与 Broker 原因串）；异常沿 `InnerException` 链查找根因，`SocketException` 细分为拒绝连接 / DNS 解析失败 / 网络不可达 / 主机不可达 / 超时 / 连接重置，`AuthenticationException` → `TLS handshake failed`，`TimeoutException` / `MqttCommunicationTimedOutException` → `timed out`，`WebSocketException` → `WebSocket handshake failed`；订阅、取消订阅、发布的结果码同样翻译为可读原因。
- **线程模型**：MQTTnet 的收消息与断线回调运行在其后台线程，服务事件也在该线程触发；视图通过 `PostToUi`（先判 `CanTouchControls()` 再判 `InvokeRequired`，捕获 `InvalidOperationException`）切回 UI 线程，接收消息只入队，由定时器在 UI 线程批量追加到 `ListView`，避免每来一条就跨线程刷新。
- **日志与消息分离**：连接、订阅、发布、重连等系统事件写入 `Log` 页签（经 `Smart.Channel` 有界通道与 `LogChannelPump` 合并刷新）；收发消息进入消息列表（`Time / Dir / Topic / QoS / Retain / Size / Payload` 预览）。这样高价日志刷新不会拖慢消息追加，消息列表也不会被系统事件淹没。
- **Payload 格式化（`Helpers/MqttPayloadFormatter`）**：预览取前 80 字节并按 UTF-8 解码，控制字符转义为 `\xNN`；详情 `FormatText` 用严格 UTF-8 解码，失败替换非法字节并在末尾追加 `(invalid UTF-8 bytes were replaced)`；`FormatHex` 输出空格分隔大写字节；`FormatJson` 用 `JsonDocument` + `Utf8JsonWriter`（`Indented = true`、`UnsafeRelaxedJsonEscaping`）输出两空格缩进且中文不转义；`TryParseHex` 清洗空白、`,`、`-`、`:` 之后，仅剥离位于开头或分隔符之后的 `0x` 前缀（单独 `0x` 报错），再校验奇偶与字符集。
- **资源释放**：`FormClosing` 与 `Disposed` 双入口调用幂等 `ReleaseResources()`：退订服务事件、`_service.Dispose()`（取消连接 / 重连令牌、释放客户端）、停止并释放消息定时器、取消日志令牌并等消费任务退出后释放 `CancellationTokenSource`；窗体已释放时 `PostToUi` 与日志入队静默忽略，不抛 `ObjectDisposedException`。
- **配置不落盘**：所有连接设置仅保存在 `FrmMqttClient` 的字段中，由设置对话框构造时传入、确认后回写，密码不写日志。

### 数据流

```
[Host/Port/TLS + Settings] ──BuildOptions──> IMqttClient.ConnectAsync ──> Broker
[Topic filter + QoS] ──ValidateFilter──> SubscribeAsync ──> Broker ──> Subscribed/Updated subscription
[Topic + QoS + Retain + Payload(Text/Hex)] ──ValidateTopic / TryParseHex──> PublishAsync ──> Broker
Broker ──ApplicationMessageReceivedAsync──> MqttMessage ──> 消息队列 ──> ListView(Preview)
                                                         └─> 订阅计数(MqttTopicFilter.Matches)
选中消息 + Text/Hex/JSON ──MqttPayloadFormatter──> 详情区
```

---

## 八、常见问题（FAQ）

**Q1：连接失败会显示哪些原因？**

| 日志 | 含义 |
|---|---|
| `Connect failed: connection refused (host:port)` | 端口未监听、防火墙拦截或地址写错 |
| `Connect failed: DNS resolution failed for <host>` | 域名解析失败（检查拼写、网络与 DNS） |
| `Connect failed: TLS handshake failed: ...` | TLS 握手失败（Broker 未开 TLS 端口、证书过期、自签未信任、域名不匹配） |
| `Connect failed: timed out` | 在 10 秒内未完成连接（网络不通或 Broker 未响应） |
| `Connect failed: WebSocket handshake failed: ...` | WebSocket 握手失败（路径写错、端口不是 WebSocket 入口、服务端未配置 MQTT over WebSocket） |
| `Authentication failed: bad username or password` | 账号密码错误（检查 `MQTT Settings` 中的 Username / Password） |
| `Not authorized by broker` | Broker 拒绝该客户端接入（ACL / 权限问题） |
| `Client ID not accepted by broker: <id>` | Broker 不接受该 Client ID（格式或长度不符合要求），修改 `Client ID` 后重试 |
| `Connection Lost: NormalDisconnection (broker closed the connection; check for a duplicate Client ID, broker restart or keepalive timeout)` | Broker 主动关闭连接：常见于同一 Client ID 的其他连接登录（会话接管，先建立的连接被踢）、Broker 重启或 KeepAlive 超时 |
| `Connect failed: unsupported protocol version (UnsupportedProtocolVersion)` | Broker 不支持所选协议版本，切换 3.1.1 / 5.0 |

**Q2：为什么勾选了 TLS，端口还是 1883？**
只有端口仍为旧传输方式的默认端口时才会自动切换（TCP `1883` ↔ TLS `8883`、WebSocket `8083` ↔ WebSocket + TLS `8084`）。如果你手动改过端口，插件不会覆盖你的自定义端口，请自行核对是否与 TLS 入口一致。

**Q3：为什么在设置里选了 WebSocket，但顶栏只看到一个 TLS 复选框？**
顶栏的 `TLS` 只做"明文 / TLS"切换，完整的传输方式（TCP / TLS / WebSocket / WebSocket + TLS）在 **MQTT Settings** 的 `Transport` 下拉中选择；选了 WebSocket 传输后勾选顶栏 `TLS` 即等价于 `WebSocket + TLS`。

**Q4：为什么订阅成功了却一直没收到消息？**
先确认发布的主题是否真的匹配过滤器：`sensors/#` 能匹配 `sensors/room1/temp`，`sensors/+` 只能匹配 `sensors/room1` 而匹配不到更多的层级；再确认 Broker 上确实有人在发布该主题（可临时订阅 `#` 摸一遍）。另外 `$SYS/...` 系统主题不会被 `#` 或 `+` 作为首级匹配，需要显式订阅 `$SYS/#`。

**Q5：发布成功日志有了，但消息列表没有 `RX`？**
`Published:` 表示 Broker 已确认收到这次发布，是否回显取决于是否已订阅该发布主题以及 Broker 是否把消息回推给同一连接。若已订阅匹配主题，`RX` 行会随回显出现。

**Q6：`Pause` 取消后为什么没有补上暂停期间的消息？**
`Pause` 的语义是"丢弃而不缓存"，暂停期间到达的消息不会补发；恢复时如果丢弃过消息，日志会记录 `Paused: N message(s) discarded` 告警。需要完整记录时请关闭 `Pause`。

**Q7：消息列表最多显示多少条？丢弃后会影响接收吗？**
列表上限 5,000 行，超出时丢弃最旧的行并记录 `Buffer full: oldest messages discarded (N)` 告警（每秒最多一条），新消息仍会继续接收与追加；只是列表无法再翻到被丢弃的最旧记录。

**Q8：为什么 Payload 详情里有 `... (truncated, N bytes total)` 或 `(invalid UTF-8 bytes were replaced)`？**
前者表示 Payload 超过 256 KB，详情视图只显示前 256 KB，`N` 是真实总字节数；后者表示 Text 视图按 UTF-8 解码时遇到非法字节，已用替换字符显示并在末尾提示。二进制数据请切换到 `Hex` 视图查看完整字节。

**Q9：Hex 模式提示 `Hex Length Error` 或 `Invalid Hex Character` 怎么办？**
去掉空格等分隔符后，十六进制字符个数必须为偶数（每字节 2 个字符），否则提示 `Hex Length Error: odd character count (N)`；出现非 `0-9`、`a-f`、`A-F` 的字符时提示 `Invalid Hex Character 'x' At Position N`（位置从 1 开始）。空格、逗号、`-`、`:`、换行以及位于开头或分隔符之后的 `0x` 前缀（如 `0x0A`）都会被自动忽略，无需手动清理；单独写 `0x` 而没有数字会提示 `Invalid Hex input: '0x' prefix must be followed by hex digits`。

**Q10：为什么断线后没有自动重连？**
自动重连默认关闭，须在 **MQTT Settings** 中勾选 `Auto reconnect`。开启后断线每 5 秒重试一次，成功后自动重新订阅原有过滤器；点击 `Stop` 或主动 `Disconnect` 会停止重连。未开启时断线只记录 `Connection Lost: ...` 并复位，需要手动重新 Connect。

**Q11：重连成功后为什么订阅列表又回来了？**
开启自动重连且重连成功时，插件会按断线前记录的过滤器重新订阅（日志 `Re-subscribed N topic filter(s)`）；未开启自动重连或主动断开时，Broker 会话随连接结束，订阅列表清空，需要重新订阅。

**Q12：设置会被保存吗？密码会写进日志吗？**
不会。Client ID、用户名、密码、传输方式、路径、协议版本、KeepAlive、Clean Start、自动重连、跳过 TLS 校验都只保存在当前实例的内存中，关闭插件实例或重启程序后需重新填写；密码输入框掩码显示，不写入任何日志。

**Q13：支持 MQTT 5.0 的哪些能力？**
支持以 MQTT 5.0 协议连接（CONNECT 协议版本、结果码与原因串按 5.0 语义呈现），共享订阅过滤器 `$share/{group}/{filter}` 可直接作为订阅过滤器输入并在本地按实际过滤器计数；但不提供用户属性（User Properties）、主题别名（Topic Alias）、订阅标识符、Will 消息、共享订阅管理界面、会话过期间隔（Session Expiry Interval）的独立界面配置（取消 Clean start 时自动设为永不过期）等高级属性界面；这些能力不在本版本范围内。

**Q14：`Clean start` 该不该勾？**
默认勾选，即每次连接都建立全新会话、不保留离线期间的订阅与会话状态，适合一般调试。需要 Broker 保留会话（例如断线期间缓存 QoS 1 / 2 消息）时取消勾选，同时确认 Broker 支持会话保留并合理设置 Client ID（同一 Client ID 才能恢复同一会话）；取消勾选时 MQTT 5.0 连接会自动设置 Session Expiry Interval = `4294967295`（永不过期），MQTT 3.1.1 连接发送 Clean Session = false。注意部分 Broker 会限制或改写会话过期间隔，实际是否保留会话仍以 Broker 配置与行为为准。

**Q15：为什么 WebSocket 路径必须写 `/mqtt`？**
路径由 Broker 的 WebSocket 监听器决定：EMQX 等默认是 `/mqtt`，有些平台或网关用 `/ws`、`/mqtt/ws` 等。插件默认 `/mqtt` 并在设置中可改，填写时必须与 Broker 配置一致并以 `/` 开头，否则会报 `WebSocket handshake failed`。

**Q16：一个实例能同时连多个 Broker 吗？**
不能。一个功能实例对应一条 Broker 连接；需要同时连接多个 Broker 或同一 Broker 的多个客户端身份时，在插件树上新建多个 `MQTT Client` 实例即可，各实例完全独立。

---

## 九、与其他插件协同使用

| 插件 | 协同方式 |
|---|---|
| Network Scanner | 先用端口扫描确认 Broker 的 1883 / 8883 / 8083 / 8084 端口开放，再用 MQTT Client 连接，避免把网络问题误判为协议或账号问题 |
| WebSocket Client | 核对 Broker 的 WebSocket 握手行为（子协议 `mqtt`、升级响应头）与 MQTT Client 的 `WebSocket` 传输相互印证 |
| TcpClient | 对比裸 TCP 连接与 MQTT CONNECT 报文的交互差异，排查网关 / 代理 / 防火墙对长连接的影响 |
| Serial Monitor | 串口转 MQTT 网关联调：一端串口收发设备报文，一端 MQTT 订阅 / 发布平台消息，双向验证网关转发逻辑 |
| Super Toolbox | 设备上报的 Hex / Base64 / JSON 负载可先在 MQTT 的 Hex / JSON 视图查看，需要进一步转码时配合工具箱（如 Base64 → Hex、时间戳转换）核对数据 |
| Modbus Master | 网关同时提供 Modbus 与 MQTT 接口时，用 Modbus Master 读寄存器、用 MQTT Client 看平台侧数据，互相对照 |

---

## 十、适用人群

- **物联网 / 嵌入式工程师**：设备端与云平台之间的 MQTT 上行 / 下行联调、Topic 设计验证；
- **工控工程师**：网关、DTU、PLC 采集模块接入 MQTT Broker 的现场排障；
- **平台 / 后端开发者**：MQTT 接入点鉴权、订阅推送、QoS 与 Retain 行为验证；
- **测试与现场运维**：快速确认端口、传输入口、账号权限与证书校验问题；
- **技术学习者**：直观观察 MQTT 主题通配符、QoS、Retain 与重连重订阅的实际表现。

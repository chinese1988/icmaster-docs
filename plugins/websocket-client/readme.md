# WebSocket Client（WebSocket 客户端）

[English](./readme.en.md)

> WebSocket 客户端调试助手 —— 面向工控、物联网、Web 后端与仪器仪表场景的 WebSocket 通信调试工具。
> 支持 `ws://` / `wss://` 连接、文本与二进制帧收发、按帧记录类型与长度、握手响应状态与响应头展示、JSON 校验与美化、子协议与自定义请求头、跳过 TLS 证书校验（仅本次会话）。

---

## 一、总体概览

**WebSocket Client** 是良友工控助手（ICMaster）内置的 WebSocket 客户端调试工具，用于主动连接远程 WebSocket 服务端，并以「帧」为单位查看与发送消息。

在工业现场与研发测试中，越来越多的网关、云平台、组态系统与物联网设备通过 WebSocket 推送数据或下发指令：设备通过 WebSocket 上行遥测、平台通过 WebSocket 下发控制命令、Web 前端与后端之间通过 WebSocket 长连接通信。WebSocket Client 插件提供一个"所见即所得"的调试窗口：

- 输入完整 URL（`ws://host:port/path` 或 `wss://…`），一键建立连接；
- 以 **文本（Text）** 帧或 **二进制（Binary / Hex）** 帧发送消息，接收区自动区分帧类型；文本帧严格按 RFC 6455 固定使用 UTF-8；
- **JSON 格式**：`Send format` 下拉框选 `JSON` 时以 UTF-8 Text 帧发送，发送前校验 JSON 语法（错误给出行列位置），并在日志中把 JSON 文本规则缩进美化（实际发送的字节保持原样）；
- 实时查看收发日志：与 TCP Client 相同的**两行结构**——头行 `TX->[Text 12 bytes]:` / `RX<-[Binary 6 bytes]:`（带毫秒级时间戳、方向、帧类型与字节数），下一行着色显示数据内容（发送蓝、接收绿）；
- 展示**握手响应状态行与响应头**（如 `HTTP 101 Switching Protocols`、服务端自定义头）；握手被拒（如 403）时同样记录，便于排查鉴权与路径问题；
- 支持**子协议**、**自定义请求头**与 **TLS 证书校验跳过**（仅本次会话，不落盘）；
- 服务端主动关闭时显示关闭状态码与描述；
- 同一插件可**多开实例**，一个实例一条连接，同时调试多个服务端互不干扰。

简单说：**它是你验证"我的设备 / 平台能不能通过 WebSocket 正常收发一帧数据"时顺手可用的工具。**

### 特性速览

| 特性 | 说明 |
|---|---|
| 快速连接 | 输入完整 URL 即可连接，未写端口时自动按 `ws` 80 / `wss` 443 处理 |
| 帧级收发 | Text 帧固定按 UTF-8 收发与显示，Binary 帧按无分隔的大写 Hex 显示（与 TCP / UDP 等插件同口径）；`Send format` 下拉可选 `Hex`（Binary 帧）、`Text`（UTF-8 Text 帧）或 `JSON`（UTF-8 Text 帧 + JSON 校验与美化） |
| 握手响应 | 连接成功或被拒都在日志中记录状态行（`Handshake: HTTP 101 Switching Protocols`）与每个响应头 |
| JSON 格式 | `Send format` 选 `JSON` 时生效：发送前校验 JSON（错误提示行、列）；日志中的 JSON 文本自动缩进美化，发送内容不改动 |
| 旧编码发送 | 需要发送 GBK 等旧编码字节时，先转成字节再用 `Hex` 模式发送（Text 帧按标准只能是 UTF-8） |
| 连接配置 | 子协议、自定义请求头（每行 `Key: Value`）、跳过 TLS 证书校验（仅 `wss://`、仅本次会话） |
| 可读错误 | 连接被拒、域名解析失败、TLS 握手失败、连接超时、服务端关闭均给出明确英文原因 |
| 按帧日志 | 头行 `TX->[Text 12 bytes]:` / `RX<-[Binary 6 bytes]:` + 数据行着色；单条超 500 KB 截断并标注总字节数 |
| 接收保护 | 单条消息上限 64 MB；分片消息累积超限时中止连接并报 `Message Too Large`，避免异常服务端持续推送撑爆内存 |
| 多开实例 | 每个功能节点独立，可同时打开多个 WebSocket 客户端 |
| 轻量无依赖 | 只使用 .NET 内置 WebSocket 客户端，不依赖外部运行环境 |

---

## 二、核心特性

### 1. 连接管理

- 填写完整 **URL**（如 `ws://192.168.1.100:8080/ws` 或 `wss://iot.example.com/path`）后点击 **Connect**；
- 地址校验不通过（空、缺少协议、非 `ws://` / `wss://`、主机为空、端口非法）时，日志区给出红色错误原因，不发起连接；
- 连接进行中：按钮变为 **Cancel**，点击可立即取消这次挂起的连接（日志提示 `Connection Canceled`）；
- 连接失败：按原因给出可读提示（拒绝连接、域名解析失败、TLS 握手失败、10 秒超时等），状态自动复位为未连接；
- 连接成功：日志区先记录握手状态行与响应头（`Handshake: HTTP 101 Switching Protocols`、逐条 `Response header: Key: Value`），再记录 `Connected`，此时 `Send` 按钮可用、URL 与设置按钮锁定，避免连接中误改；
- 握手被拒（如 403 / 404）：日志区同样记录状态行（如 `Handshake: HTTP 403 Forbidden`）与响应头（如 `Response header: X-Reject-Reason: harness`），随后是红色 `Connect Failed: <原因>`，便于区分"地址通但被服务端拒绝"与"网络不通"；
- 点击 **Disconnect** 主动断开：先发送 WebSocket Close 帧并等待服务端回应（最多 2 秒），再释放底层连接，日志提示 `Connection Closed`；
- 服务端主动关闭：日志记录 `Server closed: <状态名> (<状态码>) <描述>`（如 `Server closed: NormalClosure (1000) bye`），状态自动复位为未连接，可再次连接；
- 本插件**不提供自动重连**，断线后由你手动点击 Connect（与 TCP Client 的手动重连默认行为一致）。

### 2. 文本帧与二进制帧

WebSocket 协议以「帧」传递消息，插件按帧类型分别展示与发送：

| 方向 | Text 帧 | Binary 帧 |
|---|---|---|
| 接收 | 按 **UTF-8** 解码显示（RFC 6455 规定文本帧必须为 UTF-8） | 按**无分隔的大写 Hex** 显示（如 `010300000001`，与 TCP / UDP 插件同口径） |
| 发送（`Hex`） | — | 输入 Hex 清洗校验后作为 Binary 帧发送 |
| 发送（`Text`） | 输入文本**固定按 UTF-8** 编码后作为 Text 帧发送 | — |

> **不提供 Encoding 编码下拉的原因**：RFC 6455 要求 Text 帧的载荷必须是合法 UTF-8，服务端收到非法 UTF-8 的 Text 帧会按协议错误（1007）断开，所以 Text 帧不能换编码。TCP / UDP / 串口等字节流插件没有帧类型约束，Text 模式选 Encoding 是合理的；WebSocket 若保留编码下拉只会让人误以为 Text 可以换编码。需要给按 GBK / ANSI 解释二进制帧的老设备发中文时，请先把文本转成对应编码的字节再用 `Hex` 模式发送（例如“你好”的 GBK 字节是 `C4 E3 BA C3`）。

日志行格式示例：

```
2026-12-31 12:03:45.221 RX<-[Text 27 bytes]:
{"type":"heartbeat"}
2026-12-31 12:03:46.010 TX->[Binary 6 bytes]:
010300000001
```

- 每条收发记录与 **TCP Client 同口径**：第一行是信息头 `TX->[帧类型 N bytes]:` 或 `RX<-[帧类型 N bytes]:`（带完整时间戳，黑色），第二行是数据内容（不带时间戳，发送蓝色 / 接收绿色）；TCP Client 没有帧类型，WebSocket 在括号内额外标出 `Text` 或 `Binary`；
- 头行与数据行**连续输出、不会被另一方向插到中间**（便于对照；发送与接收两组谁先出现取决于服务端回显速度）；
- `N` 为**消息总字节数**（跨多个分片到达也会拼成完整一帧后再记录，UTF-8 中文一个汉字通常占 3 字节）；
- 空消息只有头行，不追加空数据行；
- 单条消息超过 **500 KB** 时只显示前 500 KB，并在数据行末尾标注 `... (truncated, N bytes total)`；
- 日志区最多保留 500,000 个字符，超出后自动从头部裁剪，长时间运行不会无限占用内存；
- 握手日志同样以信息（黑色）记录，示例：

```
2026-12-31 12:03:44.050 Handshake: HTTP 101 Switching Protocols
2026-12-31 12:03:44.050 Response header: Upgrade: websocket
2026-12-31 12:03:44.050 Response header: Connection: Upgrade
2026-12-31 12:03:44.050 Response header: Sec-WebSocket-Accept: …
2026-12-31 12:03:44.052 Connected
```

### 2.1 JSON 模式（`Send format` 选 `JSON`）

`Send format` 下拉框有三项：`Hex` / `Text` / `JSON`。选择 `JSON` 时消息仍以 UTF-8 Text 帧发送，同时启用发送前 JSON 校验与日志格式化——相当于把 `Text` 与 JSON 辅助合并为一个选项，不需要再额外勾选复选框。

- **发送前校验**：点击 `Send` 时先按 JSON 语法校验输入；不合法则不发送，并在日志区给出红色提示，例如 `Invalid JSON at line 1, column 7: '}' is an invalid start of a value.`（行、列均从 1 开始，便于定位多行报文中的错误）；输入为空时仍按 `Send Data Cannot Be Empty` 提示；
- **发送内容原样**：校验通过后把**你输入的原始文本**按 UTF-8 发出，不会自动压缩或重新排版，字节数与输入一致；
- **日志美化**：收发日志中的 JSON 文本帧（`TX->` / `RX<-` 的数据行）会以两空格缩进、字段各占一行、中文不转义的形式显示，业务字段与嵌套结构一眼可辨；接收到的非 JSON 文本不受影响、按原样显示；数据行仍按发送蓝 / 接收绿着色，头行仍是黑色；
- 右侧提示与左侧输入框占位文字随选项变化：选 `JSON` 时提示为 `UTF-8 Text frame; JSON is validated and formatted in the log`（分三行显示），占位为 `Please enter JSON data, e.g. {"type":"ping"}`。

JSON 文本内含换行时，日志会按多行显示：只有头行带时间戳与 `[Text N bytes]`，格式化后的 JSON 整段在数据行内连续展示，这是正常现象。

### 3. 日志着色

| 颜色 | 内容 |
|---|---|
| 黑色 | 系统状态（`Connected`、`Handshake: …`、`Response header: …`、`Connection Closed`、`Connection Canceled`、`Server closed: …`）与收发头行（`TX->[Text 12 bytes]:` / `RX<-[Binary 6 bytes]:`） |
| 蓝色 | 发送数据行（头行下方的 `TX->` 数据内容） |
| 绿色 | 接收数据行（头行下方的 `RX<-` 数据内容） |
| 橙色（DarkOrange） | 告警（如跳过 TLS 证书校验的提示） |
| 红色 | 错误（URL 非法、连接失败、发送失败、协议解析错误等） |

### 4. 连接配置（Config）

点击 URL 右侧的**小齿轮**按钮打开 **WebSocket Settings** 对话框：

| 选项 | 说明 |
|---|---|
| **Subprotocol** | 可空。填写后通过 `Sec-WebSocket-Protocol` 请求子协议（如 `mqtt`、`graphql-ws`）；包含非法字符时对话框内直接提示原因 |
| **Headers** | 每行一个自定义请求头，格式 `Key: Value`（如 `Authorization: Bearer xxx`、`test: nihao`）；缺少冒号或键为空时提示出错行号；被运行时限制的请求头会提示具体原因；请求头随握手一并发送（名称不区分大小写），连接日志会以 `Request header (custom): Key: Value` 逐条记录，也可用服务端日志或抓包核对 |
| **Skip TLS certificate validation** | 默认关闭。仅对 `wss://` 生效，且**仅本次运行有效、不写入配置**；URL 为 `ws://` 时该选项置灰并提示不适用（置灰时保留之前为 `wss://` 勾选的值，切回 `wss://` 后仍生效） |

勾选跳过 TLS 校验并连接成功后，日志区顶部会有一条橙色告警 `Warning: TLS certificate validation is disabled for this session`，提醒你当前连接未校验证书。

---

## 三、应用场景

### 场景一：物联网设备与云平台联调

设备（DTU、边缘网关、采集模块）通过 WebSocket 连接云平台时，可用本插件模拟客户端或服务端观察方：

- 手工连接平台接入地址，验证 `Subprotocol` 与鉴权请求头是否填写正确；
- 直接粘贴设备上行的 JSON 消息（Text 帧），看平台是否回推数据；
- 观察平台下发的控制帧是 Text 还是 Binary，核对帧长度与内容。

### 场景二：工业网关 / 组态系统的 WebSocket 接口调试

部分组态软件、SCADA 网关、视觉相机与机器人控制器提供 WebSocket 接口（JSON 文本帧或自定义二进制帧）：

- 用 Hex 模式逐字节核对二进制帧格式与字节序；
- 用 Text 模式测试 JSON 指令、订阅主题与心跳报文；
- 对比"设备手册要求的帧格式"和"实际抓到的帧"，快速定位格式或编码差异。

### 场景三：Web 后端 / 推送服务开发调试

开发聊天、实时推送、行情、协同编辑等 WebSocket 服务时：

- 用本工具模拟浏览器客户端发起连接，单独排查握手、子协议与消息格式问题；
- 同时多开几个实例连接不同地址，验证服务端广播是否对所有连接都送达；
- 用 `Headers` 传入 Token 或自定义身份头，验证鉴权逻辑。

### 场景四：TLS 自签证书设备的现场调试

现场设备的 `wss://` 服务常使用自签证书。先在浏览器或系统中信任证书是最稳妥的做法；临时调试时，可在 Config 中勾选 `Skip TLS certificate validation` 快速确认问题是否出在证书校验上，日志中的橙色告警会持续提醒当前未校验证书。

### 场景五：教学与协议学习

学习 WebSocket 协议时，可以通过本插件直观观察：

- 连接建立后文本帧与二进制帧的差异；
- 服务端关闭时状态码（如 `1000 NormalClosure`）与描述；
- 大消息的截断提示与帧长度标注。

---

## 四、快速上手

### 第一步：打开插件

在良友工控助手主界面的左侧插件树中，找到 **WebSocket Client** 节点，双击或右键新建功能实例（可创建多个实例，如 `WebSocket Client_1`、`WebSocket Client_2`）。

### 第二步：填写 URL

在顶部 **URL** 输入框填写完整地址，例如：

| 示例 | 说明 |
|---|---|
| `ws://127.0.0.1:8080/ws` | 本机明文 WebSocket 服务 |
| `ws://192.168.1.100:9000/stream` | 局域网设备 / 网关 |
| `wss://iot.example.com:8443/path` | 加密 WebSocket 服务 |

未写端口时：`ws://` 默认 80，`wss://` 默认 443。

### 第三步：连接

点击绿色 **Connect** 按钮：

- 连接成功，日志区出现 `Connected`，`Send` 按钮变为可用；
- 连接失败，日志区出现红色 `Connect Failed: <原因>`，按钮恢复为 `Connect`；
- 想中止正在进行的连接，点击红色 **Cancel**。

连接示例（握手成功时的日志）：

```
2026-12-31 12:03:44.050 Handshake: HTTP 101 Switching Protocols
2026-12-31 12:03:44.050 Response header: Upgrade: websocket
2026-12-31 12:03:44.050 Response header: Connection: Upgrade
2026-12-31 12:03:44.052 Connected
```

握手被拒时（例如路径写错返回 404，或 Token 无效返回 403），日志中同样能看到服务端返回的状态行与响应头，随后才是 `Connect Failed:`：

```
2026-12-31 12:03:44.310 Handshake: HTTP 403 Forbidden
2026-12-31 12:03:44.310 Response header: X-Reject-Reason: harness
2026-12-31 12:03:44.312 Connect Failed: The server returned status code '403' when status code '101' was expected.
```

### 第四步：发送与接收

1. 在右侧 **Send format** 下拉框选择发送格式：
   - `Hex`（默认）：把输入当作十六进制字节，以 Binary 帧发送；
   - `Text`：以 Text 帧发送，载荷固定为 UTF-8；
   - `JSON`：以 UTF-8 Text 帧发送，发送前校验 JSON，日志中格式化显示；
2. 在左侧多行输入框输入要发送的内容（占位提示会随格式切换）；
3. 点击右下角 **Send**；
4. 日志区中出现两行一组记录：黑色头行 `TX->[Binary 6 bytes]:`，下一行蓝色数据 `010300000001`；随后是对端的绿色接收记录。

示例（`Hex` 与 `Text` 两种发送方式与回显）：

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

> 头行格式与 TCP Client 的 `TX->[N bytes]:` / `RX<-[N bytes]:` 一致，只是括号里多了帧类型 `Text` / `Binary`；`N` 是消息总字节数（“hello 世界”的 UTF-8 恰好 12 字节）。

### 第五步：断开与关闭

点击红色 **Disconnect** 断开连接；关闭页签或删除功能节点时，插件会先发送 Close 帧（最多等 2 秒）再释放连接。

---

## 五、功能详解

### 界面布局

```
┌───────────────────────────────────────────────────────────┐
│  URL [ws://host:port/path or wss://...          ] [⚙] [Connect] │
├───────────────────────────────────────────────────────────┤
│  日志区（按帧记录收发、握手与状态）                          │
│  2026-12-31 12:03:44.050 Handshake: HTTP 101 Switching…   │
│  2026-12-31 12:03:44.052 Connected                        │
│  2026-12-31 12:03:46.010 TX->[Binary 6 bytes]:            │
│  010300000001                                             │
│  2026-12-31 12:03:46.212 RX<-[Binary 6 bytes]:            │
│  010300000001                                             │
├───────────────────────────────────┬───────────────────────┤
│ Please enter hex data, e.g. ...   │  Send format          │
│                                   │  [ Hex            ▼ ] │
│        左侧：多行发送输入区          │  Hex data:            │
│        （Watermark 随格式变化）      │  spaces, commas and   │
│                                   │  0x prefixes are …    │
│                                   │  ┌─────────────────┐  │
│                                   │  │      Send       │  │
│                                   │  └─────────────────┘  │
└───────────────────────────────────┴───────────────────────┘
```

发送区布局与 **TCP Client 一致**：左侧是占满剩余宽度的多行输入面板（`panelInput` / `txtSend`，`Dock = Fill`，带 Watermark），右侧是固定 229 px 宽的发送面板（`panelSend`，`Dock = Right`，圆角与边框同 TCP Client），自上而下依次为 `Send format` 标签、下拉框、灰色提示文字、底部宽 `Send` 按钮（200×35）。

### 发送区说明

- **Send format 下拉框**（位于右侧面板顶部，对应 TCP Client 的 Encoding 下拉位置）：可选 `Hex`（默认）/ `Text` / `JSON`，切换后左侧输入框的 Watermark 与下拉框下方的灰色提示同步变化；
  - `Hex` → 以二进制帧（Binary）发送；占位 `Please enter hex data, e.g. 01 03 00 00`；提示 `Hex data: spaces, commas and 0x prefixes are ignored`；
  - `Text` → 以文本帧（Text）发送，载荷固定为 UTF-8；占位 `Please enter the text to send`；提示 `UTF-8 Text frame (RFC 6455)`；
  - `JSON` → 同样以 UTF-8 Text 帧发送，但发送前校验 JSON、日志中格式化显示；占位 `Please enter JSON data, e.g. {"type":"ping"}`；提示 `UTF-8 Text frame; JSON is validated and formatted in the log`；
- **Hex 模式清洗规则**：空格、制表符、换行、逗号、`-`、`:` 以及 `0x` 前缀会被自动忽略，方便直接粘贴报文；清洗后字符个数为奇数时提示 `Hex Length Error: odd character count (N)`；出现非十六进制字符时提示 `Invalid Hex Character 'x' At Position N`（位置从 1 开始）；
- **Text / JSON 模式**：文本按 UTF-8 编码后作为 Text 帧发送，数据行按 UTF-8 解码显示；`JSON` 模式下发送前校验 JSON 语法（错误给出行、列），收发日志中的 JSON 文本自动缩进美化，发送的文本本身保持原样；
- 未连接时 `Send` 按钮不可用；输入框为空时点击 `Send` 不发送也不报错；
- 发送失败（连接已断开等）会在日志中给出 `Send Failed: <原因>`；
- 本插件**不提供 Encoding 编码下拉**（原因见 §2 与 FAQ Q11）：Text 帧按标准只能是 UTF-8；需要发送 GBK 等旧编码字节时，请把文本转码成字节后用 `Hex` 模式发送。

### 握手响应日志

每次握手结束（无论成功还是被拒绝），日志区会在 `Connected` 或 `Connect Failed` 之前插入：

- `Handshake: <状态行>`：常见状态码带标准原因短语，如 `Handshake: HTTP 101 Switching Protocols`、`Handshake: HTTP 403 Forbidden`、`Handshake: HTTP 404 Not Found`；不常见状态码显示为 `HTTP <code>`；
- `Response header: <名称>: <值>`：响应头逐条各占一行（如 `Upgrade`、`Connection`、`Sec-WebSocket-Accept`、`Sec-WebSocket-Protocol`、服务端自定义头与 `Set-Cookie`）。

这些信息来自 `ClientWebSocket.Options.CollectHttpResponseDetails`；握手成功后即释放响应头引用，长连接期间不保留。握手失败（如 403）时的状态行与响应头同样有效，是排查“路径 / Token / 子协议不对”的第一手依据。

连接发起前还会先记录本次随握手发送的**自定义**请求头：`Request header (custom): <Key>: <Value>`（每个自定义请求头一行，仅包含 Config → Headers 中配置的项）。Host、Upgrade、Connection、Sec-WebSocket-Key、Sec-WebSocket-Version 等标准握手头由 `ClientWebSocket` 运行时自动生成且不对外暴露，不会出现在日志里——所以只配置了一个自定义头时这里只有一行，属正常现象。`Request header (custom):` 是客户端发给服务端的**请求头**，`Response header:` 才是服务端返回的**响应头**；自定义请求头不会出现在响应头里（除非服务端主动回显）；子协议不单独打印，握手成功后的 `Response header: Sec-WebSocket-Protocol` 可核对协商结果。

### 日志区说明

- 收发记录由**头行 + 数据行**组成：头行以 `yyyy-MM-dd HH:mm:ss.fff` 开头，形如 `TX->[Text 12 bytes]:` 或 `RX<-[Binary 6 bytes]:`（与 TCP Client 的 `TX->[N bytes]:` / `RX<-[N bytes]:` 同风格，括号里多一个帧类型）；数据行另起一行、不带时间戳、发送蓝色 / 接收绿色；
- 方向：`TX->` 为发送，`RX<-` 为接收；
- 类型与长度：`[Text N bytes]` / `[Binary N bytes]`，N 为该条消息**总字节数**（UTF-8 中文一个汉字通常占 3 字节）；
- 内容为空的消息只输出头行；
- 数据内容本身含换行时按原样换行显示（只有头行带时间戳）；
- 日志区字体、字号与 TCP Client 一致（Microsoft YaHei UI 10.5 pt），与 TCP / UDP 等插件相同可选中复制，也可按 `Ctrl+A` 全选后按 `Delete` 删除（删除后新日志仍正常追加）；鼠标选中日志后按 `Ctrl+C` 可复制，方便粘贴到工单或聊天窗口。

---

## 六、进阶用法与技巧

1. **先扫端口再连接**：用 Network Scanner 确认目标设备的端口确实开放，避免把"端口没开"误判成"WebSocket 路径错"；
2. **路径与查询串写全**：WebSocket 服务端往往按路径区分业务（如 `/ws/device`、`/v1/stream?token=…`），只写 `ws://host:port` 容易得到 403 / 404；
3. **子协议要与服务端一致**：部分服务端要求客户端必须声明 `Sec-WebSocket-Protocol`（如 `mqtt`、`graphql-transport-ws`），否则直接拒绝握手；在 Config 的 `Subprotocol` 中填写即可；
4. **鉴权头用 Config 的 Headers**：浏览器外的客户端可以自由携带请求头（如 `Authorization: Bearer xxx`、`X-Device-Id: 001`），注意请求头只保存在内存，关闭实例后需重新填写；
5. **核对字节数**：头行里的 `N bytes` 是排查编码问题的第一线索——`Text` 模式下“你好”固定显示 `[Text 6 bytes]`（UTF-8）；若改用 `Hex` 发送 GBK 字节 `C4 E3 BA C3`，则显示 `[Binary 4 bytes]`。如果对端收到的中文是乱码，先看头行的帧类型与字节数是否符合对方预期；
6. **先看握手响应**：连接失败时不要只看最后一行 `Connect Failed:`，它上方的 `Handshake: HTTP 403` / `Response header: …` 往往直接指出原因（例如服务端要求 `Sec-WebSocket-Protocol`，或者网关在头里给了拒绝原因）；
7. **JSON 调试技巧**：`Send format` 选择 `JSON`，日志会把回显按字段逐行缩进展开；若发送前提示 `Invalid JSON at line x, column y`，按行列检查即可（常见问题是多余逗号、单引号、未加引号的键名）；
8. **大消息截断是正常的**：单条超过 500 KB 时会显示 `... (truncated, N bytes total)`，`N` 为真实总字节数，说明消息本身完整收发，只是日志预览被截断；
9. **多开对比**：同一服务端开两个实例，一个订一个发（或两个客户端互相看广播），验证服务端推送逻辑；
10. **排查 TLS 问题**：`wss://` 连接报 `TLS handshake failed` 时，先怀疑证书链或域名不匹配；临时勾选 `Skip TLS certificate validation` 若可连上，即可确认是证书校验问题（仅用于定位，不建议长期开启）。

---

## 七、技术原理（面向专业技术人员）

### 通信模型

本插件基于 .NET 内置的 `System.Net.WebSockets.ClientWebSocket` 实现（零新增第三方包），用 `Helpers/WebSocketSession` 把连接、接收循环、关闭与释放收拢为一个轻薄封装，窗体只负责状态机与界面展示：

```
FrmWebSocketClient（状态机 / 发送区 / 日志区）
   │  Connect(url, options)
   ▼
WebSocketSession（封装 ClientWebSocket）
   │  ├─ ConnectAsync：10 秒超时 + 取消令牌；采集握手响应到 Handshake
   │  ├─ ReceiveLoopAsync：8 KB 缓冲循环 ReceiveAsync，累积至 EndOfMessage
   │  └─ SendAsync：信号量串行化 SendAsync（EndOfMessage=true）
   ▼
事件：FrameReceived / ClosedByServer / ErrorOccurred
   ▼
日志通道 SmartBoundedChannel<DataLog> → LogChannelPump（60 ms 合并）→ UIRichTextBoxLogWriter
```

### 关键设计点

- **接收循环与分片消息**：WebSocket 一帧消息可能被拆成多个分片到达；接收循环用 8 KB 缓冲区反复 `ReceiveAsync`，直到 `EndOfMessage` 为 `true` 才把完整消息作为一条日志输出；
- **超时与取消**：连接使用 `CancellationTokenSource.CancelAfter(10s)` 兜底，超时抛出 `TimeoutException` 并给出 `timed out after 10 s`；连接中点 Cancel 则通过 `Abort()` 中止底层套接字使 `ConnectAsync` 立即失败；
- **保活**：`KeepAliveInterval = 30s`，由 `ClientWebSocket` 自动收发 PING/PONG，不产生日志噪音；
- **关闭顺序**：主动断开统一走「发送 Close 帧（`CloseOutputAsync`，最多等 2 秒）→ 等待接收循环退出 → `Dispose`」，避免与并发的 `ReceiveAsync` 共用 `CloseAsync` 产生竞态；窗体关闭或释放时同样先 `CloseAsync` 再 `Dispose`，`Dispose` 幂等并从 `FormClosing` 与 `Disposed` 双重兜底；
- **可读错误映射**：连接异常沿 `InnerException` 链找到 `SocketException` / `AuthenticationException` 等根因，映射为：
  - `Connect Failed: connection refused (host:port)`
  - `Connect Failed: DNS resolution failed for host`
  - `Connect Failed: TLS handshake failed (...)`
  - `Connect Failed: timed out after 10 s`
  - `Connect Failed: network unreachable` / `connection blocked by firewall or policy` / `connection reset by remote host`
  - 握手被拒（如服务端返回 403）：`Connect Failed: The server returned status code '403' when status code '101' was expected.`
- **握手响应采集**：连接前设置 `Options.CollectHttpResponseDetails = true`，连接结束后（成功与失败两种路径）读取 `HttpStatusCode` 与 `HttpResponseHeaders` 快照为 `HandshakeInfo`。运行时在 `ConnectAsync` 失败时也会先采集响应再抛异常、`Dispose` 不会清空这两个属性，所以 403 这类拒绝握手同样能展示状态行与响应头；连接成功后立即将 `HttpResponseHeaders` 置空，避免长连接期间一直持有响应头集合；
- **设置校验**：子协议与请求头在对话框内先用临时 `ClientWebSocket` 试探 `AddSubProtocol` / `SetRequestHeader`，把运行时限制（非法字符、受限头）提前变成对话框内的可读错误，而不是等到连接时才失败；
- **发送格式语义**：`Send format` 下拉框的 `Hex` / `Text` / `JSON` 三项对应字段快照 `_sendFormat`（`SendFormat` 枚举）；`Text` 与 `JSON` 都以 Text 帧发送且固定 UTF-8，`JSON` 额外启用 `JsonText.TryValidate`（拦截非法 JSON）与日志美化，`Hex` 直接清洗为字节并以 Binary 帧发送；不设 Encoding 编码下拉（WebSocket 的 Text 帧没有编码选择余地，旧编码字节只能走 Binary 帧，由 Hex 模式手工发送）；
- **发送区布局（对齐 TCP Client）**：`splitContainer2.Panel2` 左为 `panelInput`（Dock Fill，内含 Dock Fill 的 `txtSend`，Watermark 按格式切换 `Please enter hex data…` / `Please enter the text to send` / `Please enter JSON data…`），右为 `panelSend`（Dock Right，229×220，`RadiusSides = RightTop|RightBottom`、`RectSides = Top|Right|Bottom`，内含 `Send format` 标签、`UIComboBox` `comSendMode`（199×29）、折行提示 `lblSendHint` 与 200×35 的 `Send` 按钮）；下拉选项在 `Load` 中填充并在变化时同步 `_sendFormat`、Watermark 与提示；
- **JSON 校验与美化（`Helpers/JsonText`）**：基于 `System.Text.Json`，`TryValidate` 用 `JsonDocument.Parse` 捕获 `JsonException`，把 `LineNumber` / `BytePositionInLine` 换算成从 1 开始的行列并去掉异常消息尾部自带的定位后缀；`TryFormat` 用 `Utf8JsonWriter`（`Indented = true`、`JavaScriptEncoder.UnsafeRelaxedJsonEscaping`）输出两空格缩进、中文不转义的美化文本，仅用于日志显示，发送载荷始终是用户输入的原样文本。`JSON` 不再由独立复选框控制，而是 `Send format` 下拉框的第三项，选中即同时代表「Text 帧 + JSON 校验/美化」；
- **日志两行结构与同批入队**：`EnqueueFrame` 先写黑色信息头 `TX->[Text 12 bytes]:` / `RX<-[Binary 6 bytes]:`（与 TCP Client 的 `TX->[N bytes]:` 同口径，仅多帧类型），再写蓝色 / 绿色数据行（`DataLog.ToSendLog` / `ToReceLog`）。发送完成回调与接收事件在不同线程，两次 `TryWrite` 可能被另一方向插队，因此头行与数据行在 `lock (_logGate)` 内连续入队，保证头尾不错位；收发两组之间仍可能因回显极快而先出现 `RX<-`；Binary 数据行按无分隔的大写 Hex 输出（如 `010300000001`），与 TCP / UDP 所用的 `SmartConvert.ByteArrayToHexString` 同口径；
- **异步日志**：日志通过有界通道（`SmartBoundedChannel<DataLog>`）投递，异步打印任务每 60 ms 合并刷新一次 `UIRichTextBox`；日志区上限 500,000 字符，单条消息展示上限 500 KB。单条接收消息上限 64 MB（超限中止连接并报 `Message Too Large`）；JSON 日志美化只处理不超过 64 KB 的负载，更大的文本帧按原文展示。窗体关闭或退出时直接中止套接字释放，不在 UI 线程等待关闭握手（优雅关闭仅用于主动点击 Disconnect）。

### 数据流

```
[发送框文本] ──Hex 清洗 / Text: UTF-8──> byte[] ──SendAsync(Binary|Text)──> 网络
[网络] ──ReceiveAsync 累积至 EndOfMessage──> byte[] ──Text: UTF-8（可选 JSON 美化） / Binary: Hex──> 头行 TX->/RX<- + 数据行
```

---

## 八、常见问题（FAQ）

**Q1：连接失败都会显示哪些原因？**
日志区红色提示会给出可读原因，例如：

| 日志 | 含义 |
|---|---|
| `Connect Failed: connection refused (host:port)` | 端口未监听或被拒绝 |
| `Connect Failed: DNS resolution failed for host` | 域名解析失败（检查拼写 / 网络 / DNS） |
| `Connect Failed: TLS handshake failed (...)` | `wss://` 证书校验失败（证书过期、域名不匹配、自签未信任） |
| `Connect Failed: timed out after 10 s` | 10 秒内未完成连接（网络不通、服务端未响应握手） |
| `Connect Failed: The server returned status code '403' ...` | 服务端拒绝升级握手（路径、Token 或子协议不对） |
| `Unsupported URL Scheme: http (expected ws:// or wss://)` | URL 协议不是 `ws://` / `wss://` |
| `Invalid URL: missing scheme (use ws:// or wss://)` | URL 未写协议头 |

握手被拒（如 403 / 404）时，红色错误行上方还会先出现 `Handshake: HTTP 403 Forbidden` 与 `Response header: …`，可据此判断是路径、Token 还是子协议问题。

**Q2：为什么发送了消息，日志里只有 `TX->` 头行没有 `RX<-`？**
`TX->[Text 12 bytes]:` 只表示客户端已把消息交给底层连接发送，是否回显取决于服务端；部分服务端只在订阅、鉴权或特定路径下才推送数据。可先用公开的回显服务或自建一个回显服务验证你的收发链路。

**Q3：接收到的中文显示乱码？发送中文该选什么编码？**
接收的文本帧固定按 UTF-8 解码（WebSocket 标准规定），文本帧本身也只能是 UTF-8。如果服务端把 GBK/GB18030 字节放进文本帧，中文会乱码——请让服务端按 UTF-8 发送文本帧，或改用二进制帧接收（本插件会按 Hex 显示）。发送方向：`Text` 固定 UTF-8；若对端按 GBK 等旧编码解释**二进制帧**，请把文本先转成 GBK 字节（如“你好”为 `C4 E3 BA C3`），再用 `Hex` 模式发送，日志会显示 `TX->[Binary 4 bytes]:` 与对应 Hex 字节。

**Q4：Hex 模式发送时提示 `Hex Length Error` 或 `Invalid Hex Character`？**
`Hex Length Error: odd character count (N)` 表示去掉空格等分隔符后十六进制字符个数为奇数（每个字节需要 2 个十六进制字符）；`Invalid Hex Character 'x' At Position N` 表示第 N 个清洗后字符不是 `0-9`、`a-f`、`A-F`。空格、逗号、`-`、`:`、`0x` 前缀与换行都会被自动忽略，不需要手动删除。

**Q5：为什么日志里某条消息后面有 `... (truncated, N bytes total)`？**
单条消息超过 500 KB 时，日志只显示前 500 KB 以避免界面卡顿，`N` 是消息真实总字节数（说明分片拼接本身是完整的）。同理，日志区累计超过 500,000 字符时最早的日志会被自动裁剪。

**Q6：Config 里的设置会被保存吗？**
不会。子协议、自定义请求头、跳过 TLS 校验都只保存在当前内存中，关闭插件页签或重新打开程序后需要重新填写；其中跳过 TLS 校验也只影响本次连接，不修改系统证书信任设置。

**Q7：`ws://` 时为什么跳过 TLS 校验是灰色的？**
明文 `ws://` 没有 TLS 握手，跳过证书校验没有意义，因此该选项置灰并提示 `Not applicable to ws:// connections`。只有 URL 为 `wss://` 时才可勾选；在 `ws://` 下点击 OK 不会清掉之前为 `wss://` 勾选的值，切回 `wss://` 后仍然生效。

**Q8：断线后会自动重连吗？**
本版本不提供自动重连。服务端关闭或网络断开后状态自动复位为未连接，日志会显示 `Server closed: …` 或 `Connection Lost: …`，需要重新点击 Connect。连接配置仍保留在内存中，无需重新填写。

**Q9：支持压缩扩展（permessage-deflate）或 MQTT over WebSocket 专用界面吗？**
不支持。本插件是通用 RFC 6455 客户端，不启用压缩扩展，也不为上层协议（MQTT、STOMP、Socket.IO 等）提供专用界面；上层协议的手工调试可以用 Text / Hex 帧直接模拟（必要时在 Config 中填写对应 `Subprotocol`）。

**Q10：一个实例能同时连多个地址吗？**
不能。一个功能实例对应一条连接；需要同时连接多个服务端时，在插件树上新建多个 `WebSocket Client` 实例即可，各实例完全独立。

**Q11：为什么没有 Encoding 编码下拉？我想用 GBK 发文本怎么办？**
RFC 6455 规定 Text 帧的载荷必须是合法 UTF-8，服务端收到非 UTF-8 的 Text 帧通常直接按协议错误（1007）断开，所以 Text 帧没有编码选项，固定按 UTF-8 发送；保留编码下拉只会让人误以为 Text 可以换编码。TCP / UDP / 串口等字节流插件有 Encoding 下拉是因为裸字节流没有帧类型约束，WebSocket 则不同。如果对端（多为老设备或老网关）期望的是 GBK / ANSI 编码的字节，请先把文本转成对应编码的字节，再用 `Hex` 模式发送（例如“你好”的 GBK 字节 `C4 E3 BA C3` → 日志显示 `TX->[Binary 4 bytes]:`）。

**Q12：JSON 选项会修改我发送的内容吗？会校验接收到的 JSON 吗？**
不会修改。`JSON` 是 `Send format` 下拉框的第三项，选中后等价于「以 UTF-8 Text 帧发送 + 开启 JSON 辅助」，做两件事：① 发送前用 `System.Text.Json` 校验输入是否为合法 JSON，不合法时不发送并给出 `Invalid JSON at line x, column y: …`；合法则把**原始输入**按 UTF-8 发出（不压缩、不重排）。② 日志显示时，把收发两端能解析为 JSON 的 Text 帧内容格式化为两空格缩进、中文不转义的易读排版；解析失败的内容（例如不完整的半截文本）按原样显示。

**Q13：握手日志里的响应头为什么不是完整的原始 HTTP 响应？**
`ClientWebSocket` 只通过 `HttpStatusCode` 与 `HttpResponseHeaders` 暴露响应状态码与响应头，不提供原始 HTTP 响应字节，因此日志按 `Handshake: <状态行>` 与逐条 `Response header: <名称>: <值>` 展示，不会包含 HTTP 版本号与原始头顺序。状态码按标准原因短语显示常见值（101 / 200 / 301 / 302 / 307 / 308 / 400 / 401 / 403 / 404 / 405 / 408 / 426 / 429 / 500 / 502 / 503 / 504），其余显示 `HTTP <code>`。

**Q14：为什么 `TX->` 组有时排在对应的 `RX<-` 组后面？**
`TX->` 在底层发送完成后才写入日志，如果服务端回显极快，`RX<-` 组可能先被日志通道刷新出来。这不代表发送顺序异常，以服务端实际收到的消息为准；发送失败时不会留下虚假的 `TX->`。头行与数据行始终成对相邻（实现中用日志锁保证连续入队），不会出现“TX 头下面跟着 RX 数据”的错位。

**Q15：为什么每条收发记录是两行，而不是一行？**
与 TCP Client、UDP、串口等插件保持一致：头行（`TX->[Text 12 bytes]:` / `RX<-[Binary 6 bytes]:`）用黑色给出时间、方向、帧类型和字节数，数据行单独着色（发送蓝、接收绿），长数据或格式化后的 JSON 不会挤在头行里，便于阅读与复制。

---

## 九、与其他插件协同使用

| 插件 | 协同方式 |
|---|---|
| Network Scanner | 先用端口扫描确认目标主机与端口开放，再用 WebSocket Client 连接，避免把网络问题误判为协议问题 |
| TCP Client | 对比裸 TCP 与 WebSocket 的握手和收发行为，排查网关 / 代理层差异（两者日志均为 `TX->[N bytes]:` 头行 + 数据行） |
| Modbus Master | 设备同时提供 WebSocket 接口时，用 Modbus Master 读寄存器、用 WebSocket Client 收平台推送，互相对照 |
| Serial Monitor | 串口转 WebSocket 网关联调：一端串口、一端 WebSocket，双向验证转发逻辑 |

---

## 十、适用人群

- **物联网工程师**：设备端与云平台之间的 WebSocket 上行 / 下发联调；
- **工控工程师**：组态网关、视觉相机、机器人控制器的 WebSocket 接口调试；
- **Web / 后端开发者**：WebSocket 服务端握手、子协议、消息格式与广播逻辑调试；
- **测试与现场运维**：快速确认端口、路径、鉴权头与证书校验问题；
- **技术爱好者**：用最直观的方式观察 WebSocket 帧与关闭状态码。

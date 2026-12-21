# Super Toolbox（超级工具箱）

> 日常编码转换工具箱 —— 汇聚字符串、十六进制、数值、URL、Base64、JWT、JSON / XML 等常用编解码与格式转换工具，一次选择、即时转换。
> 面向工控调试、协议开发、接口联调与日常开发中高频出现的"小转换"需求。

---

## 一、总体概览

**Super Toolbox** 是良友工控助手（ICMaster）内置的超级工具箱，把开发与调试中高频使用的**编码转换、格式处理**能力集合到一个窗口。

在工控与软件开发中，总有一些"小事"让人反复折腾：报文要转成 Hex 看、Hex 要还原成字符串、中文要 URL 编码、Token 想看看里面是什么……每次都要打开在线工具、装一个软件、或者写一段脚本。Super Toolbox 把这些全部内置：

- **Text Tools 页签**：18 种文本与编码类转换（含 JSON / XML 格式化与压缩），下拉选择、一键执行；
- **Number Tools 页签**：整型、浮点型数值与 Hex 互转，支持 9 种数值类型与大端/小端字节序；
- 支持多种**字符编码**（UTF-8 / ASCII / Unicode / UTF-16BE / Latin-1 / GBK / ANSI，ANSI 指向系统代码页）；
- 结果区彩色显示（信息黑、结果蓝、错误红）；
- 即开即用，无需联网、无需安装额外工具。

### 特性速览

| 特性 | 说明 |
|---|---|
| 双页签 | Text Tools（文本/编码）+ Number Tools（数值） |
| 18 种转换 | 字符串↔Hex、大小写、空格、长度、URL、Base64、JWT、JSON / XML 格式化与压缩 |
| 数值转换 | Hex ↔ 数值，9 种类型 + 大端/小端字节序 |
| 多编码支持 | UTF-8 / ASCII / Unicode / UTF-16BE / Latin-1 / GBK (CP936) / ANSI（系统代码页，简中为 CP936） |
| 一键执行 | 选择转换类型 → 输入 → 执行 |
| 彩色结果 | 信息/结果/错误分色显示，清晰易读 |
| 即时反馈 | 非法输入提示错误，不静默失败 |
| 即开即用 | 离线可用，转换逻辑全部本地完成 |
| 多开实例 | 可同时打开多个工具箱实例，并行处理多组互不相干的转换 |

---

## 二、核心特性

### 转换类型一览

| 转换 | 说明 | 典型用途 |
|---|---|---|
| Hex → Text | Hex 字符串 → 可见字符串 | 报文还原为文本 |
| Text → Hex | 字符串 → Hex 字符串 | 文本转为报文 |
| Text → Base64 | 文本 → Base64 | 文本编码 |
| Base64 → Text | Base64 → 文本 | Base64 解码 |
| Hex → Base64 | Hex → Base64 | 字节数据转 Base64 |
| Base64 → Hex | Base64 → Hex | Base64 还原为字节 |
| To Upper Case | 转大写 | Hex/字母统一大写 |
| To Lower Case | 转小写 | Hex/字母统一小写 |
| Add Spaces | 每 2 个字符加空格 | Hex 报文分段显示 |
| Remove Spaces | 移除全部空格/换行 | 清理粘贴的 Hex |
| Get Length | 获取长度 | 计算字符/Hex 长度与折半长度 |
| URL Encode | URL 编码 | 中文/特殊字符 URL 转义 |
| URL Decode | URL 解码 | URL 编码还原 |
| JWT Decode | JWT 解码 | 查看 Token 的 Header 与 Payload |
| JSON Format | JSON 格式化 | 接口报文按两空格缩进排版 |
| JSON Minify | JSON 压缩 | 去掉多余空白，压成单行 |
| XML Format | XML 格式化 | 配置文件 / 报文按两空格缩进排版 |
| XML Minify | XML 压缩 | 去掉元素间排版空白，压成单行 |

> 命名口径：**格式互转**一律写成 `源 → 目标`（前 6 项，紧邻排列，便于按目标格式查找）；**按格式名索引的处理**写成「格式名 + 操作」（`URL Encode` / `URL Decode` / `JWT Decode` / `JSON Format` / `XML Minify` …）；**文本处理**用动词开头（`To…` / `Add…` / `Remove…` / `Get…`）。文本一侧统一叫 `Text`，与 Cipher Toolkit 的 `Data: Text / Hex` 同词。新增的 JSON / XML 四项追加在末尾，既归入「按格式名处理」一组，也不打乱既有 14 项的序号与习惯位置。

### 1. 字符串与 Hex 互转

工控调试中最常用的转换：

- **Hex → Text**：`01 03 00 00` → 还原为可见字符串（按所选编码）；
- **Text → Hex**：`hello` → `68656c6c6f`（按所选编码转字节再转 Hex）。

> 注意：Hex 转字符串时，无法显示的控制字符会以不可见/特殊形式出现，这是正常现象。

### 2. Hex 格式化

- **Add Spaces**：先清理空白与分隔符，再每两个字符插入空格，把 `01030000` 变成 `01 03 00 00`——报文阅读、粘贴到 Modbus Parse 前的标准格式化；对已经带空格的报文再执行也不会被切碎；
- **Remove Spaces**：只移除空白（半角/全角空格、制表、换行），把多行粘贴的报文压成一行，便于继续处理；`0x` 前缀与 `,`、`-`、`:` 等分隔符会保留，后续转换仍会自动忽略它们。

### 3. URL 编解码

- **URL Encode**：`温度 25℃` → `%E6%B8%A9%E5%BA%A6%2025%E2%84%83`；
- **URL Decode**：还原为原文。
- 适用于 HTTP 接口调试、查询参数构造、日志中的 URL 分析。

### 4. Base64 编解码

- 文本 ↔ Base64：`hello` ↔ `aGVsbG8=`；
- Hex ↔ Base64：字节数据（如报文）直接转 Base64（如作为 JSON 字段传输）；
- 适用于接口数据传递、Token/证书文本、图片字节等场景。

### 5. JWT 解码

- 输入 JWT（`xxxxx.yyyyy.zzzzz`），一键解析出 **Header** 与 **Payload** 的 JSON 内容；
- 快速查看 Token 中的签名算法、过期时间（exp）、用户信息等；
- 注意：JWT Decode 仅解码（不验证签名），用于查看内容而非安全校验。

### 6. 大小写与长度

- To Upper Case / To Lower Case：统一 Hex 或字母大小写；
- Get Length：**合法 Hex** 按归一化后的 Hex 位数显示长度（位数、X4 十六进制、折半长度=字节数、16 位字数）——构造协议帧长度字段时非常实用，空格与换行不影响结果；**其他任意文本**（如 JWT）按字符数显示，中间的空白计入长度，只忽略首尾空白。

### 7. 数值与 Hex 互转（Number Tools 页签）

工控报文里最常见的需求：把一段 Hex 解成真正有意义的工程量，或者反过来把工程量打包成报文。**Number Tools** 页签专为此设计，与文本类转换分区互不干扰。

| 配置项 | 说明 |
|---|---|
| Select | `Hex → Number`（Hex → 数值）/ `Number → Hex`（数值 → Hex） |
| Type | `byte` / `short` / `ushort` / `int` / `uint` / `long` / `ulong` / `float` / `double` 共 9 种 |
| Endian | `Big-Endian`（大端）/ `Little-Endian`（小端），默认大端；Type 默认 int |

- **Hex → Number**：按所选类型与字节序把 Hex 串依次解成数值列表，逗号分隔输出；输入中的空格、制表符与换行会自动忽略，字节数不足一组的尾部数据会被忽略并给出提示；
- **Number → Hex**：把一组数值打包成以空格分隔的 Hex 串；多个数值可用逗号、分号或空格分隔一次批量转换，整型还支持 `0x` 前缀的十六进制写法（如 `0x0064`）；
- 输入为空、字符数为奇数、含非法 Hex 字符、字节数少于类型所需长度、数值超出类型范围等，都会给出明确错误提示而非静默失败。

典型用法：Modbus 保持寄存器读回 `43 66 00 00`，按 `float` + 大端解出 `230.0`；反过来输入 `230.0, 25.5` 按 `float` 即可拼出可直接下发的报文字节。

### 8. JSON / XML 格式化与压缩（Text Tools）

接口联调、协议配置与日志排查中常见的「一坨 JSON / XML 看不清」：

- **JSON Format**：按 2 空格缩进重排；数字字面量（`1.0`、超大数）与重复键原样保留，中文与 `<`、`&` 等符号不转义成 `\uXXXX`；
- **JSON Minify**：去掉全部非必要空白，压成单行；
- **XML Format**：按 2 空格缩进重排；原文档带 `<?xml ...?>` 声明时原样保留在首行；
- **XML Minify**：去掉元素之间的排版空白与换行，压成单行；声明存在时保留在最前；
- 两项均**不读 Encoding**：编码下拉自动置灰，输出始终是 Unicode 文本；
- 输入为空给出 `Warning: input is empty`；JSON / XML 语法非法（尾随逗号、注释、单引号、标签不匹配、多个根元素等）以红色显示 `Invalid JSON: …` / `Invalid XML: …`，并带解析器给出的行列位置；
- **XML 空白口径**：只清理「纯元素内容」里的排版空白——混合内容（如 `<p>Hello <b>a</b> !</p>`）、纯文本节点（含 `<v>   </v>` 这种全空白字段值）、CDATA 与 `xml:space="preserve"` 作用域内的空白一律保留，不会改掉字段值；
- **DTD 禁止**：带 `<!DOCTYPE>` 的输入按非法 XML 报错（防实体炸弹 / XXE）；JSON 嵌套上限 256 层（解析与输出两侧同值），超出报 `Invalid JSON: … maximum configured depth of 256`。

> 实现直接使用 .NET 内置的 `System.Text.Json` 与 `System.Xml.Linq`，未新增 NuGet 包；全部本地计算。

---

## 三、应用场景

### 场景一：工控报文处理（核心场景）

设备通信调试中来回切换"文本 ↔ Hex"：

- 设备返回的 Hex 报文，选 `Hex → Text` 看可读内容；
- 要把文本指令发给设备，选 `Text → Hex` 转成报文；
- Add Spaces 格式化报文 → 粘贴到 Modbus Parse / 发送工具；
- Remove Spaces 清理从日志复制的多行 Hex。

### 场景二：接口联调与数据传递

- 中文参数 → URL Encode 构造请求；
- 日志中的 URL → URL Decode 还原可读内容；
- 字节数组（报文、图片）用 `Hex → Base64` 放入 JSON 传输；
- 对接方返回的 Base64 用 `Base64 → Hex` 还原原始字节分析。

### 场景三：JWT 调试

对接带 JWT 认证的接口时：

- 用 JWT Decode 查看 Token 内容，确认过期时间与权限声明；
- 快速排查"Token 无效"是签名问题还是内容问题（解码可见内容，签名校验需用公钥）。

### 场景四：日常开发小工具替代

不再打开在线转换网站（还担心数据泄密），Super Toolbox 全部本地完成：大小写转换、长度计算、Base64、URL 编解码等。

### 场景五：协议字段构造

用 **Get Length** 计算报文长度（含折半长度=字节数），填入协议长度字段；用 To Upper Case 统一大小写风格，保持报文一致性。

### 场景六：寄存器数值换算（Number Tools）

设备返回的温度、压力、流量多为 float/double 或多寄存器拼接的 32/64 位整型：

- 把报文中的 Hex 数据段粘到 Number Tools，按 float / double / int 等类型与大端/小端组合解出工程值；
- 反过来把要下发的设定值打包成 Hex 报文，配合 Modbus Master 写寄存器或 TCP/UDP/串口工具直接发送；
- 多寄存器数据一次解出多个值，比逐个心算快得多，也能快速验证设备字节序约定。

---

## 四、快速上手

### 第一步：打开插件

在主界面插件树中找到 **Super Toolbox**，创建功能实例。

### 第二步：选择转换类型

- 文本 / 编码类转换：在 **Text Tools** 页签的 **Select** 下拉框中选择（如 `Hex → Text`）；
- 数值类转换：切到 **Number Tools** 页签，在 **Select** 中选择 `Hex → Number` 或 `Number → Hex`，再按需指定 **Type**（数值类型）与 **Endian**（字节序）。

### 第三步：输入内容

在输入框填入源数据：

- Hex 类转换：粘贴 Hex 字符串（空格会被自动忽略）；
- 文本类转换：直接输入文本；
- JWT 解码：粘贴完整 JWT。

### 第四步：选择编码（按需）

需要按特定编码解释文本时，在 **Encoding** 下拉框选择（UTF-8 / ASCII / Unicode / UTF-16BE / Latin-1 / GBK (CP936) / ANSI，ANSI 会显示实际代码页如 `ANSI (CP936)`）。

> 编码下拉只在当前转换用得到它时才可选：`Hex → Text`、`Text → Hex`、`Text → Base64`、`Base64 → Text` 四项可选，其余转换（Hex 互转、Base64 ↔ Hex、大小写、空格、长度、URL、JWT、JSON / XML 格式化与压缩）会自动置灰——它们不读编码，选什么都不影响结果。

### 第五步：执行

点击按钮（按钮文字自动变为所选转换名），结果区显示：

```
Hex → Text:
hello
```

### 第六步：清理

点击 Clear 清空输入与结果，进行下一次转换。

结果区也带右键菜单：在结果区上点右键选 Clear，只清结果区的历史输出，输入区与当前选项保持不动——换样本连续转换时不用重新选类型和编码。

---

## 五、功能详解

### 界面布局

```
┌────────────────────────────────────────────────┐
│  页签：[Text Tools] [Number Tools]             │
├────────────────────────────────────────────────┤
│  Text Tools：                                  │
│    选择：Select（转换类型）                    │
│    编码：Encoding（编码，用到时可选）          │
│    输入区：Source                              │
│    [执行按钮]  [Clear]                         │
├────────────────────────────────────────────────┤
│  Number Tools：                                │
│    选择：Select（Hex → Number / Number → Hex） │
│    类型：Type（byte / short / … / double）     │
│    字节序：Endian（Big-Endian / Little-Endian）│
│    输入区：Source                              │
│    [执行按钮]  [Clear]                         │
├────────────────────────────────────────────────┤
│  结果区（彩色显示）                            │
└────────────────────────────────────────────────┘
```

### 转换行为细节

| 转换 | 输入要求 | 说明 |
|---|---|---|
| Hex → Text | Hex（偶数位） | 空白/换行/`0x` 前缀/常见分隔符自动忽略；长度奇数或含非 Hex 字符时**红色报错**；解码出的控制字符会额外提示个数 |
| Text → Hex | 任意文本 | 按所选编码转字节；只去掉首尾空白，文本中间的空格会保留 |
| Add Spaces | Hex | 先归一化再每 2 位插空格，首尾不留空格；奇数位会提示最后一组不完整 |
| Remove Spaces | 任意 | 只移除空白（半角/全角空格、制表、换行），保留 `0x` 前缀与分隔符 |
| Get Length | 任意 | 先校验是否合法 Hex：**是**则按归一化后的 Hex 位数计 `Length`(位数) / `HexLength`(X4) / `HalfLength`(字节数) / `HalfHexLength` / `Words`(16 位字数，位数为 4 的倍数时才显示)，原始文本长度不同时附带 `(text length n)`；**不是**合法 Hex 时按字符数计（中间空白计入、只忽略首尾空白）并给出提示，不再输出 Hex 专属字段 |
| JWT Decode | 完整 JWT | 输出 Header / Payload 两段；段数不对时报错 |
| JSON Format / JSON Minify | 合法 JSON（对象、数组、字符串、数值、`true` / `false` / `null` 任一顶层类型） | 非法（尾随逗号、注释、单引号、`NaN` 等）报 `Invalid JSON: …`；`Format` 两空格缩进、`Minify` 单行；中文与数字字面量原样保留 |
| XML Format / XML Minify | 合法 XML（单一根元素） | 非法、多个根元素、带 `<!DOCTYPE>` 报 `Invalid XML: …`；声明原样保留；`Format` 两空格缩进、`Minify` 单行；混合内容 / 纯空白文本 / CDATA / `xml:space="preserve"` 保留 |
| Base64 转换 | 合法 Base64 / 文本 / Hex | 非法 Base64 报 `Input is not a valid Base64 string` |
| Hex → Number | 偶数长度 Hex（空白/`0x`/分隔符自动忽略） | 按 Type 与 Endian 解为数值列表；尾部不足一组的字节被忽略并给出提示；超过 2000 个值时只显示前 2000 个 |
| Number → Hex | 逗号 / 分号 / 空格分隔的多个数值 | 整型支持 `0x` 前缀；输出以空格分隔的 Hex；`NaN`/`Infinity` 会按 IEEE754 编码并给出提示 |

> 输入侧统一口径：空白（含全角空格）、换行、制表符、`0x`/`0X` 前缀、`,` `，` `;` `；` `-` `:` `：` 分隔符都会被当作分隔处理，可直接粘贴从日志、抓包工具、设备手册里复制的内容。
> 例外是 `Get Length`：它同时服务任意文本，只有**确认是合法 Hex** 时才套用上述口径，否则按字符数计（见上表与 FAQ Q5）。

### 编码选择

- 只影响文本↔字节的四项转换：Hex → Text / Text → Hex / Text → Base64 / Base64 → Text；选到其余转换（含 JSON / XML 格式化与压缩）时编码下拉自动置灰，避免误以为它会参与运算；
- **GBK (CP936)** 用于中文环境（与国产设备/系统交互时常用），以前这一项叫 GB2312；
- **Latin-1** 把每个字节原样映射成一个字符，适合"先看清原始字节"；反方向把中文按 Latin-1 编码会变成 `?`；
- **UTF-16BE** 用于大端宽字符串（部分仪表与自定义协议按网络字节序传字符串），现有的 `Unicode` 是小端（UTF-16 LE）；
- **ANSI 现在指向系统 ANSI 代码页**（简体中文 Windows 为 `CP936`，等价于 GBK），下拉项会显示实际代码页，如 `ANSI (CP936)`。
  在此之前该项取的是 `Encoding.Default`，而 .NET Core 起它恒为 UTF-8，会导致"选 ANSI 仍是 UTF-8"。需要严格按 UTF-8 处理时请显式选 `UTF-8`。

---

## 六、进阶用法与技巧

1. **报文格式化流水线**：`Remove Spaces`（清理）→ `To Upper Case`（统一大写）→ `Add Spaces`（分段）——三步把乱七八糟的日志报文整理成规整格式；
2. **长度字段计算**：构造协议帧时用 Get Length 看"折半长度"直接得到字节数，填入长度字段，省去心算；
3. **JWT 查看有效期**：Payload 中的 `exp` 是 Unix 时间戳，可结合 Data Hasher 或其他工具换算为可读时间；
4. **Base64 传报文**：调试 JSON 接口时，把二进制报文 Hex → Base64 放入字段传输，接收方 Base64 → Hex 还原——工控数据上云调试的常用技巧；
5. **中文编码陷阱**：与 GBK/GB2312 系统交互时，文本↔Hex/Base64 转换记得切换 `GBK (CP936)` 编码，否则中文会变乱码。
6. **数值换算流水线**：报文 Hex → `Remove Spaces` 清理 → Number Tools 按类型与字节序解算 → 得到工程值；反过来把设定值打包成 Hex，再 `Add Spaces` 分段后下发，形成完整的"读—算—写"闭环。

---

## 七、技术原理（面向专业技术人员）

### 转换引擎

所有转换均为本地同步计算（封装于 Smart.Helper 的 `SmartConvert` 与 .NET 标准库）：

```
字符串 ↔ 字节：Encoding（UTF-8/ASCII/Unicode/UTF-16BE/Latin-1/GBK/ANSI=系统代码页）编码/解码
Hex ↔ 字节：SmartConvert.HexStringToByteArray / ByteArrayToHexString
Base64：Convert.ToBase64String / FromBase64String
URL：WebUtility.UrlEncode / UrlDecode
JWT：SmartConvert.DecodeJwt（Base64Url 解码 Header/Payload）
JSON 格式化/压缩：JsonDocument.Parse → JsonSerializer.Serialize(JsonElement)
                  WriteIndented = true/false，UnsafeRelaxedJsonEscaping 保留中文；最大深度 256
XML 格式化/压缩：XmlReader（DtdProcessing.Prohibit）→ XDocument(LoadOptions.PreserveWhitespace)
                  → 清理元素间排版空白 → XmlWriter 缩进 / 单行输出（2 空格，原样保留声明与文本换行）
长度：合法 Hex 用 HexText 归一化后的位数，其他文本用字符串 Length（均以 X4 十六进制对照显示）
数值 ↔ Hex：BinaryPrimitives 按 Big-Endian / Little-Endian 读写
            整型：Read/Write Int16/32/64（Big/Little Endian）
            浮点：SingleToInt32Bits / DoubleToInt64Bits 后再按字节序读写
```

### 关键设计点

- **Hex 容错**：所有 Hex 入口（Hex → Text / Hex → Base64 / Add Spaces / Get Length / Number Tools）共用一个归一化入口
  `HexText`，先清理空白与分隔符再校验；**非法输入一律报错，不再"回显原文"或静默输出空结果**
  （`SmartConvert.HexStringToByteArray` 对非法输入返回长度 0 的数组而不抛异常，必须显式判空）；
- **Get Length 的口径判定**：它同时服务"任意文本"，因此先校验是否合法 Hex，合法才用 Hex 位数口径；否则退回字符数口径并提示，
  而不是把 `HexText.Normalize` 的结果直接当长度（`-` 是 Hex 分隔符却也是 Base64Url 合法字符，JWT 的签名段会被静默少算 1）；
- **Add Spaces 算法**：归一化后按每 2 位（1 字节）分组、组间插空格，首尾不留空格；奇数位时最后一组只含 1 个字符并给出提示；
- **编码可插拔**：所有文本↔字节转换通过 `Encoding` 抽象完成，切换编码即切换转换口径；
- **结果着色**：信息行（转换名）带时间戳、黑色，结果蓝色、错误红色，沿用整套软件的 DataLog 配色规范；
- **JWT 解码**：将 JWT 按 `.` 分段，Header/Payload 段做 Base64Url 解码输出 JSON，签名段（第三段）不做校验——纯查看工具语义。
- **JSON / XML 格式化**：合法性判定完全交给框架解析器（`JsonDocument` / `XDocument`），不手写扫描器；输入首尾空白与开头的 BOM 先剥掉再解析，空输入由执行入口统一给出橙色警告，解析失败统一转成带原因的 `ArgumentException` 走红色错误行。
  XML 解析刻意用 `LoadOptions.PreserveWhitespace` 完整读入后再按语义清理排版空白：默认解析会把 `<v>   </v>` 这类纯空白字段值当缩进丢掉；清理由 `StructuredTextFormatter` 完成，并受 `xml:space` 约束。

---

## 八、常见问题（FAQ）

**Q1：Hex 转字符串乱码？**
确认所选编码与数据来源编码一致（GBK/GB2312 数据用 UTF-8 解码必然乱码）；确认输入确实是 Hex 而非普通文本。
国产设备多用 GBK/GB2312，选 `GBK (CP936)` 或 `ANSI (CP936)` 通常就对了。
如果输出区看起来是空白而不是乱码，说明解出来的字节本身就是控制字符（工具会在结果下方提示不可见字符个数），不是失败。

**Q2：Base64 解码报错？**
Base64 字符串要求 4 的倍数长度且只能包含 Base64 字符集。检查是否混入了换行/空格（Remove Spaces 可先清理）。

**Q3：JWT Decode 显示乱码或失败？**
确认粘贴的是完整 JWT（三段的完整 Token），不含引号或多余字符；JWT 的标准编码是 Base64Url（含 `-`、`_`），工具已兼容处理。

**Q4：Add Spaces 后长度不对？**
Add Spaces 会先清理空白与分隔符，再按每 2 位分组，结果首尾不带空格；因此对已经格式化的报文再执行一次也不会被切碎。奇数位输入时最后一组只含 1 个字符，工具会在结果下方给出 `Warning: hex digit count is odd`。

**Q5：Get Length 的折半长度是什么？**
`HalfLength` 是归一化后的 Hex 位数除以 2，即 **Hex 对应的字节数**——填协议长度字段时直接用；`Words` 是 16 位字的个数（Hex 位数为 4 的倍数时才显示，避免 3 字节被显示成"1 个字"）。
该口径只适用于**合法 Hex**：空格、换行、`0x` 前缀与常见分隔符都不计入，原始文本长度不同时会附带 `(text length n)` 供对照。
JWT、普通文本等不是合法 Hex 的输入按**字符数**计——中间的空白属于内容，只忽略首尾空白——并给出 `Warning: input is not hex digits ...` 提示。例如 368 字符的 JWT 就是 `Length:368`，不会因为签名段里有一个 `-`（Hex 分隔符，同时也是 Base64Url 的合法字符）而被剥成 367。

**Q6：工具联网吗？**
不联网。所有转换在本地完成，敏感数据不会上传。

**Q7：Number Tools 解出来的数值不合理（比如 float 是个天文数字）？**
先换字节序：在 Endian 中切换 Big-Endian / Little-Endian 再试；仍不合理则确认 Type 是否选对（16 位寄存器拼成的 32 位值应选 int/float，单寄存器应选 short/ushort）。这是设备字节序与数据类型的约定差异，不是转换错误。

**Q8：一次能转换多个数值吗？**
能。Number → Hex 支持逗号、分号或空格分隔的多个数值一次打包；Hex → Number 则把整段 Hex 按类型依次解成数值列表输出。

**Q9：提示字节数不足或长度不是偶数？**
Hex → 数值时，字节数必须不少于所选类型所需长度（byte 1、short/ushort 2、int/uint/float 4、long/ulong/double 8），且总长度必须为偶数；不足一组的尾部字节会被忽略并在结果中提示。

**Q10：JSON / XML 格式化报错或 DOCTYPE 被拒绝？**
先看红色错误行 `Invalid JSON: …` / `Invalid XML: …` 末尾的行列位置；常见原因是 JSON 带尾随逗号、注释、单引号或单双引号混用，或 XML 标签未闭合、存在多个根元素。带 `<!DOCTYPE>` 的 XML 会被有意拒绝（禁止 DTD，防实体展开攻击），如确需处理此类文档请先在外部去掉 DTD 声明。首尾空白与开头的 BOM 会被自动剥掉，无需手工清理。

---

## 九、与其他插件协同使用

| 插件 | 协同方式 |
|---|---|
| Modbus Parse | Add Spaces 格式化报文后再粘贴解析；解析出的寄存器 Hex 可用 Number Tools 换算成工程值 |
| Modbus Master / Slave | 读回的寄存器数据按 float/int 等类型换算核对，或把设定值打包成写寄存器报文 |
| TCP/UDP 系列 | 将日志中的报文 Remove Spaces / To Upper Case 整理后复用 |
| Data Hasher | 编码转换与哈希校验互补，完整的数据处理链 |
| Serial Monitor | 文本指令与 Hex 报文互转后发送 |

---

## 十、适用人群

- **工控工程师**：报文格式整理、文本↔Hex 转换；
- **接口/后端开发者**：URL、Base64、JWT 日常处理；
- **测试人员**：报文构造与还原、数据格式转换；
- **协议开发者**：长度计算、字节序格式化；
- **任何与技术打交道的人**：把常用"小转换"装进工具箱。

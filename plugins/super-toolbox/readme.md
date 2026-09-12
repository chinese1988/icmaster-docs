# Super Toolbox（超级工具箱）

> 日常编码转换工具箱 —— 汇聚字符串、十六进制、URL、Base64、JWT 等常用编解码与格式转换工具，一次选择、即时转换。
> 面向工控调试、协议开发、接口联调与日常开发中高频出现的"小转换"需求。

---

## 一、总体概览

**Super Toolbox** 是良友工控助手（ICMaster）内置的超级工具箱，把开发与调试中高频使用的**编码转换、格式处理**能力集合到一个窗口。

在工控与软件开发中，总有一些"小事"让人反复折腾：报文要转成 Hex 看、Hex 要还原成字符串、中文要 URL 编码、Token 想看看里面是什么……每次都要打开在线工具、装一个软件、或者写一段脚本。Super Toolbox 把这些全部内置：

- **14 种常用转换**，下拉选择、一键执行；
- 支持多种**字符编码**（UTF-8 / ASCII / Unicode / GB2312 / ANSI）；
- 结果区彩色显示（信息黑、结果蓝、错误红）；
- 即开即用，无需联网、无需安装额外工具。

### 特性速览

| 特性 | 说明 |
|---|---|
| 14 种转换 | 字符串↔Hex、大小写、空格、长度、URL、Base64、JWT |
| 多编码支持 | UTF-8 / ASCII / Unicode / GB2312 / ANSI |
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
| To PlainString | Hex 字符串 → 可见字符串 | 报文还原为文本 |
| To HexString | 字符串 → Hex 字符串 | 文本转为报文 |
| To Upper | 转大写 | Hex/字母统一大写 |
| To Lower | 转小写 | Hex/字母统一小写 |
| Add Spaces | 每 2 个字符加空格 | Hex 报文分段显示 |
| Del Spaces | 移除全部空格/换行 | 清理粘贴的 Hex |
| Get Length | 获取长度 | 计算字符/Hex 长度与折半长度 |
| URL Encode | URL 编码 | 中文/特殊字符 URL 转义 |
| URL Decode | URL 解码 | URL 编码还原 |
| JWT Decode | JWT 解码 | 查看 Token 的 Header 与 Payload |
| PlainString To Base64 | 文本 → Base64 | 文本编码 |
| HexString To Base64 | Hex → Base64 | 字节数据转 Base64 |
| Base64 To PlainString | Base64 → 文本 | Base64 解码 |
| Base64 To HexString | Base64 → Hex | Base64 还原为字节 |

### 1. 字符串与 Hex 互转

工控调试中最常用的转换：

- **To PlainString**：`01 03 00 00` → 还原为可见字符串（按所选编码）；
- **To HexString**：`hello` → `68656c6c6f`（按所选编码转字节再转 Hex）。

> 注意：Hex 转字符串时，无法显示的控制字符会以不可见/特殊形式出现，这是正常现象。

### 2. Hex 格式化

- **Add Spaces**：每两个字符插入空格，把 `01030000` 变成 `01 03 00 00`——报文阅读、粘贴到 Modbus Parse 前的标准格式化；
- **Del Spaces**：移除空格与换行，把多行粘贴的报文压成一行，便于继续处理。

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

- To Upper / To Lower：统一 Hex 或字母大小写；
- Get Length：显示字符长度与十六进制长度；偶数长度时还显示"折半长度"（Hex 字节数）——构造协议帧长度字段时非常实用。

---

## 三、应用场景

### 场景一：工控报文处理（核心场景）

设备通信调试中来回切换"文本 ↔ Hex"：

- 设备返回的 Hex 报文 → To PlainString 看可读内容；
- 要把文本指令发给设备 → To HexString 转成报文；
- Add Spaces 格式化报文 → 粘贴到 Modbus Parse / 发送工具；
- Del Spaces 清理从日志复制的多行 Hex。

### 场景二：接口联调与数据传递

- 中文参数 → URL Encode 构造请求；
- 日志中的 URL → URL Decode 还原可读内容；
- 字节数组（报文、图片）→ HexString To Base64 放入 JSON 传输；
- 对接方返回的 Base64 → Base64 To HexString 还原原始字节分析。

### 场景三：JWT 调试

对接带 JWT 认证的接口时：

- 用 JWT Decode 查看 Token 内容，确认过期时间与权限声明；
- 快速排查"Token 无效"是签名问题还是内容问题（解码可见内容，签名校验需用公钥）。

### 场景四：日常开发小工具替代

不再打开在线转换网站（还担心数据泄密），Super Toolbox 全部本地完成：大小写转换、长度计算、Base64、URL 编解码等。

### 场景五：协议字段构造

用 **Get Length** 计算报文长度（含折半长度=字节数），填入协议长度字段；用 To Upper 统一大小写风格，保持报文一致性。

---

## 四、快速上手

### 第一步：打开插件

在主界面插件树中找到 **Super Toolbox**，创建功能实例。

### 第二步：选择转换类型

在 **Select** 下拉框中选择要执行的转换（如 `HexString To PlainString`）。

### 第三步：输入内容

在输入框填入源数据：

- Hex 类转换：粘贴 Hex 字符串（空格会被自动忽略）；
- 文本类转换：直接输入文本；
- JWT 解码：粘贴完整 JWT。

### 第四步：选择编码（按需）

需要按特定编码解释文本时，在 **Encoding** 下拉框选择（UTF-8 / ASCII / Unicode / GB2312 / ANSI）。

### 第五步：执行

点击按钮（按钮文字自动变为所选转换名），结果区显示：

```
HexString To PlainString:
hello
```

### 第六步：清理

点击 Clear 清空输入与结果，进行下一次转换。

---

## 五、功能详解

### 界面布局

```
┌─────────────────────────────────────────────┐
│  选择：Select（转换类型）                      │
│  编码：Encoding（字符编码）                    │
│  输入区：Source                               │
│  [执行按钮]  [Clear]                         │
├─────────────────────────────────────────────┤
│  结果区（彩色显示）                            │
└─────────────────────────────────────────────┘
```

### 转换行为细节

| 转换 | 输入要求 | 说明 |
|---|---|---|
| To PlainString | Hex（偶数长度） | 非 Hex 字符时输出原文（容错）；控制字符不可见 |
| To HexString | 任意文本 | 按所选编码转字节 |
| Add Spaces | Hex | 每 2 字符插空格 |
| Del Spaces | 任意 | 移除空格/换行/回车 |
| Get Length | 任意 | 偶数长度时额外显示折半长度（字节数） |
| JWT Decode | 完整 JWT | 输出 Header / Payload 两段 |
| Base64 转换 | 合法 Base64 / 文本 / Hex | 非法 Base64 会报错 |

### 编码选择

- 影响涉及文本↔字节的转换：To PlainString / To HexString / PlainString To Base64 / Base64 To PlainString；
- GB2312 用于中文环境（与国产设备/系统交互时常用）。

---

## 六、进阶用法与技巧

1. **报文格式化流水线**：`Del Spaces`（清理）→ `To Upper`（统一大写）→ `Add Spaces`（分段）——三步把乱七八糟的日志报文整理成规整格式；
2. **长度字段计算**：构造协议帧时用 Get Length 看"折半长度"直接得到字节数，填入长度字段，省去心算；
3. **JWT 查看有效期**：Payload 中的 `exp` 是 Unix 时间戳，可结合 Data Hasher 或其他工具换算为可读时间；
4. **Base64 传报文**：调试 JSON 接口时，把二进制报文 HexString To Base64 放入字段传输，接收方 Base64 To HexString 还原——工控数据上云调试的常用技巧；
5. **中文编码陷阱**：与 GBK 系统交互时，文本↔Hex/Base64 转换记得切换 GB2312 编码，否则中文会变乱码。

---

## 七、技术原理（面向专业技术人员）

### 转换引擎

所有转换均为本地同步计算（封装于 Smart.Helper 的 `SmartConvert` 与 .NET 标准库）：

```
字符串 ↔ 字节：Encoding（UTF-8/ASCII/Unicode/GB2312/ANSI）编码/解码
Hex ↔ 字节：SmartConvert.HexStringToByteArray / ByteArrayToHexString
Base64：Convert.ToBase64String / FromBase64String
URL：WebUtility.UrlEncode / UrlDecode
JWT：SmartConvert.DecodeJwt（Base64Url 解码 Header/Payload）
长度：字符串 Length（X4 十六进制显示）
```

### 关键设计点

- **Hex 容错**：To PlainString 尝试按 Hex 解析，解析失败时输出原文（而非报错），兼顾"纯 Hex 报文"与"半文本半 Hex"输入；
- **Add Spaces 算法**：按字符位置每 2 个字符插入空格（`i % 2 == 0` 时前置空格），等价于按字节分组，对偶数长度 Hex 完全正确；
- **编码可插拔**：所有文本↔字节转换通过 `Encoding` 抽象完成，切换编码即切换转换口径；
- **结果着色**：信息行（转换名）带时间戳、黑色，结果蓝色、错误红色，沿用整套软件的 DataLog 配色规范；
- **JWT 解码**：将 JWT 按 `.` 分段，Header/Payload 段做 Base64Url 解码输出 JSON，签名段（第三段）不做校验——纯查看工具语义。

---

## 八、常见问题（FAQ）

**Q1：Hex 转字符串乱码？**
确认所选编码与数据来源编码一致（GB2312 数据用 UTF-8 解码必然乱码）；确认输入确实是 Hex 而非普通文本。

**Q2：Base64 解码报错？**
Base64 字符串要求 4 的倍数长度且只能包含 Base64 字符集。检查是否混入了换行/空格（Del Spaces 可先清理）。

**Q3：JWT Decode 显示乱码或失败？**
确认粘贴的是完整 JWT（三段的完整 Token），不含引号或多余字符；JWT 的标准编码是 Base64Url（含 `-`、`_`），工具已兼容处理。

**Q4：Add Spaces 后长度不对？**
Add Spaces 按每 2 个字符分组；奇数长度输入的最后一组不足 2 字符会保持原样（结果前后可能有空格，Trim 后使用）。

**Q5：Get Length 的折半长度是什么？**
偶数长度时，折半长度 = 字符数 / 2，即 Hex 字符串对应的**字节数**——填协议长度字段时直接用。

**Q6：工具联网吗？**
不联网。所有转换在本地完成，敏感数据不会上传。

---

## 九、与其他插件协同使用

| 插件 | 协同方式 |
|---|---|
| Modbus Parse | Add Spaces 格式化报文后再粘贴解析 |
| TCP/UDP 系列 | 将日志中的报文 Del Spaces / To Upper 整理后复用 |
| Data Hasher | 编码转换与哈希校验互补，完整的数据处理链 |
| Serial Debug | 文本指令与 Hex 报文互转后发送 |

---

## 十、适用人群

- **工控工程师**：报文格式整理、文本↔Hex 转换；
- **接口/后端开发者**：URL、Base64、JWT 日常处理；
- **测试人员**：报文构造与还原、数据格式转换；
- **协议开发者**：长度计算、字节序格式化；
- **任何与技术打交道的人**：把常用"小转换"装进工具箱。

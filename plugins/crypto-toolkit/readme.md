# Cipher Toolkit（加密算法工具箱）

[English](./readme.en.md)

> 加密与签名工具 —— 一个窗口完成 RSA / AES / AES-GCM 与国密 SM2 / SM4 / SM4-GCM 的加解密、签名验签与密钥格式转换。
> 面向协议对接、密钥调试、固件签名校验与国密改造验证场景。

---

## 一、总体概览

**Cipher Toolkit** 是良友工控助手（ICMaster）内置的加密算法工具箱，把工程对接中最常用的四类加密算法收进同一窗口，七个选项卡一页一类，切页即切换算法，不必在多个命令行、在线网站或自写脚本之间来回倒腾。

加密算法在工程中的用途主要落在三处：

- **链路加密**：设备与平台之间传输敏感数据时，用 AES / SM4 对报文加密，用 RSA / SM2 交换密钥或签名；
- **身份与完整性**：私钥签名、公钥验签，确认数据来自可信方且未被篡改（固件升级包签名验证是典型场景）；
- **协议对接联调**：第三方 SDK 返回的密文解不开、自己算的签名对方验不过，需要逐环节拆开比对。

这些工作以往要么写脚本、要么找在线工具（敏感密钥外传风险），Cipher Toolkit 全部**本地离线**完成：

- **RSA Cipher**：公钥加密、私钥解密，支持 6 种填充，密钥可在 4 种封装格式间互转；
- **RSA Sign**：私钥签名、公钥验签，4 种摘要算法；
- **AES**：128 / 192 / 256 位密钥，CBC / ECB / CFB8 / CFB128 / CTR / OFB 六种模式，4 种填充；
- **SM2 Cipher**：国密椭圆曲线加解密，三条曲线、两种密文排列；
- **SM2 Sign**：国密签名验签，支持自定义用户 ID；
- **SM4**：国密分组密码，CBC / ECB / CTR / CFB128 / OFB 五种模式，4 种填充；
- **AES / SM4 GCM**：认证加密（AEAD），加密同时产出认证标签，可挂 AAD，解密先验签再出明文。

### 特性速览

| 特性 | 说明 |
|---|---|
| 算法覆盖 | RSA 加解密与签名验签、AES、AES-GCM、国密 SM2 加解密与签名验签、国密 SM4、国密 SM4-GCM |
| 模式覆盖 | AES 六种（CBC / ECB / CFB8 / CFB128 / CTR / OFB）、SM4 五种（CBC / ECB / CTR / CFB128 / OFB）；CFB128 与 Java `AES/CFB`、OpenSSL `-aes-256-cfb` 逐字节一致 |
| 数据输入 | Text 文本（按所选编码转字节）与 Hex 十六进制两种输入 |
| 结果输出 | 密文 / 签名可选 Base64 或小写 Hex |
| 编码可选 | 文本输入支持 UTF-8 / ASCII / Unicode / UTF-16BE / Latin-1 / GBK / ANSI，与 Data Hasher、Super Toolbox 共用同一份编码集 |
| 密钥生成 | 四个页面均可一键生成密钥对，RSA 支持 1024 / 2048 / 3072 / 4096 位 |
| 密钥格式转换 | RSA 密钥在 Base64/PKCS#1、Base64/PKCS#8、PEM/PKCS#1、PEM/PKCS#8 之间任意转换 |
| 密钥自动识别 | RSA 公钥/私钥粘贴即用：PEM 与 Base64 自动区分，PKCS#8 与 PKCS#1 自动识别 |
| 密钥文件 | 公钥、私钥可分别从文件加载或保存到文件；也可把密钥对存成单个文件，便于备份与移交 |
| 国密完整 | SM2 三条曲线（sm2p256v1 / wapi192v1 / wapip192v1）、C1C2C3 与 C1C3C2 双排列、SM2 用户 ID 可填 |
| 认证加密 | AES-GCM / SM4-GCM：12 字节 nonce、标签 12~16 字节可调、支持 AAD 与两种标签排列，同一 nonce 重复使用会被警告 |
| 错误提示 | 输入非法（奇数长度 Hex、非法字符、非法 Base64、密钥缺失）逐一明确报错，不静默失败 |
| 结果着色 | 成功绿色、错误红色，结果区追加输出便于连续比对 |

---

## 二、核心特性

### 1. RSA Cipher（RSA 加解密）

非对称加密的标准用法：**公钥加密、私钥解密**。公钥可以任意分发，私钥必须自己保管——这是"把数据安全地送给对方"的基本模型。

- **密钥来源**：直接把已有密钥粘贴到 Public Key / Private Key 框，按 Key Size 一键生成，或用密钥框右侧的 **Load…** 从文件读入、**Save…** 写回文件（详见「密钥文件读写」）；
- **密钥位数**：1024 / 2048 / 3072 / 4096，默认 2048。1024 位仅用于兼容老设备，新项目建议 2048 位及以上；
- **填充方式（Padding）**：共 6 种，默认 `OAEP / SHA-256`：

| 选项 | 特点 | 适用 |
|---|---|---|
| PKCS#1 v1.5 | 最老、兼容性最好，密文长度 = 密钥字节数 | 老设备、老接口 |
| OAEP / SHA-1 | 标准 OAEP，SHA-1 摘要 | 兼容仅支持 SHA-1 的对端 |
| OAEP / SHA-256 | **默认值**，安全强度与兼容性的平衡点 | 新项目首选 |
| OAEP / SHA-384 | 更长摘要 | 高安全等级要求 |
| OAEP / SHA-512 | 最长摘要 | 高安全等级要求 |
| Raw (no padding) | 裸 RSA，不做填充 | 仅用于复现老协议；输入按无符号大端解释，长度**不超过**密钥字节数且数值小于模数；短于密钥字节数也能加密，但**前导 `00` 解不回来** |

> 加密与解密必须使用**同一种填充**，否则解出来是乱码或直接报错。跨系统对接时先确认对端用的是 PKCS#1 还是 OAEP——这是 RSA 对接失败最常见的原因。

- **可加密的明文长度有上限**：受填充占用影响，2048 位密钥 + OAEP/SHA-256 最多约 190 字节，PKCS#1 约 245 字节，裸 RSA 上限为**密钥字节数减 1**（2048 位 = 255 字节；BouncyCastle 的裸 RSA 按 `GetInputBlockSize()` 返回 255，不是 256）。超长会直接报错——RSA 不适合加密大块数据，工程上的做法是用 RSA 加密一个对称密钥，再用 AES/SM4 加密业务数据；
- **加密结果长度固定**：密文长度恒等于密钥字节数（2048 位 = 256 字节），与明文长短无关；
- **解密结果双输出**：解密后同时给出按所选编码还原的文本与原始 Hex，文本乱码时可从 Hex 判断是否解对了。

### 2. RSA Sign（RSA 签名验签）

**私钥签名、公钥验签**，用于证明"这段数据确实由持有私钥的人发出，且没有被改过"。

- **摘要算法（Digest）**：SHA-1 / SHA-256（默认）/ SHA-384 / SHA-512；
- **签名结果**：长度等于密钥字节数（2048 位 = 256 字节），可选 Base64 或 Hex 表示；签名会同时写入 Signature 框，方便复制给对端；
- **验签结论**：`Signature valid.`（绿）或 `Signature INVALID.`（红），并附带数据长度、签名长度与所用算法；
- **验签只改一个字节就会失败**——这是签名机制的正常表现，也是判断"对方验签失败"到底是数据不一致还是算法不一致的依据；
- 本页不提供"裸 RSA 签名"（不带摘要的原始私钥运算），因为它不抗伪造，实际协议中极少单独使用。

> 对接排查顺序：先确认摘要算法一致（SHA-256 对 SHA-1 必然验不过），再确认签名格式（Base64 / Hex 解码是否正确），最后确认待签数据是否被对端加了时间戳、盐值或做了 URL 编码。

### 3. AES（对称加密）

对称加密：**加解密用同一把密钥**，速度快，适合加密业务数据本身。

- **密钥长度（Key Size）**：128 / 192 / 256 位，默认 256。密钥必须是 16 / 24 / 32 字节，用 Base64 表示；
- **模式（Mode）**：

| 模式 | 是否需要 IV | 说明 |
|---|---|---|
| CBC | 需要 | **默认值**，最常用的块链接模式，相同明文连续加密结果不同，安全性优于 ECB |
| ECB | 不需要 | 相同明文块产生相同密文块，会泄露数据结构，仅用于兼容老协议 |
| CFB8 (8-bit feedback) | 需要 | 8 位反馈（.NET 的 `CipherMode.CFB`），对应 OpenSSL `-aes-256-cfb8` |
| CFB128 (Java default) | 需要 | 128 位反馈，对应 Java `AES/CFB`、OpenSSL `-aes-256-cfb`——这两者的默认语义就是它，对接时**先试这一项** |
| CTR | 需要 | 计数器模式，对应 Java `AES/CTR/NoPadding`、OpenSSL `-aes-256-ctr`；IV 即初始计数器块 |
| OFB | 需要 | 输出反馈，对应 OpenSSL `-aes-256-ofb` |

- **流式模式（CFB8 / CFB128 / CTR / OFB）不填充**：填充下拉会被固定为 None 并置灰，密文与明文等长，明文也不要求块对齐；切回 CBC / ECB 会自动恢复你原先选的填充；
- **流式模式没有完整性校验**：密钥错、密文被截断都不会报错，只是解出无意义的数据（块模式至少会报 `Padding is invalid`）。结果区会补一行橙色的 `Note:` 说明，判断是否解对要靠已知明文或 Hex 比对；
- **CFB8 与 CFB128 不互通**：两者只有密文第 1 个字节相同，第 2 个字节起就分叉。对接 OpenSSL `-aes-256-cfb`、Java `AES/CFB` 这类 128 位反馈的实现请选 **CFB128**，只有对端明确声明 CFB8 时才选 CFB8。选错时两边都能"成功"加解密各自的数据，问题要到对接现场才炸——下拉里的括号就是为了不让这两项选混；
- **CTR 的 IV 是初始计数器块**：同一密钥下**绝不可复用**，否则两条明文的异或值直接泄露。计数器按整块 128 位大端自增（OpenSSL / Java / BouncyCastle 的共同口径），不支持 RFC 3686 那种"32 位计数器 + 96 位 nonce"的变体；

- **填充（Padding）**：PKCS7（默认）/ Zeros / ANSIX923 / None。块模式（CBC、ECB）下明文不是 16 字节整数倍时必须填充，只有确认对端也按"不填充 + 自行对齐"处理时才选 None；
- **Zeros 填充不可逆**：加密时补 `00` 到整块，解密时**不剥除**，所以解出来的 Text 尾部是一串 NUL（肉眼几乎看不见）、长度是 16 的整数倍。二进制数据请用 PKCS7；选 Zeros 时结果区会补一行 `Note:` 说明这一点；
- 不提供 ISO10126 填充：.NET Core 起该填充在 AES 上会直接抛 `PlatformNotSupportedException`，放出来只会误导；
- **IV 取值**：CBC / CFB8 / CFB128 / CTR / OFB 必须给出 16 字节 IV（Base64），**同一密钥下每次加密都应用新的随机 IV** 并随密文一起传给对端；IV 不是密钥，可以明文传输；**ECB 不使用 IV**，切到 ECB 时 IV 输入框会置灰并在 hint 中说明（算法层本来就会忽略它，置灰是为了避免"填了却没生效"）；
- **Generate Key** 会一次性生成配套的 Key 与 IV，省去自己凑随机数。

### 4. SM2 Cipher（国密椭圆曲线加解密）

SM2 是国家密码管理局发布的椭圆曲线公钥算法（GB/T 32918），在政务、能源、金融等国产化改造项目中替代 RSA。

- **曲线（Curve）**：`sm2p256v1`（默认，国密标准推荐曲线）、`wapi192v1`、`wapip192v1`。对接时以对端声明的曲线为准，曲线不一致无法互通；
- **密钥表示**：SM2 密钥在本页用 **Hex** 表示（国密生态中公私钥通常按 Hex 交换）。**长度随曲线而定**：默认曲线 `sm2p256v1` 公钥 65 字节（`04` 前缀 + X + Y）、私钥 32 字节，部分国内 SDK 会省略 `04` 前缀只给 64 字节，两种写法都能导入；两条 192 位曲线（`wapi192v1` / `wapip192v1`）为公钥 49 字节（或 48 字节 X‖Y）、私钥 24 字节。**公钥必须按上表长度填**，按 65 / 49 字节以外的长度填会直接报错；192 位曲线的私钥还额外接受 32 字节写法（前 8 字节为 `00`，是本工具 6.0.0 之前导出的旧格式），新生成的密钥一律按 24 字节写出；
- **密文排列（Cipher Mode）**：`C1C2C3`（默认，国密标准）与 `C1C3C2`（新版标准与部分 SDK 采用）。这两个排列装的是同样三段数据，只是顺序不同，跨系统对接时必须与对端一致；
- **密文长度** = 明文长度 + C1 + 32（C3 摘要），其中 C1 = 1 + 2 × 坐标字节数。默认曲线 `sm2p256v1` 坐标 32 字节，C1 为 65 字节，所以密文比明文长 **97 字节**；`wapi192v1` / `wapip192v1` 坐标 24 字节，C1 为 49 字节，只长 **81 字节**。无论哪条曲线，SM2 密文都比明文长得多，这是正常现象；
- **C1 的 `04` 前缀可有可无**：本工具输出的 C1 带 `04`（未压缩点编码），而部分设备 / SDK 省掉这一个字节，解密时两种写法都能识别，不必手工补 `04`；反过来，只有 96 / 80 字节这种"少了点前缀"的密文才会被判定为长度不足；
- 密文默认按 **Hex** 显示（国密对接的常见交换格式），可切到 Base64。

### 5. SM2 Sign（国密签名验签）

- **曲线**同上三选一，签名与验签必须同曲线；
- **用户 ID（ID）**：SM2 签名在计算摘要前要把用户 ID 拼进被签数据，标准缺省值为 `1234567812345678`，框内已预填该值；**清空后同样按缺省值处理**，与只按"私钥 + 数据"实现的对接方也能对上；若对端用了自定义 ID（部分平台把设备编号、账号当 ID），在此填入即可；
- **签名长度不固定**：SM2 签名是 DER 编码的 `SEQUENCE{r, s}`，r、s 的最高位为 0 时会省掉前导零字节，所以 `sm2p256v1` 的长度在 70~72 字节之间浮动，两条 192 位曲线在 54~56 字节之间。**不要用固定长度去校验或拼接 SM2 签名**；
- **签名编码**：本页生成的签名**恒为 DER**；验签时除了 DER，还能直接接受部分设备 / SDK 交换的 `r‖s` 定长拼接（`sm2p256v1` 64 字节、192 位曲线 48 字节），两种写法按长度自动识别，不必手工转换；
- **输出编码**默认 Hex，可切 Base64；验签结论与 RSA 页一致（`Signature valid.` / `Signature INVALID.`）。

> 对接排查顺序：曲线 → 用户 ID → 签名格式。三者任一不一致都会验签失败，而报错信息都只说"无效"，所以必须逐项核对。

### 6. SM4（国密分组密码）

SM4 是国家密码标准的分组密码（GB/T 32907），密钥与分组长度都固定为 128 位，作用与 AES 对应。

- **固定 128 位**：所以本页没有密钥长度选项，密钥必须是 16 字节（Base64）；
- **模式**：CBC（默认）/ ECB / CTR / CFB128 / OFB，语义与 AES 页的同名模式一致（CBC、ECB 为块模式，后三种为流式用法），除 ECB 外都必须给 IV；
- **填充**：PKCS7（默认）/ PKCS5 / Zero / NoPadding。PKCS5 与 PKCS7 在 16 字节分组下等价（PKCS5 原本只定义 8 字节分组），保留两项是为了与按 PKCS5 命名的对端对齐；
- **流式模式（CTR / CFB128 / OFB）不填充**：填充下拉固定为 NoPadding 并置灰，密文与明文等长、明文不要求块对齐。与 AES 页一样，这三项没有完整性校验——密钥错或密文被截断都只会解出无意义的数据，结果区会补一行橙色 `Note:`；CTR 的 IV 是初始计数器块，同一密钥下绝不可复用；
- **Zero 填充会吃掉尾部 `00`**：加密时用 `00` 补齐最后一块，解密时把明文尾部所有 `00` 一并剥掉，所以长度会变短、真正以 `00` 结尾的数据无法还原（这一点与 AES 页的 `Zeros` **相反**——.NET 的 `Zeros` 解密时不剥除）。二进制数据请用 PKCS7；选 Zero 时结果区会补一行 `Note:` 说明；
- 选 NoPadding 时明文必须是 16 字节的整数倍（**只对块模式 CBC / ECB 有效**，流式模式按字节处理、不受此限），否则直接报错提示长度不符；
- **Generate Key** 一次生成配套的 Key 与 IV（各 16 字节，Base64）。

### 7. GCM（AES-GCM / SM4-GCM，认证加密）

GCM 是“加密 + 校验”一体的模式（AEAD）：加密时同时产出一个认证标签，解密时先验标签、再出明文，密文或标签被改过一个字节就整体拒绝。而 CBC / ECB 只保证机密性，密钥或 IV 不对时解出来只是一堆乱码，看不出数据有没有被篡改——这也是对端越来越多改用 GCM 的原因（Java 的 `AES/GCM/NoPadding`、国密网关的 SM4-GCM 都是这类）。

AES-GCM 与 SM4-GCM 的参数模型完全一致，因此共用一页，由页内 **Algorithm** 切换：

- **密钥**：AES 支持 128 / 192 / 256 位，SM4 固定 128 位（16 字节），均用 Base64 表示。切换算法时，若已填的密钥长度与新算法不匹配，密钥框会被清空并在结果区说明——避免拿着 32 字节的 AES 密钥去跑 SM4 才报错；
- **Nonce（12 字节，Base64）**：GCM 的随机量叫 nonce，**长度固定 12 字节**，不是 CBC 的 16 字节 IV，填 16 字节会直接报错。同一个密钥下**每条消息都必须换一个新的 nonce**：重用不仅会泄露两条明文的异或值，还会让人伪造认证标签，危害比 CBC 的 IV 重用严重得多。所以这一页单独提供 **New Nonce** 按钮，只换 nonce、不动密钥；若用同一组 Key + Nonce 连按两次 Encrypt，结果区会给出橙色警告；
- **认证标签（Tag Size）**：12 / 13 / 14 / 15 / 16 字节，**默认 16 字节**（128 位）。双方必须取同一个值，否则解密一律报认证失败；
- **AAD（附加认证数据）**：可留空。填了就会参与标签计算但不被加密，适合挂“设备号 / 时间戳 / 报文头”这类既要明文传输、又必须防篡改的字段。解密时 AAD 必须与加密时完全一致（少一个空格都算不一致）。AAD 的解析格式跟随 **Data** 下拉：选 Text 按当前编码转字节，选 Hex 按十六进制字节。输入框是单行，最多 32767 个字符（Hex 方式约合 16 KB 字节）；AAD 实际通常只有几十字节，太长既填不进去也没有安全收益；
- **Payload（标签排列）**：`Cipher | Tag`（默认，与 Java、OpenSSL 一致）或 `Tag | Cipher`（部分 .NET 与国产实现）。排列选错的表现是认证失败，不是乱码；
- **Data / Cipher / Encoding**：与 AES、SM4 页一致——输入可 Text 或 Hex，密文与标签可 Base64 或 Hex；
- **Generate Key** 一次生成配套的 Key 与 Nonce，结果区还会单独回显一行 `Tag:`，方便只取标签的场景；日志里的算法名带实际位长（如 `AES-256-GCM`）。

> 认证失败时结果区只给一句 `Authentication failed`，并列出需要逐项核对的内容（密钥、nonce、AAD、标签长度、排列顺序）。GCM 不会告诉你具体错在哪一项——能区分“标签错”与“数据错”的实现本身就是一种攻击入口。

### 8. 密钥文件读写（RSA / SM2）

非对称算法的密钥通常来自文件（OpenSSL 导出的 PEM、设备厂商给的 txt），每次复制粘贴既麻烦又容易粘错。四个非对称页都提供文件读写：

| 操作 | 位置 | 作用 |
|---|---|---|
| **Load…** | `Public Key` / `Private Key` 页签内，密钥框上方 | 从文件读入**当前这一个**密钥 |
| **Save…** | `Public Key` / `Private Key` 页签内，密钥框上方 | 把**当前这一个**密钥写入文件 |
| **Load Pair…** | 顶部密钥区左侧按钮列 | 一次读入公钥 + 私钥（单个文件内含两段） |
| **Save Pair…** | 顶部密钥区左侧按钮列 | 把公钥 + 私钥写入同一个文件，便于备份移交 |

- **导入不看格式**：文件里是 PEM 还是纯 Base64、PKCS#1 还是 PKCS#8，都能直接读——读入后按当前 Key Format 的下拉值重新写回框内，所以文件格式和下拉框不一致也不会显示成另一种样子；
- **导出跟着下拉走**：Save 写出的内容与框里看到的完全一致，选 `PEM / PKCS#8` 就写 `-----BEGIN PRIVATE KEY-----`，选 `Base64 / PKCS#1` 就写纯 Base64；
- **Save 要求框内有值**：公钥或私钥为空时 Save 会报错并提示，不会写出空文件；
- **Save Pair 要求两个框都有值**：只有一边有值时请用对应的 Save…；
- **写文件用 UTF-8 无 BOM**：否则 BOM 会被当成密钥正文的第一个字节，读回去解析失败；
- SM2 页的密钥是 Hex 语义，文件内容即 Hex 文本，读入后统一转小写，便于和别处的密钥逐字符比对。

### 9. 结果区与清理

- 结果区**追加输出**，连续操作的历史记录保留，便于对比"改一个参数后结果变了没有"；需要重来点 **Clear**；
- 只想清结果、保留输入时，在结果区点右键选 **Clear**：它只清结果区，输入框、Signature 框、密钥与各选项都不动；
- 成功信息绿色、错误信息红色，一眼可辨；
- **Clear 不清空密钥**：连续对多段数据加解密时，密钥是最不愿重贴的内容。RSA Sign / SM2 Sign 页的 Clear 还会一并清空签名框。

---

## 三、应用场景

### 场景一：与第三方平台的加密接口对接

平台文档给出"RSA 公钥 + AES 密钥"，但自己算出来的密文对方解不开：

- 用 RSA Cipher 的 **Convert** 把平台给的密钥转成项目里需要的封装格式（如 Java 侧要 PKCS#8）；
- 用 AES 页逐项比对模式（CBC / ECB / CFB8 / CFB128 / CTR / OFB）、填充（PKCS7 / Zeros）、IV 与编码——这四项任一不同结果就完全不同。文档只写"CFB"时先试 CFB128（Java / OpenSSL 的默认口径），写成 CFB8 才选 CFB8；
- 用 RSA Sign 复现对方的签名算法，验证签名串是否一致。

### 场景二：固件 / 升级包签名校验

- 发布前用私钥对固件摘要签名，把签名随包发布；
- 现场用公钥验签，确认固件未被替换或损坏；
- 国密项目用 SM2 Sign 完成同一套流程，注意用户 ID 与曲线要和设备端一致。

### 场景三：国密改造验证

设备从 RSA/AES 迁移到 SM2/SM4 时：

- 同一段业务数据分别用 AES 与 SM4 加密，比对密文长度、分组对齐行为；
- 用 SM2 三条曲线分别试算，确认设备实际使用的曲线；
- C1C2C3 与 C1C3C2 密文互转比对——若设备把两种排列混用，表现为"密文长度一样但解不开"，这一项最容易被忽略。

### 场景四：密钥格式搬运

同一个 RSA 密钥在不同生态里有四种写法：OpenSSL traditional（PEM/PKCS#1）、PKCS#8（Java、C#、大多数 SDK）、以及去掉首尾标记的纯 Base64。Cipher Toolkit 的 Convert 一次完成转换，导入时则不必关心是哪种——粘贴进去自动识别。

### 场景五：教学与协议学习

- 亲手改一个字节看验签失败，理解摘要与签名的关系；
- 对比 ECB 与 CBC 模式下相同明文块的密文差异，理解为什么 ECB 不安全；
- 用同一组 Key / IV 分别跑 CFB128、CTR、OFB：前 16 字节密文完全相同，从第二块起才分叉——这正是"拿一小段明文试一下就以为模式选对了"会翻车的原因；
- 观察 AES 与 SM4 的密文长度、填充对齐行为。

---

## 四、快速上手

### 第一步：打开插件

在主界面插件树中找到 **Cipher Toolkit**，创建功能实例。窗口底部有七个选项卡：`AES` / `SM4` / `AES / SM4 GCM` / `RSA Cipher` / `RSA Sign` / `SM2 Cipher` / `SM2 Sign`——三个分组密码在前，非对称算法在后，默认停在 **AES**。

### 第二步：生成一对密钥（以 RSA 为例）

1. Key Size 选 `2048`，Key Format 选 `Base64 / PKCS#1`；
2. 点 **Generate**，几秒内公私钥两个框自动填入（4096 位需要数秒，期间按钮会临时禁用）；
3. 需要别的格式时，切换 Key Format 后点 **Convert**，两个框即按新格式重写；
4. 想留档就点 **Save Pair…** 存成一个文件，下次点 **Load Pair…** 直接读回来，不必再生成；只备份公钥或只备份私钥时，用对应框右侧的 **Save…**。

### 第三步：加密一段数据

1. 在上方输入框填写要加密的内容（水印 `Plaintext (Text / Hex) to encrypt, or ciphertext (Base64 / Hex) to decrypt...`）；
2. Data 选 `Text`，Encoding 保持 `UTF-8`；Padding 保持 `OAEP / SHA-256`；Cipher 选 `Base64`；
3. 点 **Encrypt**，结果区显示：

```
Encrypt OK — plaintext 16 bytes, ciphertext 256 bytes (RSA/OAEPPadding/SHA256).
o43ah...（Base64 密文）
```

### 第四步：解密验证

1. 把上一步的密文粘回输入框（Cipher 仍为 `Base64`）；
2. 点 **Decrypt**，结果区给出明文文本与 Hex：

```
Decrypt OK — ciphertext 256 bytes, plaintext 16 bytes (RSA/OAEPPadding/SHA256).
Text (utf-8): hello rsa 图传
Hex: 68656c6c6f2072736120e59bb4e4bca0
```

### 第五步：签名与验签

1. 切到 **RSA Sign** 页，密钥框与本页不共享，需要重新生成或粘贴；
2. 填数据，Digest 选 `SHA-256`，点 **Sign**，签名写入 Signature 框；
3. 点 **Verify**，看到绿色 `Signature valid.` 即通过；改一个字节再验，会变成红色 `Signature INVALID.`。

### 第六步：国密算法

切到 **SM2 Cipher** 页：Curve 保持 `sm2p256v1`，点 **Generate** 生成 Hex 公私钥，Cipher 保持默认 `Hex`，即可加密。SM4 页操作与 AES 页完全一致。

---

## 五、功能详解

### 界面布局

对称与非对称采用同一套骨架，只有顶部密钥区的内容不同。

```
对称（AES / SM4）
  ┌ 顶部密钥条      Key Size [▼]  [Generate Key]
  │                 Key → IV → 灰字算法提示（密钥长度 · 分组 · IV 要求）
  └ 下方左右两栏（中间分隔条可拖动）
       左栏   参数表单：标签在上、控件在下
              Mode / Padding / Data / Cipher / Encoding
       右栏   Input → [Encrypt] [Decrypt] …… [Copy] [Clear] → Result

非对称（RSA / SM2）
  ┌ 顶部密钥区
  │   左侧  [Generate] [Convert] [Load Pair…] [Save Pair…]
  │         Key Size [▼]  Key Format [▼]（SM2 换成 Curve）
  │   右侧  Public Key / Private Key 两个页签，
  │         每页 [Load…] [Save…] 在密钥框上方
  └ 下方左右两栏（中间分隔条可拖动）
       左栏   参数表单：标签在上、控件在下
              Padding / Data / Cipher / Encoding
              签名页换成 Digest / Data / Sign Fmt / Encoding（SM2 签名页另有 User ID）
       右栏   签名页先有一行 Signature，再是
              Input → [Sign] [Verify] …… [Copy] [Clear] → Result
```

七个选项卡共用同一套骨架：**顶部密钥区 → 下方左栏参数 + 右栏输入/结果**，切页时只有字段内容变化。

- **顶部密钥区**：对称算法是一条「Key Size + Generate Key」生成行，加 Key、IV 两行；非对称算法左边是「造密钥」的按钮与参数，右边把公钥、私钥拆成两个页签，各自的 `Load… / Save…` 就贴在密钥框上方——单把密钥的读写不必再在两行长列表里找按钮；
- **密钥区与下方两栏之间也有一条可拖动的分隔条**：密钥框想看全文时把密钥区往上拉，想把参数与结果做得更宽时往下压；窗体缩放时密钥区高度保持不变，多出来的高度都留给下方两栏；
- **左栏参数**：加密/解密真正用到的参数竖排成一张表单，**标签在上、控件在下**，一条参数占一行。这样标签有多长都不会把控件顶到右边去，一列控件左沿对齐；槽距与 Modbus Master 的串口参数组同一节奏（标签高 16 + 间距 5 + 控件高 30）。参数变了只看左栏，结果变了只看右栏；
- **左右两栏之间是可拖动的分隔条**：写长密钥、长标签时可以往右拖，左栏里的下拉框会跟着变宽（固定宽度模式，右栏相应收窄）；拖动范围受左栏最小宽度 240px 限制，不会把控件压到看不清；分隔条上有一个**朝左的箭头**，点一下把参数栏整个收起、把整幅宽度让给输入与结果，再点一下展开；
- **右栏**：签名页在 Input 上方多一行 Signature（Sign 写入、Verify 读取）；Input 与 Result 之间是操作条，动作按钮（Encrypt / Decrypt 或 Sign / Verify）靠左，结果按钮（Copy / Clear）靠右，**Clear 恒在最右且为红色**；
- Input 与 Result 之间另有一条可拖动的分隔条，写长报文时可以把输入区拉大、结果区留窄；
- 结果区为空时居中显示操作提示（如 `No result yet.`），有内容后自动隐去。

### 各页控件一览

| 选项卡 | 密钥区（左 / 右） | 左栏参数（标签在上） | 操作条 |
|---|---|---|---|
| AES | 一条生成行：Key Size + Generate Key，下面 Key、IV | Mode / Padding / Data / Cipher / Encoding | Encrypt、Decrypt、Copy、Clear |
| SM4 | 一条生成行：Generate Key，下面 Key、IV | Mode / Padding / Data / Cipher / Encoding | Encrypt、Decrypt、Copy、Clear |
| AES / SM4 GCM | 一条生成行：Algorithm、Key Size、Generate Key、New Nonce，下面 Key、Nonce | Tag Size / Payload / Data / Cipher / AAD / Encoding | Encrypt、Decrypt、Copy、Clear |
| RSA Cipher | 左：Generate、Convert、Load Pair…、Save Pair…、Key Size、Key Format<br>右：Public Key / Private Key 两页签 | Padding / Data / Cipher / Encoding | Encrypt、Decrypt、Copy、Clear |
| RSA Sign | 同上 | Digest / Data / Sign Fmt / Encoding | Sign、Verify、Copy、Clear（Signature 在 Input 上方） |
| SM2 Cipher | 左：Generate、Load Pair…、Save Pair…、Curve<br>右：Public Key / Private Key 两页签 | Cipher Mode / Data / Cipher / Encoding | Encrypt、Decrypt、Copy、Clear |
| SM2 Sign | 同上 | User ID（预填标准缺省值）/ Data / Sign Fmt / Encoding | Sign、Verify、Copy、Clear（Signature 在 Input 上方） |

**Clear 固定在最右侧且为红色**：七个页面位置一致，连续操作后想清屏时不必找按钮在哪。**Load Pair… / Save Pair… 只出现在四页非对称算法上**，对称算法一对 Key/IV 直接粘贴更快。

### 密钥文件

导入时自动识别，导出时按 Key Format 或当前框内格式写出：

| 场景 | 文件内容 | 说明 |
|---|---|---|
| Save（PEM） | `-----BEGIN PUBLIC KEY-----` 等首尾标记 + 换行折行的 Base64 | 可直接给 OpenSSL、Java、Go 使用 |
| Save（Base64） | 单行纯 Base64，无首尾标记 | 给只认裸串的老接口 |
| Save Pair | 注释头 + 两个节标记 + 两段密钥 | 见下 |
| SM2 Save | 小写 Hex 文本（默认曲线 `sm2p256v1`：公钥 130 字符、私钥 64 字符；192 位曲线：98 / 48 字符） | 与设备手册里的写法一致 |

密钥对文件由本插件自己约定格式，人和工具都能读：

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

读密钥对文件时，先按 `# --- xxx key ---` 节标记拆分；没有标记时退化为按 `-----BEGIN/END xxx-----` 扫描，所以把 OpenSSL 导出的两个 PEM 直接首尾相接拼成一个文件，也能正确读出公私钥。

> **保管提醒**：Save / Save Pair 写出的私钥是**明文**（UTF-8 无 BOM），本工具不加密、不设文件权限。请存放于受控目录，导出后自行加密或移入密钥库；需要移交时优先走专用通道，不要随日志、聊天窗口传递。

### 输入与输出格式

| 下拉 | 取值 | 说明 |
|---|---|---|
| Data | Text / Hex | 待加密或待签名的数据。Text 按 Encoding 转字节；Hex 直接按原始字节 |
| Cipher | Base64 / Hex | 密文的表示方式。RSA·AES·SM4 默认 Base64，SM2 默认 Hex |
| Sign Fmt | Base64 / Hex | 签名的表示方式。RSA Sign 默认 Base64，SM2 Sign 默认 Hex |
| Encoding | 七种编码 | 仅在 Data 为 Text 时有效，默认 UTF-8 |

**Hex 输入的宽容度**：空格、换行、制表符、逗号（含全角 `，`）、分号（含全角 `；`）、连字符、冒号（含全角 `：`）都会被忽略，`0x` 前缀也会被剔除。所以 `0x01, 03\n00-00` 与 `01030000` 等价，可以直接粘贴从日志、手册里复制的报文。但**长度必须为偶数、字符必须合法**，否则报错：

| 提示 | 含义 | 处理 |
|---|---|---|
| `Hex input is empty.` | 去掉分隔符后没有内容 | 检查是否只粘了分隔符 |
| `Hex Length Error: odd character count (n)` | Hex 字符数为奇数 | 常见于少粘一位或 `0` 与 `O` 混淆 |
| `Invalid Hex Character 'x' At Position n` | 第 n 位出现非 Hex 字符（位置**从 1 开始数**） | 提示会指明位置，逐位核对即可 |

### 密钥的输入与识别

| 页 | 公钥 | 私钥 |
|---|---|---|
| RSA Cipher / RSA Sign | 以 `-----BEGIN` 开头按 PEM 解析，否则按 Base64 解析 | 同上；纯 Base64 时自动先试 PKCS#8，再试 PKCS#1 |
| SM2 Cipher / SM2 Sign | Hex，长度随曲线：`sm2p256v1` 65 字节（带 `04` 前缀）或 64 字节（X‖Y）；192 位曲线 49 / 48 字节 | Hex，`sm2p256v1` 32 字节；192 位曲线 24 字节（旧版工具按 32 字节、前 8 字节 `00` 导出的写法也接受） |

RSA 密钥粘贴时**不需要指定格式**：PEM 与 Base64 由首行标记自动区分，PKCS#1 与 PKCS#8 也由解析结果自动判定（两者的 DER 结构互斥，不会解析错）。只有"生成"和"转换"时才需要选 Key Format——它决定**输出**成哪种写法。

### Key Format 四种写法对照

| 选项 | 私钥首行 | 典型来源 |
|---|---|---|
| Base64 / PKCS#1 | （无首尾标记） | 老版本 OpenSSL、部分设备固件 |
| Base64 / PKCS#8 | （无首尾标记） | Java、C#、Go 等多数 SDK |
| PEM / PKCS#1 | `-----BEGIN RSA PRIVATE KEY-----` | OpenSSL traditional（`openssl genrsa`） |
| PEM / PKCS#8 | `-----BEGIN PRIVATE KEY-----` | OpenSSL 新版（`openssl genpkey`）、主流云平台 |

公钥的输出只有一种结构：X.509 SubjectPublicKeyInfo（PEM 首行 `-----BEGIN PUBLIC KEY-----`，即 OpenSSL 默认的公钥写法），所以 Key Format 只决定写 Base64 还是 PEM，不改变结构。导入比输出宽松：SPKI 与 PKCS#1 裸公钥（`-----BEGIN RSA PUBLIC KEY-----`，`openssl rsa -RSAPublicKey_out` 的产物）都能识别，但导出统一写成 SPKI。

---

## 六、进阶用法与技巧

1. **先用默认值跑通再对齐对端**：默认组合（RSA/OAEP-SHA256、AES-256/CBC/PKCS7、SM2/sm2p256v1/C1C2C3、SM4/CBC/PKCS7）覆盖多数标准实现，跑通后再逐项改成对端的参数，改动与结果一一对应，排查有据可依；
2. **一次只改一个参数**：AES 对接失败时，依次确认密钥长度 → 模式 → 填充 → IV → 编码，五项同时改会失去判断依据；
3. **用密文长度快速判断模式**：AES 密文长度等于明文长度 → 多半是 CFB8 / CFB128 / CTR / OFB，或块模式选了 NoPadding；等于上取整的 16 倍数 → 块模式 + 填充。SM2 密文长度 = 明文 + 97（`sm2p256v1`）或 + 81（两条 192 位曲线）；
4. **Convert 是格式搬运工**：拿到一份不知格式的 RSA 私钥，粘进框里点 Convert 选目标格式，比用 OpenSSL 命令行更快，也不会因忘记 `-traditional` 参数而导出成另一种封装；
5. **验签失败是诊断工具**：改一个字节观察从 valid 变 INVALID，可确认链路本身没问题；再用同一组参数比对对端的签名值，即可把问题锁定在"数据"还是"算法"；
6. **IV 每次都要新**：除 ECB 外的模式（CBC / CFB8 / CFB128 / CTR / OFB）每次加密前点一次 Generate Key（会同时给出新 Key 与新 IV），或自行更换 IV。所有模式都要求 IV 不可复用，CTR / OFB 尤其致命——同一组 (Key, IV) 复用两次，两条明文的异或值就直接泄露；
7. **SM2 签名别比长度**：`sm2p256v1` 70~72 字节、192 位曲线 54~56 字节都合法，比长度会误判。要比对就比 Base64/Hex 解码后的字节，或在同一 ID 与曲线下直接验签；
8. **敏感密钥不出本机**：全部计算在本地完成，不需要把私钥贴到在线工具里。

---

## 七、技术原理（面向专业技术人员）

### 算法实现来源

七个页面的全部加解密、签名验签能力都由 **Smart.Security 6.2.0** 提供（底层为 BouncyCastle.Cryptography），插件本身只做三件事：界面数据整理、密钥文本导入导出、结果着色输出。

| 页面 | 调用 |
|---|---|
| RSA Cipher | `SmartRSACipher.GenerateRSAKeyPair` / `Encrypt` / `Decrypt` / `Import*` / `Export*` |
| RSA Sign | `SmartRSACipher.Sign` / `VerifySign` |
| AES | `SmartAESCipher.GenerateKey` / `Encrypt` / `Decrypt` |
| SM2 Cipher | `SmartSM2Cipher.GenerateSM2KeyPair` / `Encrypt` / `Decrypt` |
| SM2 Sign | `SmartSM2Cipher.Sign` / `VerifySign` |
| SM4 | `SmartSM4Cipher.GenerateKey` / `Encrypt` / `Decrypt` |
| AES / SM4 GCM | `SmartAESGcmCipher` / `SmartSM4GcmCipher` 的 `GenerateKey` / `GenerateNonce` / `Encrypt` / `Decrypt`（用 byte[] 重载，标签与密文由本页按 Payload 下拉拼接） |

### 参数映射

- **RSA 填充**：下拉项一一映射到 `RSAPadding`（`PKCS1Padding` / `OAEPSHA1Padding` / `OAEPSHA256Padding` / `OAEPSHA384Padding` / `OAEPSHA512Padding` / `None`）；
- **RSA 摘要**：`SHA-1/256/384/512` 映射到 `RSASignAlgorithm`；
- **AES 模式与填充**：CBC / ECB / CFB8 直接使用 .NET 的 `CipherMode` 与 `PaddingMode`（走 Windows CNG，AES-NI 硬件加速），因此与 .NET 生态内的实现天然一致；ISO10126 因 .NET Core 起在 AES 上抛 `PlatformNotSupportedException` 而刻意不提供；
- **AES 的 CFB128 / CTR / OFB**：BCL 的 `CipherMode` 里没有可直接使用的实现——Windows 上 `OFB`、`CTS` 直接抛 `Specified cipher mode is not valid for this algorithm`；CFB 即使把 `FeedbackSize` 设成 128，也要求输入长度是 16 字节的整数倍，尾部不满一块就抛 `The input data is not a complete block`，做不到 OpenSSL / Java 那种任意长度的流式处理——这三项由 Smart.Security 6.2 起经 BouncyCastle 提供（`AesCipherMode`），密文与 OpenSSL 逐字节一致，插件侧只负责把下拉映射到枚举；
- **流式模式的填充强制为 None**：CFB8 / CFB128 / CTR / OFB 按标准都不填充。若给 CFB8 保留填充，.NET 会真的补字节（37 字节明文加密后变 38 字节），与任何不填充的实现都对不上；解密对端数据时又按块校验，导致 `Padding is invalid`；BouncyCastle 则会接受 `AES/CTR/PKCS7Padding` 这类组合并真的补填充，密文比明文多出整块字节。库侧与界面侧都强制取 None，不允许带填充；
- **SM2 密文排列**：`C1C2C3` / `C1C3C2` 映射到 BouncyCastle 的 `SM2Engine.Mode`；
- **SM4 模式与填充**：映射到 Smart.Security 的 `SM4CipherMode`（`ECB` / `CBC` / `CTR` / `CFB` / `OFB`）与 `SM4PaddingMode`（`NoPadding` / `PKCS5Padding` / `PKCS7Padding` / `ZeroPadding`）；流式模式同样只接受 `NoPadding`，其中 `CFB` 在 BouncyCastle 里是 128 位反馈，与 OpenSSL `-sm4-cfb` 逐字节一致；
- **GCM 参数**：Nonce 固定 12 字节、Tag 12~16 字节（默认 16），由 `SmartAESGcmCipher` / `SmartSM4GcmCipher` 自行校验；本页额外在调用前校验密钥长度与 nonce 长度，以便给出可执行的提示（库侧报的是参数名，现场不易读懂）；
- **GCM 的 Payload 排列**：`Cipher | Tag` 交给库的 byte[] 重载时先按顺序拼成一段再传入，`Tag | Cipher` 则先切开 —— 两种排列都能与对端对齐；
- **GCM 的 AAD**：按 Data 下拉解析（Text 用所选编码、Hex 用十六进制），留空即不传 AAD。GCM 里 AAD 长度为 0，传 `null` 与传空数组算出的标签完全相同（实测同 key/nonce 下标签逐字节一致），本页只是把空输入统一归一为 `null`，对端传空数组也能解开；注意纯空白输入同样按“不使用 AAD”处理，而含空格的非空 AAD 会原样计入字节。

### 密钥文本的导入判定

```
公钥文本 ──含 "-----BEGIN" ?── 是 ─→ ImportPublicKeyPem
                              └── 否 ─→ 去空白 → ImportPublicKey（Base64/DER）
                                        内部先按 X.509 SubjectPublicKeyInfo 解析
                                        └─ 抛异常 ─→ 按 PKCS#1 RSAPublicKey 解析

私钥文本 ──含 "-----BEGIN" ?── 是 ─→ ImportPrivateKeyPem（内部按 PEM 标记区分 #1/#8）
                              └── 否 ─→ 去空白 ─→ ImportPrivateKeyPkcs8
                                                  └─ 抛异常 ─→ ImportPrivateKey（PKCS#1）
```

"先 PKCS#8 再回落 PKCS#1"之所以安全，是因为 PKCS#1 的 DER 喂给 PKCS#8 解析会直接抛 `ArgumentException`——两条分支互斥，不存在"都能解析出结果、取错分支"的情形。公钥同理：SPKI 里带算法标识（`SEQUENCE{ AlgorithmIdentifier, BIT STRING }`），PKCS#1 是裸的 `SEQUENCE{ modulus, exponent }`，结构互斥；`openssl rsa -RSAPublicKey_out` 导出的正是后者，两种都能导入。

### 输出编码

- **Hex**：`Convert.ToHexString(...).ToLowerInvariant()`，与 Data Hasher 的输出口径一致（小写、无空格）；
- **Base64**：`Convert.ToBase64String(...)`；
- **Hex 输入解析**：先归一化（剔除空白、中文/英文逗号分号、连字符、冒号，并剥离**位于串首或分隔符之后**的 `0x` 前缀），再校验长度奇偶与字符合法性，最后 `Convert.FromHexString`。校验失败按"空 / 奇数长度 / 非法字符（带位置）"三档分别提示，避免把静默失败漏到界面上。`0x` 只在这个位置被剥离：`AA-BB`、`0x0A0B` 正常，而 `00x1`、`b0x1` 这类畸形输入会因残留的 `x` 报"非法 Hex 字符"，不会被悄悄改成另一个字节。

### 编码集来源

文本输入的编码下拉来自 `ICMaster.Common.EncodingEx`，与 Data Hasher、Super Toolbox、串口/TCP/UDP 插件共用同一份定义（UTF-8 / ASCII / Unicode / UTF-16BE / Latin-1 / GBK(CP936) / ANSI(当前系统代码页)）。

### 线程模型

RSA 密钥生成（尤其 4096 位）耗时可达数秒，放在线程池执行（`Task.Run`），生成期间禁用 Generate 按钮避免重入。其余运算通常为毫秒级，直接在 UI 线程完成；但 AES/SM4 处理**几 MB 级输入**时 UI 会短暂无响应（同步计算），大批量数据请分段处理。

---

## 八、常见问题（FAQ）

**Q1：同一个密钥和同一段明文，我的密文和别人的不一样，正常吗？**

正常。CBC / CFB8 带随机 IV，OAEP 填充本身也引入随机数，同样的输入每次加密结果都不同——这是加密算法应有的性质（语义安全）。判断是否对得上，要看**能不能解开**、签名的验签结果，而不是比密文。

**Q2：RSA 解密报错，或者解出来是乱码？**

按顺序核对四件事：① 填充方式是否与加密方一致（PKCS#1 对 OAEP 必然失败）；② 密文格式（Base64 / Hex）是否选对；③ 密文是否被截断、是否多了换行或引号；④ 公私钥是否配对（同一对密钥）。四项都确认后再怀疑数据本身曾被二次编码。

**Q3：RSA 加密提示明文过长？**

RSA 能加密的长度受填充占用限制：2048 位密钥 + OAEP/SHA-256 约 190 字节，PKCS#1 约 245 字节，裸 RSA 上限为密钥字节数减 1（256 字节密钥 → 255 字节；裸 RSA 按 `GetInputBlockSize()` 计算，比密钥长度少 1）。超过上限时请改用"RSA 加密对称密钥 + AES/SM4 加密业务数据"的混合方案，这也是业界的标准做法。

**Q4：AES 报 "CTR mode requires an explicit initialization vector"？**

除 ECB 外的模式都必须给 16 字节 IV（Base64 表示）：CBC / CFB8 / CFB128 / CTR / OFB 都要。提示原文是 `{模式名} mode requires an explicit initialization vector; falling back to an all-zero IV is not allowed`（SM4 页对应 `SM4 {模式名} mode requires an initialization vector`），花括号处就是当前选中的那一项——工具不允许悄悄回落到全零 IV。可以点 Generate Key 一次生成配套的 Key 与 IV；ECB 不需要 IV，切到 ECB 后该提示不会再出现。

**Q5：SM2 密文为什么比明文长很多？**

SM2 密文由 C1（曲线点，`sm2p256v1` 65 字节 / 192 位曲线 49 字节）+ C2（与明文等长）+ C3（32 字节摘要）组成，因此比明文长 97 字节（`sm2p256v1`）或 81 字节（`wapi192v1` / `wapip192v1`）。AES/SM4 才是"长度基本不变"的分组密码。

**Q6：SM2 验签一直失败？**

逐项核对三个要素：**曲线**（sm2p256v1 / wapi192v1 / wapip192v1）、**用户 ID**（留空即标准缺省值 `1234567812345678`，对端若自定义了 ID 必须填一致）、**签名格式**（Hex / Base64）。这三点任一不符都会失败，且报错都是"无效"。

**Q7：SM2 签名长度有时 70、有时 71、有时 72 字节，是不是有问题？**

没问题。SM2 签名是 DER 编码的 `SEQUENCE{r, s}`，整数的高位为零时会省略前导零，因此 `sm2p256v1` 在 70~72 字节之间浮动（192 位曲线 54~56 字节）。不要用固定长度校验签名；与只做 `r‖s` 定长拼接的设备对接时，直接把那 64（或 48）字节填进验签框即可，工具会自动识别。

**Q8：SM4 选 NoPadding 报长度错误？**

NoPadding 要求明文长度是 16 字节的整数倍。要么补足对齐，要么改用 PKCS7 / PKCS5（会自动填充并在解密时自动去除）。

**Q9：Convert 按钮没反应？**

公私钥两个框都是空的。Convert 只处理已填入的密钥，至少填一个才会执行；只有公钥时会保留私钥框不动。

**Q10：Clear 为什么没清掉密钥？**

设计如此。连续对多段数据加解密时，密钥最不愿反复重贴；Clear 只清输入框与结果区。想换密钥直接改对应的密钥框，或重新 Generate 覆盖。

**Q11：私钥粘贴进去提示解析失败？**

常见原因：从网页/文档复制时把换行丢了（PEM 的首尾标记行因此和其他内容挤在一起）、带上了首尾的引号或反引号、复制的是"公钥"却粘到了私钥框。PEM 文本必须保留 `-----BEGIN ...-----` 与 `-----END ...-----` 两行；纯 Base64 可以直接粘，空格与换行会被自动忽略。

**Q12：从文件 Load 进来的密钥，和文件里的内容看起来不一样？**

这是刻意的归一化：Load 会先把密钥解析成内部表示，再按**当前 Key Format 的下拉值**重新写回框内。所以文件里是 PKCS#8、而下拉选的是 `Base64 / PKCS#1` 时，框里显示的就是 PKCS#1 的 Base64——两边讲的是同一把密钥，只是写法不同。想原样保留文件写法，把 Key Format 切到对应的值再 Load。

**Q13：Save Pair 存出来的文件能直接给 OpenSSL 用吗？**

不能直接当单个密钥文件用——文件里同时有两段密钥，还有 `#` 开头的注释头与节标记。要交给别的工具，用对应框右侧的 **Save…** 单独导出，得到的就是干净的 PEM 或纯 Base64。Save Pair 的用途是**本工具自己留档与移交**，读回来靠 `# --- xxx key ---` 标记定位。

**Q14：GCM 解密一直报 Authentication failed，怎么查？**

按顺序核对五项：① **Nonce** 是否 12 字节且与加密端完全一致；② **Tag Size** 是否与加密端相同（12~16，默认 16）；③ **Payload** 排列是否选对（`Cipher | Tag` 还是 `Tag | Cipher`，选错必然是认证失败）；④ **AAD** 是否与加密端一字不差（包括空格与换行）；⑤ 密钥位长是否一致。GCM 只会告诉“对不上”，不会告诉是哪一项——这是刻意的，能区分具体原因的实现在密码学上叫 oracle，是要被避免的。

**Q15：AES 页切到 CFB8 / CFB128 / CTR / OFB 后填充下拉变灰了？**

设计如此。这四种都是流式用法，标准里不需要填充，OpenSSL、Java、BouncyCastle 的对应实现也从不填充；.NET 在 CFB 模式下若保留填充会多补 1 字节，并让解密对端密文时报 `Padding is invalid and cannot be removed.`。所以选这几项时填充固定为 None（SM4 页固定为 NoPadding），切回 CBC / ECB 会自动恢复你原先选的填充。

**Q16：CTR / OFB 解密出来是乱码，却显示 Decrypt OK？**

流式模式没有填充，也就没有"填充校验"这一层：密钥错、IV 错、密文被截断都不会报错，只会得到长度正确的无意义数据（块模式至少会抛 `Padding is invalid`）。这不是工具的缺陷，而是这几种模式的固有性质——它们只保证机密性，不保证完整性，结果区因此会补一行橙色 `Note:` 提醒。排查时用同一组 Key / IV 加密一段已知明文，比对密文的前 16 字节；需要"错了就报错"的能力，请改用 GCM 页（AES-GCM / SM4-GCM）。

---

## 九、与其他插件协同使用

| 插件 | 协同方式 |
|---|---|
| Data Hasher | 先哈希再签名是标准流程：用 Data Hasher 算出 SHA256/SM3 摘要（或其他哈希），再对摘要签名；本插件负责加解密与签名，不做哈希 |
| Super Toolbox | Base64 / Hex / URL 之间的搬运交给 Super Toolbox（如把密文做 URL 转义后再拼进 GET 请求）；本插件的 Hex 归一化可直接吃 Add Spaces 处理过的报文 |
| TCP Client / TCP Server / UDP 系列 | 设备通信链路上收到加密报文时，复制 Hex 到本插件解密、或加密后贴回发送框，完成"加密链路"的端到端验证 |
| Modbus Parse | 解析出寄存器数据后需要加密上传时，从报文取 Hex 数据在本插件加密，再与平台侧结果比对 |

---

## 十、适用人群

- **上位机 / 嵌入式开发工程师**：与平台、设备对接加密接口时的参数比对与联调；
- **工业安全与合规工程师**：国密 SM2 / SM4 改造验证、签名流程核对；
- **测试工程师**：构造加密报文、伪造与篡改测试数据、验证验签策略；
- **运维与技术支持**：现场快速判断"密文解不开"是参数问题还是数据问题；
- **信息安全学习者**：在真实工具里观察填充、模式、IV、摘要对结果的影响，理解教科书里的概念。

# 良友工控助手 - 插件文档中心

[English](./README.en.md)

## 项目简介

良友工控助手（ICMaster）是一款专为工业自动化领域设计的综合性调试与开发工具集。本项目为良友工控助手的官方插件文档中心，汇集了 16 款核心插件的完整使用指南、技术原理详解及应用场景说明。

良友工控助手致力于为工控工程师、自动化集成商、嵌入式开发者提供一站式的通信调试解决方案，覆盖 Modbus 协议、串口通信、网络调试、数据处理等常见工业场景。

想先了解产品的整体定位、核心能力与适用场景，请阅读 [良友工控助手简介](./plugins/良友工控助手简介.md)。

## 插件列表

本项目包含以下 16 款插件文档：

### 通信协议类

| 插件名称 | 说明 | 核心功能 |
|---------|------|---------|
| [Modbus Master](./plugins/modbus-master/readme.md) | Modbus 主站 | 协议与通道自由组合、表格化数据视图、多任务并行、请求响应匹配 |
| [Modbus Slave](./plugins/modbus-slave/readme.md) | Modbus 从站 | 多通道多协议接入、四类数据区模拟、自动变化规则、数据仿真 |
| [Modbus Parse](./plugins/modbus-parse/readme.md) | Modbus 报文解析 | 全协议帧结构解析、请求/响应方向识别、寄存器数值高级解析 |

### 网络通信类

| 插件名称 | 说明 | 核心功能 |
|---------|------|---------|
| [TCP Client](./plugins/tcp-client/readme.md) | TCP 客户端 | 连接管理、自动重连、双模式收发、多编码支持 |
| [TCP Server](./plugins/tcp-server/readme.md) | TCP 服务端 | 双栈网络监听、多客户端并发管理、灵活数据发送 |
| [TCP Forwarder](./plugins/tcp-forward/readme.md) | TCP 端口转发 | 多映射规则管理、Socks5 代理转发、连接级实时监控 |
| [UDP Unicast](./plugins/udp-unicast/readme.md) | UDP 单播 | 本地端口监听、指定目标发送、收发模式独立切换 |
| [UDP Broadcast](./plugins/udp-broadcast/readme.md) | UDP 广播 | 广播接收/发送、单播发送、数据报大小控制 |
| [UDP Multicast](./plugins/udp-multicast/readme.md) | UDP 组播 | 组播组接入、组播发送、环回控制、高级网络参数 |
| [WebSocket Client](./plugins/websocket-client/readme.md) | WebSocket 客户端 | ws / wss 连接、Text / Binary 帧收发、握手响应展示、JSON 校验与日志美化、子协议与自定义请求头 |
| [MQTT Client](./plugins/mqtt-client/readme.md) | MQTT 客户端 | TCP / TLS / WebSocket / WSS 四种传输、MQTT 3.1.1 / 5.0、通配符与共享订阅、QoS 0/1/2 与 Retain 发布、Text / Hex / JSON 负载查看、自动重连与重订阅恢复 |

### 串口通信类

| 插件名称 | 说明 | 核心功能 |
|---------|------|---------|
| [Serial Monitor](./plugins/serial-debug/readme.md) | 串口调试助手 | 完整串口参数配置、双模式数据收发、定时自动发送、DTR/RTS 控制 |

### 网络工具类

| 插件名称 | 说明 | 核心功能 |
|---------|------|---------|
| [Network Scanner](./plugins/port-scanner/readme.md) | 网络扫描 | 灵活目标规则配置、并发主机发现、自动端口扫描、Ping / Traceroute 链路诊断 |

### 数据工具类

| 插件名称 | 说明 | 核心功能 |
|---------|------|---------|
| [Data Hasher](./plugins/data-hasher/readme.md) | 数据哈希 | 数据哈希、文件哈希、HMAC 哈希，多种算法与大写/编码可选 |
| [Super Toolbox](./plugins/super-toolbox/readme.md) | 超级工具箱 | 字符串与 Hex 互转、URL / Base64 编解码、JWT 解码、JSON / XML 格式化与压缩、数值 ↔ Hex 换算、时间戳转换、校验和 / CRC 计算 |

### 加密与安全类

| 插件名称 | 说明 | 核心功能 |
|---------|------|---------|
| [Cipher Toolkit](./plugins/crypto-toolkit/readme.md) | 加密算法工具箱 | RSA / AES 加解密与签名验签、国密 SM2 / SM4、AES / SM4 GCM 认证加密、密钥格式转换 |

## 应用场景

良友工控助手主要适用于以下场景：

- **PLC 通信调试**：Modbus RTU/TCP 协议调试与数据采集
- **设备接入联调**：TCP/UDP 协议设备接入测试
- **协议学习与教学**：Modbus 协议解析与报文分析
- **嵌入式开发**：串口通信、AT 指令调试
- **物联网应用**：MQTT 主题订阅与消息发布调试、TCP/UDP 通信测试，以及设备与云平台之间的 WebSocket 长连接调试
- **网络运维**：端口扫描、主机发现、网络故障排查

## 快速开始

### 第一步：下载安装

请通过以下任一渠道获取最新版本客户端：

- **Microsoft Store**：搜索「良友工控助手」安装；
- **绿色版（Windows x64）**：在 [Releases](https://github.com/chinese1988/icmaster-docs/releases/latest) 下载 `ICMaster_<版本>_x64_green.zip`，解压后直接运行 `ICMaster.exe`，免安装、无需 .NET 运行时；
- **官方网站**：https://www.aomomo.top/

### 第二步：打开插件

启动客户端后，在插件列表中选择需要使用的插件并打开。

### 第三步：配置参数

根据实际需求配置通信参数（端口、波特率、IP地址等）。

### 第四步：开始使用

参照各插件的详细文档进行操作。

## 文档结构

每个插件的文档包含以下章节：

1. **总体概览**：插件功能简介与特性速览
2. **核心特性**：主要功能特性详细说明
3. **应用场景**：典型使用场景举例
4. **快速上手**：5-6 步快速入门指南
5. **功能详解**：界面布局与功能细节
6. **进阶用法与技巧**：高级使用技巧
7. **技术原理**：面向技术人员的原理说明
8. **常见问题（FAQ）**：常见问题解答
9. **与其他插件协同使用**：插件组合使用指南
10. **适用人群**：推荐用户群体

## 插件协同

部分典型插件组合使用场景：

- **Modbus 完整测试**：Modbus Master + Modbus Slave（主从联调）
- **报文分析**：Modbus Parse 配合任意通信插件（报文解析）
- **网络排查**：Network Scanner + TCP Client/Server（网络诊断）
- **数据处理**：Data Hasher + Super Toolbox（数据转换与校验）
- **加密联调**：Cipher Toolkit + 任意通信插件（加密链路的端到端验证）
- **WebSocket 联调**：WebSocket Client + Network Scanner / TCP Client（先确认端口开放，再对比裸 TCP 与 WebSocket 的握手与收发）
- **MQTT 联调**：MQTT Client + Network Scanner / WebSocket Client / Serial Monitor（先确认 Broker 端口开放，核对 MQTT over WebSocket 握手与子协议，验证串口转 MQTT 网关的双向转发）

## 文档更新

本项目文档会随良友工控助手客户端更新而持续维护。如有发现文档内容与实际功能不符，欢迎提交 Issue 或 Pull Request。

## 联系我们

- 官方网站：https://www.aomomo.top/
- 问题反馈：https://gitee.com/oodeveloper/icmaster-docs/issues

---

*本项目最终解释权归良友工控助手团队所有。*
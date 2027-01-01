# Liangyou Industrial Control Assistant - Plugin Documentation Center

[中文版](./README.md)

## Project Introduction

Liangyou Industrial Control Assistant (ICMaster) is a comprehensive debugging and development toolset designed specifically for the industrial automation field. This project serves as the official plugin documentation center for Liangyou Industrial Control Assistant, compiling complete usage guides, detailed explanations of technical principles, and application scenario descriptions for 16 core plugins.

Liangyou Industrial Control Assistant is committed to providing one-stop communication debugging solutions for industrial control engineers, automation integrators, and embedded developers, covering common industrial scenarios such as Modbus protocols, serial communication, network debugging, and data processing.

For an overview of the product's positioning, core capabilities and typical scenarios, see [ICMaster Introduction](./plugins/ICMaster-Introduction.en.md).

## Plugin List

This project includes documentation for the following 16 plugins:

### Communication Protocol Class

| Plugin Name | Description | Core Features |
|---------|------|---------|
| [Modbus Master](./plugins/modbus-master/readme.en.md) | Modbus Master | Free combination of protocols and channels, tabular data view, multi-task parallelism, request-response matching |
| [Modbus Slave](./plugins/modbus-slave/readme.en.md) | Modbus Slave | Multi-channel multi-protocol access, four types of data area simulation, automatic change rules, data emulation |
| [Modbus Parse](./plugins/modbus-parse/readme.en.md) | Modbus Message Parsing | Full protocol frame structure parsing, request/response direction identification, advanced register value parsing |

### Network Communication Class

| Plugin Name | Description | Core Features |
|---------|------|---------|
| [TCP Client](./plugins/tcp-client/readme.en.md) | TCP Client | Connection management, auto-reconnect, dual-mode send/receive, multi-encoding support |
| [TCP Server](./plugins/tcp-server/readme.en.md) | TCP Server | Dual-stack network listening, multi-client concurrent management, flexible data sending |
| [TCP Forwarder](./plugins/tcp-forward/readme.en.md) | TCP Port Forwarding | Multiple mapping rule management, Socks5 proxy forwarding, connection-level real-time monitoring |
| [UDP Unicast](./plugins/udp-unicast/readme.en.md) | UDP Unicast | Local port listening, specified destination sending, independent switching of send/receive modes |
| [UDP Broadcast](./plugins/udp-broadcast/readme.en.md) | UDP Broadcast | Broadcast receive/send, unicast sending, datagram size control |
| [UDP Multicast](./plugins/udp-multicast/readme.en.md) | UDP Multicast | Multicast group access, multicast sending, loopback control, advanced network parameters |
| [WebSocket Client](./plugins/websocket-client/readme.en.md) | WebSocket Client | ws / wss connections, Text / Binary frames, handshake response display, JSON validation and log formatting, subprotocols and custom headers |
| [MQTT Client](./plugins/mqtt-client/readme.en.md) | MQTT Client | TCP / TLS / WebSocket / WSS transports, MQTT 3.1.1 / 5.0, wildcard and shared subscriptions, QoS 0/1/2 and Retain publishing, Text / Hex / JSON payload views, auto-reconnect with re-subscribe recovery |

### Serial Communication Class

| Plugin Name | Description | Core Features |
|---------|------|---------|
| [Serial Monitor](./plugins/serial-debug/readme.en.md) | Serial Monitoring | Complete serial parameter configuration, dual-mode data send/receive, timed auto-sending, DTR/RTS control |

### Network Tools Class

| Plugin Name | Description | Core Features |
|---------|------|---------|
| [Network Scanner](./plugins/port-scanner/readme.en.md) | Network Scan / Host Discovery / Diagnostics | Flexible target rule configuration, concurrent host discovery, automatic port scanning, continuous ping and traceroute diagnostics |

### Data Tools Class

| Plugin Name | Description | Core Features |
|---------|------|---------|
| [Data Hasher](./plugins/data-hasher/readme.en.md) | Data Hashing | Data hash, file hash and HMAC hash with multiple algorithms, encoding and uppercase options |
| [Super Toolbox](./plugins/super-toolbox/readme.en.md) | Super Toolbox | String and Hex conversion, URL / Base64 encoding and decoding, JWT decoding, JSON / XML formatting and minification, number ↔ Hex conversion, timestamp conversion, checksum / CRC calculation |

### Encryption & Security

| Plugin Name | Description | Core Features |
|---------|------|---------|
| [Cipher Toolkit](./plugins/crypto-toolkit/readme.en.md) | Cipher Toolkit | RSA / AES encryption and signatures, SM2 / SM4 (Chinese national standards), AES / SM4 GCM authenticated encryption, key format conversion |

## Application Scenarios

Liangyou Industrial Control Assistant is primarily suitable for the following scenarios:

- **PLC Communication Debugging**: Modbus RTU/TCP protocol debugging and data collection
- **Device Integration Debugging**: TCP/UDP protocol device integration testing
- **Protocol Learning and Teaching**: Modbus protocol parsing and message analysis
- **Embedded Development**: Serial communication, AT command debugging
- **IoT Applications**: MQTT topic subscription and message publishing debugging, TCP/UDP communication testing, plus WebSocket long-connection debugging between devices and cloud platforms
- **Network Operations**: Port scanning, host discovery, network troubleshooting

## Quick Start

### Step 1: Download and Install

Get the latest client from any of the following:

- **Microsoft Store**: search for "Liangyou Industrial Control Assistant" and install;
- **Portable build (Windows x64)**: download `ICMaster_<version>_x64_green.zip` from [Releases](https://github.com/chinese1988/icmaster-docs/releases/latest), extract and run `ICMaster.exe` — no installation and no .NET runtime required;
- **Official website**: https://www.aomomo.top/

### Step 2: Open Plugin

After starting the client, select the plugin you need to use from the plugin list and open it.

### Step 3: Configure Parameters

Configure communication parameters (port, baud rate, IP address, etc.) according to actual requirements.

### Step 4: Get Started

Refer to the detailed documentation of each plugin for operation.

## Document Structure

Each plugin's documentation contains the following chapters:

1. **Overview**: Plugin function introduction and feature overview
2. **Core Features**: Detailed explanation of main functional features
3. **Application Scenarios**: Examples of typical use cases
4. **Getting Started**: 5-6 step quick start guide
5. **Feature Details**: Interface layout and functional details
6. **Advanced Usage and Tips**: Advanced usage techniques
7. **Technical Principles**: Principle explanation aimed at technical personnel
8. **Frequently Asked Questions (FAQ)**: Common question answers
9. **Collaboration with Other Plugins**: Plugin combination usage guide
10. **Target Audience**: Recommended user groups

## Plugin Collaboration

Typical plugin combination usage scenarios:

- **Complete Modbus Testing**: Modbus Master + Modbus Slave (Master-Slave Integration Debugging)
- **Message Analysis**: Modbus Parse combined with any communication plugin (Message Parsing)
- **Network Troubleshooting**: Network Scanner + TCP Client/Server (Network Diagnosis)
- **Data Processing**: Data Hasher + Super Toolbox (Data Conversion and Verification)
- **Encryption Integration**: Cipher Toolkit + any communication plugin (end-to-end verification of encrypted links)
- **WebSocket Integration**: WebSocket Client + Network Scanner / TCP Client (confirm the port is open, then compare raw TCP with WebSocket handshakes and traffic)
- **MQTT Integration**: MQTT Client + Network Scanner / WebSocket Client / Serial Monitor (confirm the broker port is open, verify the MQTT over WebSocket handshake and subprotocol, and validate bidirectional forwarding through a serial-to-MQTT gateway)

## Document Updates

This project's documentation will be continuously maintained alongside updates to the Liangyou Industrial Control Assistant client. If you find discrepancies between the document content and actual functionality, please feel free to submit an Issue or Pull Request.

## Contact Us

- Official Website: https://www.aomomo.top/
- Feedback: https://gitee.com/oodeveloper/icmaster-docs/issues

---

*The Liangyou Industrial Control Assistant team reserves the right of final interpretation of this project.*
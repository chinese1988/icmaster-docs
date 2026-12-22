# Liangyou Industrial Control Assistant - Plugin Documentation Center

## Project Introduction

Liangyou Industrial Control Assistant (ICMaster) is a comprehensive debugging and development toolset designed specifically for the industrial automation field. This project serves as the official plugin documentation center for Liangyou Industrial Control Assistant, compiling complete usage guides, detailed explanations of technical principles, and application scenario descriptions for 14 core plugins.

Liangyou Industrial Control Assistant is committed to providing one-stop communication debugging solutions for industrial control engineers, automation integrators, and embedded developers, covering common industrial scenarios such as Modbus protocols, serial communication, network debugging, and data processing.

## Plugin List

This project includes documentation for the following 14 plugins:

### Communication Protocol Class

| Plugin Name | Description | Core Features |
|---------|------|---------|
| [Modbus Master](./plugins/modbus-master/readme.md) | Modbus Master | Free combination of protocols and channels, tabular data view, multi-task parallelism, request-response matching |
| [Modbus Slave](./plugins/modbus-slave/readme.md) | Modbus Slave | Multi-channel multi-protocol access, four types of data area simulation, automatic change rules, data emulation |
| [Modbus Parse](./plugins/modbus-parse/readme.md) | Modbus Message Parsing | Full protocol frame structure parsing, request/response direction identification, advanced register value parsing |

### Network Communication Class

| Plugin Name | Description | Core Features |
|---------|------|---------|
| [TCP Client](./plugins/tcp-client/readme.md) | TCP Client | Connection management, auto-reconnect, dual-mode send/receive, multi-encoding support |
| [TCP Server](./plugins/tcp-server/readme.md) | TCP Server | Dual-stack network listening, multi-client concurrent management, flexible data sending |
| [TCP Forwarder](./plugins/tcp-forward/readme.md) | TCP Port Forwarding | Multiple mapping rule management, Socks5 proxy forwarding, connection-level real-time monitoring |
| [UDP Unicast](./plugins/udp-unicast/readme.md) | UDP Unicast | Local port listening, specified destination sending, independent switching of send/receive modes |
| [UDP Broadcast](./plugins/udp-broadcast/readme.md) | UDP Broadcast | Broadcast receive/send, unicast sending, datagram size control |
| [UDP Multicast](./plugins/udp-multicast/readme.md) | UDP Multicast | Multicast group access, multicast sending, loopback control, advanced network parameters |

### Serial Communication Class

| Plugin Name | Description | Core Features |
|---------|------|---------|
| [Serial Monitor](./plugins/serial-debug/readme.md) | Serial Monitoring | Complete serial parameter configuration, dual-mode data send/receive, timed auto-sending, DTR/RTS control |

### Network Tools Class

| Plugin Name | Description | Core Features |
|---------|------|---------|
| [Network Scanner](./plugins/port-scanner/readme.md) | Network Scan / Host Discovery / Diagnostics | Flexible target rule configuration, concurrent host discovery, automatic port scanning, continuous ping and traceroute diagnostics |

### Data Tools Class

| Plugin Name | Description | Core Features |
|---------|------|---------|
| [Data Hasher](./plugins/data-hasher/readme.md) | Data Hashing | Data hash, file hash and HMAC hash with multiple algorithms, encoding and uppercase options |
| [Super Toolbox](./plugins/super-toolbox/readme.md) | Super Toolbox | String and Hex conversion, URL / Base64 encoding and decoding, JWT decoding, JSON / XML formatting and minification, number ↔ Hex conversion, timestamp conversion |

### Encryption & Security

| Plugin Name | Description | Core Features |
|---------|------|---------|
| [Cipher Toolkit](./plugins/crypto-toolkit/readme.md) | Cipher Toolkit | RSA / AES encryption and signatures, SM2 / SM4 (Chinese national standards), AES / SM4 GCM authenticated encryption, key format conversion |

## Application Scenarios

Liangyou Industrial Control Assistant is primarily suitable for the following scenarios:

- **PLC Communication Debugging**: Modbus RTU/TCP protocol debugging and data collection
- **Device Integration Debugging**: TCP/UDP protocol device integration testing
- **Protocol Learning and Teaching**: Modbus protocol parsing and message analysis
- **Embedded Development**: Serial communication, AT command debugging
- **IoT Applications**: TCP/UDP communication testing prior to MQTT
- **Network Operations**: Port scanning, host discovery, network troubleshooting

## Quick Start

### Step 1: Download and Install

Please visit the Liangyou Industrial Control Assistant official website to download the latest version of the client.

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

## Document Updates

This project's documentation will be continuously maintained alongside updates to the Liangyou Industrial Control Assistant client. If you find discrepancies between the document content and actual functionality, please feel free to submit an Issue or Pull Request.

## License

This project's documentation is open source under the [MIT](./LICENSE) license.

## Contact Us

- Official Website: https://icmaster.example.com
- Technical Support: support@icmaster.example.com
- Feedback: https://gitee.com/oodeveloper/icmaster-docs/issues

---

*The Liangyou Industrial Control Assistant team reserves the right of final interpretation of this project.*
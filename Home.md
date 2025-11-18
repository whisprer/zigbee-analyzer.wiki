Welcome to the zigbee-analyzer wiki!
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Zigbee Analyzer</h1>
<p>A production-grade Zigbee network analyzer written in Rust, designed for security research, network debugging, and protocol analysis.</p>
<p><img src="https://img.shields.io/badge/zigbee-analyzer-blue" alt="Zigbee Analyzer">
<img src="https://img.shields.io/badge/rust-1.70+-orange" alt="Rust">
<img src="https://img.shields.io/badge/license-MIT%2FApache--2.0-green" alt="License"></p>
<h2>🎯 Project Overview</h2>
<p>Zigbee Analyzer is a comprehensive toolkit for capturing, analyzing, and reverse-engineering Zigbee (IEEE 802.15.4) networks. Built with a modular architecture, it supports multiple hardware adapters and provides real-time analysis capabilities.</p>
<p><strong>Key Features:</strong></p>
<ul>
<li>📡 <strong>Real-time packet capture</strong> with multiple hardware backend support</li>
<li>🔍 <strong>Deep protocol analysis</strong> (MAC, Network, APS, ZCL layers)</li>
<li>🌐 <strong>Network topology mapping</strong> and device discovery</li>
<li>🔐 <strong>Cryptographic analysis</strong> for encrypted networks</li>
<li>💾 <strong>PCAP export</strong> for Wireshark integration</li>
<li>🖥️ <strong>Terminal UI</strong> with live packet inspection</li>
<li>🧩 <strong>Modular architecture</strong> for easy extensibility</li>
</ul>
<h2>🚀 Quick Start</h2>
<pre><code class="language-bash"># Clone the repository
git clone https://github.com/yourusername/zigbee-analyzer.git
cd zigbee-analyzer

# Build all crates
cargo build --release

# Run with your hardware (auto-detects devices)
cargo run --release

# Or run specific examples
cargo run --example simple_capture
cargo run --example pcap_record output.pcap 60
</code></pre>
<h2>📚 Documentation Structure</h2>
<ul>
<li><strong>[[Getting Started]]</strong> - Installation and first capture</li>
<li><strong>[[Architecture]]</strong> - System design and crate structure</li>
<li><strong>[[Hardware Support]]</strong> - Compatible devices and drivers</li>
<li><strong>[[Protocol Documentation]]</strong> - IEEE 802.15.4 and Zigbee layers</li>
<li><strong>[[API Reference]]</strong> - Core APIs and traits</li>
<li><strong>[[Examples]]</strong> - Code examples and tutorials</li>
<li><strong>[[Driver Development]]</strong> - Creating new hardware drivers</li>
<li><strong>[[Contributing]]</strong> - Development guidelines</li>
<li><strong>[[Troubleshooting]]</strong> - Common issues and solutions</li>
</ul>
<h2>🛠️ Supported Hardware</h2>
<p>Currently supported Zigbee adapters:</p>

Device | Status | Capture | Injection | Notes
-- | -- | -- | -- | --
TI CC2531 | ✅ Stable | ✅ | ❌ | USB dongle, most common
TI CC2652R | 🚧 In Progress | ✅ | 🚧 | Newer, more capable
TI CC2652P | 🚧 Planned | - | - | High-power variant
Atmel RZRaven | 📋 Planned | - | - | AVR-based
nRF52840 | 📋 Planned | - | - | Nordic Semi dongle


<h2>💡 Use Cases</h2>
<ul>
<li><strong>Security Research</strong>: Analyze smart home device communications</li>
<li><strong>Network Debugging</strong>: Troubleshoot Zigbee mesh networks</li>
<li><strong>Protocol Development</strong>: Test custom Zigbee implementations</li>
<li><strong>Penetration Testing</strong>: Assess Zigbee network security</li>
<li><strong>IoT Research</strong>: Reverse-engineer proprietary protocols</li>
</ul>
<h2>🏗️ Architecture</h2>
<p>The project is organized as a Rust workspace with multiple crates:</p>
<pre><code>zigbee-analyzer/
├── zigbee-core/        # Core packet structures and parsing
├── zigbee-hal/         # Hardware abstraction layer
├── zigbee-drivers/     # Hardware-specific drivers
├── zigbee-analysis/    # Analysis and pattern recognition
├── zigbee-crypto/      # Cryptographic operations
├── zigbee-storage/     # Database and persistence
└── zigbee-ui/          # User interface (TUI)
</code></pre>
<p>See <strong>[[Architecture]]</strong> for detailed information.</p>
<h2>📖 Learning Resources</h2>
<ul>
<li><a href="https://standards.ieee.org/standard/802_15_4-2020.html">IEEE 802.15.4 Specification</a></li>
<li><a href="https://zigbeealliance.org/developer_resources/zigbee-specification/">Zigbee Alliance Specifications</a></li>
<li><a href="https://github.com/riverloopsec/killerbee">KillerBee Framework</a> (Python alternative)</li>
<li><a href="https://www.wireshark.org/docs/dfref/z/zbee.html">Wireshark Zigbee Dissectors</a></li>
</ul>
<h2>🤝 Contributing</h2>
<p>We welcome contributions! Please see our <strong>[[Contributing]]</strong> guide for:</p>
<ul>
<li>Code style guidelines</li>
<li>Testing requirements</li>
<li>Pull request process</li>
<li>Development setup</li>
</ul>
<h2>📄 License</h2>
<p>This project is dual-licensed under MIT OR Apache-2.0.</p>
<h2>🔗 Links</h2>
<ul>
<li><a href="https://github.com/yourusername/zigbee-analyzer">GitHub Repository</a></li>
<li><a href="https://github.com/yourusername/zigbee-analyzer/issues">Issue Tracker</a></li>
<li><a href="https://github.com/yourusername/zigbee-analyzer/discussions">Discussions</a></li>
<li><a href="https://crates.io/crates/zigbee-analyzer">Crates.io</a> (coming soon)</li>
</ul>
<hr>
<p><strong>Status</strong>: Active Development | <strong>Version</strong>: 0.1.0-alpha | <strong>Last Updated</strong>: November 2025</p></body></html><!--EndFragment-->
</body>
</html># Zigbee Analyzer

A production-grade Zigbee network analyzer written in Rust, designed for security research, network debugging, and protocol analysis.

![Zigbee Analyzer](https://img.shields.io/badge/zigbee-analyzer-blue)
![Rust](https://img.shields.io/badge/rust-1.70+-orange)
![License](https://img.shields.io/badge/license-MIT%2FApache--2.0-green)

## 🎯 Project Overview

Zigbee Analyzer is a comprehensive toolkit for capturing, analyzing, and reverse-engineering Zigbee (IEEE 802.15.4) networks. Built with a modular architecture, it supports multiple hardware adapters and provides real-time analysis capabilities.

**Key Features:**
- 📡 **Real-time packet capture** with multiple hardware backend support
- 🔍 **Deep protocol analysis** (MAC, Network, APS, ZCL layers)
- 🌐 **Network topology mapping** and device discovery
- 🔐 **Cryptographic analysis** for encrypted networks
- 💾 **PCAP export** for Wireshark integration
- 🖥️ **Terminal UI** with live packet inspection
- 🧩 **Modular architecture** for easy extensibility

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/yourusername/zigbee-analyzer.git
cd zigbee-analyzer

# Build all crates
cargo build --release

# Run with your hardware (auto-detects devices)
cargo run --release

# Or run specific examples
cargo run --example simple_capture
cargo run --example pcap_record output.pcap 60
```

## 📚 Documentation Structure

- **[[Getting Started]]** - Installation and first capture
- **[[Architecture]]** - System design and crate structure
- **[[Hardware Support]]** - Compatible devices and drivers
- **[[Protocol Documentation]]** - IEEE 802.15.4 and Zigbee layers
- **[[API Reference]]** - Core APIs and traits
- **[[Examples]]** - Code examples and tutorials
- **[[Driver Development]]** - Creating new hardware drivers
- **[[Contributing]]** - Development guidelines
- **[[Troubleshooting]]** - Common issues and solutions

## 🛠️ Supported Hardware

Currently supported Zigbee adapters:

| Device | Status | Capture | Injection | Notes |
|--------|--------|---------|-----------|-------|
| TI CC2531 | ✅ Stable | ✅ | ❌ | USB dongle, most common |
| TI CC2652R | 🚧 In Progress | ✅ | 🚧 | Newer, more capable |
| TI CC2652P | 🚧 Planned | - | - | High-power variant |
| Atmel RZRaven | 📋 Planned | - | - | AVR-based |
| nRF52840 | 📋 Planned | - | - | Nordic Semi dongle |

## 💡 Use Cases

- **Security Research**: Analyze smart home device communications
- **Network Debugging**: Troubleshoot Zigbee mesh networks
- **Protocol Development**: Test custom Zigbee implementations
- **Penetration Testing**: Assess Zigbee network security
- **IoT Research**: Reverse-engineer proprietary protocols

## 🏗️ Architecture

The project is organized as a Rust workspace with multiple crates:

```
zigbee-analyzer/
├── zigbee-core/        # Core packet structures and parsing
├── zigbee-hal/         # Hardware abstraction layer
├── zigbee-drivers/     # Hardware-specific drivers
├── zigbee-analysis/    # Analysis and pattern recognition
├── zigbee-crypto/      # Cryptographic operations
├── zigbee-storage/     # Database and persistence
└── zigbee-ui/          # User interface (TUI)
```

See **[[Architecture]]** for detailed information.

## 📖 Learning Resources

- [[IEEE 802.15.4 Specification](https://standards.ieee.org/standard/802_15_4-2020.html)](https://standards.ieee.org/standard/802_15_4-2020.html)
- [[Zigbee Alliance Specifications](https://zigbeealliance.org/developer_resources/zigbee-specification/)](https://zigbeealliance.org/developer_resources/zigbee-specification/)
- [[KillerBee Framework](https://github.com/riverloopsec/killerbee)](https://github.com/riverloopsec/killerbee) (Python alternative)
- [[Wireshark Zigbee Dissectors](https://www.wireshark.org/docs/dfref/z/zbee.html)](https://www.wireshark.org/docs/dfref/z/zbee.html)

## 🤝 Contributing

We welcome contributions! Please see our **[[Contributing]]** guide for:
- Code style guidelines
- Testing requirements
- Pull request process
- Development setup

## 📄 License

This project is dual-licensed under MIT OR Apache-2.0.

## 🔗 Links

- [[GitHub Repository](https://github.com/yourusername/zigbee-analyzer)](https://github.com/yourusername/zigbee-analyzer)
- [[Issue Tracker](https://github.com/yourusername/zigbee-analyzer/issues)](https://github.com/yourusername/zigbee-analyzer/issues)
- [[Discussions](https://github.com/yourusername/zigbee-analyzer/discussions)](https://github.com/yourusername/zigbee-analyzer/discussions)
- [[Crates.io](https://crates.io/crates/zigbee-analyzer)](https://crates.io/crates/zigbee-analyzer) (coming soon)

---

**Status**: Active Development | **Version**: 0.1.0-alpha | **Last Updated**: November 2025
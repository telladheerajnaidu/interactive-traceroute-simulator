# 🌐 Interactive Traceroute & Network Simulator

A comprehensive web-based educational tool for simulating network traceroute and ping operations with interactive topology design.

![Network Simulator](https://img.shields.io/badge/status-active-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)

## ✨ Features

### 🛠️ Network Topology Designer
- **Drag & Drop Interface** - Add routers, switches, servers, firewalls, and cloud devices
- **Visual Network Builder** - Connect devices by right-clicking and selecting devices
- **Real-time Configuration** - Click devices to modify IP addresses, hostnames, and status
- **Pre-built Scenarios** - Home Network, Enterprise Network, and Complex Multi-path topologies

### 🔍 Interactive Traceroute Simulation
- **Realistic Packet Flow** - Animated visualization showing how packets traverse the network
- **Comprehensive Error Simulation** including:
  - `*` Request timeouts
  - `!H` Host unreachable
  - `!N` Network unreachable  
  - `!P` Protocol unreachable
  - `!F` Fragmentation needed
  - **Too many hops** - TTL exceeded errors
- **Configurable Parameters** - Max hops (default 30), timeout values, packet size

### 🏓 Advanced Ping Functionality
- **Real-time Ping Results** with packet count, interval, and size configuration
- **Detailed Statistics** - RTT measurements, packet loss, jitter, and standard deviation
- **Visual Feedback** - Animated packet transmission with success/failure indicators

### ⚙️ Device Configuration & Error Injection
- **Per-device Settings** - Configure IP addresses, hostnames, latency, and operational status
- **Error Simulation** - Set devices to offline, timeout, or online states
- **Network Performance** - Configurable base latency for realistic network simulation

## 🚀 Getting Started

### Quick Start
1. Open `index.html` in your web browser
2. Use **Quick Topologies** to load pre-built networks
3. Or drag devices from the library to create your own topology
4. Switch to **Traceroute** or **Ping** tabs to run simulations

### Building Custom Networks
1. **Add Devices**: Drag from Device Library to canvas
2. **Connect Devices**: Right-click to enter connection mode, then click two devices
3. **Configure**: Click on devices to modify their settings
4. **Simulate**: Use Traceroute/Ping tabs to test network behavior

## 🎯 Educational Value

Perfect for:
- **Network Administration Students** learning routing and troubleshooting
- **CCNA/CCNP Certification** preparation
- **Network Engineers** demonstrating concepts to colleagues
- **IT Professionals** understanding network packet flow and error conditions

## 🛠️ Technical Implementation

- **Pure HTML5/CSS3/JavaScript** - No external dependencies
- **Canvas-based Visualization** - Smooth animations and interactions
- **Responsive Design** - Works on desktop and tablet devices
- **Modular Architecture** - Clean, maintainable code structure

## 📱 Browser Compatibility

- ✅ Chrome 60+
- ✅ Firefox 55+  
- ✅ Safari 12+
- ✅ Edge 79+

## 🤝 Contributing

Contributions welcome! Feel free to:
- Report bugs or suggest features
- Submit pull requests
- Improve documentation
- Add new network scenarios

## 📄 License

MIT License - feel free to use for educational and commercial purposes.

## 🎉 Live Demo

[View Live Demo](https://telladheerajnaidu.github.io/interactive-traceroute-simulator/)

---

**Built with ❤️ for network education and learning**

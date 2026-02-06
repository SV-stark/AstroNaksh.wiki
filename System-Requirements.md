# 💻 System Requirements

Complete system requirements for running AstroNaksh on Windows, Linux, and Web.

---

## 📋 Minimum Requirements

| Specification | Minimum | Recommended |
|---------------|---------|-------------|
| **Operating System** | Windows 10 (64-bit) / Ubuntu 20.04 | Windows 11 / Ubuntu 22.04+ |
| **Processor** | Intel Core i3 / AMD equivalent | Intel Core i5+ / AMD Ryzen 5+ |
| **RAM** | 4 GB | 8 GB or more |
| **Storage** | 500 MB free space | 1 GB free space |
| **Display** | 1280 × 720 resolution | 1920 × 1080 or higher |
| **Graphics** | OpenGL 2.0 support | Dedicated GPU recommended |

---

## 🖥️ Windows Requirements

### Supported Versions
- Windows 10 (version 1809 or later)
- Windows 11 (all versions)

### Additional Requirements
- Visual C++ Redistributable (usually pre-installed)
- Microsoft Edge WebView2 (for web features)

### Installation Size
- Application: ~150 MB
- Swiss Ephemeris data: ~300 MB
- City database: ~50 MB

---

## 🐧 Linux Requirements

### Supported Distributions
- Ubuntu 20.04 LTS or later
- Fedora 35 or later
- Debian 11 or later
- Other distributions with GTK3 support

### Dependencies
```bash
sudo apt-get install libgtk-3-0 libblkid1 liblzma5
```

### Additional Notes
- X11 or Wayland display server
- glibc 2.17 or later

---

## 🌐 Web Requirements

### Supported Browsers
| Browser | Minimum Version |
|---------|-----------------|
| Google Chrome | 88+ |
| Mozilla Firefox | 85+ |
| Microsoft Edge | 88+ |
| Safari | 14+ |

### Browser Features Required
- JavaScript enabled
- WebGL support
- Local storage enabled
- Cookies enabled (for preferences)

### Recommended Settings
- Hardware acceleration enabled
- At least 1280 × 720 viewport

---

## 📱 Not Currently Supported

| Platform | Status |
|----------|--------|
| Android | Not available |
| iOS | Not available |
| macOS | Not officially tested |

> **Note:** Mobile versions may be available in future releases.

---

## ⚡ Performance Recommendations

### For Best Experience

| Factor | Recommendation |
|--------|----------------|
| **SSD** | Faster chart loading |
| **16 GB RAM** | Multiple charts simultaneously |
| **1080p Display** | Full chart visibility |
| **Wired Internet** | Faster initial setup |

### What Affects Performance
- Number of saved charts
- Chart complexity (multiple vargas)
- Display resolution
- Background applications

---

## 🧪 Checking Compatibility

### Windows
```powershell
# Check Windows version
winver
```

### Linux
```bash
# Check distribution
cat /etc/os-release

# Check glibc version
ldd --version
```

### Browser
Visit `chrome://gpu` (Chrome) or `about:support` (Firefox) to check WebGL support.

---

## 🔗 Related Topics

| Topic | Description |
|-------|-------------|
| [[Installation|Installation]] | How to install AstroNaksh |
| [[Quick Start|Quick-Start]] | Getting started guide |

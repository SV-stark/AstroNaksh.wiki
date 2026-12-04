# 📥 Installation Guide

This guide covers all methods to install and run AstroNaksh on your system.

---

## 📋 Prerequisites

Before installing, ensure you have:

| Requirement | Version |
|-------------|---------|
| **Dart SDK** | ^3.10.7 (via Flutter SDK) |
| **Flutter SDK** | Compatible with Dart ^3.10.7 |
| **Git** | Latest version |

---

## 💻 System Requirements

| Specification | Minimum | Recommended |
|---------------|---------|-------------|
| **Operating System** | Windows 10 / Ubuntu 20.04 | Windows 11 / Ubuntu 22.04 |
| **RAM** | 4 GB | 8 GB+ |
| **Storage** | 500 MB free | 1 GB free |
| **Display** | 1280 × 720 | 1920 × 1080 |

---

## 🔧 Installation Methods

### Method 1: From Source (Developers)

1. **Clone the Repository**
   ```bash
   git clone https://github.com/SV-stark/AstroNaksh.git
   cd AstroNaksh
   ```

2. **Install Dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the Application**
   ```bash
   flutter run
   ```

### Method 2: Build Release Version

#### Windows Release
```bash
flutter build windows --release
```
The executable will be in `build/windows/x64/runner/Release/`

#### Web Release
```bash
flutter build web --release
```
The web files will be in `build/web/`

#### Linux Release
```bash
flutter build linux --release
```
The executable will be in `build/linux/x64/release/bundle/`

---

## 📁 Important Files & Directories

After installation, these directories are essential:

| Directory | Purpose |
|-----------|---------|
| `assets/ephe/` | Swiss Ephemeris data files (required for calculations) |
| `assets/data/` | City database and reference data |
| `data/` | Application database (charts are saved here) |

> ⚠️ **Important**: The `assets/ephe/` directory must contain valid Swiss Ephemeris files or the app won't start correctly.

---

## 🔄 Updating the Application

To update to the latest version:

```bash
cd AstroNaksh
git pull origin main
flutter pub get
flutter run
```

---

## 🐛 Troubleshooting Installation

### Issue: Flutter not found
**Solution**: Ensure Flutter is in your system PATH
```bash
flutter doctor
```

### Issue: Missing dependencies
**Solution**: Run pub get again
```bash
flutter clean
flutter pub get
```

### Issue: Build errors on Windows
**Solution**: Ensure Visual Studio Build Tools are installed with C++ development workload

### Issue: SwissEph errors
**Solution**: Verify the `assets/ephe/` directory contains the ephemeris files

---

## ➡️ Next Steps

After successful installation:
1. [[Quick Start Guide|Quick-Start]] – Learn the basics
2. [[Birth Chart|Birth-Chart]] – Create your first chart
3. [[Settings|Settings]] – Customize the application

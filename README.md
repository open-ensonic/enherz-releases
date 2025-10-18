# Enhertz Releases

Official release repository for [Enhertz](https://github.com/open-ensonic/enhertz) - A visual flow-based development tool.

## About Enhertz

Enhertz is a modern, cross-platform desktop application that provides a visual interface for creating flowgraphs. It enables users to design signal processing workflows using a drag-and-drop interface and compile them to executable Python code.

## Download

Download the latest release for your platform:

### macOS
- **Apple Silicon (M1/M2/M3)**: Download `*_aarch64.dmg`
- **Intel**: Download `*_x64.dmg`

### Windows
- **Windows x64**: Download the `.msi` installer

### Linux
- **Debian/Ubuntu**: Download `.deb` package
- **AppImage**: Download `.AppImage` (universal Linux binary)

## Installation

### macOS
1. Download the appropriate `.dmg` file for your Mac
   - Check: Apple menu → About This Mac → Chip/Processor
2. Open the `.dmg` file
3. Drag Enhertz to your Applications folder
4. First launch: Right-click the app and select "Open" to bypass Gatekeeper

### Windows
1. Download the `.msi` installer
2. Double-click to run the installer
3. Follow the installation wizard
4. Launch Enhertz from the Start Menu

### Linux
**AppImage:**
```bash
chmod +x enhertz_*.AppImage
./enhertz_*.AppImage
```

**Debian/Ubuntu:**
```bash
sudo dpkg -i enhertz_*.deb
```

## Verification

All releases include SHA256 checksums (`.sha256` files) for verification:

```bash
# Verify download integrity
sha256sum -c <filename>.sha256
```

## Features

- Visual flowgraph editor with drag-and-drop interface
- Real-time compilation and execution
- Project management system
- Cross-platform support (macOS, Windows, Linux)
- Built with modern web technologies (Tauri + Vue 3)

## Requirements

- **Python 3.x**: For running compiled flowgraphs
- **Conda** (optional): For environment management

## Support

- 🐛 [Report Issues](https://github.com/open-ensonic/enhertz-releases/issues)

## Development

This repository only contains releases. For source code, development, and contributions, visit:
- **Main Repository**: [open-ensonic/enhertz](https://github.com/open-ensonic/enhertz)

---

Built with [Tauri](https://tauri.app/) • Made with ❤️ by Taoist Labs

# SD.Next Installer & Launcher

A simple, all-in-one application for installing and running [SD.Next](https://github.com/vladmandic/sdnext) on Windows 10/11.

**Download**: <https://github.com/vladmandic/sdnext-launcher/releases>

![sdnext-launch-screenshot](https://raw.githubusercontent.com/vladmandic/sdnext-launcher/refs/heads/main/public/screenshot-launch.jpg)

- **No Setup Hassles** — All dependencies bundled; Python and Git included
- **One-Click Installation** — Download and run; the installer handles everything
- **Customizable Setup** — Choose GPU backend (CUDA, ROCm, Zluda, IPex, DirectML, OpenVino), installation path, and advanced options
- **Built-in Launcher** — Launch SD.Next directly from the app without command line
- **Real-time Progress** — Live terminal output and status updates

## System Requirements

- Windows 10 or Windows 11
- 6+ GB free disk space for SD.Next and dependencies
- Internet connection for downloading during installation
- Standard user privileges (no admin rights required)
- Files only modify the installer directory (zero system contamination)

## Installation Steps

1. **Download** `SD.Next-<version>.exe` or `SD.Next-<version>.zip`
2. **Bootstrap** — Click "Bootstrap" on first run to unpack bundled tools
3. **Configure** — Set GPU backend, installation path, and startup options
4. **Install** — Click "Install" to complete setup
5. **Launch** — Click "Launch" to start SD.Next

**Duration**: 10–30 minutes depending on internet speed and hardware.

### File Format

- **EXE**: Self-extracts before launching (adds a few seconds delay)
- **ZIP**: Requires manual extraction; runs immediately once extracted

### Installation Folders

The installer creates an **sdnext** folder (customizable) with:
- `bin/` — Portable Git and Python executables
- `venv/` — Virtual environment with SD.Next dependencies
- `app/` — SD.Next application files

![sdnext-launch-bootstrap](https://raw.githubusercontent.com/vladmandic/sdnext-launcher/refs/heads/main/public/screenshot-bootstrap.jpg)
![sdnext-launch-install](https://raw.githubusercontent.com/vladmandic/sdnext-launcher/refs/heads/main/public/screenshot-install.jpg)
![sdnext-launch-options](https://raw.githubusercontent.com/vladmandic/sdnext-launcher/refs/heads/main/public/screenshot-options.jpg)

## Troubleshooting

- **Check logs first** — Terminal output contains detailed error information
- **Full docs** — Available in the installer's **Docs** tab
- **Report issues** — Use [GitHub Issues](https://github.com/vladmandic/sdnext/issues)  

# Rain Assistant — Installer

One-liner install scripts for [Rain Assistant](https://rain-assistant.com).

## Install

### Windows (PowerShell)

```powershell
irm https://raw.githubusercontent.com/camilo-gutierrez/rain-assistant-installer/main/install.ps1 | iex
```

### Linux / macOS

```bash
curl -fsSL https://raw.githubusercontent.com/camilo-gutierrez/rain-assistant-installer/main/install.sh | bash
```

These scripts automatically download Python, ffmpeg, and everything needed. Zero dependencies required on a clean machine.

## What it does

1. Downloads a portable Python 3.12 (Windows) or installs via package manager (Linux/macOS)
2. Installs ffmpeg
3. Creates an isolated environment in `~/.rain/`
4. Installs the `rain-assistant` package from PyPI
5. Adds the `rain` command to your PATH

## Uninstall

```bash
# The installer creates an uninstall script:
~/.rain/uninstall.sh   # Linux/macOS
~/.rain/uninstall.ps1  # Windows
```

## License

Apache-2.0

# Minecraft Mod Disabler

GUI tool for managing and disabling Minecraft mods (`.jar`) before launching, built with Python and packaged as a signed Windows executable And It Runs on Python.

## Features
- Quickly toggle Minecraft mod `.jar` files on or off before opening your launcher.
- Custom Barrier + `MOD` icon (`icon.ico`) for Windows Explorer and builds.
- Supports code signing for local trust verification.

## Usage (Prebuilt `.exe`)
1. Download `MC Mod Disabler.exe` from **Releases** (keep it outside your `mods` folder, or exclude it from toggling).
2. Run it and select your Minecraft `mods` folder.
3. Toggle mods as needed before launching.

## Build from Source
```powershell
pyinstaller --noconfirm --onefile --windowed --icon "icon.ico" --name "MC Mod Disabler" "MC Mod Disabler.py"
```

## Signing & Trust (Optional)
If you sign your local build with a self-signed certificate (e.g., `TjaloInc.pfx`):
1. Sign `dist\MC Mod Disabler.exe` with `signtool.exe` and a timestamp server.
2. On test machines that need to trust the cert, import the **public** `.cer` only (never commit `.pfx` or private keys).

## License
See [LICENSE](LICENSE).

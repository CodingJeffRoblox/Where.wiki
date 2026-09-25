# Installing Where

Download the file for your computer from the
[latest release](https://github.com/CodingJeffRoblox/Where/releases/latest).

| Your computer | Download | Then |
|---|---|---|
| **Windows** 10 / 11 | `Where-Setup-<version>-windows-x64.exe` | Run it |
| Windows, no install | `Where-<version>-windows-x64-portable.zip` | Unzip anywhere, run `Where.exe` |
| **Mac** (Apple Silicon or Intel) | `Where-<version>-macos-universal.dmg` | Open it, drag Where to Applications |
| **Linux** (any distro) | `Where-<version>-linux-x64.AppImage` | Make it runnable, then run it |
| Ubuntu / Debian / Mint | `Where-<version>-linux-x64.deb` | `sudo apt install ./Where-<version>-linux-x64.deb` |
| Linux on ARM (e.g. Raspberry Pi 5) | `…-linux-arm64.AppImage` or `.deb` | Same as above |
| Chrome / Edge / Brave | `Where-<version>-browser-extension.zip` | See [Saving Links](Saving-Links-from-Your-Browser) |

Not sure if your PC is x64 or ARM? On Windows, open **Settings → System →
About** and check *System type*. On Linux, run `uname -m`: `x86_64` means
x64, and `aarch64` means ARM.

## The first launch

The downloads aren't code-signed yet, so your computer asks once:

- **Windows:** *Windows protected your PC* → **More info → Run anyway**.
- **Mac:** right-click Where in Applications → **Open** → **Open**.
- **Linux AppImage:** `chmod +x Where-*.AppImage`, then run it. On Ubuntu
  22.04 and newer you may also need `sudo apt install libfuse2`.

## Windows

The installer:
- installs Where just for you, so there's no admin prompt
  (`%LOCALAPPDATA%\Programs\Where`),
- adds Where to the Start menu, with an optional desktop icon,
- adds an uninstaller under **Settings → Apps**,
- opens Where when it finishes.

The portable zip runs from any folder, even a USB stick. It includes the
Microsoft C++ runtime, so it works on PCs without the Visual C++
Redistributable.

## Mac

The `.dmg` works on both Apple Silicon and Intel Macs with a recent version of macOS.
Drag **Where** into **Applications**, then open it from Launchpad or
Spotlight.

## Linux

- **AppImage:** one file, no install. Keep it anywhere, for example `~/Apps`.
- **.deb:** installs to `/opt/where`, adds Where to your applications menu and
  a `where` command in the terminal.
- **.tar.gz:** unzip it and run `./install.sh` to add a menu entry
  (`./install.sh --remove` takes it away).

Where needs GTK 3. It's already installed on almost every desktop Linux. If
not, run `sudo apt install libgtk-3-0` or use your distro's package manager.

## Updating

Download the new version and install it over the old one. Your data is
stored separately and is kept (see [Your Data and Privacy](Your-Data-and-Privacy)).

## Uninstalling

- **Windows:** Settings → Apps → Where → Uninstall.
- **Mac:** drag Where from Applications to the Trash.
- **Linux:** `sudo apt remove where` for the .deb. For an AppImage, delete
  the file.

Uninstalling keeps your data. To remove it too, delete the data folder shown
in **Settings → Privacy**.

## Build it yourself instead

Prefer to build from the source code? See [Building from Source](Building-from-Source).
One double-click installs everything and builds Where for your computer.

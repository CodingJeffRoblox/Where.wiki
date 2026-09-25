# Building from Source

One script sets everything up and builds Where for the computer it runs on:
Windows, Mac or Linux, Intel/AMD or ARM.

## 1. Get the code

```sh
git clone https://github.com/CodingJeffRoblox/Where.git
cd Where
```

(Or **Code → Download ZIP** on GitHub and unzip it.)

## 2. Run the setup script

| Your computer | Run | You get |
|---|---|---|
| **Windows** | double-click `start-where.bat` | `Where.exe`, Desktop and Start menu shortcuts |
| **Mac** | double-click `start-where.command` | `Where.app` in `~/Applications` |
| **Linux** | `bash start-where.sh` | `Where`, added to your applications menu |

The script installs anything missing:

- **Windows:** Git, Visual Studio C++ Build Tools, Rust, Flutter. Turn on
  **Developer Mode** when asked.
- **Mac:** Xcode (from the App Store; install it and open it once),
  CocoaPods, Rust, Flutter.
- **Linux:** clang, cmake, ninja, pkg-config, GTK 3 (via `apt`, `dnf`,
  `pacman` or `zypper`), Rust, Flutter.

The first run downloads several GB and can take **20–40 minutes**. After
that, builds take about a minute.

| Option | What it does |
|---|---|
| *(none)* | Set up if needed, build, open Where |
| `update` | Pull the latest code from GitHub first |
| `cli` | Build and open the command-line version |

Example: `start-where.bat update` or `bash start-where.sh update`.

Where the app ends up:

| System | Path |
|---|---|
| Windows | `apps\where_flutter\build\windows\x64\runner\Release\Where.exe` |
| Mac | `apps/where_flutter/build/macos/Build/Products/Release/Where.app` (copied to `~/Applications`) |
| Linux | `apps/where_flutter/build/linux/<x64 or arm64>/release/bundle/Where` |

## Doing it by hand

You need **Rust** (stable), **Flutter** (stable) and your platform's C/C++
build tools.

```sh
# engine + CLI
cargo build --release -p where_ffi -p where_cli

# Mac / Linux app (also makes installable packages with --archive)
bash scripts/package.sh            # add --universal on a Mac for Intel + Apple Silicon
bash scripts/package.sh --archive  # .dmg/.zip on Mac, .tar.gz/.deb/.AppImage on Linux

# Windows app
cd apps/where_flutter
flutter pub get
flutter build windows --release
# then copy target\release\where_ffi.dll next to Where.exe
```

Run the app against a different engine library with the `WHERE_FFI_LIB`
environment variable.

## Checks before a pull request

```sh
cargo fmt --all
cargo clippy --all-targets -- -D warnings
cargo test --all
cd apps/where_flutter && flutter analyze && flutter test
```

CI runs the Rust checks on Windows, Mac and Linux, and `flutter analyze` on
every push and pull request.

Having trouble? See [Troubleshooting](Troubleshooting#building-from-source).

# Lucky Dog Releases

Official pre-built releases of **Lucky Dog** for macOS, Windows and Linux.

## Download

Download the latest version from the [Releases](https://github.com/Debbl/lucky-dog-release/releases/latest) page.

| Platform | Architecture | File |
| :--- | :--- | :--- |
| macOS | Apple Silicon (`arm64`) | `lucky-dog-{version}-mac-arm64.dmg` |
| macOS | Intel (`x64`) | `lucky-dog-{version}-mac-x64.dmg` |
| Windows | `x64` | `lucky-dog-{version}-windows-x64-setup.exe` (installer) or `lucky-dog-{version}-windows-x64.zip` (portable) |
| Linux | `x64` | `lucky-dog-{version}-linux-x64.tar.gz` |

### Windows

Run the installer, or unzip the portable build and start `Lucky Dog.exe`. The builds are not code-signed yet, so SmartScreen may warn on first launch: choose **More info → Run anyway**.

### Linux

Needs GTK 4.14+ and WebKitGTK 6 (e.g. Ubuntu 24.04 or later: `sudo apt install libgtk-4-1 libwebkitgtk-6.0-4`). Unpack the archive and run `Lucky Dog/LuckyDog`.

### Differences from macOS

On Windows and Linux there is no menu bar panel, no Xueqiu sign-in window and no keep-awake while syncing, and updates are installed by downloading a new release (the in-app updater is macOS only).

## Feedback

If you encounter any issues or have suggestions, please open an issue in [Issues](https://github.com/Debbl/lucky-dog-release/issues).

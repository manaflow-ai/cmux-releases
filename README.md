# cmux

cmux is a Ghostty-based terminal with vertical tabs, splits and workspaces, and a web browser in the same window.
It runs on macOS, Windows and Linux.
This repository has the downloads: binaries; the source is not public yet.

## Download

The newest version is on the [latest release](https://github.com/manaflow-ai/cmux-releases/releases/latest) page.

| System | File |
|---|---|
| macOS 14+, Apple silicon | `cmux-VERSION-macos-arm64.dmg` |
| Windows 10 and 11, x64 (installer, per user) | `cmux-VERSION-windows-x64-setup.exe` |
| Windows 10 and 11, x64 (portable) | `cmux-VERSION-windows-x64-portable.zip` |
| Debian, Ubuntu (x86_64 / arm64) | `cmux_VERSION_amd64.deb` / `cmux_VERSION_arm64.deb` |
| Fedora, RHEL (x86_64 / aarch64) | `cmux-VERSION-1.x86_64.rpm` / `cmux-VERSION-1.aarch64.rpm` |
| Other Linux (x86_64 / aarch64) | `cmux-VERSION-linux-x86_64.tar.gz` / `cmux-VERSION-linux-aarch64.tar.gz` |

## Check a download

Each release has a file `SHA256SUMS`. Compute the SHA-256 of your file and compare it with its line:

- macOS: `shasum -a 256 FILE`
- Linux: `sha256sum -c SHA256SUMS --ignore-missing`
- Windows (PowerShell): `Get-FileHash FILE -Algorithm SHA256`

The Windows files have an Authenticode signature of Manaflow. The macOS app is signed with the Developer ID of Manaflow, Inc. and notarized by Apple.

## Known limits

- The source is not public yet.
- The app does not update itself. Get a new version from this page.
- The macOS app is `cmux.app`: it replaces the cmux app in /Applications. The cmux app does not update to this version.
- No build yet for Windows on ARM64 or for Intel Macs.
- Each release lists its own limits in its notes.

## Problems

Open an issue in this repository.

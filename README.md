# SHORTKEY

**life's short. smart text expander.**

Type a short code, press a key, and SHORTKEY turns it into the full text. It lives in your tray (menu bar on Mac) and is made for everyday typing on Windows and Mac.

[Download](https://github.com/bass4th/shortkey/releases/latest) · [Website](https://apptreesoft.com/shortkey/polar/) · [Buy](https://apptreesoft.com/shortkey/polar/#buy) · [User guide](https://apptreesoft.com/shortkey/guide/windows/)

## 치치4키

[키별 사용법과 모드 전환](docs/chichi4.md) · [치치 모드 앱 다운로드 (Mac · Windows)](https://github.com/bass4th/shortkey/releases/tag/chichi4-mode-v7)

## Download

Get the latest installer from [Releases](https://github.com/bass4th/shortkey/releases/latest).

| System | File | Requirements |
|---|---|---|
| Windows | `SHORTKEY-Setup-<version>.exe` | Windows 10 or 11 |
| Mac (Apple Silicon) | `SHORTKEY-<version>-arm64.dmg` | macOS 26 or later (tested on 26.7 and 27.2) |
| Mac (Intel) | `SHORTKEY-<version>-x86_64.dmg` | macOS 26 or later (tested on 26.7 and 27.2) |

Each release also lists a SHA-256 checksum for every file. Compare it with the checksum of the file you downloaded.
On Mac: `shasum -a 256 <file>`. On Windows (PowerShell): `Get-FileHash <file> -Algorithm SHA256`. The Mac apps are signed with a Developer ID and notarized by Apple. The Windows installer is not code-signed yet, so Windows SmartScreen may show a warning the first time; choose **More info**, then **Run anyway**.

## Install

**Windows**
1. Run the installer.
2. If you see a message about the Microsoft Edge WebView2 Runtime, install it first. Windows 11 includes it. On a PC with no internet, download the offline installer ("Evergreen Standalone Installer") from Microsoft on another PC and run it once.

**Mac**
1. Open the `.dmg` and drag SHORTKEY to Applications.
2. Open SHORTKEY from Applications. macOS checks it once because it came from the internet; choose **Open** if asked.
3. When macOS asks, allow SHORTKEY under System Settings > Privacy & Security > Accessibility. SHORTKEY receives key presses system-wide and compares them only with your shortcuts; macOS requires this permission.

## Start in 3 steps

1. Open SHORTKEY and add a shortcut, for example `addr` → your address.
2. In any place where you type, write `addr`.
3. Press the convert key. `addr` becomes your full text.

You can also select text and press the register key to turn it into a new shortcut.

## Default keys

You can set the key you find comfortable in Settings.

| Action | Windows | Mac |
|---|---|---|
| Convert | Ctrl+Insert | ⌃⌥J |
| Quick Search | Ctrl+Shift+Space | ⌃⌥Space |
| Open linked item (a linked file, folder, or URL) | Ctrl+Alt+F12 | ⌃⌥R |
| Batch convert | Ctrl+Shift+F12 | ⌃⌥B |
| Save selected text as a shortcut | Ctrl+F11 | ⌃⇧; |
| Memo | Ctrl+F10 | ⌃⌥M |

## Free and Pro

This page is for the direct download. The Windows version is also planned for the Microsoft Store, and a Mac App Store version is sold separately by Apple.

- **Free:** every feature for 14 days, then up to 10 of your own shortcuts with no time limit. Official free packs included.
- **Pro:** $19.99, one-time payment (not a subscription). Unlimited shortcuts and your own packs.
- A license key is for one system: a Windows key works on up to 2 Windows computers, and a Mac key works on up to 2 Macs.
- 1.x updates are free with no time limit. A new major version (for example 2.0) would be an optional purchase.
- Refunds: request within 14 days of purchase.

Details and checkout: https://apptreesoft.com/shortkey/polar/#buy

## Privacy

- Your shortcuts are stored only on your computer. No account, no cloud sync, no ads, no usage analytics.
- Converting works offline. The internet is used only to verify your license key (and to check a pack you added from a web address). SHORTKEY does not check for updates by itself.
- The database and automatic backups are encrypted. Manual backups are encrypted with a password you choose.

## Where it may not work

SHORTKEY is made for everyday typing and is not guaranteed to work in every app or field. It may not work in apps run as administrator, in password fields, and on remote desktop screens.

## Languages

English, 한국어, 日本語, 简体中文, 繁體中文, Deutsch, Español, Français, Português (BR), Bahasa Indonesia, ไทย, Tiếng Việt, Italiano, Polski, Türkçe. Support is provided in English.

## Updates

SHORTKEY does not update itself. When a new version is out, download the new installer from [Releases](https://github.com/bass4th/shortkey/releases/latest) and install it over the old one. Your shortcuts are kept.

## Support

Email: apptreesoft1@gmail.com (you can also send it from Settings > About). Please include your SHORTKEY version and system.

## License

SHORTKEY is commercial software. The source code is not published in this repository. Third-party notices are included in the app and installer. Terms of use: https://apptreesoft.com/shortkey/terms/ (draft, pending legal review). Privacy policy: https://apptreesoft.com/shortkey/privacy/.

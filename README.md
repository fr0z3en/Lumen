<p align="center"><img src="docs/icon.png" width="120" alt="Lumen"></p>

<h1 align="center">Lumen</h1>

<p align="center"><b>English</b> · <a href="README.ru.md">Русский</a></p>

Lumen opens Discord and YouTube on networks that block them, without a VPN. It is a friendly app for Windows and Linux around the open-source [zapret](https://github.com/bol-van/zapret2) packet engine and the strategy set of [zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube): one switch, automatic choice of the working strategy, a tray icon, start with Windows. Free, English and Russian interface.

**[⬇ Download the latest version](../../releases/latest)** · [How to use](#how-to-use) · [License](LICENSE)

## Features

- **One switch.** Press the big button, Lumen does the rest. On the first start it finds the working settings by itself: it tries the strategies one by one and keeps the one that opens Discord and YouTube on your connection (1–3 minutes). If the sites already open without any help, it tells you so.
- **24 strategies** from the zapret-discord-youtube 2.0 set, a manual choice with the score of the last test next to each one.
- **Access check** at any moment: 12 addresses (Discord, YouTube, Google, Cloudflare), with the answer time of each.
- **Your own lists:** add sites to unblock and exceptions, switch the address (IPSet) mode, update the address list from the upstream project.
- **Tray icon and start with Windows.** The program starts minimized and turns the bypass on at once; closing the window keeps it running in the tray.
- **Diagnostics:** finds what usually breaks the bypass: no administrator rights, the Base Filtering Engine service is off, VPN, a system proxy, AdGuard, Killer, SmartByte, Intel Connectivity, Check Point, other bypass tools, TCP timestamps, an unsuitable install path. It fixes what it can.
- **Game filter** and the YouTube window mode as in the upstream scripts.
- **Russian and English** everywhere: the window, the tray menu, the installer and these docs. Dark and light theme.
- **No hidden traffic.** The program talks to the Internet only to check access (the addresses you see on the Home page), to look for a new Lumen version on GitHub (can be turned off) and, on request, to download the address list.

## Screenshots

<p align="center"><img src="docs/screens/en-1-home.png" width="860" alt="Home"></p>
<p align="center"><img src="docs/screens/en-2-strategies.png" width="860" alt="Strategies"></p>
<p align="center"><img src="docs/screens/en-3-lists.png" width="860" alt="Lists"></p>
<p align="center"><img src="docs/screens/en-4-diagnostics.png" width="860" alt="Diagnostics"></p>
<p align="center"><img src="docs/screens/en-5-settings.png" width="860" alt="Settings"></p>

## Install

1. Download `Lumen-Setup-<version>.exe` from [Releases](../../releases/latest) and run it. It asks for administrator rights (the packet driver needs them) and installs into `Program Files`.
2. Or take `Lumen-<version>-portable.zip`, unpack it into any folder (best a short path without Cyrillic, such as `C:\Lumen`) and run `Lumen.exe`.
3. Check the SHA-256 sum from `SHA256.txt` (in PowerShell: `Get-FileHash .\Lumen-Setup-<version>.exe`).

**Requirements:** 64-bit Windows 10 or 11, about 250 MB on disk. The installer adds the Microsoft Edge WebView2 component if it is missing.

### Linux

Lumen also runs on Linux (x86-64 and ARM64) with `systemd` and `nftables`. It installs and starts itself and picks a strategy on its own, no clicks needed.

```sh
tar xzf lumen-<version>-linux-x64.tar.gz
cd lumen-<version>-linux-x64
sh install.sh
```

The window opens from the application menu or with the command `lumen` (a Chromium-based browser opens it as an app window, any other browser opens a tab). Remove with `sh /opt/lumen/uninstall.sh`. The Linux version has no tray icon yet; the program runs as a system service. macOS support is planned.

## How to use

1. Start Lumen. On the Home page press **Find automatically** (or just the big button) and wait until the search ends.
2. Done: the button glows, the tray icon is colored. Close the window if you like, the bypass keeps working.
3. Turn on **Start with Windows** in Settings so it works after every restart.
4. If a site still does not open: **Strategies → Test all strategies**, then look at **Diagnostics**.

## How it works

Many providers block sites by looking at the first packets of a connection (the TLS server name, the QUIC handshake). The zapret engine (`winws2.exe`) intercepts those packets with the WinDivert driver and slightly changes them on the fly: splits, fakes, reorders. The blocking equipment no longer recognizes the request, the site receives a normal one. Nothing is relayed through third-party servers and nothing is encrypted: this is not a VPN, and the speed stays the same. Lumen starts and stops the engine, builds its command line from the strategy you choose, and checks the result.

## Antivirus and Windows warnings

The WinDivert driver is a legitimate packet-capture driver, but some antiviruses and Windows Defender flag it. Add the Lumen folder to the exclusions. The files are not signed with a certificate, so SmartScreen may show "Windows protected your PC": press **More info → Run anyway**.

## Credits

Lumen is built on the work of others; their licenses are in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt):

- [zapret / zapret2](https://github.com/bol-van/zapret2) by bol-van: the packet engine;
- [zapret-discord-youtube](https://github.com/Flowseal/zapret-discord-youtube) by Flowseal: strategies, lists and the idea;
- [WinDivert](https://github.com/basil00/WinDivert) by basil00: the packet-capture driver.

## Support

If something does not work: Diagnostics → **Show the log file**, attach it to an [issue](../../issues/new) or send it on Discord: **koeete**.

## License and responsibility

Lumen is free to install and use, personally and commercially, under the [license agreement](LICENSE). Copying, modifying and redistributing it (other than the original installer) is not allowed. The program changes only your own network traffic on your own computer. Laws about access to information differ between countries: use it in accordance with the rules that apply to you. The software is provided "as is", without any warranty.

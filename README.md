# B-link

**Simple controls. One executable. Seven Gates.**

A compact Windows app by [DigiCodes](https://github.com/digicodes), with Turkish, English and Russian interfaces.

[Download for Windows x64](https://github.com/digicodes/B-link/releases/latest/download/B-link-Windows-x64.zip) · [Türkçe](README.tr.md) · [Русский](README.ru.md) · [Support the project](https://buymeacoffee.com/digicodes)

![B-link interface](B-link-off.png)

## Get started

1. Download the ZIP from [Releases](https://github.com/digicodes/B-link/releases/latest) and extract it.
2. Close any older B-link instance, then run **B-link.exe** and approve the Windows administrator prompt.
3. Choose a Gate by clicking the Gate selector, then click **Start**.
4. To change Gates, stop the engine first. Click **Stop** when finished.

The download ZIP contains only **B-link.exe**. The app extracts required runtime components under `%LOCALAPPDATA%\B-link\Runtime` while running. No separate installer or Python installation is needed.

## Features

- Seven selectable Gates; Gate 1 is the default.
- Turkish, English and Russian language selection, remembered between launches.
- Red card when stopped; mint card once the local engine confirms startup.
- White Start/Stop button, elapsed timer and a compact dark interface.
- Support button with a beating heart and a smooth green hover effect.
- GitHub links in the footer and an automatically updated copyright year.

![B-link running](B-link-on.png)

## Compatibility

B-link is **not a VPN**: it does not provide a remote exit IP or a VPN tunnel. A mint card confirms that the local engine started; it does not verify access to a particular website. Results depend on the network, provider and filtering method. Try another Gate if needed.

The presets were selected for Turkish connections. The Russian interface is available for Russian-speaking users, including users affected by access restrictions in Russia; Russian-network compatibility has not been verified. Access to YouTube, Discord or other services is not guaranteed.

## Support

B-link is free to download. If it helps you, [support DigiCodes on Buy Me a Coffee](https://buymeacoffee.com/digicodes), star the repository or share feedback through [Issues](https://github.com/digicodes/B-link/issues).

## Components and notices

B-link includes a custom desktop interface around [GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI) and [WinDivert](https://github.com/basil00/WinDivert). Third-party rights and licenses are retained. See [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) and the accompanying license files. The application also embeds the panel sources and notices, exportable through its license/source menu.

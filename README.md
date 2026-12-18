<p align="center"><strong>English</strong> &nbsp; · &nbsp; <a href="README.tr.md">Türkçe</a> &nbsp; · &nbsp; <a href="README.ru.md">Русский</a></p>

<p align="center">
  <img src="assets/cover-en.png" alt="B-link by DigiCodes · DPI bypass for Windows · One EXE, seven Gates, three languages" width="100%">
</p>

<p align="center">
  <a href="https://github.com/digicodes/B-link/releases/latest/download/B-link-Windows-x64.zip"><img src="assets/download-en.png" width="260" alt="Download B-link for Windows x64"></a>
</p>
<p align="center">
  <a href="https://github.com/digicodes/B-link/releases/latest">Release notes</a> &nbsp; · &nbsp;
  <a href="https://github.com/digicodes/B-link/releases/latest/download/SHA256SUMS.txt">SHA-256</a> &nbsp; · &nbsp;
  <a href="https://buymeacoffee.com/digicodes">Support B-link</a>
</p>

<p align="center"><a href="https://github.com/digicodes/B-link/releases/download/v1.4.5/B-link-Windows-x86.zip"><strong>Windows 32-bit</strong></a> &nbsp; · &nbsp; <a href="https://github.com/digicodes/B-link/releases/download/v1.4.5/B-link-Linux-amd64-Beta.deb"><strong>Linux 64-bit · Beta</strong></a> &nbsp; · &nbsp; <a href="https://github.com/digicodes/B-link/releases/download/v1.4.5/SHA256SUMS-additional.txt">SHA-256</a></p>

**B-link** helps you try different settings when your network filters traffic using deep packet inspection (DPI). Choose a **Gate** and start it from one panel. B-link runs locally on Windows. It leaves your public IP address visible and does not create a VPN tunnel.

## Linux beta

The 64-bit Debian/Ubuntu package uses a different engine. Gate numbers do not correspond to Windows. It handles local TCP web traffic on ports 80 and 443. UDP traffic and Discord voice are not supported. The seven Gates, a local HTTP connection and cleanup were tested in a virtual machine. **Real-network performance and distribution compatibility remain unverified.**

Install the downloaded file with `sudo apt install ./B-link-Linux-amd64-Beta.deb`, then start B-link from the applications menu. A graphical PolicyKit authentication agent and a compatible Linux kernel are needed. [Release notes](https://github.com/digicodes/B-link/releases/tag/v1.4.5)

## Get started

You’ll need **32-bit or 64-bit Windows**, **.NET Framework 4.8** and administrator access. B-link is free and needs no installer.

1. Extract the ZIP for your Windows version and run **B-link.exe**. Approve the Windows administrator prompt.
2. Click the language code in the top right to choose **English**. Start with **Gate 1** and click **START**.
3. When the card turns green, reopen the site or app you want to use. To try a different setting, click **STOP**, select another **Gate**, then click **START** again.

<p align="center">
  <img src="assets/en-off.png" width="44%" alt="B-link off with Gate 1 selected"> &nbsp;
  <img src="assets/en-on.png" width="44%" alt="B-link on with the elapsed timer and Stop button">
</p>

The green card means the local engine is running. To check access, try the service itself. B-link remembers the last Gate and language you selected.

## YouTube, Discord and network compatibility

A page can load even when streaming or voice calls fail. On YouTube, check that a video plays without stalling. On Discord, test text chat and a voice channel separately.

The Windows Gates were configured for networks in Türkiye. [OONI and RKS Global reported](https://ooni.org/post/2024-russia-report/#social-networks-and-youtube) that YouTube performance in Russia varied by network in 2024. **B-link hasn’t been tested on Russian networks.** Results depend on how your provider filters traffic.

## Common questions

<details>
<summary><strong>How is B-link different from a VPN?</strong></summary>

A Gate is a group of local settings, not a server or a country. B-link does not route traffic through a remote VPN server, change your location or hide your IP address. It does not add a layer of encryption.

</details>

<details>
<summary><strong>Why is the Gate menu greyed out?</strong></summary>

Click **STOP** before changing Gates. Click the Gate number below the card to open the list. You can also start or stop B-link from its icon in the Windows notification area.

</details>

<details>
<summary><strong>Where does the EXE put its files?</strong></summary>

The ZIP contains only **B-link.exe**. When you click **START**, the app extracts its network components to `%LOCALAPPDATA%\B-link\Runtime`. It needs administrator access to run the network driver. B-link removes the temporary components on stop and schedules locked files for removal on restart.

</details>

## Feedback and support

[Report an issue](https://github.com/digicodes/B-link/issues/new) with your Windows version, the Gate number, the service you tried and what happened. For example, “Gate 2, Windows 11, YouTube opens but videos don’t start.”

If B-link helped you, you can [support DigiCodes on Buy Me a Coffee](https://buymeacoffee.com/digicodes) or star this repository.

---

**[DigiCodes](https://github.com/digicodes) · Components and licenses**  
B-link uses [GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI) and [WinDivert](https://github.com/basil00/WinDivert). See the [third-party notices](THIRD-PARTY-NOTICES.txt). To export the panel source and license texts, right-click the B-link tray icon and select **Licenses and sources**.

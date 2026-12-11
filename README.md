<p align="center">
  <img src="assets/banner.png" alt="DepotOS Browser — zero ads, no tracking, built different" width="100%">
</p>

<p align="center">
  <a href="https://github.com/Dishonor1/navigateur-depotos/releases/latest"><img src="https://img.shields.io/github/v/release/Dishonor1/navigateur-depotos?style=flat-square&label=version&color=ff2638&labelColor=000000" alt="Latest version"></a>
  <a href="https://github.com/Dishonor1/navigateur-depotos/releases"><img src="https://img.shields.io/github/downloads/Dishonor1/navigateur-depotos/total?style=flat-square&label=downloads&color=e9e6df&labelColor=000000" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/windows-10%20%7C%2011-e9e6df?style=flat-square&labelColor=000000" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/price-free-e9e6df?style=flat-square&labelColor=000000" alt="Free">
  <img src="https://img.shields.io/badge/languages-13-e9e6df?style=flat-square&labelColor=000000" alt="13 languages">
</p>

<p align="center">
  <a href="https://github.com/Dishonor1/navigateur-depotos/releases/latest"><b>⬇ Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="https://depotos.lol">Website</a>
  &nbsp;·&nbsp;
  <a href="CHANGELOG.md">What's new</a>
  &nbsp;·&nbsp;
  <a href="LISEZMOI.md">Lire en français</a>
</p>

---

**DepotOS Browser** is a free web browser for Windows 10 and 11. It blocks every ad, nobody follows you around, and it stays light on your PC.

It runs on the Edge engine that is already inside Windows (WebView2), so the installer is only **about 2.5 MB** and security fixes arrive with Windows Update.

> **13 languages:** English, Français, Español, Deutsch, Português, Italiano, Nederlands, Polski, Türkçe, Русский, العربية, 日本語, 中文.
> The browser uses your Windows language automatically, and you can change it in Settings → appearance → language.

<p align="center">
  <img src="assets/screenshots/start-page.png" alt="Start page" width="100%">
</p>

## Features

### Zero ads
- A real built-in ad blocker with the same lists as uBlock Origin and Brave: EasyList, EasyPrivacy, Liste FR, uBlock filters and Peter Lowe's list. That's **about 130,000 rules**, updated automatically every 4 days.
- **YouTube ads** are removed before the video starts.
- Cookie banners are refused for you, and the empty boxes ads leave behind are cleaned up.

### Nobody follows you
- Trackers blocked, **tracking tags removed from links** (utm_, fbclid, gclid…).
- **Anti-fingerprinting:** sites can't recognise you from your graphics card, audio or CPU.
- **Your real IP stays hidden** in video calls (WebRTC), even behind a VPN.
- HTTPS first, Global Privacy Control signal, SmartScreen.
- **Nothing is sent to DepotOS.** No account, no statistics, no ads.

### Password vault
- Encrypted by Windows (DPAPI), unlock with **Windows Hello** (PIN, fingerprint or face).
- Each password is tied to its **exact site**: a fake site never gets your password.
- Generates strong passwords and **warns you about leaks** (Have I Been Pwned, only 5 characters of a hash ever leave your PC).
- Import and export from Chrome, Edge, Firefox, Bitwarden…

<p align="center">
  <img src="assets/screenshots/side-tabs-vault.png" alt="Side tabs, tab groups and the password vault" width="100%">
</p>

### Fast and light
- **Ctrl + K command palette:** type what you want to do (more than 40 commands), and find open tabs, bookmarks and history.
- Tabs you don't look at **go to sleep**, then are freed (0 MB). Eco mode when the window is minimised.
- New tabs open instantly. Built-in **task manager** (Shift + Esc).

<p align="center">
  <img src="assets/screenshots/command-palette.png" alt="Ctrl + K command palette" width="49%">
  <img src="assets/screenshots/task-manager.png" alt="DepotOS task manager" width="49%">
</p>

### Everything else
- **13 languages**, picked automatically from Windows. Arabic reads right to left.
- **Your own links** on the start page: add, remove, rename and drag them into place.
- **DepotOS inspector** (Ctrl+Shift+C): pick an element in the page, see and edit its HTML, in the DepotOS look.
- **Tabs on the side**, **tab groups** with names and colours.
- **Side bar apps:** Discord, Spotify, WhatsApp, Deezer, YouTube Music, Telegram… or any site.
- **Profiles** (personal, school, games…), each completely separate.
- **Sound booster** up to 500 %, with bass, voice and treble.
- Split screen, reader mode, full-page screenshot, picture-in-picture, forced dark mode.
- Search shortcuts in the address bar: `!yt`, `!w`, `!maps`, `!gh`…
- Import your bookmarks from Chrome, Edge, Brave, Opera or Vivaldi.

## Install

1. Download **`Navigateur-DepotOS-…-installation.exe`** from the [latest release](https://github.com/Dishonor1/navigateur-depotos/releases/latest).
2. Windows may show **"Windows protected your PC"**. That's because the browser is new and not signed yet. Click **More info**, then **Run anyway**.
3. Click **Install**. No administrator password is needed.

**Microsoft Store:** coming soon. The Store version installs with no warning at all.

**Needs:** Windows 10 or 11. WebView2 and .NET Framework 4.8 are already on almost every PC. If one is missing, the installer tells you and opens the right Microsoft page.

### Updates are signed
The browser checks this repository for a new version every 6 hours and installs it after asking you. Every update is **signed with the DepotOS key** (RSA‑3072). An update without a valid signature is refused, even if someone took over this GitHub account. More in [SECURITY.md](SECURITY.md).

## Keyboard shortcuts

| Keys | Action |
|---|---|
| Ctrl + K | command palette |
| Ctrl + T / Ctrl + W | new tab / close tab |
| Ctrl + Shift + T | reopen closed tab |
| Ctrl + Shift + N | private window |
| Ctrl + Shift + E | split screen |
| Ctrl + Shift + S | full-page screenshot |
| Ctrl + Shift + P | picture-in-picture |
| F9 | reader mode |
| Shift + Esc | task manager |

## Something wrong?

[Open an issue](https://github.com/Dishonor1/navigateur-depotos/issues/new/choose). If you can, attach the `journal.txt` file: press **Windows + R**, type `%LOCALAPPDATA%\DepotOS\Navigateur` and press Enter.

Found a security problem? Please don't post it publicly, see [SECURITY.md](SECURITY.md).

## Privacy

DepotOS Browser has no account, no analytics and no ads. Your history, passwords and settings stay on your PC. Read the full [privacy policy](PRIVACY.md).

## Credits

Built on [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/). Filter lists by the [EasyList](https://easylist.to/) authors, [uBlock Origin](https://github.com/uBlockOrigin/uAssets) contributors, [Liste FR](https://github.com/easylist/listefr) and [Peter Lowe](https://pgl.yoyo.org/adservers/). Fonts Jersey 10 and Jacquard 24 (SIL Open Font License). Leak checks by [Have I Been Pwned](https://haveibeenpwned.com/).

<p align="center"><sub>DepotOS · <a href="https://depotos.lol">depotos.lol</a></sub></p>

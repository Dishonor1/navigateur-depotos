# Privacy policy — DepotOS Browser

*Last updated: December 11, 2026* · [Version française](politique-de-confidentialite.md)

DepotOS Browser is built **not to follow you**. This page explains, simply, what stays on your PC and what goes over the internet.

## What we don't do
- We collect **no personal data**. There is no DepotOS account, no statistics, no advertising and no tracking.
- We sell and share **nothing**, because we receive nothing.

## What stays on your PC
Your history, bookmarks, settings, tabs, downloads and profiles stay only on your computer, in your Windows user folder.
Your **password vault** is encrypted by Windows (DPAPI): only your Windows account, on this PC, can read it.

## What goes over the internet, and why
- **The sites you visit** receive what any browser sends them (your IP address, the page you ask for). The browser blocks trackers and scrambles your device fingerprint to limit what they learn.
- **The search engine you choose** (DuckDuckGo by default) receives what you type in the address bar when it's a search.
- **The ad blocker's filter lists** are downloaded from their authors (EasyList, uBlock Origin, Liste FR, Peter Lowe) about every 4 days. Nothing about you is in these downloads.
- **The vault's leak alert** asks Have I Been Pwned (api.pwnedpasswords.com) by sending only the first 5 characters of a password's SHA-1 hash ("k-anonymity"). Neither your password nor its full hash ever leaves your PC. You can turn this alert off in the settings.
- **Microsoft Edge WebView2** (the engine that comes with Windows) and **Microsoft Defender SmartScreen** (protection against dangerous sites and files) may exchange information with Microsoft, depending on your Windows settings and the [Microsoft privacy statement](https://privacy.microsoft.com/privacystatement).
- In the version downloaded from GitHub (not the Microsoft Store one), the browser checks GitHub for updates.

## Your choices
You can erase everything at any time (Menu → Settings → data), erase automatically when you quit, use a private window, or delete a whole profile.

## Contact
Any question: open an issue on https://github.com/Dishonor1/navigateur-depotos

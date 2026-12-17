# Web-OS

**Web-OS** is a browser-based desktop environment for running HTML/JS apps, mini-games, media, and local files — all packed into a single HTML file.

[👉 Start now](https://99fk.github.io/Web-OS/)

---

<p align="center">
  <img width="24%" alt="Browser" title="Browser" src="https://github.com/user-attachments/assets/82c8969a-9136-41aa-a330-e6e6ad92aa91" />
  <img width="24%" alt="Chess" title="Chess" src="https://github.com/user-attachments/assets/45d6f25f-29ef-4e93-a37a-31397a330914" />
  <img width="24%" alt="Player" title="Player" src="https://github.com/user-attachments/assets/7c5b6ebe-935d-4563-9bd5-e9f515a112b7" />
  <img width="24%" alt="Terminal" title="Terminal" src="https://github.com/user-attachments/assets/114dfb39-e941-4446-aea7-d7d53737f07d" />
</p>

---

> **No public gateways:** This tool is meant to run locally or against your own [IPFS node](https://ipfs.tech) — not behind somebody else's reverse proxy. The whole point is opening your own files without Cloudflare asking you to prove you're human first, hitting `429` sunset notices, or waiting on rate-limited gateways. If you still load it through a public gateway, expect limited read-only behavior and random breakage.

---

## ✅ Features

- **Window manager:** Drag, 8-direction resize, step-scale (`−`/`+`), minimize, and maximize windows with automatic per-app window size memory
- **Desktop folders, Quick Search & taskbar pinning:** Create folders, organize apps and files via drag & drop or context menus, jump to anything via Quick Launcher (`Ctrl+K`), and pin favorites to the taskbar 📁
- **Start menu & quick links:** Cascading Apps & Folders submenu, taskbar language switcher, fullscreen toggle, live clock, and built-in Support dialog
- **Portable Full-HTML Export & Import:** Save the entire Web-OS—including all installed apps, folders, notes, files, and settings—into a single self-contained `.html` file and clear browser `localStorage` anytime 📦
- **Built-in App Manager & IPFS CID Launcher:** Create, edit, and organize custom HTML/JS apps or pin local IPFS apps (`http://127.0.0.1:8080/ipfs/{CID}` / `localhost:8080`) directly to the desktop 🌐
- **Embedded app frames:** Runs apps inside isolated `srcdoc` iframes with `no-referrer` policy and disabled inner context menus
- **Drag & drop file import:** Drop files directly onto the desktop or restore full `.html` snapshots, `.json` backups, and `.json` patches 💾
- **Built-in file viewers & Quick Notes:** View/edit text files, inspect images (fit / 100% zoom), play local audio/video, and keep persistent scratchpad notes
- **Interactive terminal:** `ls`, `cat`, `find`, `run`, `rm`, `mkdir`, `ipfs`, `open` (`--win`), `notes`, `export`, `clearstorage`, `sysinfo`, `apps`, `settings`, `support`, `cls`, `help` (with command history & `Tab` autocomplete)
- **Multi-language UI:** Supports **EN, DE, ES, FR, TR** (defaulting to English) with optional fullscreen startup and customizable wallpapers, accent colors, and icon sizes
- **Included apps & tools:** Comes with *Web-OS Browser* (local link hub, bookmarks & IPFS CID launcher), *Pixel Studio* (image editor), *Office Clone* (documents, spreadsheets & presentations), *Web-VLC Media Player*, *Code Playground*, *Calculator*, *Welcome*, and classic offline mini-games
- **Single-file, zero-dependency architecture:** No build step, no external frameworks, private, and licensed under GPL-3.0

---

## 💻 Usage

1. **Run online:** Open [https://99fk.github.io/Web-OS/](https://99fk.github.io/Web-OS/) directly in your browser
2. **Or run locally:** Download `index.html` from this repository and open it via `file://` in any modern browser
3. **Manage apps & files:** Launch, organize into folders, create, edit, export as standalone HTML, and import

---

## 💡 Notes

This project is designed to be lightweight, portable, and self-contained.

You can host it on GitHub Pages or [IPFS](https://ipfs.tech), use it locally from disk, or integrate your own single-file HTML/JS apps.

- **Local-first & private:** Web-OS has no backend server, user accounts, or telemetry. Settings, notes, folders, and local files stay in your browser (`localStorage`) or inside your exported `.html` file.
- **Offline vs. online usage:** Core desktop features, file viewers, notes, and local apps work offline. Opening external websites in *Web-OS Browser*, clicking external links, or loading unpinned IPFS CIDs / remote media streams requires an active network connection or a running local IPFS gateway (`127.0.0.1:8080` / `localhost:8080`).
- **Extensible:** You can inspect, modify, or expand the single HTML file directly.

---

## 🛡️ Disclaimer

This tool comes with no warranty. Use at your own risk.  
The developer assumes no liability for any data loss or misuse.

---

## 💜 Support

**Web-OS** is free open-source software built purely for fun. If you enjoy using it and want to support future updates, Monero (`XMR`) donations are appreciated:

`41uDMZeLdd3ES1LaDePxwVM8jJDisM79q6ftr3ZFwauyU8k8ZUayrdhfn686v66UFHiy8qR1RJqveN7tEc74CrWwLgswGdo`

---

## ⚠️ Notice

- Verify the file with the signed SHA-256 value below before running. If in doubt, do not run it.

- Only files that match the SHA-256 hash in the signed message below are to be considered official.
Anything else may not originate from me.
If there are updates, they will be announced here.
 
***
🔑 Public key: [https://github.com/99fk.gpg](https://github.com/99fk.gpg)

---
```text
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA512

Web OS

Last updated: 2026-12-16


SHA-256 (index.html): 3c9ae9e4c9a2085b29ec30b2fcc381e823faa13bea7ef9137051cf5bda1eba62

SHA-256 (index.packed.html): 1deefb8160343b720be846e0ac824c79e29c6f92061b24e23a8dfe7fd3ca912c
-----BEGIN PGP SIGNATURE-----

iQIzBAEBCgAdFiEEyqOv6n6E/L1LXkPbrzOs4RwgC4cFAmsiWE4ACgkQrzOs4Rwg
C4fXoxAAnDzgv+8462CjvPlkZTB82NWygLIF/qAEmWd3Vu8aR+gQJGDu1DUrm4dy
MoI/JI8CpmuxyNB+qTeLHXqDXacRErd7fA22mMwbiAHPe0sC7DdMKeJC2ftCBpVA
8h5BSAwujMdzhCqbdNfnrRys2hpVSMeHUH9tTpuCOA/YGFaSy2Z94TyIB/BtjIg4
5+VciLFcUvoRxtZgUIF/aR45bkKPeAszV2KKMUaaq5qTo8+xbClZZ4QwrnoVT4U/
GcPnqV/I8SQ4dcHadLR4gru97l/FNbKURGhLVG0U2Rx9F8QuJw4Zq73rEUHlXClE
8xC/9tJhNGPOV4prsLg1ajB+3EcBCfy2WHORU/rBJSXUkqCVkUwyb41CgxdWReRA
8ZMW6y2tuFWPwD4FL3rTbOAd0tSXqfNnng/5YXxaeGux++b0+oLzoWEEyyzlxvln
+fmFM/DqH1Uy0b0MO+LJqPKMaftJnMSB9lU4Ic01mhJeKh8f0tfXW9W+5oOJmvyS
/PcT0jFtIHpYhDyC02Ag4BXjclyvKQI1GBZrocb/fTDpigjm9R5gk9USNWCNEZC6
NoLnhHGvYMvFD+3u5GKxukiNJO8sbO+1Pbszhz+XAT1xGFU9jAOYmA69g+7dbEHT
5hCiQrBKV/Zdjz7hXrQsfXpxlhsX1dmL5lSW52C5FeeU6wAJS8E=
=CPdJ
-----END PGP SIGNATURE-----

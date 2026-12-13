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

Last updated: 2026-12-13


SHA-256 (index.html): fdd5da0aa093137128e0f0d5116c8d9e91a661b1cf3b8c7ffa167a801caaa625

SHA-256 (index.packed.html): e611ff7bb43b25a09046db1e5a3ed6e8f60709a656ef3a58b9891bac1598aa35
-----BEGIN PGP SIGNATURE-----

iQIzBAEBCgAdFiEEyqOv6n6E/L1LXkPbrzOs4RwgC4cFAmseT+wACgkQrzOs4Rwg
C4eyFBAAnRNJ16p5xmRVGaiTT0UzC7o2u0vyzOv/yaCbG11M+MWNvcZL+1zDxa/U
5JGg5uScqqnp5eUDsK4EbjGqC1GmrSxvwinOuqmyzsCP9b3q9+JuQ/0xrhaiiFR+
C/ETLTXIxHqJHozuGU6Q/zuvEfF3nMvsoZecJsM5AwLZ578r3gjyt/5crUgbkKBB
KdWpMDlgIlCyzBMy+QCXqd8F2yS5R9kb969wp5rUIikypKVn0wHa1q1qDrXA3tY7
kvYbXcNXFbgVMIeoWgPGvYzMUjSEE4IiSxycg3pRcQBENoXZ5/fdjfdSnxM8L5HT
9nmJJfKmTS9st5H1mKyvznt5FFzOi+0xSlswW5MQDMX7fTUQ1JXa0jA3lSdaNqq/
BkQ98bN5frDswXxVVuyjUXAxCW/btCYpqHorZkva0ZqK9YujA/cebPIhHEdT6jRk
Xy+OGgCGqAwQo9vi+udRCnw8B5ZBI2JYf+bPY1ggPouWk9GLy5szR4gnnY5jyzu4
FS0WHNX0eIKMKh4aLJAoGUj8V3BgQoj5CFK3y6RZ1eJpbLBREAIIcDMOU2DU8IH1
qxch7LiKsvd57fm/xczd6E0yGfnmZnRvVfWGbTVGV9RgPNVQnUD3PIC8TKReuofA
0GWtFowfrgbN3yVb1tHqwtrUC4XjDD+SalCh70r/LiubbmgTaR0=
=+vV3
-----END PGP SIGNATURE-----

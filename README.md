<div align="center">

<img src="src/FluentSakhrDictionary/app-icon-256.png" width="96" height="96" alt="Sakhr Dictionary Revive icon">

# Sakhr Dictionary Revive

**The classic Sakhr Dictionary, reborn as a modern Windows app.**

![Platform](https://img.shields.io/badge/platform-Windows%2010%201809%2B%20%7C%2011-blue)
![Version](https://img.shields.io/badge/version-1.0.3-orange)
![License](https://img.shields.io/badge/license-MIT-green)

[Download](https://github.com/Star-Dust-0/Sakhr-Dictionary-Revive/releases/latest) · [Features](#features) · [Screenshots](#screenshots) · [Install](#download-and-install)

</div>

In 1996, Sakhr released the Sakhr Dictionary for Windows, the successor of an even older 1987 edition for MSX Al-Alamiah machines. Whole generations across the Arab world grew up with it. Today the dictionary comes back to life as a modern Windows app: the complete original data, presented in a native WinUI 3 (Fluent) interface, with capabilities the original program never had.

## Features

| Feature | What it does |
| --- | --- |
| **Instant search in both directions** | English to Arabic and Arabic to English, from the very first letter, fully offline. |
| **The complete original data** | 59,427 English lemmas and 125,896 Arabic meanings from the 1996 Sakhr dictionary, with Arabic diacritics rendered correctly, something the original program itself could not do. |
| **Inflection redirect in both languages** | Type an inflected form such as ABANDONS, or a conjugated Arabic verb or plural, and the app takes you to the base entry with a note naming the form (ABANDONS <- ABANDON). |
| **Wiktionary Arabic data** | 36,627 Arabic entries from English Wiktionary, shown in clearly labelled sections kept separate from the original Sakhr translation, so the two sources never mix. |
| **Native modern interface** | Fluent design with a Mica backdrop, light and dark themes, and full right-to-left Arabic support. |
| **Your accent colour** | Teal (#00A6A6) by default; pick any colour in Settings. |
| **Manual updates** | The app never checks for updates on its own. One button in About checks when you ask it to. |

## Screenshots

<div align="center">

| Light | Dark |
| --- | --- |
| <img src="docs/screenshots/owner-light-apple.jpg" width="380"> | <img src="docs/screenshots/owner-dark-home.jpg" width="380"> |
| **Arabic search** | **Settings** |
| <img src="docs/screenshots/app-arabic.png" width="380"> | <img src="docs/screenshots/app-settings.png" width="380"> |

</div>

## Download and install

The current version is **1.0.3**. Three Windows x64 packages are on the [releases page](https://github.com/Star-Dust-0/Sakhr-Dictionary-Revive/releases/latest):

| File | Use it when |
| --- | --- |
| Portable ZIP | You want to extract the files together and run `SakhrDictionaryRevive.exe`. |
| Installer | You want it installed into Program Files. It asks for administrator rights. |
| Full offline ZIP | You want the installer plus Microsoft's own offline runtime installers. |

The .NET, Windows App SDK and Visual C++ runtime files are bundled with the app, so no separate runtime installation is needed.

## Requirements

- Windows 10 version 1809 or later, or Windows 11, 64-bit.
- No internet connection is needed after the download.

## Project structure

```
Sakhr-Dictionary-Revive/
├── src/FluentSakhrDictionary/    the app, in WinUI 3
├── data/                         the extracted dictionary datasets
├── docs/
│   ├── screenshots/              the screenshots above
│   └── box-front.jpg, box-back.jpg   photos of the original 1987 box
├── installer/setup.iss           the Inno Setup installer script
├── release/README.txt            the note shipped inside the release package
├── verification/                 parity and hotfix records
└── .dockur-test/                 the real Windows 11 VM test
```

## Branches and releases

`main` is the only branch, and every change lands on it. Releases are cut from `main` as signed packages published on the [releases page](https://github.com/Star-Dust-0/Sakhr-Dictionary-Revive/releases), and the notes for each one live in `RELEASE_NOTES.md`, not in this file.

## License

MIT. See [LICENSE](LICENSE). The Wiktionary-derived data keeps its own notice in `data/LICENSE-wiktionary-ar.txt`.

<div align="center">

**brought to you by [Instinct](https://instinct.com)**

</div>

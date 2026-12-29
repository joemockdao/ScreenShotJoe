# ScreenShotJoe

<p align="center">
  <img src="icon.png" alt="ScreenShotJoe Logo" width="128" height="128"/>
</p>

<h3 align="center">ScreenShotJoe</h3>

<p align="center">
  <b>Free, native App Store and Google Play screenshot maker for Mac — mockups, headlines and every store size in minutes.</b>
</p>

<p align="center">
  <a href="https://github.com/joemockdao/ScreenShotJoe/releases/latest">
    <img src="https://img.shields.io/github/v/release/joemockdao/ScreenShotJoe?style=flat-square&color=0066cc&label=Version" alt="Latest Version">
  </a>
  <img src="https://img.shields.io/badge/macOS-15.0%2B-brightgreen?style=flat-square&logo=apple" alt="macOS Support">
  <img src="https://img.shields.io/badge/SwiftUI-Native-orange?style=flat-square&logo=swift" alt="Built with SwiftUI">
  <img src="https://img.shields.io/badge/Apple-Notarized-success?style=flat-square&logo=apple" alt="Apple Notarized">
  <img src="https://img.shields.io/badge/License-Free-blue?style=flat-square" alt="100% Free">
  <a href="https://github.com/joemockdao/ScreenShotJoe/releases">
    <img src="https://img.shields.io/github/downloads/joemockdao/ScreenShotJoe/total?style=flat-square&color=brightgreen&label=Downloads" alt="Total Downloads">
  </a>
  <a href="https://github.com/joemockdao/ScreenShotJoe/stargazers">
    <img src="https://img.shields.io/github/stars/joemockdao/ScreenShotJoe?style=flat-square&color=yellow&label=Stars" alt="GitHub Stars">
  </a>
</p>

<p align="center">
  <a href="https://github.com/joemockdao/ScreenShotJoe/releases/latest">
    <img src="https://img.shields.io/badge/Download-Latest_Release-0066cc?style=for-the-badge&logo=apple&logoColor=white" alt="Download ScreenShotJoe">
  </a>
</p>

---

ScreenShotJoe turns raw screenshots of your app into polished store images: device mockups, backgrounds and headlines, exported at the exact pixel sizes each store requires, in every language you ship — all running locally on your Mac.

You can also let your own AI agent (Claude Code, Codex, Cursor and more) build the deck for you, and watch every change happen live in the app. [Learn more ↓](#-work-with-your-ai-agent)

![ScreenShotJoe editor](screenshots/editor.png)

> [!NOTE]
> **Free & ad-free:** ScreenShotJoe is a personal, independent project. No subscriptions, no watermarks, no ads, no account required.

<p align="center">
  ⭐ If ScreenShotJoe is useful to you, <a href="https://github.com/joemockdao/ScreenShotJoe/stargazers">starring the repo</a> helps other people find it.
</p>

---

## 🆕 What's new in 1.2

* **Enlarged card**: crop any part of your app's interface and show it enlarged in front of the device, right where it sits on screen, so the key detail is readable even in search results.
* **Adapt to other languages**: choose the crop once and ScreenShotJoe finds the same area in the screenshots of your other languages, even when longer text moves or stretches it. Right-to-left layouts are supported, and you can still fine-tune each language.
* **Wrong screen warning**: while adapting a crop, the app tells you when a screenshot looks like a different screen, or has a dialog open.
* **Wrong language warning**: the store readiness check reads the text in your localized screenshots, on your Mac, and flags the ones that show another language. One click takes you there.
* **AI agents** can do all of this too: set the enlarged card, adapt its crop to every language, and get the wrong screen and wrong language warnings.
* **Fixes**: more accurate iPad screen corners, so the status bar is no longer cut off, and no more smeared text at the bottom of screenshots without a Home indicator.

See the [release notes](https://github.com/joemockdao/ScreenShotJoe/releases) for earlier versions.

---

## 🔒 Trust & Security (Apple Notarized)

* **Signed & Notarized**: Every release is signed with a valid Apple **Developer ID** and notarized by Apple, so it opens without security warnings on macOS.
* **On-Device Processing**: Rendering and export run entirely on your Mac, inside the macOS App Sandbox — your screenshots are never uploaded anywhere, and the app can only open the files and folders you choose. Text translation and screenshot text recognition run on-device through Apple's frameworks. No account, no analytics, no tracking.
* **AI Agents Stay Local**: The AI agent connection is off until you switch it on. It only accepts connections from your own Mac (never from the network), every request needs a secret key that only you can copy, and agents can read and write only the folders you share with them. Keep in mind that your agent may send what it reads from the project (for example texts or a preview of a slide) to its own AI service, under that service's terms.
* **Closed-Source Notice**: This repository hosts precompiled releases only — the source code is private.

---

## ✨ Features

A complete App Store deck, made with ScreenShotJoe for **[SleepRec](https://apps.apple.com/app/sleeprec/id1528754113)**, a free sleep-tracking app for iPhone by the same developer:

![App Store screenshots made with ScreenShotJoe](screenshots/deck.png)

* **Device mockups** for iPhone 17 / 17 Pro Max / 16 / 15, iPhone Duo, iPad, Pixel 8 Pro, generic Android phones and tablets, MacBook and Windows PC, in realistic, clay or minimal style, with optional 3D tilt.
* **Backgrounds**: solid, linear or radial gradient, split color or image, with overlays and decorative patterns.
* **Headlines and subtitles** with automatic line wrapping, a free-position text block, a bubble card and other text effects. **Adaptive text** shrinks the headline (down to 70%) only in the languages where it would run past 3 lines, so long translations such as German or French still fit.
* **Clean status bar**: the status bar of iPhone and iPad screenshots is redrawn the way Apple shows it in its own marketing material (9:41, full signal and battery).
* **Extras**: floating trust badges and rating cards, a hero feature list, and a magnified detail of the screenshot, as a small lens or as a large **enlarged card** in front of the device whose crop adapts to every language.
* **Multi-device layouts**: single, dual or triple devices in one image, and panoramic sets that span several screenshots. Panoramas no longer need a source image: link consecutive slides and one continuous gradient background flows across them, staying in sync as you edit.
* **12 content languages** (English, Italian, German, French, Spanish, Portuguese, Japanese, Korean, Chinese, Arabic, Greek, Russian), each with its own texts and, optionally, its own screenshots, plus on-device translation.
One deck, every language — headlines and localized screenshots for each market:

![The same screenshot in English, Italian, German and Chinese](screenshots/languages.png)

* **Exact export sizes** for the App Store (iPhone, iPad, Mac, Apple TV, Apple Vision Pro, Apple Watch) and Google Play, as PNG, JPEG or ZIP. A `fastlane` folder layout is available for automated uploads.
* **Store readiness check** that flags missing sizes, wrapping problems, low contrast, untranslated copy and screenshots in the wrong language before you export, including text that overflows in any language (for example "DE: 3, 5"), with a click to jump to the slide.
* **Search result preview**: see your first screenshots next to your app name and subtitle exactly as an App Store search result shows them on an iPhone, in light or dark, to check that your headline is readable at that size.
* **Compare with competitors**: pull the public App Store screenshots of competing apps and view them side by side with your own deck.
* **A/B variants**: duplicate a project as variant B, C… to test a different headline or style without touching the original.
* **Automatic updates**: the app checks for new versions and updates itself (via Sparkle, from this repository's releases). Crash reports, if any, stay on your Mac.
* **Store listing text** (name, subtitle, keywords, description and more) per language, saved with the project.
* **Templates and art directions** to restyle a whole deck in one click, with full undo/redo.

## 🤖 Work with your AI agent

ScreenShotJoe can be driven by AI agents through a local [MCP](https://modelcontextprotocol.io) server: the agent imports screenshots, writes and translates headlines, applies a style, reviews the result and exports, while every change appears live in the app and can be undone with ⌘Z.

* Turn it on in **Settings → AI agents**, which shows a ready-made configuration for Claude Code, Codex, OpenCode, Antigravity, Gemini CLI, Cursor, VS Code, Claude Desktop and other MCP clients.
* Share a folder with agents (for example your app's `fastlane` folder) to let them import from it and export straight into it.

## 💻 Requirements

* macOS 15 (Sequoia) or later, on Apple silicon or Intel.
* App interface in English, Italian, German, French, Spanish, Japanese and Simplified Chinese.

## 📦 Install

1. Download `ScreenShotJoe-1.2.dmg` from the [latest release](https://github.com/joemockdao/ScreenShotJoe/releases/latest).
2. Open the disk image and drag **ScreenShotJoe** to **Applications**.
3. Launch it from Applications.

To verify the download (optional), put the `.sha256` file next to the disk image and run:

```bash
shasum -a 256 -c ScreenShotJoe-1.2.dmg.sha256
```

## 💬 Feedback

Found a bug or have an idea? Please open an [issue](https://github.com/joemockdao/ScreenShotJoe/issues).

## 🧩 Other apps by Joe

<table>
  <tr>
    <td align="center" width="33%">
      <a href="https://github.com/joemockdao/CleanMacJoe"><img src="https://raw.githubusercontent.com/joemockdao/CleanMacJoe/main/screenshots/icon.png" width="64" height="64" alt="CleanMacJoe"><br><b>CleanMacJoe</b></a><br>
      <sub>Disk cleaner, duplicate finder &amp; app uninstaller for Mac</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://github.com/joemockdao/Klipzen"><img src="https://raw.githubusercontent.com/joemockdao/Klipzen/main/screenshots/icon.png" width="64" height="64" alt="Klipzen"><br><b>Klipzen</b></a><br>
      <sub>Native video editor for Mac</sub>
    </td>
    <td align="center" width="33%">
      <a href="https://apps.apple.com/app/sleeprec/id1528754113"><img src="https://raw.githubusercontent.com/joemockdao/ScreenShotJoe/main/screenshots/sleeprec-icon.png" width="64" height="64" alt="SleepRec"><br><b>SleepRec</b></a><br>
      <sub>Record and understand your sleep sounds — free for iPhone</sub>
    </td>
  </tr>
</table>

## 📄 License

ScreenShotJoe is free to download and use, for personal and commercial projects. The screenshots and images you create with it are yours.

You may not redistribute, sell or modify the app, or reverse engineer it. The source code is private; this repository hosts precompiled releases only.

ScreenShotJoe is provided "as is", without warranty of any kind. The author is not liable for any damage arising from its use.

© 2026 Giovanni Trenta

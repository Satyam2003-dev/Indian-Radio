<div align="center">

# 📻 Radio Virasat
### *India's radio, reimagined.*

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](#)
[![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](#)
[![HLS.js](https://img.shields.io/badge/HLS.js-Audio_Stream-ff4757?style=for-the-badge)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

A wooden cassette radio in your browser, with 348 live Indian stations built in.

🔴 Live: https://satyam2003-dev.github.io/Indian-Radio/Indian-Radio.html

[Live Demo](https://satyam2003-dev.github.io/Indian-Radio/Indian-Radio.html) • [Features](#-features) • [Day and Night](#-day-and-night) • [Shortcuts](#-keyboard-shortcuts)

</div>

---

## 📑 Overview

**Radio Virasat** is a web radio that looks and works like an old wooden cassette deck. Pick a station and its tape goes into the deck, the reels turn, and the needle moves on the dial.

| Collection | Stations |
|---|---|
| Akashvani (All India Radio) | 247 |
| Web radio | 87 |
| Private FM | 14 |
| **Total** | **348** |

Everything is in one HTML file, `Indian-Radio.html`. There is nothing to install or build.

---

## ✨ Features

### 🎧 Listening
- **Live streams**: HLS (`.m3u8`) and direct audio streams, with HLS.js built into the file.
- **Backup streams**: some stations have more than one stream address, listed in order of preference.
- **Status lamp**: green means the station is broadcasting, red means it is stopped or off air.
- **Media controls**: play, pause and change station from your device's media controls, where the browser supports it.

### 📼 The radio
- **Working controls**: volume and tuning knobs, a dial you can drag, and deck keys for favourite, previous, play, next, stop/eject and shuffle.
- **Deck sounds**: key clicks, and static while tuning. You can turn these off.
- **Mini player**: stays on screen when you scroll down to the station list.

### 🔎 Finding stations
- **Search** by station, city, state or language.
- **Browse** by language, or browse Akashvani by state.
- **Find more online** through the Radio Browser directory.
- **Favourites and Recent** are saved in your browser. Clearing your history keeps your favourites.

### 💤 Sleep timer
- Turns the radio off after 15, 30, 60 or 90 minutes.

---

## 🌗 Day and Night

The scene, the wood and the background sound all change with the time of day. Choose **Auto** to follow your clock, or pick **Day** or **Night** yourself.

| Mode | Background sounds |
|---|---|
| 🌞 **Day** | Birds and river, Breeze in the banyan, Bansuri by the river |
| 🌙 **Night** | Crickets and river, Night wind and owl, Soft santoor |

Background sound gets softer while a station plays. You can change its volume or turn it off in Settings.

---

## 🎹 Keyboard Shortcuts

| Key | Action |
|---|---|
| <kbd>Space</kbd> | Play or pause |
| <kbd>←</kbd> <kbd>→</kbd> | Previous or next station |
| <kbd>↑</kbd> <kbd>↓</kbd> | Volume |
| <kbd>M</kbd> | Mute |
| <kbd>F</kbd> | Add or remove favourite |
| <kbd>/</kbd> | Search |

---

## 📁 Files

| File | What it is |
|---|---|
| `Indian-Radio.html` | The complete app: code, fonts, pictures, videos and sounds |
| `README.md` | This page |
| `LICENSE` | MIT License |

To run it on your own computer, download `Indian-Radio.html` and open it in a browser. You need an internet connection to play stations. The file is about 16 MB, so the first load can take a moment.

---

## 🙏 Credits

- Akashvani station list: the official live page, via [codito/akashvani](https://github.com/codito/akashvani)
- Other stations: the [Radio Browser](https://www.radio-browser.info/) directory
- Stream playback: [HLS.js](https://github.com/video-dev/hls.js) (Apache-2.0)

Radio Virasat is an independent player. It is not run by Prasar Bharati or any station listed. Some local stations sign off at night.

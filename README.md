<p align="center"><strong>English</strong> &nbsp;·&nbsp; <a href="./README.ru.md">Русский</a> &nbsp;·&nbsp; <a href="./README.zh.md">简体中文</a> &nbsp;·&nbsp; <a href="./README.es.md">Español</a> &nbsp;·&nbsp; <a href="./README.ar.md">العربية</a> &nbsp;·&nbsp; <a href="./README.pt.md">Português</a></p>

# Orbit — Dynamic Island for Windows 11

**A native desktop island for the things you do every day.** Control music, check the weather, start a timer, edit screenshots and process files without leaving the app you're using. Hover over the island to expand it; move away and it folds back up.

**Lightweight by design.** Built in Rust with a native Direct2D and DirectComposition interface, without an embedded WebView2 browser. Orbit redraws only when needed, keeping CPU, GPU and memory overhead low.

### [⬇ Download Orbit for Windows 11 (x64)](https://github.com/drewstepann-blip/orbit-releases/releases/latest)

[Latest release notes](https://github.com/drewstepann-blip/orbit-releases/releases) · [Report a bug or suggest a feature](https://github.com/drewstepann-blip/orbit-releases/issues)

<p align="center">
  <img src="images/hero.png" width="100%" alt="Orbit Dynamic Island for Windows 11: native desktop music controls expand from the top of the screen.">
</p>

## What you can do with Orbit

- **Media controls** — pause, resume, skip tracks and view playback information from the island.
- **Weather and timers** — check your local forecast, set a countdown or use a Pomodoro timer.
- **Screenshot Island** — capture a screenshot, crop it, cover sensitive areas, extract text with Windows OCR, copy or drag it to another app.
- **File Drop** — keep files close at hand, convert images to PNG, JPG, WebP, BMP or TIFF, create ZIP archives and batch rename files without overwriting the originals.
- **AI assistant and translation** — use a local Ollama model or an OpenAI-compatible API for chat and translation.
- **Make it yours** — arrange modules, choose a classic or oval island, and try the experimental Liquid Glass theme (BETA), with live backdrop blur and responsive highlights.

<p align="center">
  <a href="images/weather.png"><img width="49%" src="images/weather.png" alt="Orbit weather widget with seven-day forecast and chance of rain."></a>
  <a href="images/timer.png"><img width="49%" src="images/timer.png" alt="Orbit countdown and Pomodoro timer."></a>
</p>
<p align="center">
  <a href="images/chat.png"><img width="49%" src="images/chat.png" alt="Orbit AI assistant on the Windows desktop."></a>
  <a href="images/translate.png"><img width="49%" src="images/translate.png" alt="Orbit side-by-side translator."></a>
</p>

## Get started

1. Open the [latest release](https://github.com/drewstepann-blip/orbit-releases/releases/latest), download the file ending in `-setup.exe` from **Assets**, and run it.
2. Open **Settings → Modules** to select and reorder your modules.
3. Set your city in **Weather**. For AI chat and translation, connect Ollama or an OpenAI-compatible API in **Settings → Assistant**.

Orbit is built for **Windows 11 x64**. Basic features are available immediately. Clipboard history, File Drop and the AI assistant require an active Orbit license.

Check for updates in **Settings → About**. Orbit verifies the update signature before installation. This repository contains the Windows release builds and update manifests.

## Feedback

Have a feature idea or found something that doesn't work? [Open an issue](https://github.com/drewstepann-blip/orbit-releases/issues) and include your Orbit version, Windows version and a short description. If Orbit makes your desktop a little easier to use, star this repository to follow future releases.

<sub>Screenshots use sample data. Weather data by <a href="https://open-meteo.com/">Open-Meteo</a>. Location search uses <a href="https://www.geonames.org/">GeoNames</a>.</sub>

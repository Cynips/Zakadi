# 🦻 Zakadi - Intuitive Communication

Zakadi is a lightweight, single-page web application that turns speech into text in real time, displayed in large, high-contrast characters. There is no backend and nothing to install.

It is built primarily for accessibility (deaf and hard-of-hearing people, noisy environments, language barriers).

## ✨ Features

- 🎙️ **Real-time transcription** with a clear distinction between validated text and text still being recognized.
- 🌍 **Language selector** (French, English US/UK, Spanish, German, Italian, Portuguese, Dutch, Russian, Arabic). The choice is remembered. The interface itself is in French.
- 🧠 **Anti-duplication algorithm (overlap merge)** that removes repeated words caused by recognition restarts and by the duplication bug seen on Chrome Android during long dictations.
- 🔁 **Robust session handling**: recognition restarts automatically when the browser ends a session, without looping when something is really wrong (no microphone, permission denied, no network…) – a clear message is shown instead.
- 🎧 **Noise filter (best effort)**: enables the browser's noise suppression / echo cancellation and a voice-band filter (high-pass 120 Hz, low-pass 7 kHz, light compression). The filtered audio is handed to speech recognition on browsers that accept a custom audio track (recent Chrome / Edge). On other browsers, the toggle has no effect on recognition.
- 🌗 **High contrast, light/dark themes** following the system preference; text sizes from 18 to 64 px; the page can be zoomed freely.
- 📱 **Responsive design**, with a horizontal ticker mode in landscape on phones.
- 🔆 **Screen stays on** while listening (Screen Wake Lock API, where supported).
- ⌨️ **Keyboard input** as an alternative to voice.
- 📋 **One-tap copy** of the whole transcription. **Clear** needs a second tap to confirm, to avoid losing a conversation by accident.
- 🔗 **QR code sharing** of the app's actual address (works unchanged on GitHub Pages or on a custom domain).
- 📲 **Installable and offline-ready (PWA)**: add it to the home screen; the interface opens without a network connection.

## 🎯 Use cases

- **Accessibility**: a pocket subtitler for face-to-face conversations. Hold out the phone, let the other person speak, read their words in large print.
- **Noisy environments**: bar, workshop, street.
- **Presentations & conferences**: project the app (or use landscape mode) to provide live subtitles.
- **Note-taking & dictation**: dictate ideas and paste the text elsewhere.

## 🚀 Using it

Open the published address in **Chrome or Edge** (recommended; Safari and Chrome Android also provide speech recognition, Firefox does not). Microphone access requires HTTPS, which GitHub Pages provides.

You can also open `index.html` locally, but some browsers refuse microphone access on `file://` pages, and the offline/installable features need HTTPS.

## 🔒 Privacy

Zakadi has no server of its own and stores nothing except your settings (text size, language, noise-filter choice) in the browser. **Speech recognition itself is provided by your browser**: in Chrome and Edge, the audio is sent to the browser vendor's speech service to be transcribed. Do not use Zakadi for confidential conversations unless you accept that.

## 🛠️ Publishing (GitHub Pages)

The project is plain static files with no build step.

1. In the repository: **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)`**.
2. The site is served at `https://<user>.github.io/<repository>/`.
3. **Custom (sub)domain**: add a `CNAME` file at the repository root containing the host name (this project uses `zakadi.cynipsam.com`), create a `CNAME` DNS record pointing that host to `<user>.github.io`, then tick **Enforce HTTPS** in the Pages settings.
4. When you publish a new version, change `CACHE_VERSION` in `sw.js` so that installed copies refresh their offline cache.

## 📁 Files

| File | Role |
| --- | --- |
| `index.html` | The whole application (markup, styles, script) |
| `manifest.webmanifest` | Install metadata (name, colors, icons) |
| `sw.js` | Service worker (offline cache) |
| `icons/` | App icons generated from the logo |
| `Licence.txt` | License |

## ☕ Support the project

A button is integrated into the app, or donate directly via PayPal: [paypal.me/cynips](https://paypal.me/cynips)

## ⚖️ Copyright and License

Copyright (c) 2026 Jonathan Leclere. All rights reserved. See `Licence.txt`.
Use is permitted strictly for personal and non-commercial purposes. For any specific use request or partnership, contact the author: return43@hotmail.fr

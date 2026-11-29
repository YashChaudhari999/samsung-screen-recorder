<div align="center">

<img src="app/src/main/res/mipmap-xhdpi/ic_launcher.webp" width="100" alt="App Icon" />

# Samsung Screen Recorder

**A lightweight, native Android screen recorder built for Samsung Galaxy & Android 7–16 — clean UI, zero ads, 100% offline.**

[![Visit Official Website](https://img.shields.io/badge/Visit%20Website-S%20Recorder-7f64ed?style=for-the-badge&logo=vercel&logoColor=white)](https://s-recorder-website.vercel.app/)
[![Download APK](https://img.shields.io/github/downloads/YashChaudhari999/samsung-screen-recorder/total?style=for-the-badge&logo=android&logoColor=white&color=4CAF50&label=Download%20APK)](https://github.com/YashChaudhari999/samsung-screen-recorder/releases/latest/download/samsung-screen-recorder.apk)

[![License: Personal Use Only](https://img.shields.io/badge/License-Personal%20Use%20Only-ffbaff.svg?style=flat-square)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Android%207--16-3DDC84?style=flat-square&logo=android)](#)
[![Release](https://img.shields.io/github/v/release/YashChaudhari999/samsung-screen-recorder?style=flat-square)](https://github.com/YashChaudhari999/samsung-screen-recorder/releases)
[![Website Status](https://img.shields.io/badge/Website-Live-ffbaff?style=flat-square)](https://s-recorder-website.vercel.app/)
[![Stars](https://img.shields.io/github/stars/YashChaudhari999/samsung-screen-recorder?style=flat-square)](https://github.com/YashChaudhari999/samsung-screen-recorder/stargazers)

[Website](#-official-website--play-store-beta) · [Download](#-download) · [Features](#-features) · [Screenshots](#-screenshots) · [Installation](#-installation) · [Tech Stack](#-tech-stack) · [Contributing](#-contributing) · [License](#-license)

</div>

---

## 🌐 Official Website & Play Store Beta

Explore the interactive app showcase, try the live Quick Settings control preview, read technical architecture breakdowns, or join the **Google Play closed-beta waitlist** on the official S Recorder website:

<div align="center">

[![Open S Recorder Website](https://img.shields.io/badge/Open%20Website-s--recorder--website.vercel.app-7f64ed?style=for-the-badge&logo=vercel&logoColor=white)](https://s-recorder-website.vercel.app/)
[![Join Google Play Beta](https://img.shields.io/badge/Google%20Play-Beta%20Waitlist-ffbaff?style=for-the-badge&logo=googleplay&logoColor=1a0e1a)](https://s-recorder-website.vercel.app/#waitlist)

</div>

| Section | What You'll Find | Direct Link |
|---|---|---|
| **Interactive Showcase** | Live UI preview (`Full` / `Partial Screen`, audio toggles), setup steps & FAQ | [s-recorder-website.vercel.app](https://s-recorder-website.vercel.app/) |
| **Early-Access Waitlist** | Sign up to get notified as soon as Google Play closed testing opens | [Join Waitlist →](https://s-recorder-website.vercel.app/#waitlist) |
| **Updates & Milestones** | Release history (`v1.0.0` – `v1.0.2`), Scoped Storage & GLES engineering notes | [/updates](https://s-recorder-website.vercel.app/updates) |
| **Support & Setup Guide** | Quick Settings tile setup, Samsung Galaxy A/F/M & Android 10+ audio notes | [/support](https://s-recorder-website.vercel.app/support) |
| **Privacy Policy** | 100% local processing details, zero-tracker pledge & permission breakdown | [/privacy](https://s-recorder-website.vercel.app/privacy) |
| **Terms & License** | Responsible recording guidelines & Personal Use Only software terms | [/terms](https://s-recorder-website.vercel.app/terms) |

---


## 📥 Download

Grab the latest signed APK directly or visit the website for beta rollout updates — no sign-up required.

<div align="center">

### [⬇️ Download Latest APK (v1.0.2)](https://github.com/YashChaudhari999/samsung-screen-recorder/releases/latest/download/samsung-screen-recorder.apk) · [🌐 Visit Official Website](https://s-recorder-website.vercel.app/)

*Requires Android 7.0 – Android 16 · ~6.3 MB · No ads, no watermarks, no trackers*

</div>

> ⚠️ While Play Store rollout is in progress, allow **"Install from unknown sources"** for your browser/file manager if installing the APK directly. See [Installation](#-installation) below.

---

## ✨ Features

- 🎥 **Native screen recording** powered by Android's `MediaProjection` and hardware `MediaCodec` (`AVC/H.264`)
- ✂️ **GPU partial-screen capture (OpenGL ES)** — drag and resize a custom recording frame so alerts and status bars stay out of frame
- 🎨 **Clean One UI–inspired panel** — great for Samsung Galaxy smartphones (including A, F, and M series models without a built-in recorder) and all Android 7.0–16 devices
- ⚡ **Quick Settings tile** — launch directly from the notification shade without idling background services
- 📱 Responsive **portrait & landscape** controls with a subtle floating pause/stop pill
- 🎙️ Record **internal device audio** (`AudioPlaybackCapture` on Android 10+), **internal + mic**, or **mute** cleanly
- ⏸️ **Pause & resume** recordings on the fly without starting over
- 🔒 **Screen lock continuity** — automatically saves segments when the screen locks and stitches them cleanly into one MP4 upon resume
- 🕒 Built-in **3-second countdown** before recording begins
- 📁 Saves offline straight to **`Movies/Screen Recordings`** via Android Scoped Storage (`MediaStore`)
- 🚫 **100% local & private** — zero ads, zero watermarks, zero analytics SDKs, zero cloud uploads

---

## 🎥 Demo Video

<div align="center">
  <img src="docs/Video/Demo_Screen_Recording.gif" width="250" alt="Demo Video" />
</div>

---

## 🖼️ Screenshots

| Home | Recording | Quick Settings Tile | Partial Screen Demo |
|:---:|:---:|:---:|:---:|
| ![Home](docs/screenshots/home.jpg) | ![Recording](docs/screenshots/recording.jpg) | ![Tile](docs/screenshots/tile.jpg) | ![Partial Screen Demo](docs/screenshots/partial_demo.jpg) |

---

## 🛠️ Installation

### Option 1 — Download the APK (recommended)

1. Tap the [**Download APK**](https://github.com/YashChaudhari999/samsung-screen-recorder/releases/latest/download/samsung-screen-recorder.apk) button above.
2. Open the downloaded file.
3. If prompted, enable **"Install unknown apps"** for your browser.
4. Follow the on-screen prompts to complete installation.

### Option 2 — Build from source

```bash
# Clone the repository
git clone https://github.com/YashChaudhari999/samsung-screen-recorder.git
cd samsung-screen-recorder

# Build a debug APK
./gradlew assembleDebug

# The APK will be generated at:
# app/build/outputs/apk/debug/app-debug.apk
```

---

## 🧰 Tech Stack

- **Language:** Pure Java
- **Compatibility:** Min SDK `24` (Android 7.0) · Target SDK `36` (Android 16)
- **Video & Cropping:** `MediaProjection`, Hardware `MediaCodec` (AVC), `OpenGL ES` GPU partial cropping, `MediaMuxer`
- **Audio & Storage:** `AudioPlaybackCapture` (`Android 10+`), `AudioRecord`, Scoped Storage (`MediaStore` → `Movies/Screen Recordings`)
- **Architecture:** Standard Android (`AppCompatActivity`, `TileService`, foreground `Service`) with R8 resource & code shrinking

---

## 🤝 Contributing

Contributions and feedback are welcome to help fix bugs, improve documentation, or suggest features (subject to the **Personal Use Only** license terms below).

### Fork and clone the repo

[Fork](https://docs.github.com/en/get-started/quickstart/fork-a-repo) the [repository](https://github.com/YashChaudhari999/samsung-screen-recorder) to your own GitHub account, then [clone](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) it to your local machine:

```bash
git clone https://github.com/<your-username>/samsung-screen-recorder.git
cd samsung-screen-recorder
```

Add the original repository as an `upstream` remote so you can keep your fork in sync:

```bash
git remote add upstream https://github.com/YashChaudhari999/samsung-screen-recorder.git
```

### Create a new branch

Once you've cloned the repo, create a new branch off `main` for your change. Use a descriptive, kebab-case name that reflects the work:

```bash
git checkout -b feature/pause-resume-recording
```

Some naming conventions to follow:

| Prefix | Use case |
|---|---|
| `feature/` | A new feature or enhancement |
| `fix/` | A bug fix |
| `docs/` | Documentation-only changes |
| `refactor/` | Code changes that don't alter behavior |
| `chore/` | Tooling, CI, or dependency updates |

### Make your changes

- Keep changes focused — one branch, one purpose. Avoid bundling unrelated fixes into a single PR.
- Follow the existing code style (standard [Kotlin coding conventions](https://kotlinlang.org/docs/coding-conventions.html)).
- Add or update comments where logic isn't self-explanatory.
- Test your changes on a real device or emulator before submitting.

### Commit your changes

Write clear, meaningful commit messages. We loosely follow [Conventional Commits](https://www.conventionalcommits.org/):

```bash
git add .
git commit -m "feat: add pause/resume support to recording service"
```

### Push and open a Pull Request

```bash
git push origin feature/pause-resume-recording
```

Then open a pull request against the `main` branch of this repository. A good PR description includes:

- **What** the change does and **why** it's needed
- **How** you tested it (device/emulator, Android version)
- Screenshots or a screen recording, if the change is visual
- A reference to any related issue (e.g. `Closes #12`)

### Before you submit

- [ ] Code builds successfully (`./gradlew assembleDebug`)
- [ ] No unused imports or debug logging left behind
- [ ] UI changes tested on both light and dark mode
- [ ] Commit messages are clear and descriptive
- [ ] PR description explains the change and testing steps

Once submitted, a maintainer will review your PR, may request changes, and will merge it once it's ready. Thanks for contributing! 🎉

---

## 🐛 Reporting Issues

Found a bug or have a feature request? [Open an issue](https://github.com/YashChaudhari999/samsung-screen-recorder/issues/new) and include:

- Device model and Android version
- Steps to reproduce
- Expected vs. actual behavior
- Screenshots/logs if applicable

---

## 📄 License

```text
Samsung Screen Recorder Software License (Personal Use Only)

Copyright (c) 2026 Yash Chaudhari. All rights reserved.

1. Grant of License (Personal Use Only)
Permission is hereby granted to you, free of charge, strictly to download,
install, and use Samsung Screen Recorder (the "Software") on compatible Android
devices solely for your own personal, non-commercial use.

2. Restrictions (No Selling or Redistribution)
Unless authorized in writing by Yash Chaudhari, you may NOT sell, sublicense,
monetize, distribute, redistribute, mirror, or upload copies or modified builds
of the Software to third parties or app marketplaces.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
You are free to **use** Samsung Screen Recorder personally, but **selling or redistributing** the app is strictly prohibited — see [LICENSE](LICENSE) for full terms.

---
## ☕ Support

If Screen Recorder is useful to you, consider supporting its continued development. ❤️

Your support helps me keep the project **free, ad-free, and actively maintained**, while continuing to improve its features and user experience.

[💖 Support Screen Recorder](https://github.com/sponsors/YashChaudhari999)
<div align="center">

Made with ❤️ by [Yash Chaudhari](https://github.com/YashChaudhari999)

If you found this useful, consider giving it a ⭐!

</div>
<!-- Featured-repo -->

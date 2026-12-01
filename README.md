[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/H4S12B9OKI)
# Vedra Opus

Vedra Opus is a desktop app for building interactive eLearning courses: slides, layers and triggers, quizzes, audio and video, and publishing to SCORM, xAPI, cmi5 or plain HTML.

This repository is where its test builds are published, so you can download and try them. The source code is at **[lpgeach/vedra-opus-source](https://github.com/lpgeach/vedra-opus-source)**, under the GNU General Public License, version 3 or later.

[![Sponsor Vedra Opus](https://img.shields.io/badge/Sponsor-Vedra%20Opus-db61a2?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/lpgeach)

<img src="images/editor-light.png" alt="The Vedra Opus editor in its light theme, with the demo course open on its title slide: the ribbon above, slides on the left, the slide on the stage, its triggers and layers on the right and its timeline below" width="920">

<img src="images/editor-dark.png" alt="The editor in its dark theme, showing the demo course's table of the parts of the UK space industry" width="920">

_The editor in its light and dark themes, with the demo course, The UK Space Industry in 2026._

## ⬇️ Download

**Latest: [Vedra Opus alpha-9.1-public](https://github.com/lpgeach/vedra-opus-releases/releases/tag/v0.1.0-alpha.9.1)** for Windows, macOS and Linux.

📖 **New here?** [The Vedra Opus help](help/README.md) covers every feature, with pictures from the app.

### Windows 10 or 11 (64-bit)

1. Download **[`Vedra-Opus-0.1.0-alpha.9.1-x64.exe`](https://github.com/lpgeach/vedra-opus-releases/releases/download/v0.1.0-alpha.9.1/Vedra-Opus-0.1.0-alpha.9.1-x64.exe)** (305 MB).
2. Run it. The alpha is **not signed** yet, so Windows shows "Windows protected your PC": choose **More info → Run anyway**.
3. Choose where to install it, and start Vedra Opus from the Start menu.

### macOS 11 or later

1. Download the one for your Mac:
   - **Apple Silicon** (M1 and later): **[`Vedra-Opus-0.1.0-alpha.9.1-arm64.dmg`](https://github.com/lpgeach/vedra-opus-releases/releases/download/v0.1.0-alpha.9.1/Vedra-Opus-0.1.0-alpha.9.1-arm64.dmg)** (348 MB)
   - **Intel**: **[`Vedra-Opus-0.1.0-alpha.9.1-x64.dmg`](https://github.com/lpgeach/vedra-opus-releases/releases/download/v0.1.0-alpha.9.1/Vedra-Opus-0.1.0-alpha.9.1-x64.dmg)** (364 MB)
   - Not sure? Apple menu → About This Mac: "Chip: Apple M…" is Apple Silicon; "Processor: Intel" is Intel.
2. Open it and drag **Vedra Opus** into **Applications**.
3. The alpha is **not notarised by Apple** yet, so the first time macOS will not open it. Try opening it once, then go to **System Settings → Privacy & Security** and choose **Open Anyway** beside Vedra Opus.

### Linux (64-bit)

Choose one:

- **AppImage**, for most distributions: download **[`Vedra-Opus-0.1.0-alpha.9.1-x86_64.AppImage`](https://github.com/lpgeach/vedra-opus-releases/releases/download/v0.1.0-alpha.9.1/Vedra-Opus-0.1.0-alpha.9.1-x86_64.AppImage)** (358 MB), make it executable (`chmod +x Vedra-Opus-0.1.0-alpha.9.1-x86_64.AppImage`) and run it. If it does not start, install FUSE 2 (on Ubuntu 24.04: `sudo apt install libfuse2t64`).
- **Debian or Ubuntu package:** download **[`Vedra-Opus-0.1.0-alpha.9.1-amd64.deb`](https://github.com/lpgeach/vedra-opus-releases/releases/download/v0.1.0-alpha.9.1/Vedra-Opus-0.1.0-alpha.9.1-amd64.deb)** (300 MB), then `sudo apt install ./Vedra-Opus-0.1.0-alpha.9.1-amd64.deb`.

The natural voices work on Linux as they are; for Linux's own system voices as well, install espeak-ng (`sudo apt install espeak-ng`). The Linux version needs glibc 2.28 or later (Ubuntu 20.04, Debian 10, Fedora 29, RHEL 8 and their successors; `ldd --version` shows yours).

### Checking a download

Their SHA-256:

```
8d46808e6fd57367641b120198fa95d3b8d9a2dda614ba74dd07ed1e39562f0f  Vedra-Opus-0.1.0-alpha.9.1-x64.exe
a7299b8e2827fd04971d0f9c5e88d93eb9f4de2a62a725df56311a4f9add6a02  Vedra-Opus-0.1.0-alpha.9.1-arm64.dmg
d8e12a6b131032e405891b307aab343f26909271be4974607e3ba07e0302a0ac  Vedra-Opus-0.1.0-alpha.9.1-x64.dmg
83cc9bea6c98b6f113df2aa880a00640fd66409dcc8d807ba815b180cdd6b3fa  Vedra-Opus-0.1.0-alpha.9.1-x86_64.AppImage
b36b262daefd8bd1983532b720b5524460eb8d5cbdcde8b046471d993351a3b5  Vedra-Opus-0.1.0-alpha.9.1-amd64.deb
```

In PowerShell: `Get-FileHash .\Vedra-Opus-0.1.0-alpha.9.1-x64.exe`. In the macOS Terminal: `shasum -a 256 Vedra-Opus-0.1.0-alpha.9.1-arm64.dmg`. On Linux: `sha256sum Vedra-Opus-0.1.0-alpha.9.1-x86_64.AppImage`.

## 🚀 Getting started

- On the Welcome screen, **Explore the Demo Course** opens a finished sample course to look through, preview and change.
- **New Project** starts a blank course; **New from Template…** starts from one of the starter templates.
- **Import PowerPoint…** and **Import Storyline Course…** bring in existing material.

## ⚠️ This is an alpha

- Things will be missing and some will break. Keep copies of projects you care about.
- **Projects** from earlier alphas open in alpha 9.1. **Projects saved in alpha 9 or 9.1 cannot be opened in alpha 8 or earlier,** because they use a newer project format (emphasis, styles, review comments, headings and the phone layout).
- **Updates:** **Help → Check for Updates** finds new versions here on Windows (from alpha 4) and in the Linux AppImage (from alpha 5). On macOS, with the .deb, and from alpha 3 or earlier, download new versions from this repository's [Releases](https://github.com/lpgeach/vedra-opus-releases/releases) page.

## 📦 Third-party source

Vedra Opus ships ffmpeg (LGPL 2.1 or later), LibreOffice (MPL 2.0) and, for the natural voices' pronunciation, eSpeak NG (GPL 3.0 or later). The complete source of each, exactly as built for each version, is published here alongside it: for alpha 9.1, **[Third-party source for Vedra Opus alpha-9.1-public](https://github.com/lpgeach/vedra-opus-releases/releases/tag/sources-0.1.0-alpha.9.1)**. You do not need it to install or use the app.

**Help → Third-Party Notices…** in the app lists every licence, including the demo course's music and pictures.

## 💜 Support Vedra Opus

If Vedra Opus is useful to you, you can support its development through GitHub Sponsors:

[![Sponsor Vedra Opus](https://img.shields.io/badge/Sponsor-Vedra%20Opus-db61a2?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/lpgeach)

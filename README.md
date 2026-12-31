<img src="docs/icon.png" width="96" alt="">

# Tatap

A macOS menu bar app that recognises its owner's face, for Macs that have no Face ID.
Everything stays on the Mac: no network, no stored pictures.

[Try it in the browser](https://tatap-three.vercel.app): a simulation of the scan and of the window planned for 0.4.

<img src="docs/window.jpg" width="420" alt="Tatap's window with the Add Your Face button">

## Previews

| | |
|---|---|
| ![General page: when to look and how strict to be](assets/previews/preview-1.png) | ![The two eyes: looking, asking and answering](assets/previews/preview-2.png) |
| ![Face page](assets/previews/preview-3.png) | ![Password page, locked until practice has worked](assets/previews/preview-4.png) |
| ![Measure page](assets/previews/preview-5.png) | ![Diagnostics page](assets/previews/preview-6.png) |

Taken from the app with no face enrolled. The camera is not shown.

[Watch the demo video](assets/demo.mp4)

## Download

Packages are published on the [Releases](https://github.com/qalvinahmad/tatap/releases) page.
If that page is empty, none is out yet.

| Your Mac | File |
|---|---|
| Apple silicon (M1 or later) | `Tatap-…-apple-silicon.dmg` |
| Intel with a T2 chip (most models from 2018 to 2020) | `Tatap-…-intel.dmg` |

Not sure? Apple menu → **About This Mac** shows *Chip* on Apple silicon and *Processor* on Intel.
Tatap needs macOS 15 or later and the Mac's built-in camera. External cameras are not used.

This is a **practice** package. It shows whether your face matches, also while the
Mac is locked. It cannot store a password and does **not** unlock the Mac.

## Install

1. Open the disk image and drag Tatap to Applications.
2. Open Tatap. macOS blocks it the first time, because it is not notarised by Apple.
   If you trust it, go to System Settings → Privacy & Security and choose **Open Anyway**.
3. The Tatap window opens. Choose **Add Your Face**. Later, find Tatap in the menu bar.
4. On the General page choose **Start Practice**, then **Try a Scan** from the menu bar icon.

To remove it: Face → **Delete All Data**, then move the app to the Trash.

## What has been tested

| | Apple silicon | Intel |
|---|---|---|
| Installs, opens and shows its window | Yes, macOS 26 build machine | Yes, macOS 26 build machine |
| Face model gives the expected result | Yes, on a test image | Yes, on a test image |
| Time to compare one face | about 0.02 s on a virtual machine | 0.5 to 1 s on a virtual machine |
| Camera, enrolment and lock screen | Not yet | Not yet |

## Know before you use it

- It is not Face ID and is less secure than Touch ID. A video of you, a twin or a
  lookalike may be accepted.
- Accuracy has not been measured. The Measure page lets you measure it on your own Mac.
- The app is in English, and in Indonesian on Macs set to Indonesian.

## Features

- Recognises the owner's face from the menu bar
- Works while the Mac is locked
- Everything stays on the Mac: no network, no stored pictures
- Packages for Apple silicon and Intel Macs with a T2 chip
- Uses the built-in camera only

## Tech stack

Swift · Python

## Documentation

- [Documentation](docs/README.md): features, platforms and how to try it
- [Changelog](CHANGELOG.md): what changed and when

## Source code

The source code is kept in a **private repository**. It is available on request for hiring and
client reviews.

<p align="center"><img src="assets/source/private-repo.png" width="760" alt="Private repository on GitHub" /><br><sub>The private repository on GitHub.</sub></p>

## Licences

The app is © 2026 Alvin Ahmad. Face model: AuraFace v1 by fal, Apache-2.0. The full
text is in the disk image. "Face ID" and "Touch ID" are trademarks of Apple Inc.

<p align="center">
  <img src="images/icon.png" width="160" alt="MVR Code app icon">
</p>

<h1 align="center">MVR Code</h1>

<p align="center">
  <b>A code editor and mobile IDE for Android, iPhone and iPad, built with Flutter</b><br>
  Code editor · Terminal · Git · SSH / SFTP · Web emulator
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.74-blue" alt="Version 1.74">
  <img src="https://img.shields.io/badge/Android-7%2B%20(arm64)-3DDC84" alt="Android 7 or newer, arm64">
  <img src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-15%2B-black" alt="iOS and iPadOS 15 or newer">
  <img src="https://img.shields.io/badge/Flutter-app-02569B" alt="Flutter app">
</p>

---

## ✨ Features

### On both Android and iOS

- **Code editor** with syntax highlighting, several editor engines, find and replace, and a keyboard toolbar.
- **File explorer** to create, rename, copy, move and delete files and folders, including hidden ones.
- **Tabs for media**: images, video, audio and PDF open next to your code.
- **Run button** for your code, which turns into **Stop** while the program is running.
- **Language servers** for errors and suggestions, for the open file or the whole workspace.
- **Source control (Git)**: stage, commit, sync, branches, stash and diff.
- **Remote editing** over SSH and SFTP, with password or key login and jump servers.
- **Web emulator** with iPhone 13, Galaxy S21, iPad Pro 11" and Galaxy Tab S11 Ultra frames, in portrait or landscape.
- **Themes and fonts**, including your own `.ttf` / `.otf` font files.
- Layouts for phones, split screen and large tablet screens.

### 🤖 Android

- A **Termux-based terminal** with packages installed through `pkg`.
- Editor engines: CodeForge, Lite, Monaco and CodeMirror 6.
- Open and edit folders from the device storage.
- Flutter projects can be previewed as Flutter Web (Flutter must be installed in the terminal).
- Optional **Shizuku** support, to keep the terminal running in the background.

### 🍎 iPhone and iPad

- An **Alpine Linux terminal** with packages installed through `apk`.
- Editor engines: Lite, Monaco and CodeMirror 6.
- Alpine's folders (`root`, `home`, `etc`, `opt`, …) appear under **MVR Code** in the Files app.
- Open and edit files and folders from the Files app.
- A separate build for **TrollStore** users, with direct access to the device storage.

---

## 📱 Screenshots

### iPad

<p align="center">
  <img src="images/ipad-welcome.png" width="90%" alt="Welcome screen on iPad">
</p>
<p align="center">
  <img src="images/ipad-editor.png" width="90%" alt="File explorer and editor on iPad">
</p>
<p align="center">
  <img src="images/ipad-emulator.png" width="90%" alt="Editor with the web emulator beside it on iPad">
</p>

### Phone

| Welcome | Editor | Terminal | Explorer |
|:---:|:---:|:---:|:---:|
| <img src="images/phone-welcome.png" width="200" alt="Welcome screen"> | <img src="images/phone-editor.png" width="200" alt="Code editor"> | <img src="images/phone-terminal.png" width="200" alt="Terminal output"> | <img src="images/phone-explorer.png" width="200" alt="File explorer"> |

| Languages | SSH remotes | Web emulator | Emulator tab |
|:---:|:---:|:---:|:---:|
| <img src="images/phone-languages.png" width="200" alt="Language installer"> | <img src="images/phone-ssh.png" width="200" alt="SSH connection form"> | <img src="images/phone-emulator.png" width="200" alt="Web page in the iPhone 13 frame"> | <img src="images/phone-emulator-tab.png" width="200" alt="Welcome screen with the Emulator tab"> |

---

## ⬇️ Download

Get the latest files from the **Releases** page.

- **Android:** install the `.apk` file.
- **iPhone / iPad:** `MVR-iOS.ipa` is unsigned. Install it with a sideloading tool such as AltStore or Sideloadly.
- **TrollStore users:** install `MVR-iOS-TrollStore.ipa`.

---

## 🙏 Credits

### Design

The user interface is inspired by **[Code App](https://github.com/thebaselab/codeapp)** by **thebaselab**.

### Terminals

- **iOS:** the Alpine Linux terminal is powered by **[iSH-AOK](https://github.com/emkey1/AOK-Workstation)** by emkey1, which is based on **[iSH](https://github.com/ish-app/ish)**. The Linux system is **[Alpine Linux](https://alpinelinux.org)**.
- **Android:** the terminal uses **[Termux](https://github.com/termux/termux-app)**.

### Editors and tools

[Flutter](https://flutter.dev) · [CodeForge](https://github.com/heckmon/code_forge) · [Monaco Editor](https://github.com/microsoft/monaco-editor) (Microsoft) · [CodeMirror](https://codemirror.net) · [xterm.js](https://github.com/xtermjs/xterm.js) · [device-frames-media](https://github.com/jonnyjackson26/device-frames-media)

### Fonts

Default fonts: **Nunito** for the app and editor, **Maple Mono** for the terminal.

| Font | Copyright holder |
|---|---|
| Nunito | The Nunito Project Authors |
| Maple Mono | The Maple Mono Project Authors (subframe7536) |
| JetBrains Mono | The JetBrains Mono Project Authors |
| Fira Sans | Mozilla Foundation and Telefonica S.A. |
| IBM Plex Mono | IBM Corp. |
| Geist Mono | The Geist Project Authors (Vercel) |
| Red Hat Mono | The Red Hat Project Authors |
| DM Mono | The DM Mono Project Authors |
| Anonymous Pro | Mark Simonson |
| DejaVu Sans Mono | Bitstream, Inc. and the DejaVu contributors |
| Liberation Mono, Sans, Serif | Google and Red Hat |
| Inter | The Inter Project Authors |
| Poppins | The Poppins Project Authors |
| Outfit | The Outfit Project Authors |
| Work Sans | The Work Sans Project Authors |
| Instrument Sans | The Instrument Sans Project Authors |
| Bricolage Grotesque | The Bricolage Grotesque Project Authors |
| Jura | The Jura Project Authors |
| Smooch Sans | The Smooch Sans Project Authors |
| Crimson Pro | The Crimson Pro Project Authors |
| Lora | The Lora Project Authors |
| Libre Baskerville | The Libre Baskerville Project Authors |
| Young Serif | The Young Serif Project Authors |
| Gloock | The Gloock Project Authors |
| Italiana | Santiago Orozco |
| Erica One | LatinoType |
| Nothing You Could Do | Kimberly Geswein |

All names and trademarks belong to their owners. Each component is used under its own licence, which you can read in the app under **Help → Licences**.

---

<p align="center">
  Developed by <b>MVR74</b> (Mohammad Vasif Rajpura)<br>
  <a href="https://github.com/MVR74">github.com/MVR74</a>
</p>

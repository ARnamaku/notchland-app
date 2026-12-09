<p align="center">
  <img src="docs/icon.png" width="112" alt="Notchland logo">
</p>

<h1 align="center">Notchland</h1>

<p align="center">
  <a href="README.md">Bahasa Indonesia</a> · <b>English</b>
</p>

<p align="center">
  <b>A Dynamic Island for Windows and Linux.</b><br>
  A small island at the top edge of your screen: quiet when idle, there when something needs your attention,<br>
  and a full panel the moment you hover over it.
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Download the latest version</b></a> ·
  <a href="#installation">Installation</a> ·
  <a href="#features">Features</a> ·
  <a href="https://saweria.co/notchland"><b>☕ Support on Saweria</b></a>
</p>

<p align="center">
  <img src="docs/preview.png" alt="Notchland preview: the music panel open at the top edge of the screen">
</p>

---

## Preview

| Idle | Prayer time alert |
|---|---|
| ![Notchland eyes while idle](docs/preview-mata.png) | ![Prayer time alert with a Close button](docs/preview-adzan.png) |

| Music & lyrics | Prayer times |
|---|---|
| ![Music tab](docs/preview-musik.png) | ![Prayer tab](docs/preview-prayer.png) |

| Today | Control panel |
|---|---|
| ![Today tab: calendar, agenda, tasks, weather](docs/preview-today.png) | ![Control tab: Wi-Fi, Bluetooth, volume, brightness](docs/preview-control.png) |

| Settings (dark) | Settings (light) |
|---|---|
| ![Settings in dark mode](docs/preview-pengaturan-gelap.png) | ![Settings in light mode](docs/preview-pengaturan-terang.png) |

> The app interface is currently in Bahasa Indonesia.

---

## Installation

### Windows 10 / 11

1. Open the [**Releases**](../../releases/latest) page and download **`Notchland_x.y.z_x64-setup.exe`**.
2. Run the file.
   - If **Open File – Security Warning** appears, click **Run**.
   - If **Windows protected your PC** (SmartScreen) appears, click **More info → Run anyway**.

   These warnings appear because the installer is not signed with a paid code-signing certificate yet. They do not mean the file is harmful.
3. Follow the installer: **Next → Install → Finish**. Tick *Create desktop shortcut* if you want one.
4. The island appears at the top edge of the screen right away. Hover over it to open the panel.

> **Location tip:** for accurate prayer times and weather, turn on **Settings → Privacy & security → Location → Location services** and **Let desktop apps access your location**. If the automatic location is off, open Notchland Settings → **Ibadah → Cari kota atau kabupaten** (search for your city).

### Updating

No need to uninstall. Either:

- **From the app:** Settings → **Tentang (About) → Periksa pembaruan (Check for updates) → Perbarui sekarang (Update now)**. Notchland downloads the new version, installs it and reopens.
- **Manually:** download the new installer from [Releases](../../releases/latest) and run it. The old version is upgraded in place, and your settings and data are kept.

### Linux

Download the file for your distribution from [Releases](../../releases/latest):

| Distribution | File | How to install |
|---|---|---|
| Any distribution | `Notchland_x.y.z_amd64.AppImage` | `chmod +x Notchland_*.AppImage && ./Notchland_*.AppImage` |
| Ubuntu, Debian, Linux Mint | `Notchland_x.y.z_amd64.deb` | `sudo apt install ./Notchland_*_amd64.deb` |
| Fedora, openSUSE | `Notchland-x.y.z-1.x86_64.rpm` | `sudo dnf install ./Notchland-*.rpm` |
| CachyOS, Arch, Manjaro | `AppImage`, or the `.deb` via `debtap` | The AppImage is the easiest |

On COSMIC, KDE Plasma, Hyprland, Sway and niri the island sits on the top layer through *layer-shell*. On GNOME it runs through XWayland.

### Opening Settings

Notchland is a single app. To open **Settings**, either:

- Launch **Notchland** again from the Start menu or desktop while the island is running.
- Click the Notchland tray icon and choose **Pengaturan** (Settings).
- Open the **Atur** tab on the island and click **Buka Pengaturan Notchland**.

### Uninstalling

- **Windows:** Settings → Apps → **Notchland** → Uninstall.
- **Linux:** delete the AppImage, or run `sudo apt remove notchland` / `sudo dnf remove notchland`.

---

## Features

| Area | What it does |
|---|---|
| **Eyes** | Eyes that follow your cursor, blink and change expression (smile, sad, angry, sleepy, side glance) with smooth animation. Over a dozen eye models, colors and accessories. The eyes react to battery, CPU and music. |
| **Music** | Title, artist, cover art, progress and playback controls for Spotify, YouTube and other players. **Synced lyrics** appear automatically. Scroll on the island to change the volume. |
| **Prayer** | Offline prayer times (Indonesian Ministry of Religious Affairs criteria), countdown, adhan (built-in or your own audio file), imsak and iftar during Ramadan, and schedules for other worship. Prayer alerts can be dismissed with a **Close** button. |
| **Today** | Calendar with national holidays and Hijri dates, agenda (including iCal, with a Join button for Meet/Zoom/Teams), to-do list, weather and a water tracker. |
| **Timer** | Timer, Pomodoro and stopwatch. |
| **Tools** | File shelf, clipboard history, **send files to your phone** with a QR code over Wi-Fi, screenshots and screen recording. |
| **Controls** | Wi-Fi, Bluetooth, dark mode, do not disturb, night light, battery saver, color picker, lock, power, plus volume and brightness sliders. |
| **System** | CPU, RAM, battery and every disk with read/write speed. |
| **Notifications** | System notifications shown compactly on the island, with a **meeting mode** while the mic is in use. One-tap copy for OTP codes. |
| **AI coding** | Approve **Claude Code** and **Gemini CLI** commands right from the island. |
| **Dock** *(Windows)* | An app bar at the bottom of the screen with real app icons, which can replace the taskbar. Light, dark or system colors. |
| **Wallpaper** | Abstract wallpapers that match the island theme, or your own folder. |
| **Behavior** | The island **steps aside** into a small clock pill when a window sits under it, an app exclusion list, configurable tabs, and auto-hide in full screen. |
| **Appearance** | 16 gradient themes, effects, manual size, notch or floating style, and left/center/right position. |
| **General** | Start with the computer, monitor choice (primary, follow cursor or a specific monitor), GPU saver mode, settings backup, and **light/dark Settings**. |

---

## Support Notchland

Notchland is free. If it helps you, you can support its development on Saweria:

<p align="center">
  <a href="https://saweria.co/notchland"><b>☕ saweria.co/notchland</b></a>
</p>

Thank you! Every bit of support helps ship new features and fix bugs faster.

---

## For developers: progress API

Notchland listens on `http://127.0.0.1:47613`, reachable from the same computer only. Your own scripts or websites can show progress on the island:

```bash
curl -X POST http://127.0.0.1:47613/progress \
  -H "Content-Type: application/json" \
  -d '{"id":"video-1","title":"Render video","app":"AI Generator","percent":42}'

# finished (or "status":"error" on failure)
curl -X POST http://127.0.0.1:47613/progress -d '{"id":"video-1","title":"Render video","status":"done"}'
```

```js
fetch('http://127.0.0.1:47613/progress', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ id: jobId, title: 'Generate video', percent }),
}).catch(() => {}); // ignore if Notchland is not running
```

Progress that is not updated for 2 minutes is treated as stopped. `GET /ping` returns the Notchland version.

---

## Help & license

- Report a problem or suggest a feature on the [**Issues**](../../issues) page, or from Settings → Tentang (About) → **Laporkan** (Report).
- Made by [**Celebytes**](https://celebytes.com) · GitHub [notchland-app](https://github.com/ARnamaku/notchland-app).
- Full user guide (Indonesian): [docs/PANDUAN.md](docs/PANDUAN.md).
- License: **freeware**. Free to use and share, but it may not be sold or modified. See [LICENSE](LICENSE).

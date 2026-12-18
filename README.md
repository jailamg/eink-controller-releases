# E-ink Controller

**A simple Windows app for COOIOT e-ink displays** (ESP32, 4.2-inch, 400 × 300, black / white / red).

Choose what the screen should show – a picture, a notice, today's Google Calendar agenda, Malaysian prayer times or a menu – and click one button. No Chinese web panel, no installation, everything in English.

![E-ink Controller – Home](images/home.jpg)

> This repository only holds the **releases** (the program and its update information). It is an independent app; it is not made by or affiliated with the display's manufacturer.

---

## Download

1. Open **[Releases → Latest](../../releases/latest)** and download **`EinkController.exe`** (one file, ~70 MB).
2. Put it in a fixed folder, e.g. `C:\EinkController\`, and double-click it.
3. Windows may show *“Windows protected your PC”* because the app is not code-signed yet – choose **More info → Run anyway** only if you got the file from this page.

**Requirements:** Windows 10 or 11 (64-bit) and an internet connection. Nothing else to install – .NET is included in the exe.

## Getting started

1. Connect the display to Wi-Fi with the manufacturer's setup.
2. In the app: **Devices → ＋ Add new device**, type the Device ID (on the display's label / setup screen) and select **Check device**. The app verifies the display and fetches its key for you.
3. Go to **Home**, choose what the screen shows and select **Show on screen**.

The screen changes the next time it wakes up (or immediately when you press its button). **Home → “The screen now”** tells you when it has really updated.

## What it can show

| Content | Details |
|---|---|
| **Picture** | Photos, posters, logos – converted to the display's three colours, with a live preview |
| **Notice** | Title, message, header with the date and time (in Malay), colours, sizes and fonts |
| **Agenda** | Today's meetings from Google Calendar (or any iCal link): an agenda list, or a meeting-room design showing *Sedang digunakan / Kosong* with an optional booking QR code |
| **Prayer times** | Official JAKIM e-Solat times for all 59 Malaysian zones, Hijri date, next prayer highlighted |
| **Menu / price list** | Items and prices in RM, sold-out items, a promotion strip – typed in or read from a Google Sheet |

![Prayer times template](images/prayer.jpg)

## Two ways to update a screen

The mode is always shown at the top of the app, with a one-click switch:

- **● OWN SERVER (this PC)** – the PC redraws the screen every time it wakes, so the clock, calendar, prayer times and prices are always current. The PC must stay on (the app can sit in the tray and start with Windows) and be on the same network as the display.
- **☁ CLOUD (CHINA)** – a picture is sent once through the manufacturer's server; the screen keeps it even when the PC is off.

On the own server the screen also **wakes only when needed** – just after a meeting starts or ends, at each prayer time and at midnight – so a long update interval (e.g. 30 minutes, with an optional night sleep) saves battery without the screen being late.

## Updates

The app checks this page twice a day. When a new version is available a **yellow bar** appears – click **Update now**. The download is verified with its **SHA-256** checksum before it replaces the program; your settings are kept.

## Privacy and security

- Your display's API key and calendar link are stored **encrypted** on your PC, for your Windows user only (`%APPDATA%\Fi4Ink`).
- The app's own server answers **local networks only** (office, home, hotspot) – never the open internet.
- This repository contains no source code and no personal data – only the released program and `latest.json` (version, download link, checksum and notes).

## Each release contains

| File | Purpose |
|---|---|
| `EinkController.exe` | The program |
| `latest.json` | What the app reads to offer an update: version, download link, SHA-256 and what's new |

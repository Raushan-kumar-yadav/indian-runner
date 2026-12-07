# 🚆 Indian Runner

An endless runner for Android set on **Indian railway tracks**. You run between WAP-4 and WAP-7 locomotives, diesel engines, goods wagons and station platforms, collecting coins and power-ups as you go.

I designed, modeled, textured and programmed it myself between **2020 and 2022** in **Unreal Engine 4.27**.

<p align="center">
  <img src="media/gameplay.gif" alt="Indian Runner gameplay" width="320">
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇️ Download the APK (Android arm64)</b></a>
  &nbsp;·&nbsp;
  <a href="media/gameplay.mp4">▶️ Full gameplay video</a>
</p>

---

## 📅 Proof of date

The full project (`indian_runner5.zip`, 305.3 MB) was last modified on **7/17/2022, 19:59**, as shown in my MEGA cloud drive:

![indian_runner5.zip on MEGA, last modified 7/17/2022, 19:59](media/mega-zip-2022-07-17.png)

I added it to MEGA on **9/10/2022**. The Android shipping builds (`indian_runner5-Android-Shipping-arm64.apk` / `armv7.apk`) are dated **10/15/2022**. This clip is a screen recording of the MEGA file info, zoomed in on the date:

<p align="center">
  <img src="media/upload-date-proof.gif" alt="MEGA file info zoomed in to the Date added field: 9/10/2022" width="720">
</p>

<details>
<summary>Full MEGA file history (APK builds, project zip, install scripts)</summary>

![MEGA upload history](media/mega-upload-history.png)

</details>

---

## 🛠️ Tools & Tech

| Tool | What I used it for |
|---|---|
| **Unreal Engine 4.27** | Game engine: level design, materials, UMG UI, audio, Android packaging (ASTC, arm64 / armv7) |
| **Blueprint / C++** | Gameplay programming |
| **Blender** | 3D modeling of the trains (WAP-4, WAP-7, diesel engine, coaches, goods wagons), the railway station, houses, barriers, trucks, coins and power-up props |
| **Substance Painter** | PBR texturing of the trains and props (rust, scratched paint, metal, base color / normal / roughness maps) |
| **Android SDK / NDK** | Building and deploying the APK |

## 🎮 Features

- **Endless procedural track.** Track sections spawn and recycle as you run.
- **Curved-world shader** that bends the world toward the horizon.
- **Indian railway obstacles:** WAP-4 and WAP-7 electric locos, diesel engines, open goods wagons (*maal gaadi*), coaches (*bogi*), and barriers to jump over or slide under.
- **Coins and power-ups:** a **magnet** that pulls in coins and **shoes** for a boost, each with an on-screen timer bar.
- **Character selection** with male and female characters and a main menu set in a station.
- **TPP / FPP camera toggle** during a run, plus camera shake on hits.
- **HUD** for distance, coins, score and high score, with pause / resume countdown and an end-game screen.
- **Save system** that keeps the selected character and progress.
- **Sound:** SFX for coins, power-up on/off, hits, swipes and UI clicks, with a master sound mix and a settings menu.

## 📸 Screenshots

<p align="center">
  <img src="media/screenshot-character-select.png" alt="Character selection" width="280">
  &nbsp;&nbsp;
  <img src="media/screenshot-run.png" alt="Running on the tracks" width="280">
</p>

## 📁 What's in this repo

```
media/            Gameplay video / GIF, screenshots, date proof
sample-assets/    A few UE4 .uasset files from the project
  WAP-4/          WAP-4 locomotive model and materials
  WAP-7/          WAP-7 locomotive model and materials
  Blueprints/
    Obstacles/    Train, barrier, coin, magnet and shoes obstacle / pickup Blueprints
    Tiles/        Station and starting track tiles
    MainMenu/     Character selection widget and menu pawn
  Props/          Coin, magnet, shoes, barrier, van, truck, station and tree models
  Materials/      Curved-world material
  Camera/         Death camera shake
  UI/             Power-up timer bars, fades, settings, pause, resume and end-game screens
```

> **Note:** This repo is a **showcase only**. The project source, Blueprints, levels and the rest of the assets are not included, so the game can't be built from here. To play it, install the APK from [Releases](../../releases/latest).

## 📲 Install the APK

1. Download `indian_runner5-Android-Shipping-arm64.apk` from [Releases](../../releases/latest).
2. On your Android phone, allow **Install unknown apps** for your browser or file manager.
3. Open the APK and install it. It needs a 64-bit (arm64) device.

## ⚖️ License

© 2020 – 2022 Raushan Kumar Yadav. **All rights reserved.**

The game, APK, 3D models, textures, Blueprints, UI and media in this repository are my own work. They're shared here for viewing and portfolio purposes only. You may not copy, modify, redistribute or reuse them, in whole or in part, without my written permission.

---

**Made by Raushan Kumar Yadav · 2020 – 2022**

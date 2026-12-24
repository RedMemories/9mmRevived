# 9mm Revived

[![Main menu](screenshots/main-menu.png)](screenshots/main-menu.png)

> 9mm is a game by Gameloft. This is a non-commercial fan project, not affiliated with Gameloft. The game was pulled from the stores years ago. This repo is my private archive, please don't share the release files.

**Download: [Releases](../../releases)**: Android (64-bit).

## What I did

I didn't remake the game and I didn't touch the gameplay. The story, the levels, the weapons and the enemies are exactly the ones from 2011 (version 1.0.1 of 9mm HD).

As with Iron Man 3 and Modern Combat, I recompiled the whole engine to 64-bit code ahead of time: all 23,336 of its functions, rebuilt for today's phones. The game now runs as a modern native 64-bit app.

Once it was running, I gave it the treatment it deserves on a modern phone:

- **60 fps.** The engine was locked at 30. The game speed is still right: the engine measures real time between frames, so nothing runs faster.
- **Full screen at the screen's native resolution**, edge to edge on today's tall displays, camera cutout included.
- **The highest graphics profile on every GPU.** The game only knew the phones of 2011, so every newer GPU risked the low-end profile. Now everyone gets the best one, with **32-bit color** (the game asked for 16-bit), 16x anisotropic filtering and **4x anti-aliasing** on Snapdragon.
- **Textures on every GPU.** Some of the game's textures are in PVRTC, a format only old PowerVR GPUs read: they're decoded on the fly, so they show up on Adreno, Mali and the others too. I also checked every shader against stricter graphics drivers.
- **Touch controls that work on tall screens**: swiping from the edges to look around no longer triggers Android's back gesture.
- **Settings**: long-press the game icon → **Settings**: graphics quality, anti-aliasing (automatic, on or off), and the frame rate limit (60, the screen's maximum up to 120, or 30).
- **An update notice**: when a new version is out, the main menu tells you, and a tap opens its page here. It's the only thing the app ever asks the internet, once a day, and only to GitHub.

[![Downtown](screenshots/downtown.png)](screenshots/downtown.png)

## Offline, no ads

The game is fully offline, with no ads and no tracking. Gameloft's online services don't exist anymore: the game never reaches them, and the buttons that sent you there (multiplayer, Gameloft LIVE, more games, Twitter) are gone from the menu. The game data is packed inside the APK, so there's nothing to download separately.

[![Playground](screenshots/playground.png)](screenshots/playground.png)

## Install

1. Download `9mmRevived.apk` from **Releases**
2. Install it
3. Open it. The first launch takes a few seconds to copy the game files, after that it starts right away

If Android says **"App not installed"** or **"package appears to be invalid"**, the download was cut short: the full APK is about **1.8 GB** (the update one about 70 MB). Delete it and download it again, ideally with another browser.

Requirements: 64-bit Android phone with **Android 10 or newer**, about **4 GB** of free space. I tested it on a phone with a Snapdragon 8 Gen 2. I haven't tried it on phones without a Snapdragon chip yet (MediaTek Dimensity, Exynos, Google Tensor): there anti-aliasing stays off by default, and I tested the game with fake Mali and PowerVR GPUs and on ANGLE, a stricter driver. If you play on one of them, let me know how it runs.

### Updates

When a new version comes out you don't need the big download again: install `9mmRevived-update.apk` over the game. Your saves are kept.

## Reporting problems

Go to the home screen, **long-press the game icon → Save report**. The file is saved in `Download/9mmRevived`. If the game crashes, a report is saved there automatically.

Please open an issue with the file and say which version you have: it's on the main menu, next to **REVIVED**.

## Screenshots

[![Mexico](screenshots/mexico.png)](screenshots/mexico.png)

## What's next

- a test on a real phone without Snapdragon
- controller support: the engine has the controls of the Xperia Play, and they already respond to buttons; I'll finish it when I can test it with a real controller

## Credits

Revived by **RedMemories**

Thanks to the [dynarmic](https://github.com/azahar-emu/dynarmic) project: its ARM decoder is the base of the recompiler.

Original game by Gameloft.

## 🎮 What should I revive next?

Request a game or vote for the next one on **[redmemories.it](https://www.redmemories.it)**: the most voted games are the first ones I look at.

## ☕ Support my work

If you enjoy my projects and would like to support my work, you can send a tip in **USDC on the Polygon network**. Every project I create is and will always remain free, but any support is greatly appreciated and helps me keep working on new projects and improvements.

```
0x0e1C11ccA29E9D2AAa9384eE0d5464f4d079E61D
```

⚠️ Send only **USDC on Polygon** to this address: other tokens or networks could be lost.

Thank you for your support! ❤️

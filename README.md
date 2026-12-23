# 9mm Revived

![Progress](https://img.shields.io/badge/progress-15%25-orange)

> 9mm is a game by Gameloft. This is a non-commercial fan project, not affiliated with Gameloft. The game was pulled from the stores years ago. This repo is my private archive, please don't share the release files.

## Status: work in progress (~15%)

There's no release yet. The game doesn't run on modern phones yet: the APK installs and opens, but it doesn't draw anything on screen.

```
[███░░░░░░░░░░░░░░░░░]  15%
```

**Done**
- the original game (version 1.0.1) and its data analyzed: archive and texture formats, and what the old downloader and license check did
- the whole engine recompiled ahead of time to 64-bit code: 23,336 of 23,336 functions
- an APK that installs and opens without the old Gameloft downloader

**Next**
- first frame on screen, then the menus and the first mission
- the recompiled 64-bit engine turned on by default
- textures on every GPU: most of the game's textures are in a format that today's phones can't read

## The plan

As with Iron Man 3, The Dark Knight Rises and Modern Combat, I won't remake the game or touch the gameplay. Once it runs, the plan is:

- full screen on today's tall displays, at the full resolution of the screen
- 4x anti-aliasing, and the highest graphics profile on modern GPUs
- 60 fps
- working on phones without a Snapdragon chip too (MediaTek Dimensity, Exynos, Google Tensor)
- fully offline, with no ads and no tracking, and the buttons for dead online services removed
- the game data packed inside the APK, so there's nothing to download separately

I'll update the percentage here as the work goes on.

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

<p align="center">
  <img src="77u.png" width="112" height="112" alt="77U app icon">
</p>

<h1 align="center">77U — Wii U Emulator for iPhone and iPad</h1>

<p align="center">An open-source Wii U emulator for iOS and iPadOS, based on Cemu, with native Metal graphics, optional JIT and frame generation.</p>

77U brings Wii U emulation to iPhone and iPad. It supports the Wii U TV and GamePad screens, customizable touch controls, external displays and compatible Bluetooth controllers. This GitHub repository is the official source for 77U downloads and source code. 77U is currently in beta.

<p align="center">
  <a href="https://github.com/77emul/77U-BETA/releases">Download IPA</a> ·
  <a href="INSTALL.md">Installation guide</a> ·
  <a href="COMPATIBILITY.md">Game compatibility</a> ·
  <a href="CHANGES.md">Changelog</a> ·
  <a href="BUILD.md">Build from source</a> ·
  <a href="#frequently-asked-questions">FAQ</a>
</p>

## Requirements

- iOS or iPadOS 26 or later
- A device with 8 GB of RAM is recommended. Compatibility and performance vary
  by game and device.

## Getting started

1. Download the IPA from the latest release and sign it with a sideloading
   tool. Enable Developer Mode if iOS asks for it.
2. Open **Add games** and pick an extracted Wii U game folder, or a WUA, WUD or
   WUX file dumped from your own console.
3. Select a game and tap **Play**. Games run with the interpreter by default.
   For JIT, open **Settings > JIT activation** and follow the pairing file and
   LocalDevVPN steps.

The app ships without games, firmware, console keys or model weights. See the [complete iPhone and iPad installation guide](INSTALL.md) for signing, JIT setup and troubleshooting.

## Features

- Metal renderer with per-game Cemu graphic packs, resolution presets, FPS++
  and optional frame generation
- Bluetooth controllers, editable touch controls and motion input
- TV and GamePad layouts and external display support
- Game library with covers, updates and DLC
- Save export and restore, and online play through Pretendo with files from
  your own console

## Frequently asked questions

### Is there a Wii U emulator for iPhone or iPad?

Yes. 77U is a Cemu-based Wii U emulator for both iPhone and iPad running iOS or iPadOS 26 or later. A device with at least 8 GB of RAM is recommended. Compatibility varies by game, device and settings.

### How do I download and install 77U on iOS?

Get the iPhone and iPad IPA from the [official GitHub releases](https://github.com/77emul/77U-BETA/releases). Follow the installation steps in the release notes and sign the IPA using a compatible sideloading tool. The current public beta is distributed through GitHub rather than the App Store.

### Is 77U the same as Cemu?

77U is an independent, modified version of the desktop Wii U emulator [Cemu](https://github.com/cemu-project/Cemu), adapted for iOS and iPadOS with a Metal rendering backend and a mobile interface. It is not an official Cemu release.

### What is the best Wii U emulator for iPhone or iPad?

The best choice depends on the device, available memory, the games you want to play and whether your installation supports JIT. 77U is designed for iOS and iPadOS 26 or later and offers a native Metal renderer, optional JIT and frame generation, as well as separate TV and GamePad layouts. If high refresh-rate display output matters to you, the [Beta 3 release notes](https://github.com/77emul/77U-BETA/releases/tag/v0.1.0-beta.3) describe Breath of the Wild running with frame generation on compatible hardware. In the reported tests, the display could reach 60 or 120 FPS depending on hardware and settings; the extra displayed frames are generated, not a guarantee of native game emulation at those rates. There has not been a controlled comparison with every other iOS Wii U emulator, so use the compatibility reports and try the games on your own device.

### Does 77U need JIT?

77U can run games without JIT (interpreter mode). JIT is optional and can improve performance in supported setups. Open **Settings > JIT activation** for the built-in setup instructions. Not every signing method supports all JIT features.

### Does 77U have frame generation?

Yes. Frame generation is optional; the displayed frame rate can be higher than the native game frame rate. Results depend on the device, game, settings and scene. See the [Beta 3 release notes](https://github.com/77emul/77U-BETA/releases/tag/v0.1.0-beta.3) for the developer's performance notes.

### Can I use a real controller or an external display?

77U supports compatible Bluetooth controllers, editable on-screen controls, motion input and separate TV/GamePad layouts on supported displays.

### Does 77U include Wii U games?

No. Games, firmware, console keys and save data are not included. Use game files dumped from your own Wii U.

## Game compatibility

77U is an experimental beta; individual gameplay demonstrations are not a guarantee of full playability. The [release notes](https://github.com/77emul/77U-BETA/releases/tag/v0.1.0-beta.3) document improvements and known fixes for games including The Legend of Zelda: Breath of the Wild and Paper Mario: Color Splash.

Community gameplay reports (not independently tested by the project):

| Game | Reported device | Community report |
| --- | --- | --- |
| The Legend of Zelda: The Wind Waker HD | iPhone 13 | [Gameplay report](https://www.reddit.com/r/EmulationOniOS/comments/1xfwzxi/the_legend_of_zelda_the_wind_waker_on_77u_emulator/) |
| Mario Kart 8 | iPad Pro M4 | [Gameplay report](https://www.reddit.com/r/EmulationOniOS/comments/1xlvysx/mario_kart_8_on_ipad_pro_m4_using_77u_emulator/) |

See the [full compatibility and performance testing guide](COMPATIBILITY.md) for source notes and the benchmark method. You can [submit a structured game report](https://github.com/77emul/77U-BETA/issues/new?template=game-compatibility.md) with your device, OS version, 77U build, game version, rendering settings and JIT mode.

## Reporting bugs

[Open an issue](https://github.com/77emul/77U-BETA/issues/new) with your device
model, OS version, game and game version, JIT mode, and steps to reproduce.
Keep pairing files, console keys and account details out of public logs.

## License

77U is a modified version of [Cemu](https://github.com/cemu-project/Cemu).

- Source code is licensed under the Mozilla Public License 2.0
  ([LICENSE.txt](LICENSE.txt)) unless a file states otherwise.
- The JIT scripts in `dependencies/StikJIT/Resources` come from
  [StikDebug](https://github.com/StikDebug/StikDebug) and are licensed under the
  GNU AGPL 3.0 ([LICENSE-AGPL-3.0.txt](LICENSE-AGPL-3.0.txt)).
- Binary releases include those scripts and are distributed as a combined work
  under the AGPL 3.0. Each release links its complete source.
- Third-party components keep their own licenses. See
  `platform/ipados/Resources/Licenses`.

77U is an independent project and is not affiliated with or endorsed by
Nintendo or the Cemu project. Wii U is a trademark of Nintendo.

## Credits

[Cemu](https://github.com/cemu-project/Cemu),
[StikDebug and StikJIT](https://github.com/StikDebug),
[idevice](https://github.com/jkcoxson/idevice) and
[Pretendo](https://pretendo.network).

[Discord](https://discord.gg/ZaqGfVYPB) · [TikTok](https://www.tiktok.com/@77emul)

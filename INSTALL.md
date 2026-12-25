# How to install 77U, a Wii U emulator for iPhone and iPad

77U is an open-source Wii U emulator built on Cemu for iOS and iPadOS. The public beta is distributed as an IPA on GitHub, not through the App Store.

[Download the latest beta](https://github.com/77emul/77U-BETA/releases) · [Game compatibility](COMPATIBILITY.md)

## Before you install

- Requires iOS or iPadOS 26 or later. A device with 8 GB of RAM or more is recommended.
- You will need a compatible IPA signing/sideloading method. Available signing features vary by method and device. Enable Developer Mode only if the installation method or iOS requires it.
- 77U does not include Wii U games, system firmware, keys or saves. You must provide backups from your own console.

## 1. Download and install the IPA

Open the [official releases page](https://github.com/77emul/77U-BETA/releases). Select the newest compatible beta and download the iPhone/iPad IPA asset. If the release provides a SHA-256 checksum, compare it with your download to verify the file.

Sign and install the IPA with your chosen compatible sideloading tool. Follow that tool's own instructions for signing and any required device setup. The signing method affects which helper extensions and JIT options are available.

## 2. Add your Wii U games

Open 77U and tap **Add games**. Select a Wii U game folder extracted from your own console, or your own WUA, WUD or WUX game file. Select the imported game in your library and tap **Play**.

## 3. Choose JIT or interpreter mode

77U can run without JIT in interpreter mode. This is the default option, but performance varies by device and game.

For JIT, open **Settings > JIT activation**. Follow the in-app pairing-file and LocalDevVPN setup steps. JIT availability depends on your device and signing method. Do not share your pairing file or account details.

## 4. Set up graphics and controls

Use per-game graphics packs, resolution presets and optional frame generation according to what your device can sustain. Compatible Bluetooth controllers and customizable touch controls are supported. TV and GamePad layouts let you manage the two Wii U displays.

Frame generation increases displayed frames, which are separate from the native emulated frame rate. Test with and without it to understand the difference on your hardware.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| IPA does not install | Check iOS/iPadOS requirements, the downloaded file and your signing tool's installation instructions. |
| Game fails to import | Check that it is your own supported Wii U game file or extracted folder. |
| Game runs slowly or closes | Check whether JIT is active, lower graphics demands for a test, and compare with another game or resolution. Lower-memory devices may struggle; no setting guarantees compatibility. |
| JIT reports `BadBuildManifest` | Beta 3 includes a recovery attempt for this error by retrieving the developer image and retrying once. Follow the in-app setup; if the issue persists, report the exact error. |
| Optional cover enhancement model is missing | Beta 3 no longer includes the model in the IPA. On supported devices, the optional download is available from Setup or **Settings > Graphics > Cover enhancement**. |

See the [Beta 3 release notes](https://github.com/77emul/77U-BETA/releases/tag/v0.1.0-beta.3) and [changelog](CHANGES.md) for version-specific details. For a problem with a particular game, provide your device model, OS version, 77U version, game version, settings, JIT mode and reproduction steps in a [GitHub issue](https://github.com/77emul/77U-BETA/issues/new).

[Project README and license details](README.md)

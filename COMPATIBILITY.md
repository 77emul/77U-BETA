# 77U Wii U game compatibility on iPhone and iPad

77U is an open-source Cemu-based Wii U emulator for iOS and iPadOS 26 or later. These notes describe particular builds, games and devices, not a guarantee of playability for every game or device. A device with at least 8 GB of RAM is recommended.

[Download 77U](https://github.com/77emul/77U-BETA/releases) · [Installation guide](INSTALL.md) · [Project README](README.md)

## Developer release notes

| Game | Build | What the release notes establish |
| --- | --- | --- |
| The Legend of Zelda: Breath of the Wild | 0.1.0 Beta 3 (1056) | Frame generation and stability improvements; a water rendering issue was fixed. The release describes display rates up to 120 FPS on suitable high-end hardware and 60 FPS on some mid-range hardware, including generated frames. |
| Paper Mario: Color Splash | 0.1.0 Beta 3 (1056) | A game crash was fixed. Full-game compatibility was not established by that fix alone. |

Source: [77U Beta 3 release notes](https://github.com/77emul/77U-BETA/releases/tag/v0.1.0-beta.3).

## Community gameplay reports

The following are public user demonstrations, not tests independently reproduced by the project. A missing value means it was not stated in the linked report.

| Game | Reported device | JIT | Verified FPS | Source |
| --- | --- | --- | --- | --- |
| The Legend of Zelda: The Wind Waker HD | iPhone 13 | Not explicitly confirmed; StikDebug mentioned | Not reported | [Gameplay report](https://www.reddit.com/r/EmulationOniOS/comments/1xfwzxi/the_legend_of_zelda_the_wind_waker_on_77u_emulator/) |
| Mario Kart 8 | iPad Pro M4 | Poster reports it also works without JIT | Not reported | [Gameplay report](https://www.reddit.com/r/EmulationOniOS/comments/1xlvysx/mario_kart_8_on_ipad_pro_m4_using_77u_emulator/) |

Build and exact iOS/iPadOS versions are unknown for these reports. A single clip only establishes that someone reported running a particular scene. It does not establish stability over an entire game.

## How to measure performance

For a repeatable Wii U emulation test, use the same device, game build, save point, resolution, enhancements and session duration. Record the emulated game frame rate separately from the display rate when frame generation is enabled. Record both cold startup and a warmed-up repeat if measuring load times. Note any graphics errors, audio problems, crashes or memory limitations.

Suggested fields for a new report:

| Field | What to provide |
| --- | --- |
| Device | Exact iPhone/iPad model, chip and RAM if known |
| Software | iOS/iPadOS version, 77U version/build, game version |
| Settings | JIT, frame generation, resolution and graphics packs |
| Native performance | Emulated FPS, test duration and scene |
| Display performance | Output FPS with frame generation, if separately measured |
| Stability | Crashes, artifacts, loading times, temperature or throttling |
| Evidence | Optional screenshot or gameplay clip, with private data removed |

If a field is not measured, leave it unknown rather than estimate it. Reports covering a game that fails to launch are welcome too.

[Submit a game compatibility report](https://github.com/77emul/77U-BETA/issues/new?template=game-compatibility.md) or share testing results in the [77U Discord](https://discord.gg/ZaqGfVYPB). Never upload console keys, pairing files, game data, account credentials or private logs.

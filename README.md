# GsyncStatusTrayToggle

**Turn NVIDIA G-SYNC on or off from the Windows notification area, with one click or from the command line, on Windows 10 and 11.**

GsyncStatusTrayToggle is a free, open-source app that shows the G-SYNC state in its icon. One click turns G-SYNC on or off, the same way the NVIDIA Control Panel does, and its menu allows or disallows G-SYNC on each display.

<img src="images/menu.png" width="200" align="top" alt="Tray menu: Fullscreen, Fullscreen + Windowed, Allow G-SYNC with the Q90A display checked, Start with Windows, then Exit"> <img src="images/tray-icons.png" width="160" align="top" alt="Tray icon on a dark and a light taskbar: G-SYNC Off, Fullscreen, and Fullscreen + Windowed">

## What it does

- Shows the G-SYNC state in the notification area: Off, Fullscreen, or Fullscreen + Windowed, with icons for dark and light taskbars.
- Turns G-SYNC on or off with one click, in the same order as the NVIDIA Control Panel. The screen blinks once.
- Switches between Fullscreen and Fullscreen + Windowed from its menu.
- Allows or disallows G-SYNC on each display model: the "Enable settings for the selected display model" option of the NVIDIA Control Panel, handy when a clean driver install turns it off.
- Warns in its tooltip when G-SYNC is on but not allowed on a display.
- Follows changes made in the NVIDIA Control Panel, the NVIDIA app or NVIDIA Profile Inspector.
- Runs from the command line, for scripts and apps such as [AutoTrigger](https://github.com/Fr0stX76/AutoTrigger).

## Get started

1. Download the zip from the [Releases page](https://github.com/Fr0stX76/GsyncStatusTrayToggle/releases), extract it and run `GsyncStatusTrayToggle.exe`. Nothing to install. The app isn't signed, so if SmartScreen warns, choose **More info**, then **Run anyway**.
2. Left-click the icon to turn G-SYNC on or off.
3. Right-click it to choose **Fullscreen** or **Fullscreen + Windowed**, allow G-SYNC on a display, or turn on **Start with Windows**.

## Good to know

- **G-SYNC must be on to allow or disallow a display.** NVIDIA refuses the change while it is off, so the display lines are grayed out.
- **Allow G-SYNC** lists the displays that offer VRR, one line per model. A display whose VRR is off in its own menu appears once VRR is turned on there, and keeps the choice made for it.
- Some TVs keep showing VRR after G-SYNC is disallowed, as with the NVIDIA Control Panel. Games still run at a fixed refresh rate.
- Turning G-SYNC on or off, or changing the choice for a display, can make the screen go black for about a second.

## FAQ

**G-SYNC stopped working after a clean driver install.** The driver can turn G-SYNC off for G-SYNC Compatible displays. Right-click the icon and check your display under **Allow G-SYNC**.

**My TV stays in Game Mode.** ALLM was made for consoles. On a PC, the NVIDIA driver keeps it on by default, so the TV never leaves Game Mode. To fix it:

1. Set the content type to "Full-screen videos" for the TV: in the NVIDIA app, System > Displays, select the TV at the top, then Content Type; in the NVIDIA Control Panel, "Content type reported to the display". The default is Auto-select.
2. On the TV, let ALLM switch Game Mode: Auto on Samsung, ALLM on in Game Optimizer on LG.
3. Turn G-SYNC on only while playing, as in the next question.

The TV then switches to Game Mode for games and back to its normal picture for everything else. Source: [Doom9](https://forum.doom9.org/showthread.php?t=183175).

**Can G-SYNC be on only while I play?** Yes. Run `GsyncStatusTrayToggle.exe /fs` when a game starts and `/off` when it closes, for example from [AutoTrigger](https://github.com/Fr0stX76/AutoTrigger).

**Does it need administrator rights?** No.

**Does it need the NVIDIA Control Panel or the NVIDIA app?** No. It talks to the NVIDIA driver directly, through NVAPI.

**Does it change my game profiles?** No. It changes only the five G-SYNC settings of the NVIDIA global profile, and the hidden profile that keeps the choice for each display model.

**Why does `/list` print after the prompt?** The app has no console window, so a command prompt doesn't wait for it. Add `| more`: `GsyncStatusTrayToggle.exe /list | more`.

## Command line

| Command | Result |
| --- | --- |
| `GsyncStatusTrayToggle.exe /off` | G-SYNC off |
| `GsyncStatusTrayToggle.exe /fs` | G-SYNC on, fullscreen only |
| `GsyncStatusTrayToggle.exe /fsw` | G-SYNC on, fullscreen and windowed |
| `GsyncStatusTrayToggle.exe /allow NAME` | Allow G-SYNC on a display model |
| `GsyncStatusTrayToggle.exe /disallow NAME` | Disallow G-SYNC on a display model |
| `GsyncStatusTrayToggle.exe /list \| more` | List the NVIDIA displays and their choice |

`NAME` is the display name shown by Windows, such as `Q90A`, or its model code from `/list`. Put a name with spaces in quotes.

The full guide, with the exit codes, how the app works under the hood and how to build it: [docs/ADVANCED.md](docs/ADVANCED.md).

## Lightweight and private

- No administrator rights.
- No network access.
- Portable: one EXE, nothing to install. The selected mode is stored in `HKCU\Software\GsyncStatusTrayToggle`.
- Open source, under the MIT license. The build is reproducible: the same source and compiler give the same SHA-256.

## Requirements

- Windows 10 version 1607 or later, or Windows 11, 64-bit.
- An NVIDIA graphics card with a G-SYNC or G-SYNC Compatible display.

## Report a problem or uninstall

To report a problem, open an issue with your NVIDIA driver version, the output of `GsyncStatusTrayToggle.exe /list | more`, and the exit code if a command failed.

To uninstall, uncheck **Start with Windows**, choose **Exit**, then delete the GsyncStatusTrayToggle folder and, if you want, `HKCU\Software\GsyncStatusTrayToggle`. The choices made under **Allow G-SYNC** stay in the NVIDIA settings, as if made in the NVIDIA Control Panel.

## License

MIT, see [LICENSE](LICENSE). NVAPI is distributed under NVIDIA's MIT license, see [NOTICE.txt](NOTICE.txt). The icon letters are based on the [Oxanium](https://github.com/sevmeyer/oxanium) font (SIL Open Font License 1.1).

NVIDIA and G-SYNC are trademarks or registered trademarks of NVIDIA Corporation. GsyncStatusTrayToggle is not affiliated with NVIDIA.

## AI disclosure

This app was built with the help of AI (Claude, by Anthropic) under the direction of the author.

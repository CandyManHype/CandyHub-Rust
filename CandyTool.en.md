[Deutsch](CandyTool.md)　/　[Home](README.en.md) · [CandyHub](CandyHub.en.md) · **CandyTool** · [CandyTweak](CandyTweak.en.md)

# CandyTool 2.1.1

**Windows x64 · Free via CandyHub · Screenshots use sample data**

## Start with the graphs

CandyTool opens on **Overview**. The system check and shortcuts are on the left, live graphs in the centre and active profiles on the right. Scroll sideways along the bottom bar to reach every section. **Report a bug** and **Give feedback** are at the bottom right of every page.

![Overview with graphs and bottom navigation](images/CandyTool/home.en.png)

The demo runs without administrator rights, so the system check shows one issue in this screenshot.

## What happens between frames?

High frame rate but uneven motion? Two frames can take very different amounts of time to render. Add **frame time, FPS and 1% low** to your overlay and watch the graph when the next hitch hits. Keep an eye on GPU temperature and memory use alongside it.

![Per-game frame cap with a live graph](images/CandyTool/limiter_game.en.png)

**Try it.** Drive the same route twice, once with a frame cap and once without. Start a benchmark with a hotkey. Compare the runs to see whether frame times became more consistent. Session reports and history let you revisit earlier results. Copy a result card as an image, save a PNG or share it by email or via Discord.

## Monitoring

![Sensor status with current, minimum, maximum and average readings](images/CandyTool/monitor.en.png)

Keep an eye on temperatures, clocks and frame rates in a separate window. Out of the box, Sensor status lists every group in a table in Windows, and games show the Mirror view. Pick another template or arrange your own tiles, labels and graphs. Save a layout for Windows and another for games. CandyTool can switch between them automatically. While the window is open, bring it to the front from its icon in the system tray next to the clock.

## Your overlay, from a slim bar to a grid of tiles

Open **Overlay** and narrow down the list on the left using search or the component filters. The preview stays visible even when the in-game overlay is off. Here’s the new **Workbench** design.

![Workbench with CPU, GPU, RAM and FPS](images/CandyTool/workbench.en.png)

Pick CPU, GPU, memory, frame rate and DLSS readings. Reorder them, customise labels, warning thresholds and presentation, and save different sensor sets. A single line might suit a race, while a test run calls for hotspot temperature, power draw and VRAM too.

![Sensor selection, preview and overlay order](images/CandyTool/sensors.en.png)

Pick a design, adjust colours, scale, opacity and position, then save your version. Toggle the overlay in game with a hotkey.

![Designs, custom colours and positioning](images/CandyTool/design.en.png)

## A profile for each game

Want a fixed cap for racing and HDR for your next adventure? Pick a game in the library and choose which defaults to keep. CandyTool can switch profiles automatically when the game starts.

![Game profile with sensors, fans, HDR and frame rate](images/CandyTool/games_profile.en.png)

- **Frame rate and display.** Set a global or per-game cap, match your refresh rate or leave it uncapped. Supported systems offer NVIDIA driver limits, RTSS and options for G-SYNC, V-Sync and low framerate compensation (LFC).
- **All games at a glance.** Pick the FPS limit, HDR, model and DLSS version of every game right in one table.
- **Games without a launcher.** CandyTool finds them on its own if they are in a “Games” or “Spiele” folder at the top level of a hard drive or SSD, such as `D:\Games`. If a game is stored elsewhere, add its folder to **Own folders** under **DLSS & Upscalers**. It then shows up in the FPS limiter too.
- **HDR.** Switch HDR on for selected games or toggle it manually. Pick the display and decide what happens when the game exits.
- **DLSS, FSR and XeSS.** Inspect game folders and versions, swap supported upscaler files and restore originals. NVIDIA driver options cover Super Resolution, Ray Reconstruction and Frame Generation. Use **Set up profile** to choose NVIDIA settings without changing game files. File swaps for anti-cheat games are off by default. Enabling them applies to all protected games, with confirmation for each swap. Check the game’s rules.

![Installed upscalers and NVIDIA overrides for one game](images/CandyTool/upscaler_game.en.png)

## Clocks, cooling and lighting

**GPU tuning.** Inspect card details and available controls. Depending on your GPU, adjust clocks, memory, power limit and card fans. Supported cards offer voltage/frequency curve editing, undervolting and automatic tuning. Live values show the last minute as a graph. Changes only take effect after **Apply**. Check stability afterwards. The example values are for illustration only.

![Voltage/frequency curve with a selected point](images/CandyTool/tuning_vf.en.png)

**Fans and pump.** Calibrate detected outputs, choose fixed settings or temperature curves, and save profiles. Hand individual outputs back to the BIOS or driver whenever you like.

![Fan profile with outputs, controls and speeds](images/CandyTool/fans.en.png)

**RGB.** Select detected devices and headers individually or apply one effect across them. Combine colours, brightness and animations, or let temperature drive the colour.

![Lighting zones and effects](images/CandyTool/rgb.en.png)

## What does your PC need?

The **System check** on the left of Overview highlights missing components and permissions. GPU readings, CPU load, RAM and FPS work without PawnIO. CPU temperature, CPU power, motherboard readings, board fan and pump control require the PawnIO driver. Hardware, drivers, game and display determine which options are available.

Settings include driver help, startup options, hotkeys, data export, import and reset. Dedicated fan and RGB diagnostics help troubleshoot detection.

---

After installation, open **My apps** in CandyHub.

[**Download CandyHub for Windows →**](https://github.com/CandyManHype/CandyHub-Rust/releases/latest/download/CandyHub-Setup.exe)　·　[Release notes](https://github.com/CandyManHype/CandyHub-Rust/releases/latest)

[Home](README.en.md) · [CandyHub](CandyHub.en.md) · **CandyTool** · [CandyTweak](CandyTweak.en.md)

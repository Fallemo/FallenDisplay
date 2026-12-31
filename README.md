# FallenDisplay

**A small, good-looking Windows app for PC case sensor screens:** the 9.16" USB case screen (1920×462) sold as *Jungle Leopard Display* and under other brands, and 7" USB / DisplayLink screens (800×480) that Windows sees as a monitor. It replaces the bulky original software with clean themes that show CPU and GPU temperatures, load, power, RAM, network and a clock — and anyone can make their own themes in plain HTML/CSS.

![FallenDisplay](screenshots/app.png)

- **Setup wizard for any mounting** — horizontal or vertical: on the first connection a test image appears on the screen and the app asks *"Does it look right?"*. Pick 0° / 90° / 180° / 270° until it does.
- **32 built-in themes** grouped by category (**Gaming**, **Casual**, **Holidays**, **Custom**) plus one-click **+ Import theme** (`.zip` or `theme.html`): **Line Zero** (ray-traced subway control post that reacts to your sensors), **Diablo IV**, **GTA VI: Vice City**, **Guild Wars 2: Tyria**, **GW2 Live Companion**, **Lineage 2**, **Lineage 2: Aden**, **Performance**, **Performance 2**, 8 Christmas & New Year themes, Weather (the sky outside, animated), Now playing, Aquarium, Matrix, Space, Cyberpunk, Flip clock, Racing, Heat map, Neon, Minimal, Graphs, Aurora, Synthwave, Terminal and Dashboard. Switch live from the window or the tray.
- **Now playing:** cover art, title, artist and progress from Spotify, YouTube in a browser or any player that shows up in the Windows volume flyout.
- **Turns itself off** when the monitor turns off or the PC sleeps (optionally on Win+L too), and back on after.
- **Your frame rate:** Auto (what each theme needs) or a fixed 10 / 15 / 20 / 30 frames per second.
- **Themes per app:** pick a theme for a game or program; the screen switches to it while that program runs.
- **Game FPS** with 1% low and frame time: measured by FallenDisplay itself (DirectX 9-12 games, the same events PresentMon uses) or read from RivaTuner when it runs. Shown in the Performance theme.
- **Real sensors** through LibreHardwareMonitor: CPU / GPU temperature, load, clock, power, fan, VRAM, RAM, network, motherboard fans and temperature, SSD temperatures.
- **Your own themes in HTML/CSS:** a theme is a folder with a `theme.html` of 1920×462. Add `data-fd="cpu.temp"` to any element and it shows the value; bars and rings get a CSS variable. Animations, SVG, images, fonts and video all work. A guide is included.
- **Brightness** slider, start with Windows (in the tray), optional administrator mode for the CPU temperature (one Windows prompt, then it starts by itself).
- **Updates itself** from this page: it checks every few hours and installs with one click (SHA-256 verified).
- Romanian and English UI. No installer, no account, no telemetry. About 3% CPU and 1-2% GPU on a 16-core PC with an RTX 4090.

## 7" USB / DisplayLink screens

Some sensor screens are really a small USB monitor (DisplayLink and similar): Windows shows them as a second or third display, e.g. a 7" HSD070IDW1 panel at 800×480. FallenDisplay recognizes them (small, not the main monitor), asks once whether to use them, and fills that screen with a theme in its own window — no capture or USB protocol needed. Pick or change it in **Settings → Screens**. If you have both kinds of screens, each shows its own theme.

Every theme also comes in an 800×480 version — 25 in total, including **Performance** (GPU load, VRAM and power, CPU load and power, RAM, big and readable) made for these screens.

![7" screen tab](screenshots/app-panel.png)

## Themes

| | |
|---|---|
| ![Line Zero](screenshots/theme-linia-zero.png) | ![Line Zero, in games](screenshots/theme-linia-zero-tunnel.png) |
| ![Diablo IV](screenshots/theme-diablo4.png) | ![GTA VI: Vice City](screenshots/theme-gta6.png) |
| ![Performance](screenshots/theme-performanta.png) | ![Performance 2](screenshots/theme-performanta2.png) |
| ![Fireplace](screenshots/theme-semineu.png) | ![Baubles](screenshots/theme-globuri.png) |
| ![Santa's sleigh](screenshots/theme-sanie.png) | ![Frosted window](screenshots/theme-fereastra.png) |
| ![Christmas tree](screenshots/theme-brad.png) | ![Presents](screenshots/theme-cadouri.png) |
| ![Gingerbread](screenshots/theme-turta.png) | ![New Year](screenshots/theme-revelion.png) |
| ![Weather, snow](screenshots/theme-meteo-snow.png) | ![Weather, rain](screenshots/theme-meteo-rain.png) |
| ![Neon](screenshots/theme-neon.png) | ![Synthwave](screenshots/theme-synthwave.png) |
| ![Dashboard](screenshots/theme-bord.png) | ![Terminal](screenshots/theme-terminal.png) |
| ![Graphs](screenshots/theme-grafice.png) | ![Aurora](screenshots/theme-aurora.png) |
| ![Now playing](screenshots/theme-muzica.png) | ![Heat map](screenshots/theme-harta.png) |
| ![Aquarium](screenshots/theme-acvariu.png) | ![Cyberpunk](screenshots/theme-cyberpunk.png) |
| ![Space](screenshots/theme-spatiu.png) | ![Matrix](screenshots/theme-matrix.png) |
| ![Flip clock](screenshots/theme-flip.png) | ![Racing](screenshots/theme-curse.png) |
| ![Minimal](screenshots/theme-minimal.png) | |

**Weather** shows the real sky where you are: sun, clouds, rain, drizzle, snow, fog and thunderstorms with lightning, by day and by night, plus the next 8 hours. Forecast from [Open-Meteo](https://open-meteo.com) (free, no account), every 10 minutes; pick your city in **Settings → Weather** or leave it automatic (approximate location from your connection via ipwho.is). Nothing is requested online for the weather while another theme is active.

## Supported screens

| Status | Screen |
|---|---|
| **Verified** | Jungle Leopard 9.16" secondary LCD, 1920×462, USB (internal 9-pin header or Type-C), controller VID `33C3` PID `7788`, firmware 2.2 (model D215-FL7707N-9.16inch-hor) |
| **Supported, tested in simulation** | 7" USB monitors (DisplayLink and similar) that Windows shows as an extra display, e.g. HSD070IDW1 800×480 — any small non-primary monitor can be chosen |
| Should work, untested | Other 9.16" screens that show up as a USB serial device with VID `33C3` and PID `7788` / `7792` (the same controller is sold under several brands), including newer firmware versions |

Other sizes (5", 6.67", 10.26") and HID-based screens are not supported yet. If you have one, open an issue with the log (**Settings → Log**).

## Download and start

1. Download `FallenDisplay-vX.Y.Z.zip` from [Releases](https://github.com/Fallemo/FallenDisplay/releases) and unzip it into a folder of your own (e.g. `C:\Users\<you>\Apps\FallenDisplay`).
2. **Close the original software** (Jungle Leopard Display) — only one program can talk to the screen.
3. Run `FallenDisplay.exe`. A test image appears on the case screen; confirm the rotation.

Requirements: Windows 10 / 11 64-bit with the Microsoft Edge WebView2 Runtime (already part of Windows 11). The exe includes .NET, nothing else to install.

**CPU temperature:** Windows only gives it to programs running as administrator, through the free signed [PawnIO](https://pawnio.eu) driver. Turn on **Settings → Run as administrator**; if PawnIO is missing, FallenDisplay offers to install it from the official source (winget, or the author's GitHub release with the digital signature checked). Everything else works without it.

## Make your own theme

Open **themes folder** in the app (`%APPDATA%\FallenDisplay\themes`), copy a theme folder, rename it and edit `theme.html`:

```html
<script src="../fd.js"></script>
<div class="big"><span data-fd="cpu.temp"></span>°</div>
<div class="bar" data-fd-bar="gpu.load"><i></i></div>   <!-- gets --p from 0 to 1 -->
<span data-fd="time"></span>
<style> .bar i { display:block; height:8px; width: calc(var(--p) * 100%); background:#4af; } </style>
```

Open `theme.html` directly in a browser to see it with moving test values, then click **Reload themes** in the app. The full list of values and the JavaScript helpers (`FD.on`, `FD.history`, `FD.spark`) are in `HOW-TO-MAKE-A-THEME.txt` next to the themes.

## How it works

The screen is a USB serial device that only shows JPEG images; the original app renders its themes in a hidden browser and streams them. FallenDisplay does the same with a hidden WebView2: it renders the theme, captures it, rotates and compresses it, and sends it about 20 times per second. The screen's firmware and storage are never touched — no firmware update, no uploads.

## Version history

- **0.6.2** — new theme for 9.16" and 7" screens: **Line Zero**, a control post in an abandoned subway with ray-traced lighting mixed live from your sensors (gauges, tube clock, a passing train, a red beacon when it overheats); in games it switches to the tunnel, with your FPS.
- **0.6.1** — fix: CPU clock frequency (`cpu.clock` / `cpu.clock.avg`) is now read properly on Intel processors (`P-Core #` / `E-Core #` on 12th–14th Gen & Core Ultra hybrid CPUs, and `CPU Core #` on classic Intel CPUs), instead of showing `-- GHz`.
- **0.6.0** — **Theme categories & one-click theme import** (**All**, **Gaming**, **Casual**, **Holidays**, **Custom** + **+ Import theme** for `.zip` or `theme.html`); **6 new Gaming themes** (**Diablo IV**, **GTA VI: Vice City**, **Guild Wars 2: Tyria**, **GW2 Live Companion**, **Lineage 2**, **Lineage 2: Aden**); **Heat map** now displays all connected SSDs / HDDs individually.
- **0.5.9** — fixes: frame rate and language changes reach the 7" screen too; a language change in Settings is no longer lost when toggling administrator mode; weather switches units right away; more robust FPS measuring start/stop; PawnIO installer locked between signature check and install.
- **0.5.8** — fix: hardware-accelerated desktop apps (Telegram, WhatsApp, Discord, Slack, Teams, browsers, video players, game launchers like Steam/Epic/Battle.net, and Windows apps) are no longer treated as games by the FPS counter or automatic game detection.
- **0.5.7** — **Auto-switch theme in games** (**Settings → Themes per app**): automatically detects fullscreen and borderless games (Steam, Epic, Xbox, GOG, Riot, EA, Ubisoft, Battle.net, or 3D GPU apps), switches all screens to your chosen gaming theme (default: **Performance 2**), ignores browsers and video players, stays steady on Alt+Tab, and switches back when the game exits. Manual rules take priority.
- **0.5.6** — **Settings → Themes per app:** the app picker dropdown now refreshes live every time it opens, detects user apps even when minimized to tray or rendered via helper processes (e.g. `steam.exe`) while filtering out Windows services/helpers, and adds a `…` browse button to pick any `.exe` file directly.
- **0.5.5** — new theme **Performance 2** (wide 1920×462, 7" 800×480, and vertical 462×1920): same clean layout as Performance, with 1.5–2 minute history graphs instead of static bars, min–max range on each card, and dynamic load/temperature/FPS coloring (suggested by myx); fixed the **Flip clock** theme where the top half of flipped digits stayed stuck on the previous digit.
- **0.5.4** — further pipeline optimizations: reused capture/encode/serial buffers (no per-frame allocations), single-pass rotation + brightness (<1 ms), identical frames skipped even while the preview window is open, no background theme disk scans when no app rules are configured, lighter theme clock updates, and a minor GDI leak fix in the rotation test pattern.
- **0.5.3** — fix: the monitor can sleep / show the screensaver again while FallenDisplay runs (the WebView2 capture held a "Capturing" display request); capture is now ~4x faster; measured optimization of the whole pipeline: about half the CPU (theme animations no longer redrawn at the monitor's refresh rate, Nvidia read through NVML, identical frames skipped), and the frame rate you set is the one you get.
- **0.5.2** — themes per app switch both screens, each to its own version of the theme; the 9.16" screen can be mounted vertically (vertical test image and themes: Minimal, Performance).
- **0.5.1** — game FPS (own ETW measurement or RivaTuner), Performance theme for the 9.16" screen and FPS in both versions, 7" tab fix.
- **0.5.0** — 7" USB / DisplayLink screens (shown by Windows as a monitor): detection, a full-screen theme window, 25 themes for 800×480; both kinds of screens can run at the same time.
- **0.4.1** — 8 Christmas and New Year themes: Baubles, Fireplace, Santa's sleigh, Frosted window, Christmas tree, Presents, Gingerbread, New Year countdown with fireworks.
- **0.4.0** — 8 new themes (Now playing, Aquarium, Matrix, Space, Cyberpunk, Flip clock, Racing, Heat map), auto-off with the monitor / sleep (optionally lock), frame rate in Settings, GPU fans in the heat map, themes per app, motherboard fans + SSD temperatures, Terminal shows your own user@computer and uptime.
- **0.3.0** — Weather theme (animated real sky + 8-hour forecast), Synthwave, Terminal and Dashboard themes; theme animations limited to the frames actually sent and a per-theme frame rate, so much lower GPU and CPU use.
- **0.2.1** — PawnIO installs automatically (official source, signature verified) when the CPU temperature needs it.
- **0.2.0** — first public version: rotation wizard, 4 themes, sensors, custom HTML themes, brightness, administrator mode for the CPU temperature, start with Windows, in-app updates.

## License

Free for personal, non-commercial use; see [LICENSE](LICENSE). The theme files are yours to copy, change and share. FallenDisplay is not affiliated with Jungle Leopard or any display manufacturer.

*Keywords: Jungle Leopard Display alternative, 9.16 inch secondary screen, 1920x462 PC case LCD, temperature display software, AIDA64 sensor panel alternative, USB 33C3:7788.*

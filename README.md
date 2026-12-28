<p>
  <img src="assets/icon.svg" width="64" height="64" alt="game-clip icon">
  &nbsp;
  <img src="assets/icon-editor.svg" width="64" height="64" alt="game-clip Editor icon">
</p>

# game-clip

**game-clip** is a lightweight, 100% local Windows game clipper and clip editor built for NVIDIA GPUs. Keep your recent gameplay ready to save with a single hotkey, record longer sessions, and trim, crop, mix audio, and export clips right inside the app — with no accounts, no cloud uploads, and no background bloat.

> **Private test build:** Recording, trimming, cropping, and exporting require an invite license key from the developer. Without a key, you can still open the clip editor in view-only mode to watch your local clips.

## Features

- **Instant replay (`Alt+F8`):** Always ready to save your last few minutes of gameplay (2 minutes by default, adjustable from 30 seconds to 5 minutes) while keeping memory usage low.
- **Manual recording (`Alt+F7`):** Start and stop longer recordings without interrupting your instant replay buffer.
- **Built-in clip editor:** Browse your clips folder, scrub smoothly on the GPU, trim with a filmstrip timeline, crop (freeform or aspect-ratio presets), rotate to any angle, undo/redo edits, view full screen, and export straight to a new MP4.
- **Multi-track audio:** Every clip saves a ready-to-watch **Main mix** plus separate **Desktop** and **Microphone** tracks — with opt-in separate tracks per app (like your game, Discord, or music) and support for extra audio devices or external mixers. Preview and adjust each track's volume in the editor before exporting.
- **Automatic game folders:** Sorts saved clips into folders by game (for example, `Videos\game-clip\VALORANT\`) automatically and locally, without scanning your game libraries.
- **HDR & modern format support:** Optional 10-bit HDR10 recording when Windows HDR is enabled, plus playback and export support for MP4, M4V, MOV, MKV, and WebM (including keeping HDR or converting HDR clips to SDR for sharing).
- **Quiet, native Windows tray app:** Sits cleanly in your taskbar notification area with quick tray controls, sound/notification feedback, customizable hotkeys, and a built-in Settings window.
- **100% local & private:** Everything stays on your PC — no account, no telemetry, and an offline license check that never phones home.

## Download

Download the latest Windows installer (`gameclip-vX.Y.Z-windows-x64-setup.exe`) and its matching `.sha256` checksum from the [**Releases**](https://github.com/meetudev/game-clip-releases/releases) page.

- **Requirements:** Windows 11 and an NVIDIA GPU (driver 551.76 or newer). No Visual C++ Redistributable is required.
- **Upgrades & uninstalling:** Upgrades always preserve your clips, settings, and saved license key. Uninstalling never deletes your saved clips.
- **Verify your download:** Confirm the installer's SHA-256 hash matches the `.sha256` file from the same release:
  ```powershell
  Get-FileHash .\gameclip-vX.Y.Z-windows-x64-setup.exe -Algorithm SHA256
  ```
- **Windows SmartScreen:** Test builds are not code-signed yet, so Windows SmartScreen may show an unrecognized-app reputation prompt (*"Windows protected your PC"*). If Microsoft Defender or another antivirus flags a specific build with a named malware detection instead, do **not** override it — stop and report the exact detection name privately under [Support](#support).

## Getting Started

1. Run the installer and launch **game-clip** from the Start Menu.
2. Paste your invite license key into the activation window (your PC code is shown there if you need a PC-bound key).
3. Right-click the tray icon and choose **Start clipping** (clipping starts off by default; you can enable auto-start in **Settings**).
4. Press **`Alt+F8`** to save a replay clip, **`Alt+F7`** to start/stop a manual recording, or left-click the tray icon to open your clips folder.

## License

Test builds are distributed under the terms in `TESTING-LICENSE.txt` (installed alongside the app with `Inter-LICENSE.txt` and `THIRD-PARTY-NOTICES.txt`). Do not re-upload or redistribute the installer, and do not share your license key.

## Support

Issues are disabled on this repository to keep tester logs, Windows file paths, license keys, and PC codes private.

Please send bug reports, feedback, and log files (`%LOCALAPPDATA%\game-clip\logs`) directly to the developer via Discord DM (or your invite channel).

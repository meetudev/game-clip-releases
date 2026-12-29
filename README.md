<p>
  <img src="assets/icon.svg" width="64" height="64" alt="game-clip icon">
  &nbsp;
  <img src="assets/icon-editor.svg" width="64" height="64" alt="game-clip Editor icon">
</p>

# game-clip

**Save the last few minutes of your game with one hotkey. Then turn Discord down, mute Spotify, trim
the clip and share it.**

game-clip is a small, lightweight clipping app for Windows 10 and 11 PCs with an NVIDIA graphics card.
It has a built-in editor, needs no account, and keeps your clips on your PC.

> **Private test build:** recording, editing and exporting need an invite key from the developer.
> Without a key, you can still watch your clips in the editor.

[Why game-clip?](#why-game-clip) · [Download](#download) · [Getting started](#getting-started) · [Privacy](#privacy) ·
[Troubleshooting](#if-something-goes-wrong) · [Support](#support)

## Why game-clip?

- **Fix the sound after you clip.** Friend too loud on Discord? Spotify playing over the best moment?
  Record each app on its own track, then change its volume or mute it in the editor.
  [Turn this on before you record](#editing-and-sound).
- **Made to stay out of your game's way.** game-clip is written in Rust, a language known for fast,
  efficient apps. Low CPU and memory use was a priority from day one, and your graphics card's
  built-in video encoder does the heavy work.
- **No bloat.** It's about an 11 MB download, with no ads or social feed. It's a true Windows app, not
  a web page running in its own hidden browser (no Electron).
- **Your clips stay yours.** Nothing is uploaded, and there's no account to make.

## What it does

- **Instant replay:** press **Alt+F8** to save the last 2 minutes. You can change this to anything
  from 30 seconds to 5 minutes.
- **Longer recordings:** press **Alt+F7** to start and stop. Instant replay keeps working.
- **Built-in editor:** trim, crop, rotate and export to a new MP4. Your original isn't changed.
- **Separate sound tracks:** your mic and PC sound each get their own track. Tracks for each app, such as
  your game, Discord or Spotify, are optional.
- **Game folders:** clips are sorted into a folder for each game.
- **HDR (optional):** record in HDR on supported graphics cards, then keep it or convert to SDR.
- **Opens other videos:** MP4, M4V, MOV, MKV and WebM. Some formats, such as VP9, play but can't be
  exported yet.

## Download

**You need:**

- **Windows 11** (recommended), or **Windows 10 version 1903 or newer**. To check yours, press
  **Win+R** and type `winver`.
- An **NVIDIA graphics card** with driver 551.76 or newer.

**On Windows 10,** separate tracks for each app may be silent or unreliable. Main mix, Desktop audio
and Microphone don't depend on that feature.

**On Windows N or KN editions,** install Microsoft's free Media Feature Pack first. The installer
tells you if it's missing.

1. Open [**Releases**](https://github.com/meetudev/game-clip-releases/releases) and pick the newest
   version.
2. Under **Assets**, download the file ending in `-setup.exe`. Ignore the "Source code" files; they
   don't contain the app.
3. Run it.

**"Windows protected your PC"?** Test builds aren't code-signed yet, so Windows may not recognize
them. If you downloaded the installer from this page, choose **More info → Run anyway**.

**If your antivirus names a specific threat, stop.** Don't override it. Send the exact name to the
developer.

<details>
<summary>Check your download (optional)</summary>

Open PowerShell in your downloads folder and run this with the real file name:

```powershell
Get-FileHash .\gameclip-vX.Y.Z-windows-x64-setup.exe -Algorithm SHA256
```

The result should match the `.sha256` file from the same release. Capital letters don't matter.

</details>

## Getting started

1. Open **game-clip** from the Start menu and paste in your invite key.
2. Find its icon near the clock. It may be hidden under **^**.
3. Right-click the icon and choose **Start clipping**. It's off until you do this, but you can make
   it start automatically in **Settings**.
4. Play, then press **Alt+F8** when something good happens.

The icon is **grey** when off, **orange** when clipping and **red** during a longer recording.
Left-click it to open your clips folder, normally `Videos\game-clip`.

**Save before you stop:** stopping clipping clears any replay you haven't saved.

## Editing and sound

Right-click the tray icon and choose **Open editor**, or open **game-clip Editor** from the Start
menu.

| Key | Action |
|---|---|
| Space | Play or pause |
| ← / → | Move one frame (hold Shift for one second) |
| I / O | Set the start or end |
| C | Crop and rotate |
| F | Full screen |
| Ctrl+Z / Ctrl+Y | Undo or redo |
| Ctrl+S | Export |

**Main mix** is the finished soundtrack, with your PC sound and mic together. To turn
down or remove one app, such as Discord or Spotify:

1. Before recording, turn on **Separate app tracks** in **Settings → Capture → Audio** (works best on
   Windows 11).
2. In the editor's **Sound** panel, turn off **Main mix** and **Desktop audio**.
3. Turn on only the tracks you want, then set the volume of each one.

This only works for clips recorded after step 1. Turning off just the Discord track won't remove Discord from Main mix.

## Privacy

- **Your main screen is recorded, not just your game.** While clipping is on, clips can include
  notifications, chats and anything you switch to.
- **Your PC sound and mic are recorded by default,** including voice calls. You can turn the mic off
  in **Settings → Capture → Audio**.
- **Nothing is uploaded.** There is no account or telemetry, and key checks work offline.
- **Game folders work on your PC.** game-clip looks at the app in front to name the folder. It
  doesn't scan your game libraries.

Stop clipping before doing anything you don't want recorded.

## Your invite key

- See its end date in **Settings → License**.
- You'll get reminders 3 days and 1 day before it ends.
- When it ends, recording, editing and exporting stop. Your clips stay on your PC, and you can still
  watch them.
- If you're asked for your **PC code**, it's in the activation window and in **Settings → License**.

## Updating and uninstalling

- **Update:** run the newer installer. Your clips, settings and key are kept.
- **Uninstall:** use **Windows Settings → Apps → Installed apps**. Your clips are never deleted, and
  you can choose whether to remove your settings, logs and key.

## If something goes wrong

- **A hotkey does nothing:** check that the icon is orange. Another app may also be using that key;
  you can change it in **Settings**.
- **Clips are black or the cursor is missing:** open **Settings → Capture → Video → Cursor missing or
  clips black?** The usual fixes are unticking Windows' **Disable fullscreen optimizations** for that
  game, or switching the game to borderless mode.
- **An HDR clip looks washed out:** in **Export options**, choose **Convert to SDR**.
- **A clip won't play somewhere else:** in **Export options**, set the video codec to **H.264**.
- **It's using several hundred MB of memory:** that's mostly your replay, kept ready to save. A shorter
  replay or lower video quality uses less. **Settings → Capture → Video** shows an estimate.
- **A save is taking a while:** let it finish. Force-closing game-clip can lose the clip.

## Support

Message the developer on Discord, or use your invite channel. Please include:

- what you were doing and what happened
- the game, and your graphics card
- your version, from **Settings → About → Copy**
- logs, if asked: right-click the tray icon to open them, or go to `%LOCALAPPDATA%\game-clip\logs`

Send logs, PC codes and keys **privately**. Logs can include file paths and your Windows username.
That's also why Issues are turned off here.

## License

Test builds are covered by `TESTING-LICENSE.txt`, which is installed with the app. Please don't
re-upload the installer or share your key. Send people a link to this page instead.

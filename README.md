# BOZISM

A music player for Windows, macOS and Linux. YouTube, your Spotify playlists and your own music files in one place.

![BOZISM playing a playlist](screenshots/main.png)

**[Download the latest version](https://github.com/bozker/BOZISM/releases/latest)** for Windows 10 and 11, macOS 12 and newer, and Linux (Ubuntu, SteamOS and most others).

## What it does

- **Any speed**, smoothly, with or without keeping the pitch
- **Tuning**: 432 Hz, Solfeggio frequencies and more, measured per song
- **Even volume**, an **equaliser**, **gapless** playback and **crossfade**
- **Synced lyrics**, a **mini player** that stays on top, and full-screen lyrics
- **Make it yours**: picture and GIF backgrounds, gradient themes, your own fonts and app icon
- **Volume up to 200%**, whole YouTube and Spotify playlists, your Spotify data export
- Smart playlists, stats, duplicate finder, playlists in your own order, and in folders (Windows and Linux for now)
- **Offline playback** of the songs you also have as files (Windows and Linux for now)
- **Move your library** to another computer, over Wi-Fi or as a file (Windows and Linux for now)
- Optional **Discord** "Listening to" status and **Last.fm** scrobbling

<table>
  <tr>
    <td width="50%"><img src="screenshots/lyrics.png" alt="Synced lyrics"></td>
    <td width="50%"><img src="screenshots/sound.png" alt="Even volume, equaliser and crossfade"></td>
  </tr>
  <tr>
    <td align="center">Lyrics that follow the song</td>
    <td align="center">Even volume, equaliser, crossfade</td>
  </tr>
  <tr>
    <td width="50%" align="center"><img src="screenshots/mini.png" alt="The mini player"></td>
    <td width="50%"><img src="screenshots/light.png" alt="The light theme"></td>
  </tr>
  <tr>
    <td align="center">A mini player that stays on top</td>
    <td align="center">Light and dark themes</td>
  </tr>
</table>

## Download

**[Download the latest version](https://github.com/bozker/BOZISM/releases/latest)**:

- **Windows**: `BOZISM-Setup-<version>.exe`, about 14 MB
- **Mac**: `BOZISM-mac-arm64.zip` for Apple silicon (M1 and newer), `BOZISM-mac-x64.zip` for Intel Macs, about 130 MB (see [Mac](#mac) below; the newest for Macs is [2.0.3.1](https://github.com/bozker/BOZISM/releases/tag/v2.0.3.1) for now, a newer one is coming later)
- **Linux**: `BOZISM-x86_64.AppImage`, about 120 MB (see [Linux](#linux) below)

Windows 10 or 11 (64-bit). Installs just for you, no admin rights needed. BOZISM looks for updates when it opens and once a day; when there is one, a red dot appears on its logo, and one click on **Update** installs it.

### "Windows protected your PC"

BOZISM isn't signed with a paid certificate, so Windows warns you the first time you run the installer: click **More info**, then **Run anyway**.

### Antivirus

Microsoft Defender and the other major antivirus programs (Kaspersky, Norton, McAfee, Bitdefender, Avast, ESET, Malwarebytes and more) find nothing in BOZISM. A few scanners that judge files by how they look flag new, unsigned installers like this one by mistake; each release's notes link to its full [VirusTotal](https://www.virustotal.com) report.

### WebView2

BOZISM shows its window with Microsoft Edge WebView2. Windows 11 has it built in; if your PC doesn't, the installer tells you and links to Microsoft's free download.

## Mac

BOZISM for Mac needs macOS 12 (Monterey) or newer. Not sure which Mac you have? Apple menu > **About This Mac**: "Chip: Apple M..." is Apple silicon, "Processor: Intel" is Intel.

1. Download [`BOZISM-mac-arm64.zip`](https://github.com/bozker/BOZISM/releases/download/v2.0.3.1/BOZISM-mac-arm64.zip) (Apple silicon) or [`BOZISM-mac-x64.zip`](https://github.com/bozker/BOZISM/releases/download/v2.0.3.1/BOZISM-mac-x64.zip) (Intel), and double-click it to unzip it.
2. Drag **BOZISM** into your **Applications** folder (updates need it there).
3. Open it. BOZISM isn't signed by Apple (that needs a paid Apple developer account), so the first time macOS stops it:
   - **macOS 15 (Sequoia) and newer**: click **Done**, open **System Settings > Privacy & Security**, scroll down to "BOZISM was blocked", click **Open Anyway**, then **Open Anyway** again and enter your password.
   - **macOS 12 to 14**: right-click (or Control-click) BOZISM in Applications, choose **Open**, then **Open**.

After that it opens like any other app. BOZISM checks for updates once a day and, when you say so, puts the new version in place and opens again. Your library is in your Music folder (`~/Music/BOZISM`).

## Linux

BOZISM for Linux is one file, `BOZISM-x86_64.AppImage`: nothing to install, and it brings everything it needs. It's tested on Ubuntu 22.04 and 24.04 and Arch Linux, and made for 64-bit PCs with anything as new as Ubuntu 22.04 or newer: Linux Mint 21+, Fedora, Debian 12, SteamOS and others.

1. Download [`BOZISM-x86_64.AppImage`](https://github.com/bozker/BOZISM/releases/latest/download/BOZISM-x86_64.AppImage) and put it somewhere to keep it, for example a folder called `Applications` in your home folder.
2. Allow it to run: right-click it, **Properties > Permissions**, tick **Allow executing file as program** (or in a terminal: `chmod +x BOZISM-x86_64.AppImage`).
3. Double-click it. The first time, BOZISM adds itself to your app menu, so after that you can open it from there.

BOZISM looks for updates when it opens and once a day; when there is one, a red dot appears on its logo, and one click on **Update** downloads it over the same file and opens BOZISM again. Your library is in your Music folder (`~/Music/BOZISM`), and the system's media controls (media keys, your desktop's media widget, Bluetooth headphones' buttons) work with it.

If it doesn't open, start it from a terminal (`./BOZISM-x86_64.AppImage`) to see why. If it mentions FUSE, install it (Ubuntu, Mint, Debian: `sudo apt install fuse3`), or run BOZISM without it: `./BOZISM-x86_64.AppImage --appimage-extract-and-run` (slower to open).

### SteamOS (Steam Deck)

1. Switch to **Desktop Mode** (press the **Steam** button, **Power > Switch to Desktop**).
2. In Desktop Mode, download `BOZISM-x86_64.AppImage` with a browser (Firefox is in the **Discover** app) and move it to a folder in your home folder, for example `Applications`.
3. Right-click it, **Properties > Permissions**, tick **Is executable**, and double-click it to open BOZISM.
4. To use it in **Game Mode** too: in Steam (still in Desktop Mode) choose **Games > Add a Non-Steam Game to My Library**, tick **BOZISM** and click **Add Selected Programs**. Back in Game Mode it's in your library under **Non-Steam**.

In Game Mode BOZISM fills the screen like a game; use the touchscreen, or the trackpads as a mouse, and **Steam + X** for the keyboard. The mini player is for Desktop Mode.

## Privacy

Everything stays on your computer: your library is in your Music folder (`Music\BOZISM`, on a Mac or Linux `~/Music/BOZISM`). BOZISM collects nothing and has no account. It connects to YouTube (to play music), LRCLIB (lyrics), GitHub (when it opens and once a day, to check for a new version; click the logo to turn that off), and Spotify, Discord or Last.fm only if you connect them yourself. If you copy your library to another computer over Wi-Fi, it goes straight from one to the other, only while you have that open; it isn't encrypted, so do it on a network you trust.

## Something not working?

In BOZISM press **?** and click **Report a problem**: it copies a short report (BOZISM's version, your Windows, macOS or Linux version and BOZISM's own log, with your user name taken out) and opens the **[report form](https://github.com/bozker/BOZISM/issues/new?template=problem.yml)**, where you paste it. Reports are public, and need a free GitHub account.

## Uninstall

Windows **Settings > Apps > BOZISM > Uninstall**. It asks whether to keep your library, so it's still there if you reinstall.

Mac: drag BOZISM from Applications to the Bin, and if you like delete `~/Library/Application Support/BOZISM` (its cache). Your library stays in `~/Music/BOZISM` until you delete that too.

Linux: delete `BOZISM-x86_64.AppImage`, and if you like `~/.local/share/applications/bozism.desktop` (the app menu entry) and `~/.config/BOZISM` (its cache). Your library stays in `~/Music/BOZISM` until you delete that too.

## About

BOZISM is an unofficial, independent project. It isn't made by, endorsed by or affiliated with YouTube, Google, Spotify, Discord or Last.fm. This repository only hosts the downloads.

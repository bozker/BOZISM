# BOZISM

A music player for Windows. YouTube, your Spotify playlists and your own music files in one place.

![BOZISM playing a playlist](screenshots/main.png)

**[Download the latest version](https://github.com/bozker/BOZISM/releases/latest)** for Windows 10 and 11.

## What it does

- **Any speed**, smoothly, with or without keeping the pitch
- **Tuning**: 432 Hz, Solfeggio frequencies and more, measured per song
- **Even volume**, an **equaliser**, **gapless** playback and **crossfade**
- **Synced lyrics**, a **mini player** that stays on top, and full-screen lyrics
- Smart playlists, stats, duplicate finder, themes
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

**[Download the latest version](https://github.com/bozker/BOZISM/releases/latest)**: `BOZISM-Setup-<version>.exe`, about 14 MB.

Windows 10 or 11 (64-bit). Installs just for you, no admin rights needed. BOZISM checks for updates once a day and installs them when you say so.

### "Windows protected your PC"

BOZISM isn't signed with a paid certificate, so Windows warns you the first time you run the installer: click **More info**, then **Run anyway**.

### Antivirus

Microsoft Defender and the other major antivirus programs (Kaspersky, Norton, McAfee, Bitdefender, Avast, ESET, Malwarebytes and more) find nothing in BOZISM. A few scanners that judge files by how they look flag new, unsigned installers like this one by mistake; each release's notes link to its full [VirusTotal](https://www.virustotal.com) report.

### WebView2

BOZISM shows its window with Microsoft Edge WebView2. Windows 11 has it built in; if your PC doesn't, the installer tells you and links to Microsoft's free download.

## Privacy

Everything stays on your PC: your library is in your Music folder (`Music\BOZISM`). BOZISM collects nothing and has no account. It connects to YouTube (to play music), LRCLIB (lyrics), GitHub (once a day, to check for a new version), and Spotify, Discord or Last.fm only if you connect them yourself.

## Something not working?

In BOZISM press **?** and click **Report a problem**: it copies a short report (BOZISM's version, your Windows version and BOZISM's own log, with your Windows user name taken out) and opens the **[report form](https://github.com/bozker/BOZISM/issues/new?template=problem.yml)**, where you paste it. Reports are public, and need a free GitHub account.

## Uninstall

Windows **Settings > Apps > BOZISM > Uninstall**. It asks whether to keep your library, so it's still there if you reinstall.

## About

BOZISM is an unofficial, independent project. It isn't made by, endorsed by or affiliated with YouTube, Google, Spotify, Discord or Last.fm. This repository only hosts the downloads.

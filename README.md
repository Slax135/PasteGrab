<p align="center">
  <img src="icon.png" width="120" alt="PasteGrab icon">
</p>

<h1 align="center">PasteGrab</h1>

<p align="center"><b>Link in. Video out.</b><br>A simple video and music downloader for Windows.</p>

<p align="center">
  <a href="https://github.com/Slax135/video-downloader/releases/latest/download/VideoDownloader-Setup.exe"><b>⬇ Download for Windows</b></a>
</p>

<p align="center">
  <img src="screenshot.png" width="600" alt="PasteGrab window">
</p>

## Features

- **Many websites:** YouTube, Instagram, Facebook and many other sites
- **Quality:** 4K, 2K, 1080p, 720p or MP3. If a video does not exist in the quality you pick, you get the closest one available.
- **Several links at once,** and whole playlists
- **Spotify playlists, albums and songs** as MP3 (see the note below)
- **Prefer H.264** for editing apps such as Premiere Pro
- **Browser login** for posts that need an account: Firefox, Chrome, Edge, Brave, Opera and Opera GX
- **Check update** button with digitally signed updates
- Full screen, resizable window, progress and details log

## Requirements

- Windows 10 or 11 with [winget](https://learn.microsoft.com/windows/package-manager/winget/) (App Installer)
- Internet connection
- yt-dlp, ffmpeg and Deno. The app offers to install them for you (about 150 MB).

## Install

1. [Download the installer](https://github.com/Slax135/video-downloader/releases/latest/download/VideoDownloader-Setup.exe) and open it.
2. Windows may show **"Windows protected your PC"**, because the installer does not have a paid code-signing certificate. If you downloaded it from this page, click **More info → Run anyway**.
3. Follow the installer. Tick **Install / update the download tools** if this is your first time.

## How to use

1. Copy a link and click **Paste**. For several links, separate them with spaces.
2. Pick a quality.
3. Click the round **↓** button or press **Enter**.
4. Click **Folder** to see your files.

While a download is running, the button turns into **■** to cancel it. Press **F11** for full screen and **Esc** to leave it.

## Spotify

Spotify music is copy-protected, so PasteGrab does not download from Spotify itself. It reads the song list from a public link and looks for each song on YouTube.

- Spotify shares only the first 100 songs of a playlist this way.
- PasteGrab compares song lengths to find the right version, but a match can still be wrong.
- Download Spotify links separately from other links.

## Private posts

Open **Settings → Browser login**, choose your browser and click **Log in**. You sign in on the website in your own browser, so PasteGrab never sees your password. Close the browser completely before downloading.

Chrome, Edge, Brave and Opera often block other apps from reading their login. Firefox is the most reliable.

## Updating

Open **Settings → Check update**. PasteGrab checks the digital signature and the file before installing. Versions older than 1.5.0 do not have this button, so install the latest version once from this page.

## Problems?

| Problem | Try this |
|---|---|
| A download fails | **Settings → Update tools**, then try again |
| "Sign in to confirm your age" | Set **Browser login** to a browser where you are signed in |
| The video is not 1080p or 4K | The site does not offer that quality for this video |
| The video will not open in an editing app | Turn on **Prefer H.264** and download it in 1080p |
| Netflix, Prime Video or Disney+ | Not supported, because these are copy-protected |

## Please note

Download only what you own or have permission to download, and follow the terms of each website. PasteGrab is not connected to YouTube, Instagram, Facebook, Spotify or any other service.

Made possible by [yt-dlp](https://github.com/yt-dlp/yt-dlp), [FFmpeg](https://ffmpeg.org) and [Deno](https://deno.com).

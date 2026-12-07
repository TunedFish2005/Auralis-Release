# Auralis

Auralis is an offline music player for **Android 8.0 and later**. Bring your own music, organize it into playlists, and listen with your screen off. Your library lives on your phone, and imported audio plays without an internet connection.

<p>
  <img src="docs/screenshots/Now_Playing_Page.png" alt="Auralis Now Playing with demo artwork, a waveform, and playback controls" width="1000">
</p>
<p>
  <img src="docs/screenshots/1.webm" alt="Auralis Now Playing with demo artwork, a waveform, and playback controls" width="1000">
</p>

## What you can do

- **Build your library.** Import audio files or a folder, find songs with offline search, and revisit favorites and recently played tracks.
- **Make playlists.** Create and rename playlists, select multiple songs, and shuffle a playlist.
- **Keep listening in the background.** Use the mini-player, notification controls, or lock-screen controls. Open Now Playing to seek on the waveform or view the queue and lyrics.
- **Customize the player.** Choose **Pulse**, **Aurora**, or **Particles** under **Settings → Player Effects**. Each effect remembers its own colors, motion, and frequency response. Use **Simulate Beat** to try changes in the preview.
- **Save audio for offline listening.** Use direct HTTPS audio links or supported, authorized YouTube links. For a playlist link, preview it and choose the tracks you want. On-device downloading is the default.

<p>
  <img src="docs/screenshots/Lyrics.png" alt="Auralis Now Playing with demo artwork, a waveform, and playback controls" width="1000">
</p>
<p>
  <img src="docs/screenshots/1.gif" alt="Auralis Now Playing with demo artwork, a waveform, and playback controls" width="1000">
</p>

## Get started

1. Install the signed APK from the [Auralis Releases page](https://github.com/TunedFish2005/Auralis-Release/releases) when a build is available.
2. Open Auralis and tap **+** to import audio files, choose a folder, or open **Downloads**.
3. Find your imported tracks in **Library** and tap one to play it. Tap the mini-player to open **Now Playing**.

Downloads and online lyric lookup need an internet connection. You can also attach a local lyrics file from Now Playing.

## How it works

| Technology | What it does |
| --- | --- |
| **Kotlin, Jetpack Compose, and Material 3** | Build the native Android screens, controls, and themes. |
| **AndroidX Media3 and ExoPlayer** | Play audio through a media session so playback and system controls work in the background. |
| **Room and SharedPreferences** | Keep the local library, playlists, download records, and app settings on the device. |
| **WorkManager and yt-dlp** | Queue downloads and resolve supported YouTube links on Android. WorkManager manages background work and retries. |
| **Android audio analysis and Canvas** | Read audio peaks and frequency bands to animate effects behind the player controls. |
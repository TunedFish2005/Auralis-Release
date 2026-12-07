# Auralis

Auralis is an offline music player for **Android 8.0 and later**. Bring your music library with you, listen with the screen off, and make Now Playing your own with lyrics and visuals that react to the music.

[Download the latest signed APK](https://github.com/TunedFish2005/Auralis-Release/releases/latest) · [Browse releases](https://github.com/TunedFish2005/Auralis-Release/releases)

<p>
  <img src="docs/screenshots/Now_Playing_Page.png" alt="Auralis Now Playing screen with demo artwork, waveform, and playback controls" width="300">
  <img src="docs/screenshots/Lyrics.png" alt="Auralis lyrics view" width="300">
</p>

## Features

- **Your music, offline.** Import individual audio files or a whole folder. Search your library, mark favorites, and revisit recently added or previously played tracks. Removing an imported song from Auralis leaves the original file in its folder.
- **Playlists and queues.** Create, rename, and shuffle playlists. Long-press a song to select several tracks at once, or open the playback queue to see what’s next.
- **Playback around Android.** Keep listening with the screen off. Control playback from the mini-player, notification shade, or lock screen. Swipe the mini-player to skip or go back, and use the waveform in Now Playing to seek.
- **Lyrics in Now Playing.** Swipe up from the player to see lyrics. Look them up online or attach a local lyrics file, including timed LRC files.
- **Music-reactive visuals.** Switch between **Pulse**, **Aurora**, and **Particles**. Each effect remembers its own settings. Tune colors, motion, and frequency response, and use **Simulate Beat** to preview the result.
- **Background downloads.** Save audio from direct HTTPS links or supported YouTube links for content you’re authorized to download. Preview a supported playlist and choose which tracks to save. The queue handles up to three downloads at a time and retries failed transfers.
- **In-app updates.** Check for new GitHub releases from **Settings → Software Updates**. Enable automatic checks and optional downloads, then confirm installation through Android.

[Watch demo 1](docs/screenshots/1.gif) · [Watch demo 2](docs/screenshots/2.gif)

## Get started

1. Download and install the APK from the [latest release](https://github.com/TunedFish2005/Auralis-Release/releases/latest).
2. Open Auralis and tap **+** to import files, choose a folder, or open Downloads.
3. Play a track from **Library** and tap the mini-player to open **Now Playing**.

Saved music plays offline. Link downloads, online lyric lookup, and software updates need an internet connection.

## Built with

**Kotlin, Jetpack Compose, and Material 3** power the Android interface. **Media3 and ExoPlayer** handle playback and system media controls. **Room** stores the local library and playlists, while **WorkManager** runs background download jobs. Auralis uses **yt-dlp** to resolve supported YouTube links on-device and Android audio analysis to drive the player effects.

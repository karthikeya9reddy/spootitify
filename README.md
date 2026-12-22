# Spootitify

A personal browser-based music-player learning project built with HTML, CSS and JavaScript. It provides a local music library, search, playback controls and custom folders.

## Start locally

No Node.js build step or package installation is required. With Python installed, run this from the repository root:

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

On Windows, use `py -m http.server 8000 --bind 127.0.0.1`. Open http://127.0.0.1:8000/ and stop the server with Ctrl+C when finished.

1. Use Add songs to select audio files from your device that you have permission to play.
2. Search the library, select a track, and try playback, previous/next, volume and seeking.
3. Create a folder or playlist and add tracks from your library.
4. At a narrow viewport, open and close the responsive sidebar with its menu button or Escape.

The app accepts common audio extensions including MP3, WAV, M4A, OGG, AAC, FLAC, Opus and WebM. Actual decoding depends on browser support. The local music store uses IndexedDB; folder state uses localStorage. Browser storage is origin-specific and can be cleared or evicted, so keep your source music files separately. A different port or browser profile may show a different library.

## Project map

- [index.html](index.html) — page structure and playback controls.
- [script.js](script.js) — local music library, player state and interactions.
- [hamburger.js](hamburger.js) — responsive sidebar interaction.
- [css/](css/) — interface styles.
- [svg files/](svg%20files/) — interface icons.

This is a personal learning project, with no affiliation to a commercial streaming service. It is intended for music you are entitled to use; the repository is not a music distribution service. Playback and storage behavior should be checked in the browser you intend to use.

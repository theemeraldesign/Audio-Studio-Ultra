# AudioStudio Ultra

**A browser-based audio extraction, editing and export workspace.**

AudioStudio Ultra brings practical audio editing tools into the browser. It is designed for creators who need to extract audio from supported media, trim tracks, apply sound processing presets and export MP3 files without installing desktop software.

- **Live application:** https://audio-studio-by-emerald.netlify.app/
- **Source code:** https://github.com/theemeraldesign/Audio-Studio-Ultra
- **Maintainer:** [@theemeraldesign](https://github.com/theemeraldesign)

## Features

### Import and extraction
- Load supported audio formats such as MP3, WAV, AAC and M4A.
- Extract audio from supported video formats, including MP4, MOV and WebM. Actual support depends on browser decoding capabilities.
- Process media locally in the browser.

### Editing and processing
- Visual waveform and trim-range controls.
- Time-based scrubbing and playback.
- Playback speed adjustment.
- Flat, voice-focused, bass enhancement and vintage radio-style processing presets.
- Optional fade-in and fade-out transitions.

### Export and metadata
- MP3 export with configurable bitrate.
- Track title and artist metadata.
- Optional embedded album artwork.
- ID3 metadata writing.

## Technology

- HTML5, CSS3 and JavaScript.
- Web Audio API for audio decoding and processing.
- Canvas API for waveform visualisation.
- `lamejs` for MP3 encoding.
- `browser-id3-writer` for ID3 metadata.

## How to use

1. Open the live application in a supported modern browser.
2. Import an audio or supported video file.
3. Select the section to keep using the waveform controls.
4. Choose a processing preset and adjust playback or export settings.
5. Add track metadata if needed.
6. Export the processed MP3.

## Privacy and browser limitations

The project is designed around local browser processing. Imported media is handled in the user's browser rather than uploaded to an application server. Browser memory, supported codecs, file size and device performance affect which formats and files work reliably.

## Project status

The repository contains the application and its documented feature set. Check the live application for the current deployed version and verify browser compatibility with your media before relying on a specific format.

## Links

- [Open AudioStudio Ultra](https://audio-studio-by-emerald.netlify.app/)
- [Source code](https://github.com/theemeraldesign/Audio-Studio-Ultra)
- [Report an issue](https://github.com/theemeraldesign/Audio-Studio-Ultra/issues)

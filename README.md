<div align="center">

# 🎛️ AudioStudio Ultra

**Master Audio Processing & Editing Suite in Your Browser**

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-Launch_App-0088ff?style=for-the-badge)](https://audio-studio-by-emerald.netlify.app/)

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Build](https://img.shields.io/badge/Status-Production_Ready-success)
![Platform](https://img.shields.io/badge/Platform-Web_Browser-orange)
![Engine](https://img.shields.io/badge/Engine-Web_Audio_API-0088ff)

<p align="center">
  A high-performance, client-side web workstation to extract, trim, process, and master audio/video files with real-time waveform visualization and custom ID3 metadata tagging.
</p>

</div>

---

## 🌟 Overview

**AudioStudio Ultra** brings desktop-class audio manipulation directly to the browser with zero server latency. Built for creators, sound designers, and media editors, it decodes multi-format video and audio files into high-quality MP3 masters locally on your device.

👉 **Try it live:** [audio-studio-by-emerald.netlify.app](https://audio-studio-by-emerald.netlify.app/)

---

## ✨ Key Features

* 📁 **Universal Audio/Video Decoding:** Extract audio tracks instantly from `.mp3`, `.wav`, `.aac`, `.m4a`, `.mp4`, `.mov`, `.webm`, and `.mkv`.
* 🌊 **Interactive Waveform Canvas:** Precision dual-handle audio trimming with live timecode tracking and millisecond scrubbing.
* 🎚️ **DSP Sound Presets:**
  * **Flat:** Neutral, uncolored audio output.
  * **WA Voice Boost:** Equalized high-pass filter optimized for voice note clarity.
  * **Bass Punch:** Low-shelf boost for punchier low frequencies.
  * **Vintage Radio:** Narrow band-pass retro sound profiling.
* ⚡ **Variable Speed & Pitch Engine:** Smooth pitch-preserved playback rate adjustment from `0.5x` to `2.0x`.
* 🎛️ **Custom Bitrate & Transitions:** Target MP3 outputs from `32 kbps` up to `192 kbps` with optional fade-in and fade-out automation.
* 🏷️ **ID3 Metadata & Album Art:** Embed custom track titles, artist branding tags, and cover art graphics directly into the exported `.mp3` file.

---

## 🛠️ Tech Stack

* **Frontend:** HTML5, CSS3, ES6+ JavaScript
* **Audio Engine:** Web Audio API & Canvas API
* **MP3 Encoding:** `lamejs`
* **ID3 Tagging:** `browser-id3-writer`
* **Icons:** Font Awesome 6

---

## 🚀 Quick Start

1. Open [AudioStudio Ultra](https://audio-studio-by-emerald.netlify.app/) in your browser.
2. Drag and drop your audio or video file onto the drop zone.
3. Select your trim range using the waveform handles.
4. Choose an audio preset, adjust speed or bitrate, and set your ID3 tags.
5. Click **Export Master MP3** to render and download your file instantly.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for details.

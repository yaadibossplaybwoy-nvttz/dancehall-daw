# RIDDIM LAB

A browser-based dancehall, reggae, and dub sequencer with:

- 16-step drum and bass patterns
- Play and stop transport controls
- Built-in lyric tracks
- Microphone recording and downloadable vocal takes
- In-browser mix recording
- On-device approximate center/side split with separate WAV downloads

The local split works best on stereo files. It is a phase-based estimate, not
AI source separation; clean stems require a separate online service.

Open `index.html` locally or visit the GitHub Pages deployment.

## Use on Android and offline

Open the site in Chrome while online once and wait for it to finish loading so
the app shell is cached. In Chrome, use the menu's **Install app** or **Add to
Home screen** option. After installation, the studio interface loads offline;
microphone recording and audio-file imports still use files and permissions on
the device. Audio playback may pause when Android backgrounds Chrome; tap
**Unlock Audio** to resume it.

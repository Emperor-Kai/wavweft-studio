<div align="center">

<img src="screenshots/wavweft-icon.svg" alt="WavWeft Studio Logo" width="72" height="72">

# WavWeft Studio

**Free, zero-install browser Web Audio synthesizer, sampler, and Indian Classical DAW.**

Play right in mobile Chrome or on a desktop MIDI keyboard — no account, no signup, no download.

[![Launch Studio](https://img.shields.io/badge/Launch-wavweft.pages.dev-38BDF8?style=for-the-badge)](https://wavweft.pages.dev/)
[![Explore Presets](https://img.shields.io/badge/Explore-15%20Playable%20Presets-10B981?style=for-the-badge)](https://wavweft.pages.dev/explore)
[![Complete Guide](https://img.shields.io/badge/Docs-v33%20Guide-F59E0B?style=for-the-badge)](https://wavweft.pages.dev/guide)
[![Product Hunt](https://img.shields.io/badge/Product%20Hunt-WavWeft%20Studio-DA552F?style=for-the-badge)](https://www.producthunt.com/products/wavweft-studio)
[![Megachef](https://img.shields.io/badge/Megachef-Gallery%20Page-22D3EE?style=for-the-badge)](https://megachef.ai/project/PGW8d6NOon)

</div>

> **Note:** This public repository hosts **documentation, screenshots, presets overview, changelogs, and community issue tracking** for WavWeft Studio. The web application source code itself is kept private.

---

## Live Preview

![WavWeft Studio Desktop Cockpit](screenshots/studio-desktop.jpg)

| Mobile Cockpit (`360×800`) | Explore Preset Hub (`#p=v2`) | Complete v33 Guide |
| :---: | :---: | :---: |
| <img src="screenshots/studio-mobile.jpg" alt="WavWeft Studio Mobile" width="210"> | <img src="screenshots/explore-desktop.jpg" alt="Explore Presets" width="320"> | <img src="screenshots/guide-desktop.jpg" alt="Complete Guide" width="320"> |

---

## Try Dedicated Studio Rooms

| Room | What's Inside | Link |
| :--- | :--- | :--- |
| **All-Engine Studio** | Full cockpit with 9 built-in synths, 128 GM soundfonts, sequencer, Voice/DJ deck & AI Producer Agent | [Open Studio →](https://wavweft.pages.dev/) |
| **Explore Preset Hub** | 15 playable `#p=v2` tracks with inline micro-player & FNV-1a Remix Lineage Tree | [Browse Presets →](https://wavweft.pages.dev/explore) |
| **Grand & E-Piano** | Splendid Grand Piano, CP80, Wurlitzer EP200, Pianet T & TX81Z | [Open Piano →](https://wavweft.pages.dev/piano) |
| **Drum Machines** | TR-808, Linn LM-2, Casio RZ-1 & 210+ vintage DrumAbuse kits | [Open Drums →](https://wavweft.pages.dev/drums) |
| **Versilian Orchestra** | CC0 orchestral strings, brass, woodwinds, mallets, Mellotron & Smolken bass | [Open Orchestra →](https://wavweft.pages.dev/orchestra) |
| **Raag Yaman Synth** | Kalyan thaat with Teevra Ma (`#4`), 22-Shruti tuning, Meend glide & sitar soundfont | [Open Yaman →](https://wavweft.pages.dev/raag-yaman-synth) |
| **Tanpura & Shruti Box** | Continuous Sa-Pa / Sa-Ma / Sa-Ni drone with 22-Shruti Just Intonation | [Open Tanpura →](https://wavweft.pages.dev/online-tanpura-shruti-box) |
| **Phonk Beat Maker** | C# Phonk Minor Scale Lock, 808 sub, cowbell sequencer & Punch FX | [Open Phonk →](https://wavweft.pages.dev/phonk-beat-maker) |
| **Slowed + Reverb Mashup** | 4-slot vocal flipper with speed/pitch links, DJ EQ crossover & Nightcore mode | [Open Mashup →](https://wavweft.pages.dev/slowed-reverb-vocal-mashup) |

---

## What Makes WavWeft v33 Different

### 1. Instant 0ms Sound Engines + Open Sampled Libraries
- **9 built-in offline Web Audio & AudioWorklet engines:** Analog Saw Lead, Warm Detuned Pad, Deep Sub Bass, FM Glass Bell, 8-Bit Square, Vocal/Choir Formant, 2-Op FM / Phase Distortion, Drawable Wavetable, and Karplus-Strong Sitar.
- **Dual-Layer Stack/Split, Mod Matrix, Arpeggiator** and live ADSR/XY filter pad.
- **Sampled libraries via `smplr` + local `CacheStorage`:** Splendid Grand Piano, Electric Pianos, 128 GM Soundfonts (`MusyngKite` & `FluidR3_GM`), 210+ vintage drum kits, Versilian VCSL Orchestra, Mallet, Mellotron, and Smolken double bass.

### 2. Deep Indian Classical Music Toolkit
- **10 Hindustani Raags** (Yaman, Bhairav, Bhupali, Bhairavi, Malkauns, Todi, Kafi, Desh, Darbari, Bihag) with emerald key highlighting, Sargam badges & **Scale Lock**.
- **22-Shruti Just Intonation** with signed cent deltas vs 12-TET and Scala **`.scl` import/export**.
- **Taraf Glow** sympathetic string resonance bank across *every* engine.
- **Meend ribbon** with Latch, **Kan**, **Andolan**, **Gamak**, **Murki**, and recordable spline glide loops.
- **Circular Taal Sequencer:** Dadra (6), Rupak (7), Keharwa (8), Jhaptaal (10), Ektaal (12), Teentaal (16), and 32-Step Double — with **Bol-to-Beat**, **Euclidean** rhythms, and 1-tap **Tihai** fills.
- **Jugalbandi Call-and-Response Coach** and **Falling-Notes Trainer** with Wait Mode.

### 3. AI Producer Agent, Voice & DJ Mashup Deck
- **Prompt AI Producer Agent:** Type plain-English prompts (Make / Remake / Remix) to adjust BPM, Raag, Taal, drum lanes, timeline, and FX with **1-tap Undo AI / `Ctrl+Z`**.
- **AI Lyric Voiceover & Vocalizer:** Optional public Edge-TTS / Kokoro endpoints with automatic offline formant vocoder fallback.
- **AI Co-Producer Stems:** Local 4-stem procedural remixes offline, plus optional user-initiated Colab/Gradio endpoints and safe-gated WebGPU MusicGen.
- **4-Slot Voice, Pitch-Blob & DJ Deck:** Auto-transient slicing, scale-snapped Pitch-Blob correction, Slowed+Reverb / Nightcore flips, 3-band DJ EQ crossover bounce, and **6 momentary Punch FX** (`1/8 Stutter`, `Vinyl Tape Stop`, `Slowed+Reverb Throw`, `Nightcore Pitch-Up`, `Bitcrush Scream`, `Reverse Suck-In`).

### 4. Local-First Sharing, Arranging & Exports
- **2D Multi-Bar Timeline Arranger** with Bezier automation.
- **Serverless `#p=v2` Remix URLs** with QR codes and FNV-1a lineage trees on [/explore](https://wavweft.pages.dev/explore).
- **WebRTC Live Jam & Phone Controller** for 2-player jamming or XY/tilt performance.
- **Exports:** Lossless `.WAV`, per-lane stem `.ZIP`, Standard `.MID`, `.dawproject` (Bitwig / Studio One / Reaper), `.JSON` backups, and fast-bounce audio-reactive social video clips.
- **Privacy-first:** Built-in synths, recording, and project autosaves stay local (`localStorage`, `IndexedDB`, `OPFS`). Only explicitly triggered cloud AI buttons send text prompts/lyrics externally. See the full [Privacy Policy](https://wavweft.pages.dev/privacy).

---

## Feedback, Bugs & Community

- **Report a Bug:** [Open a Bug Report](../../issues/new?template=bug_report.yml)
- **Request a Feature / Instrument / Raag:** [Open a Feature Request](../../issues/new?template=feature_request.yml)
- **Product Hunt:** [Join the discussion on Product Hunt](https://www.producthunt.com/products/wavweft-studio)
- **Megachef:** [View the gallery showcase on Megachef](https://megachef.ai/project/PGW8d6NOon)
- **Full Documentation:** [wavweft.pages.dev/guide](https://wavweft.pages.dev/guide)

---

## Changelog & Roadmap

- [CHANGELOG.md](CHANGELOG.md) — Release history from v21 through v33
- [ROADMAP.md](ROADMAP.md) — Upcoming improvements & ideas

## License / Notice

All WavWeft Studio documentation and screenshots in this repository are published for public reference and feedback. The WavWeft Studio web application source code is proprietary and **not** distributed in this repository. Open-source sampled instrument libraries used by the web app retain their respective upstream licenses (CC0 / MIT / upstream terms).

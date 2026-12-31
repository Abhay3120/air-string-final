# Air String

An interactive, browser-based virtual musical instrument that lets you draw glowing strings of light in mid-air and pluck them with your hands—or play directly with a mouse or touchscreen.

Inspired by [@alapanxart](https://www.google.com/search?q=https%3A%2F%2Fwww.instagram.com%2Freel%2FDhlTF3mprmZ%2F) on Instagram.

## Features

- **Webcam Hand Tracking (MediaPipe)** — Uses `@mediapipe/tasks-vision` (21-point hand landmarks for up to 2 hands) directly in the browser.
- **3-Finger Pinch to Draw** — Pinch your thumb, index, and middle finger together to anchor and stretch a new horizontal glowing string. Using three fingers keeps tracking steady if one finger slips.
- **Velocity-Sensitive Plucking** — Sweep any fingertip (or your mouse/finger) across a string to pluck it; faster movement plays louder and brighter with spark particles and damped wave vibration.
- **Length = Pitch & Live Pitch Bend** — Longer strings play lower notes, shorter strings play higher notes. Drag a string's glowing endpoint circle to stretch it and bend the pitch in real time while it rings.
- **Mouse / Touch Fallback** — Works immediately on load with a pre-loaded 6-string luminous chord, even without a webcam or camera permission.
- **Built-in Web Audio API Synth** — Zero external audio files required. Includes:
  - **3 Instrument Tones:** Grand Piano, Electric Piano, and Celesta Harp
  - **4 Scale Modes:** E Major, Chromatic, C Pentatonic, and Free Pitch
  - **Procedural Convolution Reverb** with adjustable mix slider
  - **Stereo Panning** mapped to each string's horizontal position
- **Single-File Setup** — Everything (HTML, CSS, JS, physics, and audio engine) lives inside `air_string.html`. No build step, bundler, or backend needed.

## How to Run Locally

Because webcam access (`getUserMedia`) and ES module imports require a secure context (`localhost` or `https://`), serve the folder with a quick local server instead of double-clicking the file directly:

```bash
# Using Python 3
python3 -m http.server 8000
```

Then open `http://localhost:8000/air_string.html` in a modern browser (Chrome, Edge, Safari, or Firefox).

> **Tip:** Opening `air_string.html` directly via `file://` still works for mouse/touch play, but browsers will block webcam hand tracking.

## Deploying on GitHub Pages

1. Push `air_string.html` (and optionally rename a copy to `index.html` for a clean root URL) and this `README.md` to your GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch** and select your main branch (`/` root).
4. Save and wait a minute—GitHub Pages serves over `https://`, so webcam hand tracking works out of the box.

## Controls

| Control | Action |
| :--- | :--- |
| **Enable / Stop Camera** | Starts or stops webcam feed and loads MediaPipe hand tracking |
| **Pluck / Draw** | Switch mouse/touch between strumming strings and creating new ones |
| **Tone Selector** | Choose between Grand Piano, Electric Piano, and Celesta Harp |
| **Scale Selector** | Lock string pitches to E Major, Chromatic, C Pentatonic, or Free Pitch |
| **Reverb Slider** | Adjust procedural room reverb mix |
| **Reset Chord** | Restore the default 6-string luminous chord |
| **Skeleton** | Toggle the 21-point hand landmark wireframe overlay |
| **Undo / Clear** | Remove the last string or clear the stage |
| **Sound On / Muted** | Toggle master audio output |

## Tech Stack

- **HTML5 Canvas** — 60fps glowing string rendering, damped wave animation, pointer trails, and spark particles
- **Web Audio API** — Harmonic oscillator synthesis, velocity-sensitive lowpass filters, stereo panning, and algorithmic reverb
- **MediaPipe Tasks Vision (`@mediapipe/tasks-vision@0.10.14`)** — Loaded dynamically via jsDelivr CDN when camera tracking is enabled

## Privacy

All webcam processing runs **locally in your browser** using MediaPipe. No video frames, audio, or hand-tracking data are uploaded or stored anywhere.

## Acknowledgments

- Concept inspired by **@alapanxart**'s Air String Instagram reel
- Hand tracking powered by **Google AI Edge / MediaPipe Tasks Vision**

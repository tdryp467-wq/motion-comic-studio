---
name: motion-comic-studio
description: Generates a self-contained single-HTML Motion Comic Studio from manga/comic PDFs or page images, featuring custom instrumental BGM via Lyria (balanced volume, pre-start intro, post-end fade-out tail, and auto-ducking), pre-embedded anime-style character & narrator AI TTS voices (including multi-speaker voice maps for seamless speaker swapping without an API key), precise speech-bubble contour extraction and speaker detection (mouth/tail-based), outer-only neon contour highlighting, panel-safe camera framing & zoom animations, hybrid large-PDF drop-to-launch Canvas mode, speaker reassignment & high-quality TTS regeneration, manual 8-handle box adjustment, sticky top playback controls, and synchronized video recording with a centered download modal. Use when the user asks to turn a manga, comic, or webtoon into a motion comic or video with voices, BGM, and speech-bubble effects.
---

# Motion Comic Studio

A Gemini Skill that builds a standalone, single-file HTML **Motion Comic Studio** from manga/comic PDFs or page images—running entirely in the browser with zero external build steps.

## When to Use

- Converting a manga/comic PDF or page images into an interactive motion comic and downloadable video.
- Building a browser-based player/recorder that synchronizes speech-bubble neon highlights, panel-safe camera zoom, character/narrator AI voices (TTS), and custom Lyria BGM.
- Improving bubble detection, camera framing, voice consistency, BGM ducking, or video recording in an existing HTML motion comic tool.

## Steps

### 0. Detect Language & Reading Order (Always Do This First)

- **Comic language:** Detect `comicLang` (BCP-47, e.g. `en-US`, `ja-JP`, `ko-KR`) from the dialogue and use it for the TTS `language_code`, browser voice selection, and `utterance.lang`. Do not translate dialogue unless asked.
- **UI language:** Show every button, heading, toast, and modal in the language the user wrote their request in (`uiLang`).
- **Reading order:** Set `readingDirection` (`rtl` | `ltr` | `vertical`). Japanese manga is normally `rtl`, Western comics `ltr`, and vertical-scroll webtoons `vertical`. Translated manga often stays `rtl`, so judge by panel layout and dialogue flow, not by language alone. Sort by panel, then by bubble within each panel, and save that order in `DEFAULT_PAGES`.
- Provide "Dialogue language" and "Reading order" controls in Settings. Re-sort when the reading order changes, but never overwrite a manual order without confirmation.

### 1. Direct PDF/Image Analysis & Hybrid Launch (Light PDF = Full Auto / Large PDF = Canvas Drop-to-Launch)

Automatically choose the optimal workflow based on whether the attached PDF/images can be loaded directly—**never forcing the user to split, compress, download, and re-upload**.

- **Route A (Full Auto Mode — PDF loads normally):**
  - Parse all pages directly, embedding initial scripts, coordinates (`DEFAULT_PAGES`), and lightweight JPEG base64 Data URIs directly into the HTML. **Never ask the user to re-attach the PDF after opening the studio.**
  - Pre-generate Lyria BGM and all character/narrator TTS audio and embed them into the HTML so playback and recording work immediately with zero API key required.

- **Route B (Canvas Drop-to-Launch Mode — PDF exceeds upload/sync limits):**
  - Launch a self-contained single-HTML studio directly in Canvas where dropping the PDF renders all pages in-browser via PDF.js and enables full editing, playback, and recording on the same screen.
  - Support optional in-browser API keys (stored locally) for Gemini Vision bubble/text extraction and Gemini/local TTS, while working cleanly out-of-the-box with manual scripts, browser TTS, and built-in/Web Audio BGM.

- **Precise Speech Bubble Contour Extraction & Speaker Identification:**
  - **With Image Generation Masking (`image_gen:generate_image`):** Generate a flat 2D binary mask filling only speech bubbles and narration boxes (including tails and connected bubbles) with pure green (`#00FF00`) against pure black (`#000000`), then extract fine polygon `points` via OpenCV (`cv2.findContours` + `cv2.approxPolyDP`).
  - **OpenCV Object Extraction (when direct image reference isn't available):** Avoid large `MORPH_CLOSE` operations that break thin black bubble borders. Extract independent connected components (`cv2.connectedComponentsWithStats`) from high-brightness/low-saturation regions (`gray > 225 & sat < 35`), fill text holes with `RETR_EXTERNAL`, and dilate outward by border thickness (~3px). Snap rectangular narration boxes with `cv2.boundingRect`.
  - **Speaker Identification:** Match each bubble's tail direction / proximity to the speaking character's mouth. Assign rectangular boxes and background captions to the Narrator.
  - Store `id`, `speaker`, `emotion`, `text`, `shape` (`oval` | `rect`), `box_2d` (`[ymin, xmin, ymax, xmax]`), fine `points`, and **enclosing panel rectangle `panel_box_2d`** (0–1000 normalized integers) for every item.

### 2. Custom Instrumental BGM via Lyria (Intro, Auto-Ducking & Outro Tail)

- Generate theme-matched **instrumental-only** BGM via `music_gen:generate_music` (avoiding restricted medical/sensitive keywords; describe musical mood and instrumentation).
- Compress to lightweight MP3 (e.g., 64kbps) with `ffmpeg` and embed as base64 `data:audio/mpeg;base64,...`, with a UI button to swap BGM (MP3/WAV/M4A) and a Web Audio ambient fallback.
- Route through Web Audio API (`AudioBufferSourceNode`, `loop = true`) -> `bgmGainNode` -> both `audioCtx.destination` and `recordAudioDest`.
- **Balanced Volume & Auto-Ducking:** Default BGM volume **50% (`0.50`)**, auto-ducking ratio **55% (`0.55`, ~27.5% effective during speech)** using smooth `setTargetAtTime` transitions.
- **Pre-Start Intro & Post-End Outro Tail:**
  - **Intro (default `2.5s`, adjustable `0–5s`):** Smooth fade-in (~0.45s) at base volume before the first line begins and ducks.
  - **Outro Tail (default `3.0s`, adjustable `0–6s`):** Return camera to full-page view and restore BGM volume after the final line, then smoothly fade out (`linearRampToValueAtTime`, ~1.2s).

### 3. Outer-Only Neon Bubble Highlight & Panel-Safe Camera Framing

- **Outer-Only Neon Contour:** Clip outside the bubble using `ctx.clip('evenodd')` with the page outer rect + bubble path so interior text stays 100% crisp and unobstructed.
- **Recording-Safe Multi-Layer Glow:** Do not rely on `ctx.shadowBlur` (which can drop frames under `captureStream(30)` + `evenodd` clipping). Draw multi-pass translucent strokes with stepped widths/alphas plus a colored outer border and thin white core highlight with subtle pulsing.
- **Panel-Safe Camera Framing:** Never zoom directly onto a speech bubble center (which crops character faces/art). Frame around `panel_box_2d` using:
  `fitScale = Math.min(1 / (pw * 1.12), 1 / (ph * 1.12))` capped by user max zoom (default `1.15x`, range `1.00x–1.35x`). Clamp camera bounds to the page and apply the same transform to both artwork and neon contours.

### 4. Gemini Vision Re-Detection & Manual 8-Handle Adjustment

- Use standard `box_2d: [ymin, xmin, ymax, xmax]` (0–1000) and `shape: "oval" | "rect"` to prevent x/y inversion, applying `state.detectPadPct` (default `+12%`) and saving to `localStorage`.
- Provide interactive Canvas drag-to-move, **8-direction resize handles**, live neon preview, per-card quick-adjust buttons, shape toggle (with `padPct = 0`), reset, and JSON import/export.

### 5. Pre-Embedded Anime-Style AI Voices & Consistent Speaker Swapping

- Pre-generate TTS for **all character and narrator lines** via `text_to_speech:generate_speech` (`language_code: comicLang`; one fixed preset voice per character such as `Leda`, `Orus`, `Aoede`, `Fenrir`, `Puck`, `Zephyr`, with `Charon` for the narrator; `style` matched to each line's emotion), compress to 48kbps mono 24kHz MP3 via `ffmpeg`, and embed as a **speaker-keyed map** `EMBEDDED_VOICES = { itemId: { speakerName: "data:audio/mpeg;base64,..." } }`.
- **Pre-embed alternate voices for main cast swaps** so switching speakers in the studio keeps the exact same AI voice as other scenes without needing an API key.
- Enable narrator speech by default (`readNarrator: true`) with a toggle in Voice Settings.
- **Voice Resolution Priority on Speaker Change / Regenerate:**
  1. External TTS (if API key or local TTS URL like VOICEVOX / Style-Bert-VITS2 / OpenAI-compatible endpoint is configured), preserving unified `geminiVoice` + `stylePrompt`.
  2. Embedded speaker-keyed AI voice (`EMBEDDED_VOICES[item.id]?.[item.speaker]`) when `item.text === originalText`.
  3. Silent fallback to `window.speechSynthesis` (selecting natural neural voices that match `comicLang`, avoiding robotic pitch extremes)—**never show an API-key error modal**.

### 6. Sticky Top Playback Bar, Synced Video Recording & Single-HTML Architecture

- Place Play All, Play From Here, Play Page, Stop, and Page Navigation in a sticky top bar (`position: sticky; top: 0`).
- Record via `MediaRecorder` combining `canvas.captureStream(30)` and Web Audio `MediaStreamDestination` (MP4 preferred, WebM fallback with FFmpeg tip). Use a `33ms` heartbeat timer + immediate `renderStage()` / `videoTrack.requestFrame()` on line changes to prevent dropped frames.
- Display a **centered download modal** with a prominent download button upon recording completion.
- Wrap `localStorage` in `try/catch`, avoid `alert()`/`confirm()`, and use a responsive 2-column layout (collapsing to 1 column under `1060px`).

## Gotchas

- **Avoid inaudible BGM:** Keep default BGM at 50% × 55% ducking (~27.5% effective) with intro/outro tails.
- **Prevent cropped artwork:** Always frame via `panel_box_2d`, never raw bubble centers.
- **No upload round-trips for large PDFs:** Launch the drop-to-launch Canvas studio immediately.
- **Preserve thin bubble borders in OpenCV:** Use connected components + `RETR_EXTERNAL`, not heavy `MORPH_CLOSE`.
- **Avoid `shadowBlur` disappearing in recordings:** Use multi-layer translucent strokes + 33ms heartbeat.
- **Keep speaker voices consistent:** Use `{ itemId: { speaker: dataUri } }` and check both `item.speaker` and `item.text === originalText`.
- **Never show API-key error modals in Canvas:** Fall back gracefully to embedded or browser speech.
- **Avoid stale coordinates:** Bump the `STORAGE_KEY` version whenever the coordinate format changes, or old `localStorage` data will override the new presets.
- **Avoid vocals in BGM:** Always request instrumental-only music; vocals compete with the dialogue.
- **Keep the HTML small:** Never embed uncompressed WAV. Use 64kbps MP3 for BGM and 48kbps mono MP3 for voices.

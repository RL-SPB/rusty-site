# AGENTS.md

A tiny, dependency-free "retro corporate messenger" demo. Keep it self-contained and minimal.

## Files
- `triffid_voicemail.html` — the entire app: markup, CSS, and vanilla JS in one file. No build step, frameworks, or external libraries.
- `config.json` — server config with a section per mode: `{ "office": { "voicemailFile": "..." }, "military": { "voicemailFile": "..." } }`. A flat `voicemailFile` still works as a fallback. The page polls every 3s and swaps audio when the active mode's filename changes.
- `example.wav` — sample voicemail audio.

## Behavior to preserve
- Two modes: `office` (default, corporate grey/blue) and `military` (olive green); switch buttons store mode in `?mode=` via `history.replaceState` without reloading, and load that mode's voicemail.
- Short synthesized "new message" beep on load (Web Audio); click the voicemail card to play the audio.
- Look: old corporate UI, main-color buttons, white outlines, as little CSS and markup as possible.

Serve over HTTP (config is fetched via `fetch`, so `file://` won't work).

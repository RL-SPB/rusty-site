# AGENTS.md

A tiny, dependency-free "retro corporate messenger" demo. Keep it self-contained and minimal.

## Files
- `triffid_voicemail.html` — the entire app: markup, CSS, and vanilla JS in one file. No build step, frameworks, or external libraries.
- `config.json` — server config with a section per mode: `{ "office": { "voicemailFile": "...", "conversations": ["..."] }, "military": { ... } }`. A flat `voicemailFile` still works as a fallback. The page polls every 3s and re-applies changes without a full reload.
- `example.wav` — sample voicemail audio.

## Layout / behavior to preserve
- Mode + kiosk buttons live in a fixed top-right panel, collapsed to a small square until the toggle is clicked.
- Left side: static conversation list whose names come from config, separate per mode. Right side: the currently open conversation, empty except for the voicemail shown as a single message.
- Two modes: `office` (default, grey/blue) and `military` (olive); switching is instant (no CSS transitions) and stored in `?mode=` via `history.replaceState`.
- Short synthesized "new message" beep on load and a synthesized "tu-dum" cue when polling detects a new voicemail filename in config (Web Audio, context unlocked on first gesture); click the voicemail message to play the audio.
- `kiosk` button enters fullscreen + Pointer Lock (cursor hidden/frozen on desktop); Esc exits. Controls while locked: ←/→ or 1/2 switch mode, ↑/↓ switch conversation, P/Enter/Space plays the voicemail. Touch devices have no Pointer Lock, so the kiosk uses swipe-to-switch and tap-to-play instead.
- Look: old corporate UI, main-color buttons, white outlines, as little CSS and markup as possible.

Serve over HTTP (config is fetched via `fetch`, so `file://` won't work).

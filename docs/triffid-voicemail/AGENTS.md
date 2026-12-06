# AGENTS.md

A tiny, dependency-free "retro corporate messenger" demo. Keep it self-contained and minimal.

## Files
- `triffid_voicemail.html` — the entire app: markup, CSS, and vanilla JS in one file. No build step, frameworks, or external libraries.
- `config.json` — server config with a section per mode. `conversations` is a dictionary of dialog configs keyed by name: `{ "office": { "voicemailFile": "...", "conversations": { "Front desk": { "voicemail": true, "messages": [ { "from": "Dana", "time": "10:02", "text": "...", "mine": true } ] } } } }`. Only the dialog with `"voicemail": true` shows the voicemail card; the others show their messages. Optional `"notifyEverySeconds"` (top level or inside a mode, default 60 in code) sets the repeat interval; a per-mode value wins; `-1` disables repeats. A flat `voicemailFile` and the legacy array of names still work. The page polls every 3s and re-applies changes without a full reload.
- `sounds/example.wav` — sample voicemail audio. `voicemailFile` values in config are bare filenames resolved into `sounds/`; explicit paths or URLs are used as-is.

## Layout / behavior to preserve
- Mode + kiosk buttons live in a fixed top-right panel, collapsed to a small square until the toggle is clicked.
- Left side: static conversation list whose names come from config, separate per mode. Right side: the currently open conversation shows its configured messages; the voicemail appears only in the one dialog marked with `"voicemail": true`. Initial load and mode switch open that voicemail dialog; switching chats shows the other dialogs' messages.
- Three modes: `office` (default, grey/blue), `military` (olive), and `science` (white/blue); switching is instant (no CSS transitions) and stored in `?mode=` via `history.replaceState`.
- Short synthesized "new message" beep on load and a very loud synthesized "tu-dum" cue (square waves, low-pass + soft clip at full level) when polling detects a new voicemail filename for the active mode only — changes to the other mode's config entry are ignored (Web Audio, context unlocked on first gesture). The cue repeats every `notifyEverySeconds` (default 60s in code, configurable in config) until that voicemail is played; `-1` plays the change cue once with no repeats. Clicking the voicemail message (or P/Enter/Space in kiosk) starts playback and stops the repeats.
- The voicemail card has an expand/minimize control: it fills the whole viewport with no edge gap and hides the rest of the UI. The active conversation title stays visible in the top-left corner and is not clickable; clicking anywhere else in that full-screen view plays the voicemail. The same button (icon switches ⤢/⤡) or `F` in kiosk returns to conversation mode.
- `kiosk` button enters fullscreen + Pointer Lock (cursor hidden/frozen on desktop); Esc exits. Controls while locked: ←/→ or 1/2 switch mode, ↑/↓ switch conversation, P/Enter/Space plays the voicemail, F toggles the expanded voicemail. Touch devices have no Pointer Lock, so the kiosk uses swipe-to-switch and tap-to-play instead.
- Kiosk guards: text selection, dragging and the right-click context menu are disabled everywhere on the page.
- Look: old corporate UI, main-color buttons, white outlines, as little CSS and markup as possible.

Serve over HTTP (config is fetched via `fetch`, so `file://` won't work).

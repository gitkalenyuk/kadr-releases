# Changelog

What changed in the latest version of Kadr. More on the official website: https://kadr.uk/

## [1.2.6] - 2026-12-01

### Added

- **Antigravity CLI & live subscription limits**: Connect Antigravity CLI, choose models and reasoning effort for the main agent and helpers, and let the assistant search YouTube through Antigravity. The AI chat's limits bar now tracks Antigravity's 5-hour and weekly quotas live (automatically switching between Gemini/Orchestrator and Claude/GPT pools), showing this run's usage, this project's usage, and a video forecast.
- **Native 4K project canvases**: Create `16:9` (`3840×2160`) and `9:16` (`2160×3840`) timelines from Home, switch between 1080p and 4K in the Player or Inspector, and export 4K projects in 4K by default.
- **Channel music source controls**: Allow or block each music source explicitly per channel profile (Local & YouTube Audio Library, Kadr's generated music, Epidemic Sound, free online music), even with no pinned folders. AI agents no longer change or replace existing timeline music unless you ask.
- **Editable bug-report attachments**: Add or replace the project file, AI chat, logs, system diagnostics, and screenshots when editing a bug report that has not been opened yet.
- **Multilingual template search & «Universal» category**: Expanded template search across Ukrainian, Russian, and English terms with a dedicated «Universal» category in the library.

### Fixed

- **Cleaner watermark & logo removal without extra tracks**: Watermark covers now stay inside each clip with **0 extra timeline tracks**, a clean-background guard so empty scenery is never blurred, four explicit modes (**Crop + frames** default, **Crop only**, **Spot blur**, **Off**), and complete opt-out when turned off.
- **Helper concurrency & stability**: Parallel helper count strictly respects your «max at once» limit, eliminating overload crashes during parallel runs.
- **Editor responsiveness & compatibility**: Smoother timeline playhead and scrolling responsiveness, smaller installers and binaries, and cleaner compatibility on Windows and macOS.

## [1.2.3] - 2026-11-24

### Added

- Long videos in parts: the brief's «Length» is now a slider (seconds to hours) with «Split into parts» — minutes per part and how many AI agents work at once. The AI prepares the script, narration and style first, then every agent edits only its own part (the one that finishes takes the next), and one agent checks the whole video at the end and adds the sound, music and captions for all of it.
- Clean found footage: Kadr finds other channels' text in found videos (logos, tickers, lower thirds, subtitles, clocks), follows it as it moves, zooms in slightly, crops it out, strongly blurs what is left or puts a text-heavy clip into a frame template with your own caption, then checks again — the AI can't export while foreign text is still readable. On by default for the AI (Settings → Footage); by hand: right-click a clip → «Clean found footage».
- Expand any panel to the whole window — library, player, inspector, timeline or the AI chat: the button in its corner, a double-click on its header or Ctrl+Shift+F; Esc brings it back.

### Fixed

- Pop-ups no longer jump or close while you drag their sliders (the brief's template shares, anchored graphics and others).
- The AI panel's edge can be grabbed and dragged again; double-click returns its usual width. Every panel divider is easier to catch.
- The «Big job» estimate card can be closed (its ✕ was pushed off the panel) and stays closed for the chat.
- The timeline toolbar no longer pushes «Hide timeline» out of the window when the AI panel is docked.

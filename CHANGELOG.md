# Changelog

What changed in the latest version of Kadr. More on the official website: https://kadr.uk/

## [1.2.7] - 2026-12-02

### Added

- **Experimental token & context optimization**: Reduce AI subscription quota usage across Claude Code, Antigravity CLI, Codex, Gemini CLI, and OpenCode via four independent opt-in controls under **Settings → Experimental → Token & context optimization** (all off by default): session rotation with compact structured handoffs, prompt caching & deduplicated system/MCP instructions, compact tool outputs & downscaled preview images, and slim specialized helper roles (vision check, footage, templates, audio, section) plus helper-model routing for split-into-parts runs.
- **Proxy pool for footage sources & yt-dlp**: Configure HTTP, HTTPS, SOCKS5, and SOCKS5h proxies under **Settings → Footage → Proxy pool** with OS-encrypted credential storage, one-click latency/connectivity tests, automatic failover/rotation, and per-source or yt-dlp-specific routing.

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

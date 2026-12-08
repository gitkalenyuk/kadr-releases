# Changelog

What changed in the latest version of Kadr. More on the official website: https://kadr.uk/

## [1.2.9] - 2026-12-08

### Fixed

- **MCP HTTP gateway & long-operation stability**: Fixed MCP HTTP gateway response framing (`InvalidHTTPResponse`) and added SSE keep-alive progress pings during long tool calls (imports, footage cleaning, 3D rendering, TTS, exports) so AI sessions do not drop mid-task.
- **Memory relief & non-blocking media pipeline**: Released cached map geodata, GPU LUT/graphic/video/plane caches, and unused Go heap under RAM pressure and after export; moved footage imports and clip cleaning off global project locks with queue backpressure.
- **OpenSpeaker `tts.voice.add` & keyboard layout hotkeys**: Verified OpenSpeaker server health before saving custom voices with clear error reporting; resolved keyboard shortcuts reliably across Cyrillic and Latin layouts via `e.key` + `e.code` fallback.
- **Final Polish & 3D edit assembly**: Fixed `edit.assemble` target resolution, Stage/3D blueprint registration, clip-wrap motion cleanup, and graphic timing alignment.

### Improved

- **Antigravity quota efficiency**: Compacted helper prompts, added compact contact-sheet frame inspection (`preview.contact_sheet` `times` parameter with adaptive downscaling), trimmed MCP tool outputs, and removed duplicate instructions to reduce weekly quota burn.

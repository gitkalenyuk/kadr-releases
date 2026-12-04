# Changelog

What changed in the latest version of Kadr. More on the official website: https://kadr.uk/

## [1.2.8] - 2026-12-04

### Added

- **Native Go 3D Modeling & Studio Rendering («3D Models»)**: Built-in Go PBR 3D engine with 32 animated presets (gears, jet turbine, AI microchip, rocket, quantum core, DNA helix, golden coins, extruded Cyrillic/Latin 3D text), `.glb` import, CSG booleans, 5 studio lighting rigs, Explode & Wireframe sliders, and a live 3D Pipe-DSL script editor inside the Inspector plus dedicated Brief & Library controls.
- **304 3D Stage Blueprints & Custom `user.*` Templates**: Browse 304 built-in 2.5D/3D Stage scenes (including 24 new PBR 3D-model blueprints) with animated hover previews, drag-and-drop to the timeline, topic-matched **Auto-OK** selection, and AI-authored reusable `user.*` Stage templates.
- **Final Polish pass («Шліфування» / `/шліфуй`)**: Optional last-pass checkbox in the AI Brief (and `/шліфуй` or `/polish` in AI chat) that runs after assembly to tighten shot pacing, sync titles and captions to spoken words, swap weak stock imagery for relevant visuals or AI art, balance music ducking, verify transitions, and run QA.

### Fixed

- **Ukrainian Brief label for Polish**: Disambiguated `"Polish@@brief"` from the language name so the Final Polish toggle displays as **«Шліфування»** instead of «Польська», and unified conflicting Stage/motion keys across all 11 supported languages.

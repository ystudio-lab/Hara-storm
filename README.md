# Hara Storm — عاصفة الحارة

PS1-style 2.5D Egyptian tactical squad shooter — single-file HTML5 Canvas build (Yousry Studio).

- `index.html` — the whole game (480x270, keyboard/mouse, gamepad, mobile touch)
- `spritesheet.png` — character & prop art (procedural fallback if missing)
- `bg_vehicles.png` — Stage 1-1 alley + Stage 1-6 highway backgrounds and chase vehicles

Static site: deploys to Vercel with no build step. Add `?unlock` to the URL to open all stages.

## Audio
All SFX and the tabla/oud music are procedural (Web Audio). Optional voice lines — drop next to `index.html`: `wali_al_neam.mp3`, `abou_douma.mp3`, `seksak.mp3`, `squad_tea.mp3`, `squad_switch.mp3` (silently skipped if missing). `M` or the speaker button mutes.

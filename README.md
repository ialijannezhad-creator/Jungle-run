# Jungle Run 4x4 — Offroad Championship

A mobile-friendly Three.js off-road racing game with five handcrafted biomes, a 3D garage, career progression and touch controls.

## Play

Open `jungle-run-4x4-five-biomes.html` from a local web server or static host. Keep the `assets/` directory beside the HTML file so the bundled audio can be loaded. A quick local option is `python3 -m http.server 8000` from the repository folder, then open `http://localhost:8000/jungle-run-4x4-five-biomes.html`.

## Current feature set

- Five tracks: Jungle Run, Redstone Canyon, Alpine Switchback, Dune Crossing and Mangrove Delta.
- 20 vehicle configurations with distinct proportions, body styles, model-specific kits and progression prices.
- Separate Garage panels for vehicles, performance upgrades, paint finishes, wheel styles and expedition accessories.
- 3D showroom with auto-rotation, drag-to-orbit preview and smooth vehicle selection transitions.
- Career upgrades affect acceleration, top speed, grip, braking, steering response and ride height.
- Local recorded audio: six engine profiles, five biome ambience mixes, terrain-adaptive tire/skid playback, water and landing effects, and screen-specific music.
- Master, music, engine, effects and environment volume controls plus mute; settings persist locally.
- Existing AI navigation and race progression are preserved. Three rival body styles have different proportions, wheelbases, cabins and accessories.

## Controls

Keyboard: A/D or ←/→ to steer; W/↑ to accelerate; S/↓ to brake. On touch screens use the on-screen steer, brake and gas buttons.

## Audio credits

See [`AUDIO_ASSET_NOTES.md`](AUDIO_ASSET_NOTES.md) for the recorded CC0 audio sources and per-file provenance. All runtime audio paths are local under `assets/audio/`; no required sound is fetched from a third-party streaming URL.

## Validation

The game script is syntax-checked and a Playwright smoke test checks startup, the 20-car garage, customization persistence, audio settings, audio asset requests and a short race timer run. See `.github/workflows/browser-smoke.yml` and `tests/smoke.mjs`.

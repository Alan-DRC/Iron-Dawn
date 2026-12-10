# IRON DAWN — Browser Tactical FPS (Three.js)

A complete, playable military FPS inspired by modern AAA shooters, built with **HTML5 + CSS3 + JavaScript + Three.js (WebGL)**,
the **Web Audio API**, the **Pointer Lock API** and **touch events** (mobile). All art and sound are generated procedurally —
no external assets are required.

## Run locally
```bash
npm install
npm run dev        # development server
npm run build      # production build -> dist/index.html (single self-contained file)
```
Open the dev URL (or `dist/index.html`) in a modern desktop or mobile browser.

## Gameplay loop
Main menu → choose difficulty → choose squad size (SOLO / DUO / TRIO / SQUAD) → choose companions → loadout → DEPLOY →
fight escalating enemy rounds → earn individual match points → use the in-world Field Armory → call airstrikes or temporary reinforcements → final scoreboard at round 20 or defeat.
Persistent profile cash, owned starting weapons, loadout, settings, statistics and debug unlock state use `localStorage`; match points are separate and reset on a new deployment.

## Controls
Desktop: WASD move · Mouse aim · LMB fire · RMB ADS · R reload · 1/2/3 or Q/wheel switch · Shift sprint · C crouch · Space jump ·
**hold E** (looking at a downed teammate) revive · **F** at the supply station opens the Field Armory · Tab scoreboard · Esc/P pause.
Mobile: floating left joystick (push fully to sprint), right-side drag to look, dedicated FIRE / ADS / RELOAD / JUMP / CROUCH / SWAP /
REVIVE / ARMORY buttons, scoreboard + pause buttons. Button size is adjustable in Settings. Landscape is required.

## Project structure (`src/game/`)
| File | Purpose |
|---|---|
| `config.js` | weapons, difficulties, rosters, enemy types, save data |
| `game.js` | renderer, main loop, match lifecycle, ballistics/hit registration, revive system, spawning, scoring |
| `world.js` | map generation (merged static geometry, instancing), colliders, raycasting, A* nav grid, cover points |
| `soldier.js` | soldier models, name tags (blue **BOT** label), hit volumes, downed/dead state |
| `ai.js` | enemy brain (patrol/investigate/combat/cover/flank/search) and companion brain (follow/combat/cover/revive) |
| `player.js` | FPS controller, recoil, ADS, reload, weapon switching, revive interaction |
| `weapons.js` | procedural weapon models + viewmodel animation (ADS alignment is computed from each model's real sight line) |
| `effects.js` | pooled GPU particles, tracers, decals, flash light |
| `audio.js` | layered procedural Web Audio: weapon reports, foley, voices, ambience, UI, speech callouts |
| `input.js` | keyboard/mouse/pointer lock + mobile touch controls |
| `ui.js`, `style.css` | menus, store, settings, stats, HUD, minimap, scoreboard, pause, results |
| `menuScene.js` | animated 3D menu background and weapon/character thumbnails |
| `textures.js` | procedural canvas textures |

## Notes
- **Iron sight / crosshair fix**: each weapon model exposes its sight-line height and rear-sight position; the ADS pose is derived from those
  numbers, the viewmodel is rendered by a separate camera (no wall clipping), sights are thin open-notch/holo frames that keep the centre
  of the view clear, and the hip crosshair fades out while aiming.
- **Difficulty** changes AI behaviour (reaction time, accuracy, cover usage, flanking, intel sharing, search time; companion spacing,
  cover use, revive timing/safety), not enemy health or damage.
- Hit detection uses analytic ray casting against AABB colliders and soldier hit volumes (head sphere + torso box).

## Update notes
- Round-based survival: round 1 starts with 10 hostiles; later rounds add 3 hostiles each. Clear all enemies to advance.
- Enemy spawns validate squad sightlines and use concealed spawn lanes; if no safe lane is available, spawning waits rather than using a visible fallback.
- Field Armory is located at the south supply point. Use **F** on desktop or the **ARMORY** touch button nearby.
- Match points are individual: player and each bot earn and spend their own points. Bots purchase weapon upgrades and attachments between rounds.
- Airstrikes and 180-second reinforcements are available at the Field Armory. The final five active hostiles receive through-wall markers.
- The Settings → DATA → DEBUG button accepts the project debug key and enables unlocked equipment, unlimited match points/ammunition, and player invulnerability.
- Firearm audio remains synthesized and layered with the Web Audio API; the supplied project contained no licensed real-world firearm recordings, so none were added.

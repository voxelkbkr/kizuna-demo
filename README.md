# KIZUNA NYC — 4v4 Panoramic Pod Vertical Slice

A standalone browser demo inspired by *Mobile Suit Gundam: Senjou no Kizuna* (戦場の絆):
first-person panoramic-pod cockpit, 4v4 AI skirmish on a procedural New York City map,
heavy boost movement and the melee / tackle / quick-step combat triangle.

## Run it

Serve the folder (ES modules + importmap need http, not `file://`):

```sh
cd ~/workspace/kizuna-nyc
python3 -m http.server 8000
# open http://localhost:8000/
```

Click **SORTIE** — the mouse is captured (pointer lock). Esc pauses.
The only external dependency is Three.js from the jsDelivr CDN (importmap);
everything else — city, suits, HUD, SFX — is procedural/generated in the one file.

## Controls

| Input | Action |
|---|---|
| W A S D / Mouse | Move / look (wide-FOV pod camera, FOV kick on boost) |
| Shift | Boost-dash (drains boost; empty = overheat lockout until 35%) |
| Space | Jump, hold to hover (drains boost) |
| LMB | Main weapon (beam spray gun, 30-round mag, auto-reload) |
| G or 2 | Sub weapon (bazooka — travel time + splash) |
| F or RMB | Melee combo — press again inside the timing window to chain hits 2 and 3; 3rd hit knocks down |
| R / V / MMB | Tackle — shoulder charge; interrupts an opponent's melee and knocks down |
| Q / E or double-tap A/D | Quick-step evade (i-frames, cancels enemy melee tracking) |
| Tab | Cycle lock-on (auto-locks nearest enemy in your front cone) |
| C | Toggle pod cockpit / chase camera |
| Touch | Left stick, drag right side to look, FIRE/BOOST/JUMP/MELEE buttons |

**Combat triangle:** melee combo beats standing and shooting · tackle interrupts melee ·
quick-step evades both. **Win/loss:** each destroyed suit drains its team gauge by suit
cost (GM/Zaku 15, Ground Type/Gouf 19); gauge at zero loses. 4:00 timer, gauge decides ties.

## What's inside

- **Cockpit/HUD** — curved canopy frame (SVG) with struts and consoles, vignette, boost
  speed-lines, top-centre tactical radar (all 8 suits + lock-on sightlines), team gauges,
  boost/overheat bar, weapon cooldowns + melee-chain pips, screen-space lock-on reticle
  with range and target HP, enemy-lock warning, centre messages, hit-stop and screen shake.
- **Suits** — articulated procedural Three.js rigs (no GLB assets were reachable:
  `sliuuu/ms-arcade` returns 404 for the connected `voxelkbkr` GitHub account, and the
  accessible repos contain no `.glb` files; `docs/ms-arcade-3d-bridge.md` confirms the
  existing MS-Arcade-3D rigs are procedural JS). GM (white/red, green visor, shield,
  beam saber), Gundam Ground Type (blue trim, chest cannon, container backpack),
  Zaku II (green, mono-eye that tracks its target, spiked shoulder shield, hoses,
  heat hawk), Gouf (blue, mono-eye, heat rod, finger guns, heat sword).
  Walk cycle, gun-raise, melee chops, boost flames, knockdown/get-up are all procedural.
- **GLB path** — drop a `.glb` onto the page to replace your suit (Shift-drop replaces the
  locked enemy; auto-scaled to suit height), or place `assets/gm.glb`, `assets/ground.glb`,
  `assets/zaku.glb`, `assets/gouf.glb` beside `index.html` and they load automatically.
  Absent/failed GLBs silently fall back to the procedural rigs. Zero local assets required.
- **AI** — per-suit state machine (advance / strafe-orbit / cover behind buildings when
  reloading or low HP / melee rush), burst fire with skill-based inaccuracy, bazooka use,
  boost approaches, hops, and reactions: tackle vs your melee, quick-step evades.
- **City** — procedural Manhattan-style grid: instanced buildings with canvas-generated
  emissive window textures, two open plazas, street lamps, parked cars, barriers,
  distant skyline, fog and one shadow-casting sun. AABB collision + line-of-sight checks
  against buildings drive cover, lock loss and projectile impacts.
- **Audio** — all SFX synthesised with Web Audio (beam, gunfire, bazooka, melee whoosh/clang,
  tackle thud, explosions, lock/warning beeps, boost noise loop). No audio files.
- **Performance** — instanced buildings/props, capped pixel ratio (1.75), pooled particles,
  single 2048px shadow map that follows the player.

## Architecture notes

One file, organised in commented sections: audio → map → mecha rigs → particles/projectiles
→ units → game state → combat → AI → physics/animation → input → lock-on → HUD → main loop.
Units are plain objects (position = group position, velocity, yaw, timers) updated with
semi-implicit Euler at display rate with clamped dt; melee hit-stop scales dt briefly.
`window.__kizuna` exposes units/game/scene for console tinkering and automated tests.

## Known limitations

- GLB models from ms-arcade could not be accessed (see above), so shipped suits are
  procedural; GLB replacement is supported but untested against the real ms-arcade rigs
  (scale/orientation may need a tweak — models are auto-scaled to 9.2 units tall, feet at y=0,
  assumed to face −Z).
- AI pathing is steering + building repulsion, not navmesh; suits occasionally scrape corners.
- Restart reloads the page. No multiplayer, no suit select, one map, one loadout per suit.
- Touch controls are functional but basic; desktop keyboard + mouse is the primary target.

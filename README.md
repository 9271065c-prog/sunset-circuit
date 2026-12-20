# Sunset Circuit

An original arcade flight game built for make.fun's "Make the best flight game" bounty.

Thread twelve golden rings over a sunset coast — farmland, a winding river, hills in the
east and the sea in the west — then bring the aircraft home and land on the lit runway
before dark. Every ring adds time and points; a gentle touchdown on the strip banks a
landing bonus.

## Play

```sh
node serve.ts
# open http://localhost:8080
```

Or open `game/index.html` directly in a desktop browser. The game is one self-contained
HTML file: no build step, no network requests, no external assets. All art is drawn with
Canvas 2D polygons and all sound is generated with WebAudio oscillators.

## Controls

- **Arrows / WASD** — pitch and bank
- **Shift / Ctrl** or **mouse wheel** — throttle
- **Hold mouse** — steer toward the pointer
- **Space** — boost
- **C** — chase / cockpit camera
- **P** — pause · **M** — mute · **Enter** — start / restart

## Layout

- `game/index.html` — the whole game (terrain, aircraft, HUD, instruments, sound)
- `main.ts` — Node 22 entry program: copies `game/` and `screenshots/` to `/output`
  (`MAKEFUN_OUTPUT_DIR` locally) and writes `dossier.json` via the vendored library
- `vendor/makefun-game.ts` — make.fun's kit library, copied unchanged
- `screenshots/` — four real renders of the game (`?shot=1` … `?shot=4` stages each scene)
- `serve.ts` — tiny static server for local play

MIT licensed.

# CUL-DE-SAC ROYALE

A 2.5D pixel-art sandbox battle royale set in a procedurally generated suburban
neighborhood — built entirely in **one HTML file** with no dependencies.

You and 14 AI neighbors loot houses, fight over weapons, drive (and explode)
cars, and rotate into a shrinking storm until one neighbor is left standing.

## Play

Open `index.html` in any modern browser. That's it — works offline.

## Features

- **Procedural neighborhood** every match: road grid, 12 enterable houses with
  interiors and fading roofs, a park with a pond and loot gazebo
- **5 weapons** (pistol / SMG / shotgun / AK / sniper) in 5 rarity tiers, plus
  grenades, medkits, and shield potions
- **Emergent sandbox**: destructible fences, chain-reacting explosive barrels,
  drivable cars that smoke and explode, vehicular manslaughter
- **AI neighbors** that pathfind (A*), loot by need, strafe and burst-fire,
  heal, flee, investigate gunfire, and rotate with the zone
- **Procedural audio** via WebAudio — gunshots, engine pitch, explosions, birdsong
- Kill feed, damage numbers, hit markers, minimap with gunfire pings,
  spectator mode, and persistent win count

## Controls

| Key | Action |
| --- | --- |
| WASD | Move (Shift to sprint) |
| Mouse | Aim / fire |
| E | Pick up weapon, enter/exit car |
| R | Reload |
| 1 / 2 / 3 | Weapons / grenades (wheel cycles) |
| 4 / 5 | Use medkit / shield potion |
| Space | Handbrake (in car) |
| H | Honk |
| M / Esc | Mute / pause |

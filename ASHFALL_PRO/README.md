# ASHFALL: LAST SIGNAL — PRO build

A landscape-first third-person 3D zombie survival game using the supplied original USDZ assets.

## Included original models

- `Modern_Tactical_Soldier.usdz` — player character
- `Zombie_Scream.usdz` — standard infected
- `Animated_Injured_Zombie_Crawling_Loop.usdz` — crawler variant
- `Zombie_dog.usdz` — fast infected hound
- `Bloodthirsty_Zombie_Monster.usdz` — wave-three boss
- `Zombie_Hospital.usdz` and `Abandoned_Warehouse_-_Interior_Scene.usdz` — environment set pieces
- M416, AKM, UZI, M24 and M248 USDZ weapon assets are included for the next weapon integration pass

The original USDZ models are loaded through Three.js USDLoader. Procedural characters are retained only as a fallback if an individual asset fails to load.

## Run

Serve this folder over HTTP (not `file://`) and open `index.html` in a browser with WebGL and internet access for the Three.js module CDN.

## Controls

- Landscape mobile: left joystick to move, drag right side to aim, FIRE to shoot, grenade, dodge and reload buttons.
- Desktop: WASD / arrows, mouse aim and fire, Shift sprint, Space dodge, R reload, 1/2 switch weapon, Escape pause.

## Notes

This is an active playable prototype, not a finished commercial release. Character animation and weapon attachment are still being developed. Verify redistribution rights for each supplied third-party model before public commercial distribution.
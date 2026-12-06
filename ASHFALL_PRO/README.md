# ASHFALL: LAST SIGNAL — PRO build

A landscape-first third-person zombie-survival prototype. This is a new work branch that preserves the older ASHFALL_3D build.

## Real supplied models now wired into gameplay
- Modern_Tactical_Soldier.usdz — replaces the procedural survivor.
- Zombie_Scream.usdz — standard infected enemy.
- Animated_Injured_Zombie_Crawling_Loop.usdz — crawler variant; plays a USD animation when exposed by the loader.
- Zombie_dog.usdz — fast hound enemy variant.
- Bloodthirsty_Zombie_Monster.usdz — wave-three boss.
- Zombie_Hospital.usdz — 3D environment set piece.

All 27 supplied USDZ files are preserved in assets/models/. The remaining soldier, weapon, room, school, garage and environment models are included for the next integration pass. M416, AKM, UZI, M24 and M248 models are present but are not yet attached to the player's hands.

## Run
Serve this folder over HTTP (not file://) and open index.html. The game uses Three.js 0.180 and USDLoader from jsDelivr, so a network connection is required. It requires WebGL for the 3D renderer.

## Controls
- Mobile landscape: left joystick to move; drag the right side to aim; FIRE to shoot; grenade, dodge and reload buttons.
- Desktop: WASD / arrows, mouse aim and fire, Shift sprint, Space dodge, R reload, 1/2 switch weapon, Escape pause.

## Current status
The supplied player, walker, crawler, hound, boss and hospital models are connected to the gameplay code. Enemy types and three waves are playable. Weapon hand attachment, full character-rig retargeting, polished hit/death animations, collision against the imported environment, audio and performance profiling remain in progress.

Check redistribution permissions for third-party models before public commercial release.
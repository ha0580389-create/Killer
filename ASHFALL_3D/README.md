# ASHFALL: LAST SIGNAL — 3D Prototype

A landscape-first, third-person zombie-survival browser game built with Three.js.

## Play

Open `index.html` through GitHub Pages or a local HTTP server. It uses the Three.js ES-module CDN, so an internet connection is required at runtime.

## Controls

- **Mobile:** left joystick to move; drag on the right side of the scene to aim; FIRE to shoot; grenade, dodge and reload buttons.
- **Desktop:** WASD / arrow keys to move; mouse to aim and click to fire; Shift to sprint; Space to dodge; R to reload; 1 / 2 to switch weapons; Escape to pause.

## Included in this prototype

- 3D third-person camera and a dark quarantine-zone environment.
- Procedural survivor and zombie characters with running movement.
- Enemy pursuit and melee attacks, hit detection, weapon firing, ammunition, reload, grenades, dodge, credits, levels, three waves, and a final boss encounter.
- Touch HUD, minimap, pause, win and game-over screens.
- Optional loading for the original USDZ assets.

## Original USDZ models

Put the provided models under `assets/models/` using these exact names to enable the optional model hooks:

- `Bloodthirsty_Zombie_Monster.usdz` — optional final boss replacement.
- `Zombie_dog.usdz` — reserved for a later enemy variant.

The full supplied asset pack is not included in this first code commit. The source archive contains 27 USDZ files (~199 MB uncompressed). USDLoader in current Three.js supports USD, USDA, USDC and USDZ; assets should be tested individually on target Android devices because high-resolution textures and large scenes can exceed mobile memory. Keep the original ZIP as a backup.

## Notes

This is the first playable foundation, not a finished commercial release. The character animation is procedural in this prototype; it is not yet a retargeted animation from a supplied rig. Verify redistribution rights for every third-party model before making the assets public.
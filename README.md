# Parry Sim

A tiny Three.js/WebGL duel game. Open `index.html` in a browser with internet access (Three.js is loaded from jsDelivr).

## Controls

- **Up / Right / Down Arrow:** parry an incoming attack. You can also press these between attacks to practice the parry poses.
- **Space:** attack at any time. Attacks deal damage while the enemy is idle or stunned; hold Space to attack repeatedly.

The enemy signals its attack with its attack sprite and gives you 0.5 seconds to react. You can try different parries during that window; an incorrect direction does not end the attack. A correct block or parry ends it, while failing to respond in time costs one of the player's five hits. Losing all five restarts the duel. Parrying the opposite vertical direction (up vs. down), or matching forward/right, blocks the attack. Parrying up against forward, right against up, or down against down stuns the enemy for one second. The enemy has 5 HP, and at most 8 hits can land during one stun. Unless after a block or stun, the enemy waits 0.25 seconds before attacking again. This is increased to 0.5 seconds if a block occurs and to 1 second if parried into stun. 

## Artwork

Replace the files in `assets/` with your artwork, keeping these relative paths (or update `SPRITE_FILES` near the top of `index.html`):

- `assets/background.png`
- `assets/player/idle.png`, `up-parry.png`, `forth-parry.png`, `down-parry.png`, `attack.png`, `death.png`
- `assets/enemy/idle.png`, `up-attack.png`, `forth-attack.png`, `down-attack.png`, `stun.png`, `death.png`

Use transparent PNGs for character sprites. The game fixes the player height at 2.35 world units and the enemy at exactly twice that height; each image's aspect ratio determines its displayed width. The player/enemy positions leave space for the rapier and greatsword already included in the sprite art. A 16:9 background works well and is stretched to fill the screen. The current sprite dimensions are only placeholders make sure to use consistent canvas dimensions within each character's animation set to keep the character scale and alignment steady.

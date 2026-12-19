# Dusk Duel 🗡️

A hero-vs-villain fighting game built with plain **HTML5 Canvas + JavaScript** — no libraries. Fighters are animated in code; the character art in `assets/` is used for the title screen, VS screen and HUD portraits.

## Characters
- **Veer — The Rune Blade (hero, you).** Torn white kurta, black sash, glowing red rune sword.
  Smash power: **Blazing Rune Strike** — leaps into the air and slams the sword down, sending a fire shockwave and cracking the ground.
- **Kaal — Lord of Shadows (villain, final boss).** Black gold-trimmed coat, armoured gauntlets, purple shadow flames.
  Smash power: **Shadow Eruption** — a line of shadow-flame pillars bursts out of the ground toward you.
- Stages 1–2: Kaal's shadow warriors.

## Coin Power
Gold coins fall into the arena (and heavy hits knock coins loose). Each coin fills ¼ of **COIN POWER**. With 4 coins, press **I** to unleash your SMASH. The enemy collects coins too — grab them first!

## Controls
| Action | Keys | Mobile |
|---|---|---|
| Move | `A` / `D` or ← → | ◀ ▶ |
| Jump | `W` / ↑ / Space | ▲ |
| Block | `S` / ↓ | BLOCK |
| Sword (press 3× = combo) | `J` | SWORD |
| Kick | `K` | KICK |
| Special (energy full) | `L` | SPL |
| **Smash power** (4 coins) | `I` | SMASH |
| Pause | `P` / Esc | — |

Open `index.html` in a browser to play (keep the `assets/` folder next to it).

## How it works (learning notes)
- **Skeletal animation** – each fighter is a skeleton; poses in `POSES` are joint angles, blended every frame (`lerpPose`).
- **Costumed drawing** – `drawHero()` / `drawVillain()` paint clothes on the skeleton: kurta and coat are polygons built from the torso direction (`bodyFrame`), limbs are outlined strokes.
- **Sword** – continues along the forearm direction; its tip is the hit point for sword attacks.
- **Smash** – a small state machine (`startSmash` → `updateSmash`) plus a cinematic: slow-motion for the opponent, camera zoom (`applyCam`), screen darkening and flash.
- **Coins** – simple physics (gravity + bounce) and pickup by distance (`updateCoins`).

# Dusk Duel 🥷

A shadow-silhouette fighting game built with plain **HTML5 Canvas + JavaScript** — no libraries, no image files. Everything (fighters, animation, background, sound) is drawn or synthesised in code.

## How to play
Open `index.html` in any browser (desktop or mobile).

| Action | Keys | Mobile |
|---|---|---|
| Move | `A` / `D` or ← → | ◀ ▶ |
| Jump | `W` / ↑ / Space | ▲ |
| Block | `S` / ↓ | 🛡 |
| Punch (press 3× = jab → cross → uppercut combo) | `J` | PUNCH |
| Kick | `K` | KICK |
| Special (shadow orb, needs full energy) | `L` | SPL |
| Pause | `P` / Esc | — |

Jump + Punch/Kick does an air attack. Defeat 3 opponents (Dusk Ronin → Iron Monk → Void Lord), best of 3 rounds each.

## How it works (learning notes)
- **Skeletal animation** – every fighter is a stick skeleton (hip → knees → feet, torso → arms → head). Each pose is just a set of joint angles in `POSES`; animation = blending between poses every frame (`lerpPose`).
- **Game loop** – `requestAnimationFrame` → `update(dt)` → `render()`.
- **Hit detection** – the attacking hand/foot is tested as a circle against the defender's box built from their joints.
- **Game feel** – hit-stop (tiny freeze on impact), screen shake, sparks, slow-motion K.O.
- **AI** – reacts to your attacks (blocks / jumps over orbs) and gets smarter each stage (`skill`, `aggr` in `OPPONENTS`).
- **Sound** – generated with the Web Audio API (noise + oscillators).

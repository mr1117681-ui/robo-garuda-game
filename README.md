# ROBO-GARUDA: Sky Delivery ✈️

A 3D third-person cargo delivery game built with Three.js — a Meshy Z-Axis Awards
Gaming entry. Fly the autonomous ROBO-GARUDA airplane over remote villages and
drop medicine, food and spare parts on the red target circles.

**Play it here:** https://mr1117681-ui.github.io/robo-garuda-game/

> "From the village, for the village." — ROBO-GARUDA delivers where no road can reach.

## How to play

- **WASD / Arrow keys** — steer (left/right banks, up/down climbs and descends)
- **SHIFT** — speed boost
- **SPACE** — drop a cargo crate (with parachute) onto the red target circle
- **P** — pause · **M** — mute
- **Touch:** left virtual joystick to steer, **DROP** button on the right

Deliver **5 crates a day** to reach the next day. Each day the wind gets
stronger, mountains get taller, and birds get faster. You have **3 hull** —
crashing into a mountain, a bird, or the ground costs one. Bullseye drops
earn a +50 bonus.

## Tech

- Single self-contained `index.html` — the only external dependency is the
  Three.js CDN (`cdnjs.cloudflare.com/ajax/libs/three.js/0.160.0/three.min.js`).
- Airplane, terrain, villages, mountains, clouds and birds are all built from
  Three.js geometry in code — no model files, no image assets.
- Sound is synthesized with WebAudio (engine hum, drop whoosh, delivery
  chime, crash thud). No audio files.
- Best score is saved in `localStorage`.

## The ROBO-GARUDA story

ROBO-GARUDA is an autonomous cargo airplane for remote Indonesian villages,
from concept art to a Meshy 3D model: 10/10 deliveries, 8 cm max landing
error, 25 m/s cruise speed, 0 crashes.

*Made for the Meshy Z-Axis Awards · #ZAxisAwards @MeshyAI*

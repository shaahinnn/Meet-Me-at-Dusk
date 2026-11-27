# Meet Me at Dusk

A pixel-art 2D platformer set in a lantern-lit medieval town at dusk. Guide your character through shadowed streets, collect coins and treasure, and cross dangerous platforms while avoiding spike pits and blade traps.

**[▶ Watch or download the gameplay demo](https://github.com/shaahinnn/Meet-Me-at-Dusk/releases/download/demo-v1.0/Meet.me.at.the.dusk.mp4)**

## Project details

- **Engine:** Unity
- **Genre:** 2D platformer
- **Visual style:** Pixel art

## Gameplay systems

- Character movement and platforming
- Coins and treasure chests
- Platforms and environmental hazards
- Settings and gameplay UI

## Technical breakdown

- **Player movement:** `MovementControlNew` reads movement and jump input, updates a `Rigidbody2D`, and switches the Animator between idle and walk. Jumping is gated by contact with the Ground layer.
- **Interactions:** Coin and chest triggers update score and play feedback; the lift interaction triggers its animation and enables the chain collider.
- **Hazards:** `TrapDetect` responds to trap collisions with game-over UI and audio.
- **Challenge:** Coordinate platforming controls with multiple interaction types. Movement, pickups, lift behavior, and trap outcomes are split into dedicated gameplay components.

## Screenshots

### Title screen
![Meet Me at Dusk title screen](Screenshots/title-screen.png)

### Exploring the town
![Player exploring the dusk-lit town with coin and treasure counters](Screenshots/gameplay-town.png)

### Town market
![Player beside a market stall in the medieval town](Screenshots/gameplay-market.png)

### Platforming hazards
![Player crossing platforms above spike pits and blade traps](Screenshots/gameplay-hazards.png)

## Open the project

1. Clone or download this repository.
2. Open the project folder in Unity Hub.
3. Use the Unity Editor version listed in `ProjectSettings/ProjectVersion.txt`.
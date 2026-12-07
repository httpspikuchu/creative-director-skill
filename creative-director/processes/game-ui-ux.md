# Game UI/UX

## How it's done professionally
Game UI/UX covers everything the player uses to understand and control the game: HUD, menus, inventory, maps, onboarding and settings. It's designed from the player's needs (what information they need, and when), prototyped and tested in the engine, and built to be accessible and localizable. It has to match the world's style without getting in the way of play.

## Phases
1. **[C] Player needs and information hierarchy**: what the player must know at every moment, what they can look up, and what they don't need.
2. **[C] Diegetic or not**: which information lives inside the world (a health bar on the character's suit, a map the character holds) and which on a classic HUD.
3. **[C] Flows and wireframes**: menus, inventory, map, settings, onboarding, pause, game over.
4. **[C] Visual style**: consistent with the game's art direction ([game-art.md](game-art.md)).
5. **[C/P] Prototype in engine**: with real controls (gamepad, keyboard, touch) and at real viewing distance.
6. **[C/P] Usability playtests**: can players find things, read things and understand feedback?
7. **[C/P] Accessibility**: subtitles and their size, remappable controls, colorblind-safe cues, readable text, options for difficulty and motion.
8. **[P] Localization**: room for longer text in other languages.
9. **[C/P] Polish**: transitions, feedback, sound, consistency.

## Where the creativity goes
In diegetic interfaces that make the UI part of the world, in a HUD that shows only what's needed, in onboarding that teaches by doing, and in menus that feel like part of the experience.

## Creative questions
- What does the player need to see right now, and what can disappear?
- Could this information live inside the world?
- How does the UI feel like this game and no other?
- How does a new player learn the controls without reading a manual?

## Feasibility questions
- Platforms and input methods (gamepad, mouse and keyboard, touch).
- Screen sizes and viewing distance (TV from a couch, phone in the hand).
- Languages for localization.
- Engine UI tools and who implements.

## Common pitfalls
- A HUD that covers the play area or competes with the action.
- Text too small to read on a TV from a couch.
- Interfaces designed for mouse that are painful with a gamepad.
- Information conveyed only by color.
- No room for text expansion in other languages.
- Tutorials as text pop-ups that interrupt play.

## If it's a personal project
Redesign the UI of an existing game, explaining the problems you found and how you solved them, or design the full UI for a game jam project. Show it in motion and in context, not just as static screens.

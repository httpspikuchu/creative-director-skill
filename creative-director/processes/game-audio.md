# Game audio

## How it's done professionally
Game audio is interactive: sounds and music respond to what the player does, so they're designed as **systems**, not as a fixed soundtrack. An audio director defines the sonic identity, sound designers create and implement effects (often through audio middleware such as FMOD or Wwise), and composers write music that can adapt to gameplay. Audio is planned from the start and tested in the game, not just in a music player.

## Phases
1. **[C] Audio direction and pillars**: what the game should sound like and why, in line with the game's pillars.
2. **[C] References and sonic identity**: the palette of sounds, instruments and textures that make the world recognizable.
3. **[C] Music direction**: style, themes (for characters, places, moments) and how music adapts (layers, transitions, intensity).
4. **[C/P] Sound design**: player actions, feedback, UI, environments, creatures, ambience.
5. **[C/P] Prototyping in the engine**: hearing sounds in context, with gameplay, early.
6. **[P] Implementation**: triggers, variations, parameters, adaptive music systems.
7. **[C/P] Mix**: priorities (what must always be heard), dynamics, spatialization.
8. **[P] Voice**: casting, recording and processing, if there's dialogue.
9. **[C/P] Playtest and polish**: repetition fatigue, clarity of cues, emotional impact.

## Where the creativity goes
In the sonic identity of the world, in how sound gives feedback that makes actions feel good, in music that responds to the player, and in the use of silence.

## Creative questions
- What does this world sound like that no other does?
- Which sounds tell the player something important (danger, success, an opportunity)?
- How should the music react to what the player is doing?
- Where would silence say more than sound?

## Feasibility questions
- Audio middleware or engine tools, and who implements.
- Budget for music, sound and voice.
- Platforms (speakers, headphones, mobile with sound off).
- Number of languages for voice.

## Common pitfalls
- Leaving audio to the end of the project.
- Sounds that become irritating after the hundredth repetition (not enough variation).
- A mix where music or ambience masks important gameplay cues.
- Music written as a linear soundtrack that doesn't fit interactive moments.
- Relying on sound alone for critical information (accessibility: some players play muted or can't hear).

## If it's a personal project
Redesign the audio of an existing gameplay clip, or make the audio for a game jam project. Show the result in context (video of gameplay with your audio) and explain the system behind it, not just the sounds.

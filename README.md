# ⚔️ D&D Stinger Soundboard

**Live at: https://arjiearcos.github.io/dnd-soundboard/**

A mobile-friendly soundboard of **short, recognizable stingers** for tabletop RPG
sessions — built like video game audio cues. Use the same sound for the same trigger
every session and your players will react to the sound before you say a word.

Cues play real CC0/CC-BY sound effects (see [Credits](#credits)). Every cue also has
a Web Audio synth fallback that kicks in automatically if a file hasn't loaded —
so the board still works offline or opened straight from disk.

## The cues

### ⚔️ Combat & Danger
| Pad | Trigger |
|---|---|
| 🥁 Roll Initiative | War drum + brass blast — your "alert" sting. Consistency > the sound itself. |
| ⚙️ Trap Arms (click…) | Just the *click*. That half-second of dread is gold. |
| 🪤 Trap Triggered | Metallic snap. |
| 🐲 Boss Reveal | Low horn + dissonant swell. **Use it only for the dragon** so it becomes his leitmotif. |
| 💥 Critical Hit | Satisfying heavy impact. |
| 😬 Critical Fail | A dull thud — used sparingly. No sad trombone. |
| ☠️ Enemy Down | Creature death cry for mook cleanup kills. |
| 🔥 Fireball | Big spell whoosh-boom. |
| ❤️‍🩹 Low HP ↻ | Looping warning beep when a PC drops low. Genuinely stressful. |

### 🗺️ Exploration & Discovery
Secret door (stone sliding) · Treasure (coin pour) · Level up (victory jingle) ·
Notice ping (subtle perception chime) · Lock picked (clean open) ·
Pick snapped (lock rattle)

### 🕯️ Tension & Atmosphere
| Pad | Trigger |
|---|---|
| 🕯️ Something Is Wrong ↻ | Sub-bass drone + dissonant rub that **fades in over 4 seconds**. Don't announce it. Just start it and watch them panic. |
| 🫀 Being Watched ↻ | Looping heartbeat. |
| ⏳ Countdown ↻ | Ticking clock for timed decisions. Ends the 20-minute planning committee. |
| ⛈️ Storm ↻ | Rain and thunder ambience loop. |
| ❗ Spotted! | The "!" sting for failed stealth checks. Half-ironic, fully effective. |

### 🏰 World & NPCs
Door knock · Door slam · Town bell ("you've arrived somewhere safe") ·
🍺 Tavern ↻ (medieval feast crowd loop) ·
**Dragon (Distant)** — the same roar muffled through a lowpass + echo; play it
randomly during overland travel to make the dragon feel omnipresent ·
**Dragon (Close!)** — the real thing · Orc warhorn (raiders nearby) ·
Magic cast · Necrotic cast (the corrupted version)

### 🎲 Meta / Table
Session start sting (same cold-open every week — Pavlovian focus button) ·
Rest complete (campfire → save-point chime) · Quest accepted / Quest complete
(paired jingles, made for job-board-driven campaigns) · Shop bell

## Usage

Open the [live site](https://arjiearcos.github.io/dnd-soundboard/) on any device,
or open `index.html` locally.

- Pads marked **↻** are loops: tap to start, tap again to stop.
- **Stop All** silences everything, including loops.
- Levels run through a master compressor so no stinger blows eardrums over quiet ambience.
- To re-skin a cue, drop a new file in `sounds/` and change one line in the
  `FILES` map at the top of the script in `index.html`.

## Tech

- Plain HTML/CSS/JS, zero dependencies
- Sound files are mono MP3s (~1&nbsp;MB total), preloaded and played through the
  Web Audio API graph (per-cue gain, lowpass + delay for the distant dragon,
  loop-point trimming so MP3 loops don't click)
- Full synth fallback engine: oscillators, filtered noise, envelopes, inharmonic
  bell partials — used when a file can't load
- Responsive CSS grid: 2 columns on phones, up to 4 on desktop; sticky volume/stop bar

## Credits

All recordings were converted to mono MP3 for this project. Thanks to these
creators on [OpenGameArt](https://opengameart.org):

| Sound(s) | Source | Author | License |
|---|---|---|---|
| Trap, crits, knocks, door slam, lock open | [100 CC0 SFX #2](https://opengameart.org/content/100-cc0-sfx-2) | rubberduck | CC0 |
| Spells, coins, gem, stones, locks, creature death | [80 CC0 RPG SFX](https://opengameart.org/content/80-cc0-rpg-sfx) | rubberduck | CC0 |
| Jingles (level up, quests, session start) | [Music Jingles](https://opengameart.org/content/85-short-music-jingles) | Kenney | CC0 |
| Dragon roar | [CC0 deep monster roar](https://opengameart.org/content/cc0-deep-monster-roar) | trazzz123 | CC0 |
| Heartbeat | [Heartbeat (single sound)](https://opengameart.org/content/heartbeat-single-sound) | qubodup | CC0 |
| Ticking clock | [Ticking clock](https://opengameart.org/content/ticking-clock) | bart | CC0 |
| Tavern crowd | [Medieval: King's Feast](https://opengameart.org/content/medieval-kings-feast) | RandomMind | CC0 |
| Storm loop | [Rain and Thunder Loop](https://opengameart.org/content/rain-and-thunder-loop) | dokashiteru | [CC-BY 3.0](https://creativecommons.org/licenses/by/3.0/) |
| Town bell | [Church Bell](https://opengameart.org/content/church-bell) | qubodup | [CC-BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) |

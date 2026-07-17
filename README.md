# ⚔️ D&D Stinger Soundboard

A mobile-friendly soundboard of **short, recognizable stingers** for tabletop RPG
sessions — built like video game audio cues. Use the same sound for the same trigger
every session and your players will react to the sound before you say a word.

**No audio files required.** Every cue is synthesized live in the browser with the
Web Audio API, so the whole app is a single `index.html` that works offline.

## The cues

### ⚔️ Combat & Danger
| Pad | Trigger |
|---|---|
| 🥁 Roll Initiative | War drum + brass blast — your "alert" sting. Consistency > the sound itself. |
| ⚙️ Trap Arms (click…) | Just the *click*. That half-second of dread is gold. |
| 🪤 Trap Triggered | Metallic snap, dart thwip, thunk. |
| 🐲 Boss Reveal | Low horn + dissonant swell. **Use it only for the dragon** so it becomes his leitmotif. |
| 💥 Critical Hit | Heavy impact + steel shing. |
| 😬 Critical Fail | A dull thud — used sparingly. No sad trombone. |
| ☠️ Enemy Down | Grunt-and-gurgle for mook cleanup kills. |
| ❤️‍🩹 Low HP ↻ | Looping warning beep when a PC drops low. Genuinely stressful. |

### 🗺️ Exploration & Discovery
Secret door (stone grinding) · Treasure (jingle + coin pour) · Level up fanfare ·
Notice ping (subtle perception chime) · Lock picked (tumblers → clean *chunk*) ·
Pick snapped (tumblers → *ting*)

### 🕯️ Tension & Atmosphere
| Pad | Trigger |
|---|---|
| 🕯️ Something Is Wrong ↻ | Sub-bass drone + dissonant rub that **fades in over 4 seconds**. Don't announce it. Just start it and watch them panic. |
| 🫀 Being Watched ↻ | Heartbeat with faint breath noise. |
| ⏳ Countdown ↻ | Ticking clock for timed decisions. Ends the 20-minute planning committee. |
| ❗ Spotted! | The "!" sting for failed stealth checks. Half-ironic, fully effective. |

### 🏰 World & NPCs
Door knock · Door slam · Town bell ("you've arrived somewhere safe") ·
**Dragon (Distant)** — muffled roar with echo; play it randomly during overland travel
to make the dragon feel omnipresent · **Dragon (Close!)** — the real thing ·
Orc warhorn (raiders nearby) · Magic cast (arcane whoosh) ·
Necrotic cast (the corrupted version)

### 🎲 Meta / Table
Session start sting (same cold-open every week — Pavlovian focus button) ·
Rest complete (campfire → save-point chime) · Quest accepted / Quest complete
(two-note motifs, made for job-board-driven campaigns) · Shop bell

## Usage

Open `index.html` in any modern browser — desktop or phone.

- Pads marked **↻** are loops: tap to start, tap again to stop.
- **Stop All** silences everything, including loops.
- Every stinger is under ~3 seconds (drones excepted) and levels are normalized
  through a master compressor, so no cue blows eardrums over quiet ambience.

## Tech

- Plain HTML/CSS/JS, zero dependencies
- Web Audio API synthesis: oscillators, filtered noise, envelopes, delay echoes,
  inharmonic bell partials, and a DynamicsCompressor as a safety limiter
- Responsive CSS grid: 2 columns on phones, up to 4 on desktop; sticky volume/stop bar
- Large touch targets and `pointerdown` triggering for low-latency taps

# ⚔️ D&D Soundboard

A mobile-friendly soundboard for tabletop RPG sessions. Tap a pad to play one of 16
commonly needed sounds — dice rolls, sword clashes, dragon roars, tavern ambience,
thunder, and more.

**No audio files required.** Every sound is synthesized live in the browser with the
Web Audio API, so the whole app is a single `index.html` that works offline.

## Sounds

🎲 Dice Roll · ⚔️ Sword Clash · 🏹 Bow & Arrow · 🔥 Fireball · ✨ Magic Spell ·
💚 Healing · 🐉 Dragon Roar · 👹 Monster Growl · 🐺 Wolf Howl · ⛈️ Thunder ·
🌧️ Rain · 🍺 Tavern · 🚪 Door Creak · 👣 Footsteps · 💰 Gold Coins · 🎺 Victory

## Usage

Open `index.html` in any modern browser — desktop or phone. That's it.

- **Volume slider** controls the master volume.
- **Stop All** immediately silences everything.
- Pads light up gold while their sound is playing.

## Tech

- Plain HTML/CSS/JS, zero dependencies
- Web Audio API synthesis (oscillators, filtered noise, envelopes, delay)
- Responsive CSS grid: 2 columns on phones, up to 4 on desktop
- Large touch targets and `pointerdown` triggering for low-latency taps

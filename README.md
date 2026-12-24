# ECHOBOUND III — Siege Update

**Survive the siege. Master your echoes. Build your own unstoppable hero.**

[![Play Echobound III](https://img.shields.io/badge/PLAY%20NOW-ECHOBOUND%20III-7C4DBD?style=for-the-badge)](https://kutaycerrah24.github.io/echobound/)

An experimental, single-file, pixel-art arena roguelike built with vanilla HTML, CSS and JavaScript. No game engine, installation, build step or external runtime dependencies are required.

## Why I built this project

I started ECHOBOUND as a practical experiment to evaluate AI models in a real, iterative software development project. Rather than producing a single demo, I wanted to see how far AI-assisted development could take a game across successive updates, using feedback from actual play sessions.

The experiment explores:

- **Coding and architecture:** Can an AI build and maintain a complete browser game as one standalone HTML file?
- **Creative design:** Can AI produce original pixel art, distinct characters, enemy designs and coherent visual direction?
- **Iteration:** Can a model respond to player feedback, improve game feel, redesign interfaces and tune difficulty without losing existing features?
- **Reliability:** Can it test the game logic, diagnose issues and maintain save compatibility across versions?
- **Practical delivery:** Can it produce a game that runs directly in a modern browser, without installation or a game engine?

This repository documents the experiment and the current playable result, not a formal benchmark or commercial release. Development decisions combine my own feedback, playtesting and AI-assisted implementation.

## Gameplay previews

| Frostkeep — Siege battle | Ash Temple — Alchemist |
| :---: | :---: |
| ![Frostkeep arena with Storm Ranger attacks and multiple enemies](screenshots/siege.webp) | ![Alchemist fighting enemies in Ash Temple with green poison effects](screenshots/alchemist.webp) |

![Void Sentinel boss fight with Riftwalker in the final arena](screenshots/void-sentinel.webp)

*Frames captured directly from the game engine during automated combat scenarios; the browser HUD is not included in these canvas captures.*

## Play

- **Offline:** Download [`index.html`](./index.html) and open it directly in an updated browser.
- **Online:** [Play Echobound III on GitHub Pages](https://kutaycerrah24.github.io/echobound/). No download or installation required.

## Features

- 12 playable heroes, each with a distinct passive ability, signature projectile and combat animation.
- 16 escalating waves, four atmospheric arenas and four bosses with breakable armor.
- Three game modes: Classic, Boss Rush and Endless.
- Four difficulties, stronger enemy formations and scarcer healing in the Siege Update.
- Three selectable weapon patterns, 20 upgrades, spell evolutions, critical hits and echo-based combat.
- Permanent upgrades, hero mastery, personal records, wave-start checkpoints and detailed post-run summaries.
- English, Turkish and German interface options, graphics and accessibility settings, and optional local audio import.
- Original pixel-art artwork, animated casting and movement, particle trails, screen shake and dynamic camera effects.

## Signature attacks

| Hero | Signature |
| --- | --- |
| Echo Mage | Astral Pulse |
| Shadow Knight | Crescent Blade |
| Pyromancer | Inferno Comet |
| Frost Witch | Glacial Spear |
| Storm Ranger | Storm Arrow |
| Blood Assassin | Crimson Dagger |
| Wind Dancer | Wind Cutter |
| Soul Reaper | Soul Wraith |
| Alchemist | Venom Flask — leaves a damaging poison pool |
| Timekeeper | Clockwork Disc |
| Riftwalker | Rift Shard |
| Doom Herald | Doom Skull |

## Controls

| Input | Action |
| --- | --- |
| WASD / arrow keys | Move |
| Space | Dash and create an echo |
| E | Nova attack (when charged) |
| Q | Echo Focus (when charged) |
| P / Escape | Pause |
| Automatic | Aim and cast at nearby enemies |

Touch controls are also available on mobile devices.

## Difficulty

| Difficulty | Enemies in the first Classic wave |
| --- | ---: |
| Relaxed | 21 |
| Normal | 23 |
| Hard | 25 |
| Nightmare | 27 |

Later waves scale in enemy count, health, speed and attack pressure. Healing is deliberately limited; movement, dodging and upgrade selection matter.

## Technical details

The complete game—including original artwork, styles and game logic—is contained in one standalone HTML file. Persistent progress is saved locally in the browser via `localStorage`; no account or server is required. Saves may differ between browser profiles and between local files and hosted versions. Audio files can be imported locally from the settings menu; no soundtrack is bundled.

## Development status

This is an experimental hobby project created with AI-assisted development and original generated artwork. The 16-wave campaign and four bosses were exercised in an assisted automated simulation; all 12 signature attacks and all four difficulty tiers were also tested. Real-browser playtesting and balance tuning are ongoing. Movement is procedurally animated from the character illustrations rather than fully hand-drawn frame-by-frame sprite sheets.

Feedback, bug reports and balancing suggestions are welcome.

---

**ECHOBOUND III** · Arena roguelike · Pixel art · Experimental browser game

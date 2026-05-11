# COSMIC RIFT — README

## Overview
Console-based space shooter. Control your ship, destroy enemy waves,
survive as long as possible. Each wave is faster and more aggressive than the last.

## How to Run
1. Open project in Visual Studio
2. Make sure `Game.h` and `CosmicRift.cpp` are in the same folder
3. Set C++ Standard to C++14 (Project Properties → C/C++ → Language)
4. Disable Precompiled Headers (Project Properties → C/C++ → Precompiled Headers → Not Using)
5. Build and Run

## Controls
| Key | Action |
|-----|--------|
| W / Arrow Up | Move ship up |
| S / Arrow Down | Move ship down |
| A / Arrow Left | Move ship left |
| D / Arrow Right | Move ship right |
| SPACE | Fire laser (hold for rapid fire) |
| ESC | Quit game |

## Enemies
| Enemy | HP | Points | Behaviour |
|-------|----|--------|-----------|
| Rocket `/|\` | 1 | 100 | Marches in formation, fires straight or aimed shots |
| HeavyRocket `.=====.` | 4 | 500 | Tracks player horizontally, fires 5-bullet spread burst + aimed shot |

## Enemy Bullet Types
| Symbol | Color | Type |
|--------|-------|------|
| o | Red | Straight downward shot |
| * | Magenta | Aimed at player position when fired |
| + | Orange | Spread fan (HeavyRocket only) |

## Wave Progression
- Formation grows with each wave: more columns, more rows
- HeavyRockets appear at formation corners from Wave 2 onward
- Enemies march faster each wave
- Enemy shoot cooldown shortens each wave (fires more frequently)

## Scoring
- Rocket: 100 points each
- HeavyRocket: 500 points each
- Hi-Score shown in top bar — persisted between sessions

## Leaderboard
- Every run saved independently to `cosmic_rift_scores.txt`
- Shows top 10 runs sorted by score
- Columns: Rank, Pilot Name, Score, Wave Reached

## Lives & Invincibility
- Player starts with 3 lives
- Taking a hit grants 70 frames of invincibility (ship flickers)
- Prevents instant death from simultaneous hits
- Enemies reaching the bottom row removes a life

## Files Required
```
Game.h                        ← teacher-provided abstract base class
CosmicRift.cpp  ← full game + createCosmicRift() factory
```

## OOP Concepts Demonstrated
- **Abstraction**: Game (play()), GameObject (update/render/erase), Enemy (isHeavy/setTargetX), Projectile (isPlayerBullet/isEnemyBullet)
- **Inheritance**: 4-level hierarchy — Game → CosmicRift, GameObject → Projectile → 4 bullet types, GameObject → Enemy → Rocket/HeavyRocket
- **Polymorphism**: vector<Enemy*> and vector<Projectile*> — runtime dispatch on base pointers
- **Encapsulation**: All members private with public interface
- **Singleton**: ScoreBoard stores pilot name globally
- **Composition**: CosmicRift owns Renderer and CRLeaderboard
- **Sub-pixel physics**: Bullets accumulate fractional movement for smooth diagonal travel
- **File I/O**: cosmic_rift_scores.txt persisted between sessions

## Known Design Decisions
- CRLeaderboard (not Leaderboard) — prefix avoids LNK2005 linker conflict when compiled alongside TronGame which also defines a Leaderboard class
- eraseEnemy() and drawExplosion() are bounds-checked to never overwrite the play-area border
- When HeavyRocket dies its entire trail is cleared by wiping full-width rows from top to its position, then surviving enemies are redrawn
# CosmicRift

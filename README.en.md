# ASTRAL DESTROYER — Neon Danmaku Shooter

A bullet-hell shooter in a single HTML file. Mobile-first (portrait), also playable on PC. No server needed — just open it in a browser.
The refreshed title screen and UI load Orbitron/Rajdhani from Google Fonts and Lucide icons from jsDelivr. If the CDNs are unavailable, system fonts and icon fallbacks keep the game playable.

🎮 [▶ Play Now](index.html)

## Features
- **Portrait screen (9:16)**: optimized for phones; letterboxed automatically on PC
- **Sound On/Off**: SFX & BGM synthesized with Web Audio API; setting is saved
- **Multilingual**: JA / EN / ZH / KO. Auto-detects browser language, switchable in-game
- **High scores (TOP 5)**: stored locally via `localStorage` (with date, new-record highlight)
- **6 enemy types × 3 bosses** rotating every 4 waves

## How to Run
1. Save the game code as `index.html`
2. Open it in Chrome / Safari / Edge / Firefox
   - iOS Safari: "Add to Home Screen" recommended for fullscreen

## Controls
| | Mobile | PC |
|---|---|---|
| Move | Drag on screen | Mouse follow or WASD / Arrow keys |
| Fire | Auto-fire | Auto-fire |
| Bomb | BOMB button (bottom-right) | X / B / Shift |
| Pause | ⏸ (top-right) | P / Esc |
| Start | Tap | Enter |

## Enemies
| Enemy | Color | Behavior |
|---|---|---|
| Grunt | Blue | Formation descent, single aimed shot |
| Spinner | Magenta | Holds mid-screen, ring shots |
| Rusher | Yellow | Fast dive + spread shot |
| Sniper | Red | Stationary, fast 3-burst aimed shots (from WAVE 2) |
| Mine | Purple | Drifts down, explodes in a ring when destroyed (from WAVE 3) |
| Waver | Green | Zigzag descent, straight bullet streams (from WAVE 2) |

## Bosses (appear every 4 waves, rotating)
| Boss | Traits |
|---|---|
| SPIRAL | Double spiral, ring bursts, aimed shots |
| FORTRESS | High HP. Big bullets, falling bullet wall with a gap that follows you, summons minions |
| PHANTOM | Teleports around; flower-shaped spreads, fast blades, rapid aimed streams |

※ All bosses enter Phase 2 below 50% HP and add extra ring attacks.

## Systems
- **Graze**: skim enemy bullets for +10 pts
- **P item**: power up (max Lv5) / **B item**: +1 bomb (max 3)
- **Bomb**: converts all bullets to score and deals heavy damage to everything

## Saved Data (localStorage)
| Key | Contents |
|---|---|
| `dm_scores_v1` | High scores TOP 5 (score & date) |
| `dm_lang` | Selected language |
| `dm_sound` | Sound On/Off |

## License
Free to use, modify and redistribute. Credits appreciated.
# TOXELWAR ($TOXL)

> Half man. Half war machine. — A voxel tank-man adventure across 10 worlds. Collect **GOLD**,
> swap it for **$TOXL** at launch. **Launch: July 14, 2026, 5PM UTC.**

![TOXELWAR](assets/og.png)

## Run Locally

No build step — the whole project is static. Serve it with any local server:

```bash
cd TANKWAR
python3 -m http.server 8000
# open http://localhost:8000
```

> Don't open `index.html` via `file://` — wallets & fonts require HTTP.

## File Structure

```
TANKWAR/
├─ index.html          # landing page (3D hero, countdown, CA box, worlds, leaderboard)
├─ game.html           # the game (wallet modal, garage, HUD, skills, ranks)
├─ docs.html           # player documentation
├─ og.html             # OG image template (re-render: screenshot at 1200×630)
├─ PRD.md              # product requirements document
├─ api/
│  ├─ config.php       # ← MySQL credentials for the leaderboard
│  └─ leaderboard.php  # leaderboard API (GET top / POST score, auto-creates table)
├─ js/
│  ├─ config.js        # ← EDIT THIS on launch day (CA / buy link / socials)
│  ├─ game.js          # game engine (Three.js r128)
│  └─ hero3d.js        # 3D character on the landing page (hero + character section)
└─ assets/
   ├─ logo.png         # pixel tank-man logo
   ├─ favicon.png
   ├─ og.png           # og:image 1200×630
   ├─ backsound.mp3    # background music (replace with any mp3)
   └─ worlds/w1-10.jpg # screenshots of the 10 arenas (regen: game.html?preview=0..9)
```

## Gameplay

| Control | Action |
|---|---|
| `W / S` | Move forward / back |
| `A / D` | Turn left / right |
| `SPACE` / click | Shoot (normal → double-tap → MEGA SHELL) |
| `Q` | **NOVA BLAST** — 360° ultimate, 15s cooldown |

- **GOLD:** coins +10 • enemy tanks +25 (scales per world) • WARLORDS +300 up to +2100.
- **10 worlds:** defeat each world's WARLORD → portal opens → next world.
- **Wallets:** Phantom / Solflare / Backpack → GOLD saved per wallet (localStorage).
  **Guests** get full gameplay but GOLD is not saved.
- **Garage:** 6 tank colors × 5 helmets × 6 accessories + a CALLSIGN (your name).
- **Audio:** synth SFX + tank engine rumble while driving.

## Regenerating Assets

```bash
# world images : open game.html?preview=N (N = 0-9), screenshot at 960×540
# og image     : open og.html, screenshot at 1200×630
# pixel logo   : PIL script (see development history)
```

---

**Disclaimer:** GOLD is an in-game point system. The $TOXL swap opens at launch. Nothing here is
financial advice — it's a war game about a man who is also a tank.

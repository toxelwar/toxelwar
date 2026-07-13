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

## Deploy (Hostinger / any static hosting)

1. Upload the **entire contents of this folder** to `public_html/`.
2. Done. No build process. (The leaderboard needs one extra step — see below.)

## 🏆 Leaderboard Setup (PHP + MySQL — Hostinger)

The leaderboard API lives in `api/leaderboard.php` and needs a MySQL database:

1. hPanel → **Databases → MySQL Databases** → create a database + user (note the names).
2. Edit **`api/config.php`** and fill in `DB_NAME`, `DB_USER`, `DB_PASS`.
3. Done — the table is **auto-created** on the first request.

Behavior:
- Scores auto-submit while playing (wallet mode only): callsign, wallet, GOLD, deepest world.
- GOLD/world can only go **up** per wallet (server keeps the max).
- Home page shows the top 10 + total players; in-game **🏆 RANKS** shows the top 20.
- **Without the database** everything still works — the leaderboard sections just show a
  "goes live with the server" message. Local dev (`python3 -m http.server`) has no PHP, so
  you'll always see the fallback there.

## ⚙️ Launch Configuration — `js/config.js`

Everything you need to change on launch day lives in **one file**: [`js/config.js`](js/config.js).
The landing page and the game read it automatically — **no HTML editing required**.

| Field | What it does | Example |
|---|---|---|
| `CA` | Contract address — shown in the CA box, enables the COPY button | `'7xKX...pump'` |
| `BUY_LINK` | Buy link — the **BUY $TOXL** button activates automatically when set | `'https://pump.fun/coin/...'` |
| `SOCIALS.X` | X/Twitter link (nav + footer icons) | `'https://x.com/toxelwar'` |
| `SOCIALS.TELEGRAM` | Telegram link | `'https://t.me/toxelwar'` |
| `SOCIALS.GITHUB` | GitHub link | `'https://github.com/...'` |
| `LAUNCH_DATE` | Countdown target (ISO, UTC) | `'2026-07-14T17:00:00Z'` |

**Automatic behavior:**
- `CA: 'TBA'` → the COPY button shows a "CA drops at launch" message instead of copying.
- `BUY_LINK: ''` → the button renders as **BUY $TOXL (SOON)** (disabled).
- Once `LAUNCH_DATE` passes → the countdown flips to **WE ARE LIVE**.

Gameplay tuning (HP, damage, squad counts, GOLD rewards, the 10 world themes) lives in the
same file.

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

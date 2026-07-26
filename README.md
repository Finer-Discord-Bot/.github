# 🛡️ Better — Discord Moderation Bot

> A moderation bot built to actually keep up with your server — not just kick and ban, but *think*.

Better is a full-stack moderation system for Discord: case tracking, layered automod, anti-raid/anti-nuke defense, appeals, and a custom badge-driven userinfo system. Built for staff teams who are tired of stitching together three different bots to get one job done right.

---

## ✨ Features

### Core Moderation
- `/kick` `/ban` `/softban` `/warn` `/timeout` `/unban` `/untimeout` `/purge`
- Every action is logged to your mod-log channel as a clean embed — actor, target, reason, duration, case number

### Case System
- Every action gets a permanent, incrementing case ID
- `/case edit` / `/case reason` — staff can correct the record after the fact
- `/history @user` — full moderation history for any member, at a glance

### Escalation Engine
- Configurable thresholds (e.g. 3 warns → auto-timeout, 5 → auto-ban)
- Warnings **decay** over time instead of haunting someone forever

### Layered AutoMod
- Native Discord AutoMod integration (banned words, mention spam, link spam)
- Custom **raid detection** — join-rate tracking that triggers lockdown/verification
- **Anti-nuke** — mass-ban/mass-channel-delete detection with instant permission revocation on the actor
- Duplicate & near-duplicate message spam detection
- New-account heuristics — flags accounts under a configurable age at join

### Appeals
- `/appeal` lets punished members contest an action
- Routed straight to staff for approval or denial — no more "just DM an admin"

### Userinfo & Badges
- `/userinfo @user` — rich embed with account ID, account creation date, server join date
- Staff-assigned badge system (`/badge add` / `/badge remove`) — Verified, Booster, Early Member, Trusted, or whatever you define
- Layout: icon header, accent bar, bolded fields, badge list with icons

### Built to Not Fall Over
- Structured logging with full tracebacks (to file and/or a log channel)
- Graceful interaction-timeout handling — no more silent "Unknown interaction" failures
- Per-command cooldowns and rate-limit handling
- Role-hierarchy checks — mods can't touch someone above their pay grade

---

## 🖥️ Requirements

- Windows 11
- Python 3.11+
- A Discord bot application + token ([Discord Developer Portal](https://discord.com/developers/applications))

No external database server required — everything runs on local **SQLite**.

---

## 🚀 Setup (Windows)

```powershell
# 1. Clone the repo
git clone <your-repo-url>
cd better-bot

# 2. Create a virtual environment
python -m venv venv
venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure your bot
copy config\config.example.json config\config.json
# then edit config.json with your token, guild ID, log channel ID, staff role IDs

# 5. Run it
python bot.py
```

### Running it in the background
To keep Better running without a console window open, use `pythonw.exe` instead of `python.exe`, or set it up as a scheduled task:

```powershell
pythonw bot.py
```

---

## ⚙️ Configuration

All per-guild settings live in `config/config.json` (or the `guild_config` table in SQLite once running):

| Setting | Description |
|---|---|
| `log_channel_id` | Where mod actions get posted |
| `staff_role_ids` | Roles allowed to run moderation commands |
| `warn_threshold_timeout` | Warnings before auto-timeout |
| `warn_threshold_ban` | Warnings before auto-ban |
| `warn_decay_days` | Days before a warning expires |
| `badge_definitions` | Custom badges available via `/badge add` |

---

## 📁 Project Structure

```
better-bot/
├── bot.py                 # Entry point
├── cogs/
│   ├── moderation.py       # kick/ban/warn/timeout
│   ├── automod.py          # raid/anti-nuke/spam detection
│   ├── cases.py            # case system + history
│   ├── appeals.py          # appeal flow
│   └── userinfo.py         # userinfo + badges
├── database/
│   └── db.py               # SQLite setup + queries
├── config/
│   └── config.example.json
├── requirements.txt
└── README.md
```

---

## 🗺️ Roadmap
- [ ] Web dashboard for config + case history
- [ ] Multi-guild badge templates
- [ ] Reputation scoring
- [ ] Webhook alerts for critical anti-nuke events

---

## 🤝 Contributing
This is a private/personal project — PRs against `dev` welcome if you're on the team.

## 📄 License
Private — all rights reserved.

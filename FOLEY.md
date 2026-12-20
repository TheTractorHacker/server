# Foley fork of Music Assistant
Branch `foley` = upstream **2.11.0** (tag `upstream-2.11.0`) + our changes. Upstream docs and issues live at music-assistant/server.

## What we add
A permanent, dated **play log** (`play_events` table) and three API additions in `controllers/music/`:
- `music/play_history` (read): `userid?, after?, before?, media_type?, limit (max 1000), offset`. Your own history unless admin/service.
- `music/import_play_events` (write): `events: [{uri, played_at, seconds_played?}]` (max 5000 per call, idempotent). Used for YouTube Takeout and offline plays.
- `played_at` argument on `music/mark_played` (backfill: writes only `play_events`).
Real listens (fully played, not provider syncs) are recorded automatically. Upstream's own `play_history` table is untouched.

## Rebasing on a new upstream release X
```
git fetch https://github.com/music-assistant/server.git tag X --depth 1
git rebase --onto X upstream-2.11.0 foley
```
Then rebuild the add-on (`/addons/music_assistant_foley`: copy `constants.py`, `controllers/music/controller.py`, `controllers/music/database.py` into `patched/`, bump `config.yaml` and the Dockerfile `FROM` tag).

## Warnings
- Music Assistant **deletes `library.db` when a database migration fails**, taking `play_events` with it. Copy `/data/library.db` aside before every upgrade.
- Upgrades migrate the database one way: take a Supervisor backup first.

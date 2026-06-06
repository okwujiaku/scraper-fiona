# Fiona Discord Join Scraper

Self-bot join tracker for **fiona_dab** — all servers that account is in. Forwards captures to **Dab Auto wise** group DM.

## Quick config (`.env`)

```env
USER_TOKEN=          # fiona_dab token — never commit
CHAT_ID=1512748333968654437
CLIENT_NAME=Fiona
CAPTURE_MODE=all
DISPLAY_TIMEZONE=Africa/Lagos
DEBUG=false
TEST_CAPTURE=false
SEND_STARTUP_PING=true
```

## Local run

```powershell
cd C:\Users\HP\Downloads\scraper-fiona
pip install -r requirements.txt
python bot.py
```

Run **one** instance per token (local **or** Render, not both).

## Push to GitHub (when ready)

```powershell
cd C:\Users\HP\Downloads\scraper-fiona
git remote add origin https://github.com/okwujiaku/scraper-fiona.git
git push -u origin main
```

Create the empty repo `scraper-fiona` on GitHub first if it does not exist.

## Render

1. **New → Background Worker** → connect `okwujiaku/scraper-fiona`
2. Build: `pip install -r requirements.txt` · Start: `python bot.py`
3. Set env vars (see `render.yaml`) — add **`USER_TOKEN`** in dashboard
4. Ensure `PYTHON_VERSION=3.11.9` and `DISPLAY_TIMEZONE=Africa/Lagos`

Self-botting violates Discord ToS; use at your own risk.

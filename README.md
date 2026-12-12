# Chorcha Battle Bot

A small automation bot for creating and solving quiz battle rooms on [chorcha.net](https://mujib.chorcha.net/) using Playwright and Python.

## What it does

- Creates battle rooms for random topics from `topics.json` via the Chorcha API.
- Launches Chromium with Playwright to open each battle room and answer questions automatically.
- Captures a screenshot of the result/scoreboard screen.
- Sends a battle report (with screenshot) to a Telegram chat.
- Supports running multiple battles in parallel batches.

## Project structure

- `battle_bot.py` — main bot script (room creation, answer solving, reporting).
- `topics.json` — list of available topic IDs and names used when creating rooms.
- `requirements.txt` — Python dependencies.
- `.github/workflows/main.yml` — GitHub Actions workflow for manual runs.

## Requirements

- Python 3.11+
- Chromium (installed via Playwright)

Install dependencies:

```bash
pip install -r requirements.txt
python -m playwright install chromium --with-deps
```

## Configuration

The bot reads configuration from environment variables (or a local `.env` file as a fallback).

| Variable | Description |
|---|---|
| `CHORCHA_PHONE` | Chorcha account phone number |
| `CHORCHA_PASS` | Chorcha account password |
| `CHORCHA_NAME` | Display name used in reports |
| `TELEGRAM_BOT_TOKEN` | Telegram bot token for sending reports |
| `TELEGRAM_CHAT_ID` | Telegram chat ID to receive reports |
| `COOKIE_JSON` | (Optional) Pre-supplied cookie JSON for session reuse |

> **Note:** Keep credentials private. Do not commit `.env` or secrets to the repository.

## Usage

Run locally (defaults to an interactive prompt / fallback count):

```bash
python battle_bot.py 5
```

The argument is the number of battle rooms to create and solve.

## GitHub Actions

The included workflow (`Chorcha Quiz Battle Bot`) can be triggered manually from the **Actions** tab using the `battle_count` input.

Configure the following repository secrets before running:

- `CHORCHA_COOKIES` (optional, cookie JSON)
- `CHORCHA_PHONE`
- `CHORCHA_PASS`
- `CHORCHA_NAME`
- `TELEGRAM_BOT_TOKEN`
- `TELEGRAM_CHAT_ID`

## Contributing

Contributions are welcome. A simple way to contribute:

1. Fork the repository.
2. Create a branch for your change.
3. Make your update (bug fix, docs improvement, new topic handling, etc.).
4. Open a pull request with a clear description of what changed and why.

## Disclaimer

This project is for educational/automation experimentation. Use it responsibly and in accordance with the target platform's terms and policies.

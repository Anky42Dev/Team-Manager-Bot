# Team Manager Bot

A Telegram bot for coordinating a small team's routine, collecting updates and supporting administrative reporting.

**Scope:** Team workflow automation prototype.

## Features

- Attendance and team-member tracking.
- Daily report collection and scheduled reminders.
- Notifications and administrative menus.
- AI-assisted report analysis and CSV export flows.

## Tech stack

Python, python-telegram-bot, SQLite, APScheduler, optional LLM integration.

## Repository structure

- `team_bot/bot.py` — commands, menus and scheduled tasks
- `team_bot/database.py` — SQLite persistence
- `team_bot/ai_client.py` — LLM provider adapters
- `team_bot/config.py` — configuration
- `requirements.txt` — dependencies

## Getting started

Install dependencies into a Python virtual environment. Configure the bot for an authorized test group, use environment variables for secrets, and review [the original setup guide](team_bot/ИНСТРУКЦИЯ.md) for the project layout.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python team_bot/bot.py
```

## Data privacy

Team reports and member information should remain private. Use synthetic data and restricted bot permissions for demonstrations.

## Project status

This overview describes the repository as it exists in source control. A successful build, deployment and production readiness have not been independently verified.

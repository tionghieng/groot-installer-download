# Groot — Telegram group assistant

**Groot** (GROup bOT) is a personalised Telegram assistant that lives
in your groups and helps everyone in them. It runs on your own
machine, in Docker, 24/7, and can use any LLM — OpenAI, Anthropic,
Google Gemini, DeepSeek, a local Ollama model, or any OpenAI-compatible
custom model.

You talk to it in Telegram: in a 1:1 chat with the bot, or by
@mentioning it in a group. It only replies in groups when mentioned, so it never spams your chats.

To run it, download the **installer** below and run it once — it asks a
few questions (your LLM, your Telegram bot), writes the settings,
then Docker downloads the Groot image and starts Groot. In addition, you can download the
**launcher** (`install-groot.desktop`) and double-click it: it opens a
terminal and runs the installer for you.

This repo holds only the built executables. The Groot bot ships as a
Docker image that the installer pulls.

## What Groot does

- **Chat** — ask questions, get answers from the LLM you chose
- **Family groups** — shared calendar and reminders, shopping list,
  meal ideas, family summary, shared notes, polls
- **Friends groups** — meetup and trip planning, split expenses,
  recommendations, games
- **Work groups** — meeting notes and action items, task tracking,
  scheduling
- **Memory** — per-group memory, so each group has its own context
- **Calendar** — one shared calendar per group (a built-in calendar, or Google Calendar), with reminders before events

Private tools (changing the model, viewing logs)
stay only in your 1:1 chat with the bot. Only the admin can change
settings.

## Download

1. **Installer** — pick the build for your machine: most PCs and
   servers are amd64, Raspberry Pi and ARM servers are arm64.

   The installer downloads into `~/.groot-installer/` — the same
   folder where it later keeps its settings (`.env`,
   `docker-compose.yml`). Create the folder first, then download
   into it:

   ```sh
   # amd64 (most PCs / servers)
   mkdir -p ~/.groot-installer
   curl -L -o ~/.groot-installer/install-groot https://raw.githubusercontent.com/tionghieng/groot-installer-download/main/install-groot-linux-amd64
   chmod +x ~/.groot-installer/install-groot
   ~/.groot-installer/install-groot
   ```

   ```sh
   # arm64 (Raspberry Pi, ARM servers)
   mkdir -p ~/.groot-installer
   curl -L -o ~/.groot-installer/install-groot https://raw.githubusercontent.com/tionghieng/groot-installer-download/main/install-groot-linux-arm64
   chmod +x ~/.groot-installer/install-groot
   ~/.groot-installer/install-groot
   ```

2. **Launcher** — prefer double-clicking? Download
   `install-groot.desktop` into the same folder, then double-click
   it — a terminal opens and the installer runs. (On first use your
   file manager may ask you to trust it: right-click the file →
   Allow Launching, then double-click.)

   ```sh
   curl -L -o ~/.groot-installer/install-groot.desktop https://raw.githubusercontent.com/tionghieng/groot-installer-download/main/install-groot.desktop
   chmod +x ~/.groot-installer/install-groot.desktop
   ```

Verify the download with the checksum in the per-binary `.sha256` file:

```sh
cd ~/.groot-installer
curl -L -o install-groot-linux-amd64.sha256 https://raw.githubusercontent.com/tionghieng/groot-installer-download/main/install-groot-linux-amd64.sha256
sha256sum install-groot
```

Compare the hash it prints with the hash in
`install-groot-linux-amd64.sha256` — they must match. (For arm64, use
`install-groot-linux-arm64.sha256`.)

## Prerequisite

### System Requirement

- A Linux machine (Ubuntu works) that stays on, with
  [Docker and Docker Compose](https://docs.docker.com/engine/install/)
  installed

### Groot Requirement

- A Telegram account — you will create a bot with
  [@BotFather](https://t.me/BotFather)
- An LLM API key (e.g. DeepSeek, OpenAI) — or Ollama running locally

### Nice to Have Requirement

- A Postgres database, if you want one instead of the
  built-in SQLite (which needs no setup)
- A web search provider — SearXNG, DuckDuckGo, Tavily, Brave, or DeepSeek
  (Tavily, Brave and DeepSeek need an API key). Without one, Groot can't
  search the web
- A Google service account, if you want Google Calendar in your
  groups — every chat already gets a built-in calendar

## After installation

A successful install leaves Groot running in Docker, ready in
Telegram. Send `/start` to your bot — that establishes your 1:1
chat (DM) with Groot, where you control it.

Configuration and settings live in different places:

- **Configuration — in the installer.** What Groot connects to:
  your LLM provider and API key, your Telegram bot token, the
  database, web search, and Google Calendar. These are stored in
  the `.env` file in `~/.groot-installer/`; Groot itself never
  changes them. To change any of these — or to update, back up,
  or remove Groot — run the installer again.
- **Settings — in Telegram.** What you tune while using Groot: in
  the DM, which of your configured LLMs and search providers to
  use, each chat's calendar, and the admin tools; in each group,
  how Groot behaves there — its style, topics, and when it joins
  in. Settings save the moment you tap them and survive restarts.

Add the bot to a group as admin to bring it in — making it an
admin needs the group owner's rights. Then @mention it to talk to
it. It only replies in groups when mentioned, so it never spams
your chats.

## Help

Running the installer with no flags opens a menu:

- **Fresh machine:** Install Groot, or Restore backup (if a backup exists)
- **Set up:** Update Groot and Installer, Re-configure Groot, Create backup, Remove Groot, Start Groot

- **Install Groot** — fresh install: the wizard checks your machine,
  asks about the database, chat UI, LLM and optional extras, writes the
  settings, and starts Groot.
- **Restore backup** — fresh machine only: restores settings and
  database from a backup, then starts Groot.
- **Update Groot and Installer** — pick what to update: the Groot image
  (pull the latest and restart it) or this installer (a newer one replaces itself).
- **Re-configure Groot** — settings level: change the database, chat UI,
  LLM, service account, calendar, web search or web fetch in `.env`.
- **Create backup** — Save Groot's settings (and optionally its
  database) into `~/.groot-installer/backup/`.
- **Remove Groot** — uninstall: a backup is kept, so you can restore it later.
- **Start Groot** — check if Groot is running, then start it, restart it, stop it, or view its logs.
  Use it when you skipped starting it during setup, or stopped it.

Or run it with a flag:

```sh
./install-groot --help       # show all options
./install-groot --dry-run    # walk through without writing anything
./install-groot --check-only # check Docker only
./install-groot --uninstall  # remove Groot completely
```

Logs: `cd ~/.groot-installer && docker compose logs -f groot`

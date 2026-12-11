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

   The installer binary downloads into `~/.groot-installer/`.
   Groot's settings (`.env`, `docker-compose.yml`, data) live in
   `~/.groot/`. Create the folder first, then download into it:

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
  the `.env` file in `~/.groot/`; Groot itself never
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

- **Main menu:** Groot instances, Install Groot, Update Installer, Remove Installer.
- **Instance menu:** Re-configure Groot, Run full setup, Update Groot, Remove Groot, separator, Start Groot, Stop Groot, View logs, Create backup, Restore backup, Create snapshot, Restore snapshot, Auto-snapshot (default Off).

- **Install Groot** — fresh install: the wizard checks the target machine
  (the remote computer in remote mode),
  asks about the database, chat UI, LLM and optional extras, writes the
  settings, and starts Groot. If a backup is detected, it says so: the
  install will not affect the backup folder.
- **Re-configure Groot** — settings level: change the database, chat UI,
  LLM, service account, calendar, web search or web fetch in `.env`.
- **Run full setup** — whole wizard, Step 0 once, saved answers as defaults.
- **Update Groot** — pull the versioned image and restart Groot.
- **Update Installer** — a newer installer replaces itself.
- **Start Groot** — start with the local image, or restart and view logs when running.
- **Stop Groot** — stop the bot. Configuration and database stay.
- **Remove Groot** — uninstall Groot only: a backup is kept, so you can restore it later.
  The installer binary stays. Removing the installer is a separate step.
- **Create backup** — Save Groot's configuration (and optionally
  its database) into `~/.groot-installer/backup/`. A Backup done
  page confirms what was backed up.
- **Restore backup** — restores configuration and database from a
  backup, then asks whether to start Groot. Offered whenever a
  backup exists, fresh or installed. The opening shows the backup
  folder and the target folder state; if current configuration or
  database will be replaced, it warns first. A Restore done page
  confirms what was restored, then Groot started or Groot not
  started confirms the start answer.
- **Remove Installer** — remove this installer binary. Groot must be
  removed first: total removal is 2 steps, Remove Groot, then Remove
  Installer. A `reinstall.txt` is left behind with the command to
  download the installer again.

Or run it with a flag:

```sh
./install-groot --help       # show all options
./install-groot --dry-run    # walk through without writing anything
./install-groot --check-only # check binary and Docker runtimes
./install-groot --list-instances # list Groot instances and state
./install-groot --instance <name> --start-groot # act on one instance
./install-groot --version    # show the installer version and exit
# Groot (same as the menu items):
./install-groot --install-groot   # install Groot
./install-groot --update-groot    # pull the versioned image and restart it
./install-groot --remove-groot    # remove Groot (bot, local configuration, local database); installer and external Postgres database stay
./install-groot --remove-installer  # remove this installer; only after Groot is removed
./install-groot --start-groot     # start, restart, or view its logs
# Backup:
./install-groot --backup    # create a backup into ~/.groot-installer/backup/
./install-groot --restore   # restore a backup; warns first if Groot is already installed
# Installer:
./install-groot --update-installer  # a newer installer replaces itself
```

Instances: local binary in `~/.groot/bin/`, local Docker in
`~/.groot/docker/`, or remote over SSH. Each instance is separate.
Only those respective folders count as installed; files directly
in `~/.groot/` are ignored.
The installer records them in `~/.groot-installer/instances.json`.
Backup and snapshot keep the latest and previous copy, with a
`backup.json` in backup folders and `snapshot.json` in snapshot
folders, each with SHA-256 checksums. The SQLite database sits
under `data/` in the backup or snapshot folder, mirroring the
runtime layout, so a manual copy also works. Auto-snapshot is off by
default, shows a tick on the selected scope, never asks, and
runs before a confirmed change is applied.

Logs: Docker `cd ~/.groot/docker && docker compose logs -f groot`;
binary `journalctl --user -u groot-<instance>.service` or
`~/.groot/bin/logs/groot.log`. Binary log choices are
no logs (first and default), journal, log file, or both.
Remote install asks for the SSH login first. The remote check
uses separate simple SSH commands, with no curl or wget on
the target. Step 0 also checks the remote computer, not this
machine. Runtime choices
show Remote Binary or Remote Docker with the SSH address.
Remote Docker checks its data folder before Compose starts
and creates it only if missing,
and a setup failure shows the full Docker error.
No SSH password is stored. Opening the main menu or running
`--list-instances` never asks for an SSH login; a remote
instance shows Unknown state until it is selected. If a
password is needed after selection, the installer asks on its
own SSH password page: Enter login, Esc or Left back, Ctrl+C
quit, and empty is a valid input. That one login is reused.

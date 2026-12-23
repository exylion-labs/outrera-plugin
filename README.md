# Outrera plugin

Adds Outrera (https://outrera.com) to Claude and ChatGPT, in the desktop apps
or the terminal. You sign in with your own Outrera account.

For installations before version 2, remove the old plugin and marketplace, then
install Outrera and sign in again. Your existing account and workspace stay the same.
For terminal installations, disable the previous updater first and back up its
installed skill folders outside the skills directory. Keep any custom edits.

## Claude Code

Paste these into Claude Code, one at a time:

```text
/plugin marketplace add exylion-labs/outrera-plugin
/plugin install outrera@outrera
```

Type `/reload-plugins`, then `/mcp`, choose outrera and authenticate.

## Codex CLI

Connect Chrome first. Close Codex if it's open, then run this in a terminal:

```text
codex mcp add chrome-devtools -- npx chrome-devtools-mcp@latest --autoConnect
```

In Chrome, open `chrome://inspect/#remote-debugging` and tick Allow remote
debugging. This gives Codex full control of that Chrome, including its cookies
and saved data. Untick it to turn it off.

Start Codex, type `/plugins`, choose Add Marketplace and enter
`exylion-labs/outrera-plugin`. Choose Outrera, then Install, and choose Allow in
the browser. Outrera works in the same session.

## Claude desktop app

In the Code tab, open Plugins, choose Add, then Add marketplace, and enter
`exylion-labs/outrera-plugin`. Choose + next to Outrera. Start a new session and
say hello, then open Connectors and choose Connect next to Outrera.

## ChatGPT desktop app

Open Plugins, choose Add, then Add a marketplace, and enter
`exylion-labs/outrera-plugin`. Open the Personal tab, choose + next to Outrera,
then choose Allow in the browser.

## Skill updates in chat

When your agent opens the Outrera workspace, it checks the current version.
If its skill is missing or outdated, the agent can read the latest workflow
directly from Outrera in the same conversation. No installer is required.
This works with the connected Outrera tools even without local file access.
If the app has cached an older tool list and cannot read the public skill,
reconnect Outrera to refresh the tools.

On the next interactive use of an older skill, Codex or Claude Code can
also start the existing Outrera update job immediately on the same computer.
This requires local command access and an enabled daily updater. Once enrolled on version 2,
users do not need to reinstall for routine updates. The daily schedule stays in place.
Cloud chats and scheduled runs use in-chat refresh only. If you disable the
daily updater, Outrera also skips these on-demand job starts.

## Optional daily updates for installed copies

On macOS or Linux with user systemd, run this once in a terminal with
Python 3.8+ and the same Codex or Claude Code installation you use for Outrera.

```sh
curl -fsSL https://outrera.com/plugin/install.sh | OUTRERA_MARKETPLACE_ONLY=1 sh
```

This refreshes the Outrera Git marketplace through the available CLIs each
day. It skips clients without that marketplace. For an older terminal
installation that copied the skills, omit `OUTRERA_MARKETPLACE_ONLY=1` to
upgrade it and enable daily updates. The updater never signs in or runs
outreach. Restart your Codex session or use `/reload-plugins` in Claude Code
to load new files. Desktop installations without an accessible CLI use the
app's plugin update controls. Claude Code also offers native auto-update
under `/plugin` → Marketplaces → outrera.

Check now with `python3 ~/.outrera/update.py`. Stop the daily job with
`python3 ~/.outrera/update.py disable`. The job runs under your user account
and is independent of outreach schedules.

This repository is generated; changes made here are overwritten. All rights
reserved.

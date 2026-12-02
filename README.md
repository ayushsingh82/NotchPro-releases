# NotchPro downloads

Mac downloads for [NotchPro](https://github.com/ayushsingh82/NotchPro). Get the latest build from the [Releases](../../releases/latest) page.

- Apple silicon (M1/M2/M3/M4): `NotchPro-<version>-arm64.dmg`
- Intel Macs: `NotchPro-<version>-x64.dmg`

macOS 13 or later. Works on Macs without a notch too: the panel hangs from the top centre of the screen.

## What's inside

Rest the cursor on the notch and a panel drops out with eleven tools:

- **Home**: clock, weather, now playing with controls, your next reminder, a running timer, a pinned note, and today's agent usage.
- **Clipboard**: searchable history, with anything shaped like a secret dropped before it is stored.
- **Shelf**: drop files in, drag them back out into any app.
- **Notes** and **Scratchpad**: short notes, and one box that never closes.
- **Timers**: a timer, a millisecond stopwatch and a hydration reminder.
- **Stats**: CPU, memory, GPU, disk, network, battery, load and swap, live.
- **Agents**: Claude Code and Codex tokens and estimated cost, Claude's 5-hour window, Codex's plan limits, and which session is waiting for you. Cursor plan usage once you connect it.
- **Calendar**: the next seven days, with add, edit, delete and one-click meeting join.
- **Weather**: any city, seven days.
- **Message**: text that scrolls across the closed notch until you stop it.

Plus **Recall**, a searchable memory that stays on your Mac, and optional **agent approvals**: Claude Code and Codex ask the notch before running a command.

## First time opening

The app isn't notarized yet, so macOS warns the first time:

1. Drag NotchPro to Applications.
2. Right-click NotchPro, choose **Open**, then click **Open** again.
3. If there's no Open option: System Settings > Privacy & Security > **Open Anyway**.
4. Or run `xattr -cr /Applications/NotchPro.app` in Terminal.

Allow Calendar, Reminders and Spotify/Music when macOS asks.

## What goes online

Weather (the city you search, to Open-Meteo), a public model price table once a day for the Agents tab's cost estimates, and cursor.com only if you click **Connect Cursor**. The Agents tab reads Claude Code and Codex logs for token counts and timestamps only, never your prompts or code. No account, no analytics.

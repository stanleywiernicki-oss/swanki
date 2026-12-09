# SWANKI

An Anki add-on for USMLE-style studying, made by a medical student.

## Features

- **Question Status column**: a UWorld-style numbered list on the left of NBME-style cards. It restarts every study session, colors each number by how you answered (Again / Hard / Good / Easy), and lets you click a past number for a read-only preview. Display only: it never changes Anki's timer, grading or scheduling.
- **Working Previous button** on NBME-style cards: undoes your last answer, same as Ctrl+Z.
- **Question timer**: times each card until you reveal the answer and shows today's counts by time range in a banner on the Decks screen.
- **Focus panel** (Ctrl+Alt+M): Pomodoro focus timer (Ctrl+Alt+P), ambient sounds, music player, task list, focus report and charts.
- **Online leaderboard** (opt-in): ranks SWANKI users by time spent answering cards (Today / This week / All time).
- **Study heatmap**, **Decks-screen themes** (Matrix, USA flag, DVD, neon), custom cursor, mini-games for breaks.
- **Version backups**: every version is zipped to Documents\Anki\Add-ons\SWANKI\Versions so you can roll back.

Everything lives in the **SWANKI** menu in Anki's top bar.

## Install

In Anki: Tools → Add-ons → Get Add-ons…, paste the add-on code from AnkiWeb, then restart Anki.

## Leaderboard privacy

Nothing is shared unless you turn on "Share my stats" (Focus panel → Report → Leaderboard). When on, SWANKI sends only your display name and, per day, how long you spent answering cards and how many you answered. It is taken from Anki's own review log, counting at most 2 minutes per card. No deck names, card content or personal details are sent. Turning sharing off deletes your data from the server.

## Help, bugs and ideas

Open an issue here: https://github.com/stanleywiernicki-oss/swanki/issues

## Version history

See [CHANGELOG.md](CHANGELOG.md).

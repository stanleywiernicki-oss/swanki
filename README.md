# SWANKI

An Anki add-on for USMLE-style studying, made by a medical student.

Everything lives in the **SWANKI** menu in Anki's top bar:

```
Focus Music        Ctrl+Alt+M
Focus Timer        Ctrl+Alt+T
Mini-Games
Exam Countdown…
──────────
Look       ▸  Theme, Animation Speed, Neon Effect, Accent Color, Cursor, Laser Pen, Minimal Decks Screen
Stats      ▸  Question Timer History, Timer Banner, Study Heatmap
Settings   ▸  SWANKI Enabled, Feature Switches, NBME Style, Close Pop-ups on Outside Click, Versions & Backups
```

Every part can be switched off (Settings → Feature Switches). Switches only change what SWANKI shows or does: your cards, notes, scheduling and review history are never touched.

## Features

### On NBME-style cards
- **Question Status column:** a UWorld-style numbered list on the left of NBME-style cards (note types with "NBME" or "NMBE" in the name). It restarts every study session, marks each card with a green ✓ (correct) or red ✗ (incorrect), and lets you click a past number for a read-only preview. Display only: it never changes Anki's timer, grading or scheduling.
- **Previous button:** undoes your last answer, same as Ctrl+Z.
- **AnKing cards in NBME style** (optional): shows AnKing cards with your NBME-style design during review. Display only.

### Focus
- **Focus Music** (Ctrl+Alt+M): built-in focus sounds and tracks, layered ambience (rain, storm, ocean, fireplace, wind, stream, noise), your own music, and saved mixes.
- **Focus Timer** (Ctrl+Alt+T; Ctrl+Alt+P starts / pauses): Pomodoro with short and long breaks, tasks, settings, statistics, and study time per deck. Its colors follow your theme.
- **Report** (📊 in the Focus Timer): focus history and charts, with Pomofocus CSV import and export.
- **Click away to close:** the Focus, Games and Report windows close when you click elsewhere in Anki. Music keeps playing and the timer keeps running.

### Progress
- **Question timer:** times each card until you reveal the answer and shows today's counts by time range on the Decks screen.
- **Study heatmap** with your streak, **XP and levels** with daily challenges, **exam countdown** with a daily plan, and a **deck overview** (retention, hard cards, study time) after you click a deck.
- **Online leaderboard (opt-in):** ranks SWANKI users by time spent answering cards (Today / This week / All time).

### Look and breaks
- **Decks-screen themes:** neon city, neon photo scenes, Matrix rain, waving USA flag, bouncing logo. With Matrix rain, hold the right mouse button on an empty spot and the rain splashes off your cursor like an umbrella.
- **Cursor:** custom shapes, colors and glow, a laser pen trail, or one-click **Default Cursor**.
- **Mini-games** for breaks (Neon Run, Snake, Pong) and an attention-reset screen.
- **Version backups:** every version is zipped to `Documents\Anki\Add-ons\SWANKI\Versions` so you can roll back.

## Install

In Anki: Tools → Add-ons → Get Add-ons…, paste the add-on code from AnkiWeb (**2071116412**), then restart Anki.

## Leaderboard privacy

Nothing is shared unless you turn on "Share my stats" (Focus Timer → 📊 Report → Leaderboard). When on, SWANKI sends only your display name and, per day, how long you spent answering cards and how many you answered. It is taken from Anki's own review log, counting at most 2 minutes per card. No deck names, card content or personal details are sent. Turning sharing off deletes your data from the server.

## Help, bugs and ideas

Open an issue here: https://github.com/stanleywiernicki-oss/swanki/issues

## Version history

See [CHANGELOG.md](CHANGELOG.md).

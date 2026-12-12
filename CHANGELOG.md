# SWANKI version history

Each version adds 0.1. Full backups of every version from 2.9 on are in
`Documents\Anki\Add-ons\SWANKI\Versions` (SWANKI menu → Versions & backups).
To go back: close Anki, unzip a version over the add-on folder, restart Anki.
Older versions (2.1–2.8) only have their main file (`__init__.py`) saved, in
`Versions\Partial backups (2.1-2.8)`.

## 2.41 — Cleaner menu, click-away windows, Matrix umbrella
- **Minimal SWANKI menu:** Focus Music, Focus Timer, Mini-Games and Exam Countdown on top; everything else grouped under **Look**, **Stats** and **Settings**. No icons, short names, checkmarks for on/off items. Every feature and shortcut is still there.
- **Click away to close:** Focus Music, Focus Timer, Mini-Games and Report close when you click anywhere else in Anki (an empty spot on the Decks screen, for example). Music keeps playing and the timer keeps running. Switching between SWANKI windows or into another program leaves them open. Turn it off in Settings → Close Pop-ups on Outside Click.
- **Matrix umbrella:** with the Matrix rain theme, hold the right mouse button on an empty spot of the Decks screen. The rain lands on your cursor tip, splashes off and pours down both sides, leaving a dry patch underneath that follows you as you drag. Right-clicking a deck still opens its menu.
- **Focus Timer follows your theme:** the timer card's colors (Focus / Short break / Long break, Start button, round dots) match Neon, Matrix, USA flag and Bouncing logo, with darker shades in light mode. With no theme it looks as before.
- **Default Cursor** (Look → Cursor): one tick for the plain system cursor with no glow and the laser pen off; untick to get your previous cursor back.
- **Question Status marks:** UWorld-style green ✓ (correct) and red ✗ (incorrect) next to each number; the current card is highlighted in NBME blue.
- **During breaks** setting moved to Focus Music (keep playing, pause music, or pause music + ambience).
- Report checkboxes restyled as round green checks.
- The SWANKI on/off switch is now a plain "SWANKI Enabled" item.

## 2.40 — Focus Music and Focus Timer windows
- The Focus panel is now two small windows, styled like Synapse's:
  - **Focus Music** (♫ in the top bar, Ctrl+Alt+M): two tabs. **Sounds**: a big now-playing card with a spinning record, the 7 built-in focus sounds as tiles, and your own songs and folders. **Ambiance**: the master mixer and Stop all, your mixes (built-in and saved, with music), and every ambient layer with L / M / H levels. Toggles: *Resume playback on startup* and *Play when a focus session starts*.
  - **Focus Timer** (⏱ in the top bar, Ctrl+Alt+T; Ctrl+Alt+P still starts / pauses): the timer and four tabs: **Tasks**, **Settings** (− / + steppers, switches), **Statistics** (total Pomodoros, focus time, current and best streak, last-7-days chart, today, reset) and **Analytics** (study time per deck over 30 days, with subdecks you can open).
- Closing a window only hides it: music keeps playing and the timer keeps counting. The top bar shows the countdown while the timer runs.
- Fixed: the heatmap's date pop-up appeared far from the cursor when a theme was on.

## 2.30 — Deck overview, sleek music player, harder XP
- **Harder XP:** 1 XP per minute answering + 1 XP per 10 cards; challenges give 15–50 XP. Attending (lv 65) now takes about a year of 4 h/day; Legend (lv 100) about 2.5 years.
- **Deck overview panel** (after clicking a deck): review / learn / new progress, 30-day retention with a mood face, hard cards (3+ lapses) and finished cards (mature) you can click to browse, 30-day study time, and a Brainstorm cloud of the deck's most frequent bold / underlined / cloze terms.
- **Report → Study time by deck** (last 30 days, answering time per top-level deck).
- **Minimal Decks screen** (SWANKI menu): one compact strip instead of SWANKI's cards.
- **Accent color** (SWANKI menu): Auto, Ocean, Orchid, Forest, Deluge, Horizon, Dusty, Coral, Gold, used across SWANKI's widgets and windows.
- **Music player redesign:** album-art player, big play button, "SWANKI sounds" tiles and "My music" tabs (your own files work as before).
- **4 new built-in sounds:** Beta focus (18 Hz), Library, Jazz café, Cozy fireside.
- **Pomodoro:** day streak, best streak and sessions in the Focus panel, plus a mini "⏱ Focus" timer in Anki's top bar (click to start / pause).

## 2.22 — Games follow your theme
- Neon Run, Snake and Pong now follow Anki's Light / Dark / Follow system setting and your SWANKI theme (neon, Matrix, USA, default): backgrounds, snake and food colors, paddles, ball, text and menus. Neon Run uses lighter versions of each level's scenery in light mode.

## 2.21 — Built-in focus music
- Three tracks made live inside SWANKI (no files, no copyright): Lo-fi beats, Ambient piano, Alpha focus (10 Hz binaural, use headphones). They sit at the top of your music list and work with auto-play and saved mixes.

## 2.20 — XP, levels and daily challenges
- XP from Anki's own review log: 10 XP per minute answering (max 2 min per card) + 1 XP per card, plus daily challenge bonuses.
- Levels 1–100 with med-school ranks (Pre-Med → MS1 … Intern → Chief Resident → Attending … Legend of Medicine).
- 3 daily challenges, checked automatically. Level card with streak on the Decks screen.
- Your level and rank show on the leaderboard.

## 2.19 — Exam countdown and daily plan
- SWANKI → Exam countdown: add exams (name, date, decks).
- Countdown bars on the Decks screen plus today's plan: new cards per day needed to finish by the exam, reviews due, and whether you're on track.

## 2.18 — AnKing cards in NBME style (display only)
- SWANKI → "Show AnKing cards in NBME style": AnKing cards are drawn with your AnKing NMBE design, with the Question Status column and undo. Notes, history and AnkiHub updates are untouched.

## 2.17 — Feature switches
- SWANKI → Feature switches: turn each part of SWANKI on or off.

## 2.16 — Kill switch
- SWANKI → "SWANKI is ON/OFF" (Ctrl+Alt+K) pauses every SWANKI feature at once. Cards are never touched.

## 2.15 — Report and Games follow your theme
- Report and Games windows now follow Anki's Light / Dark / Follow system setting and the SWANKI theme, like the Focus panel. (The game play areas themselves stay dark.)

## 2.14 — Focus panel: auto-play, music in mixes, light mode
- Music can start by itself: Music → Auto-play (when the Focus panel opens / when a focus session starts / off).
- Saved mixes can include the song and music volume (tick "+ music"); ♫ marks mixes with music.
- Focus panel colors follow Anki's Light / Dark / Follow system setting and the SWANKI theme (neon, matrix, USA, default).
- Fixed the deck panel flickering during lightning on neon themes.

## 2.13 — Online leaderboard goes live
- Connected to the SWANKI Supabase server. Turn sharing on in Focus panel → Report → Leaderboard.

## 2.12 — Question Status column
- Numbered list on the left of NBME Question, NBME Question+ and AnKing NMBE cards, like UWorld.
- Starts fresh every study session: 1 = first card shown, 2 = second, and so on. A card you
  pressed Again on gets a new number when it comes back.
- Each number is colored by your answer (Again / Hard / Good / Easy); the current card is highlighted.
  Greyed numbers show how many cards are still due.
- Click a past number for a read-only preview of that card (never re-grades it).
- Top-left box shows "Item: N of total". Undo removes the last number. Display only: timing and
  scheduling are unchanged.

## 2.11 — Previous (undo) button on all NBME card types
- Previous button on NBME Question and NBME Question+ now undoes the last answer, same as Ctrl+Z
  (AnKing NMBE already had it).

## 2.10 — Version history and backups
- This changelog.
- Automatic zip backup of each new version, plus SWANKI → Versions & backups menu.

## 2.9 — Online leaderboard (built, not live yet)
- Focus panel → Report → Leaderboard: rankings by time spent answering cards (Today / This week /
  All time), opt-in sharing with a display name. Waiting on the Supabase server to be set up.

## 2.6 – 2.8 — Focus panel, games, laser cursor
- Focus panel (Ctrl+Alt+M): Pomodoro focus timer (Ctrl+Alt+P), ambient sounds, music player, tasks.
- Report window: focus history, charts, Pomofocus CSV import/export.
- Mini-games for breaks / attention reset.
- Laser cursor trail.

## 2.5 — Study heatmap
- Review heatmap on the Decks screen.

## 2.4 — Custom cursor
- Cursor shape, size, color and glow options.

## 2.3 — Neon photo themes
- Photo-based neon Decks-screen themes, with shuffle.

## 2.2 — Neon themes
- Neon City and Neon Rain Decks-screen themes, glow toggle.

## 2.1 and earlier
- Started as "Question Timer Ranges", renamed "SW Mods", then "SWANKI".
- Times each card until the answer is shown; today's counts by time range in the SW banner on the
  Decks screen; Question Timer history table.
- SWANKI top-bar menu; Matrix, USA flag and DVD themes.

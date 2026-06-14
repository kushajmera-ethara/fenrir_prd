# Tilethorn - Word Puzzle Website

---

## Project Context

Tilethorn is a calm word game for the web. You open it, you are handed a hidden five letter
word, and you have six tries to find it. After each try the tiles change colour to show how
close you were, and the game quietly keeps your runs so you can watch a streak build.

This is a front of house web build. There is no back end to write and nothing to connect to.
The puzzle words are handed to you and read by the page, and your records stay on your own
device. You hand back a working site, its source, a short screen tour, a page of developer
notes, and a record of your testing.

## How to Use This Brief

There are five hand-backs, listed in the Hand-back Overview. All five are needed.

This brief carries everything: the platform, the screens, the way a round is played, the
records that are kept, and the features. The puzzle words the page reads are printed in the
Word Set Data section of `assets.pdf`, and a picture of the Play screen is supplied as
`reference_image.png`. Build the site so it behaves exactly as written here.

Tilethorn is played for fun and personal records only. There is no prize, nothing is bought
or sold, and a round is decided by your guesses, not by chance.

## Hand-back Overview

1. Working Site - a word puzzle site that runs offline from an index.html file.
2. Source - the readable source behind the site.
3. Screen Tour - a short visual tour of the five screens.
4. Developer Notes - a short page on how to run it and how it is built.
5. Test Record - a short record of where and how it was checked.

All five hand-backs are needed. A submission that covers only some of them is not finished.

---

## Working Conventions

These apply to every hand-back unless a hand-back says otherwise.

**Platform.** Build on the plain web stack: HTML for the layout, CSS for the look, and
JavaScript for the behaviour, drawing the tiles as page elements or on a canvas at your
choice, and saving records and choices on the device in the browser. The site is a folder of
static files opened straight from index.html, loads in any recent browser, and keeps working
offline. There is no back end, no sign in, and no outside call of any kind. A helper library
on top of the plain stack is your call and is not required.

**Words from data.** The puzzle words are read from the supplied set, not typed into the
code, so the set can be changed in one place.

**Records.** Counts are whole numbers, and the win rate is shown out of a hundred.

**For fun.** Tilethorn is played for fun and for your own records. There is no prize and
nothing bought or sold.

**Hand-back shape.** Hand back the site and the source as folders, and the screen tour, the
developer notes, and the test record as PDFs. Use any tools you like; the requirement is on
the handed-back files.

**Exact names.** Use the exact names in the Hand-back Summary. Do not add a version word such
as `_v2` or `_final`.

---

## What Is Supplied

Two items come with this task. Both are there only to be used, not changed.

| Item | Used by | Contents |
|---|---|---|
| `assets.pdf` | All hand-backs | The full brief, and the word set the page reads (the answers, the accepted words, and the default settings), printed in the Word Set Data section |
| `reference_image.png` | All hand-backs | A picture of the Play screen, showing the tile grid and the on-screen keyboard, as a guide |

The page reads the puzzle words from the Word Set Data section of `assets.pdf`.

---

## Platform and Build

Build Tilethorn on the plain web stack and nothing heavier. It loads in any recent browser,
keeps working offline, and is a folder of static files opened straight from index.html. There
is no back end, no sign in, and no outside call; nothing leaves the page. It works by typing,
tapping, or clicking, and fits a phone and a desktop.

Build with:
- HTML for the layout, CSS for the look, and JavaScript for the behaviour.
- Tiles drawn with page elements or on a canvas, your choice.
- Records and choices saved on the device in the browser.
- A folder of static files opened straight from index.html, working offline.
- No back end, no stored data away from the device, no sign in, and no outside call.
- A helper library on top is optional and not required.

---

## The Screens

The site is a handful of screens. You can always step back to Play from anywhere.

| Screen | What it does |
|---|---|
| Play | The main screen. Holds the tile grid, the on-screen keyboard, and the running result. |
| How to Play | A short page that explains the tries, the tile colours, and the goal. |
| Stats | Your runs so far: games played, wins, win rate, current streak, best streak, and a small chart of how many tries your wins took. |
| Archive | A list of earlier words you can pick and play again. |
| Settings | Turns sound on or off and a colour friendly tile set on or off. Your choices are remembered. |

---

## How the Game Works

A round works the same way every time.

- A round hides one five letter word, and you get six tries to find it.
- Each try is a five letter word, entered by typing or by tapping the on-screen keyboard, and sent with Enter.
- A try is only sent if it is a real word from the supplied accepted list, otherwise the row waits for a valid word.
- After a try is sent, each tile turns one of three colours: placed for a right letter in the right spot, present for a right letter in the wrong spot, and absent for a letter that is not in the word.
- Every key on the on-screen keyboard takes the best colour it has earned so far.
- Guess the word and the round is won; use all six tries without finding it and the round ends and the word is shown.
- A round is built from a word in the supplied set, and the Archive lets you replay earlier words.

---

## Records and Streaks

Tilethorn keeps a light record of how you are doing, all on your own device.

- Games played and games won are counted, and the win rate is shown as a whole number out of a hundred.
- The current streak counts wins in a row, and the best streak remembers your longest run.
- A small chart shows how many tries your winning rounds took, from one up to six.
- All of this is saved on the device, so it is still there the next time the page is opened, until the browser data is cleared.

---

## The Features

Build all of these.

- A Play screen with a six row grid, five tiles to a row, and an on-screen keyboard.
- Typing and tapping both enter letters, Backspace clears the last one, and Enter sends a full row.
- A try is accepted only when it is a real word from the supplied accepted list.
- Each sent try colours its tiles as placed, present, or absent against the hidden word.
- The on-screen keyboard keys take the best colour each letter has earned.
- Winning shows a short well done, and losing reveals the hidden word.
- A How to Play screen explains the tries, the colours, and the goal in plain words.
- A Stats screen shows games, wins, win rate, current streak, best streak, and the tries chart.
- An Archive screen lists earlier words and lets you replay any of them.
- A Settings screen turns sound on or off and a colour friendly tile set on or off, and both are remembered.
- Clear steps between Play, How to Play, Stats, Archive, and Settings, with a way back to Play.
- The site fits a phone and a desktop and works by typing, tapping, or clicking.
- Everything is saved on the device, and the page works offline with nothing sent away.

---

## Deliverable 1 - Working Site

Hand back the working site in a folder named `play_build`, opened from `play_build/index.html`.

- Run the whole game offline in a recent browser from plain static files.
- Read the puzzle words from the supplied set rather than typing them into the code.
- Respond to typing, tapping, and clicking, and fit a phone and a desktop.

## Deliverable 2 - Source

Hand back the source in a folder named `play_source`.

- Keep the layout, look, behaviour, and any data tidy and easy to follow.
- Add short notes in the code so the logic can be read.

## Deliverable 3 - Screen Tour

Save the screen tour as `screen_tour.pdf`.

- Show each of the five screens with a short line about what it does.
- Show one round in progress so the tile colours are clear.

## Deliverable 4 - Developer Notes

Save the developer notes as `developer_notes.pdf`.

- Explain how to open and run the site, the file layout, and the main build choices.
- Say what is kept on the device, such as the records and the chosen settings.

## Deliverable 5 - Test Record

Save the test record as `test_record.pdf`.

- List what you checked: a phone and a desktop, by typing, tapping, and clicking, recent browsers, and offline.
- Note the result of each check and anything to keep an eye on.

---

## Hand-back Summary

| Hand-back | Output |
|---|---|
| Working Site | `play_build/` opened from `play_build/index.html` |
| Source | `play_source/` |
| Screen Tour | `screen_tour.pdf` |
| Developer Notes | `developer_notes.pdf` |
| Test Record | `test_record.pdf` |

All five outputs are needed. A submission missing any output is not finished.

---

## Acceptance Checks

- All five hand-backs are present and named as written, and the site opens and runs from `play_build/index.html`.
- A round hides a five letter word from the supplied set and allows six tries.
- A try is accepted only when it is a real word from the supplied accepted list.
- Each sent try colours its tiles as placed, present, or absent against the hidden word.
- The on-screen keyboard keys take the best colour each letter has earned.
- Winning ends the round well, and losing reveals the hidden word.
- The Stats screen shows games, wins, win rate, current streak, best streak, and the tries chart.
- The Archive screen lists earlier words and lets you replay any of them.
- Settings turns sound on or off and a colour friendly tile set on or off, and both are remembered.
- You can move between Play, How to Play, Stats, Archive, and Settings, with a way back to Play.
- The puzzle words are read from the supplied set rather than typed into the code.
- The whole site runs offline from static files, with no back end, no sign in, and no outside call.
- Records and chosen settings are kept on the device and are still there on the next visit.
- The site fits a phone and a desktop and works by typing, tapping, and clicking.
- Tilethorn is played for fun and personal records only, with no prize and nothing bought or sold.

---

## What Stays Out

- For fun only: there is no prize, nothing is bought or sold, and rounds are decided by your guesses, not by chance.
- Front of house only: plain web stack, with no back end, no sign in, and no outside call.
- One game: build the word puzzle described here and do not add other games.
- Words from data: read the puzzle words from the supplied set and do not type them into the code.
- Build freely: how you build it is your call within the plain web stack, and a helper library on top is optional.

---

## Final Note

This brief, together with the supplied word set in `assets.pdf`, is self-contained. The five
outputs described here are the complete hand-backs for the Tilethorn word puzzle website.

---

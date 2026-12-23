# Using Glint

Everything Glint does today, in detail. The short version is in the [README](../README.md).

- `Alt+Space` (or `Ctrl+Space` if taken) opens and closes the panel.
- Drag Glint by bare glass (the empty search field, or free space in a panel) to move it. It opens there
  again until Glint or Windows restarts, then goes back to its usual place. At the bottom of the screen it
  glides up to make room for a panel, and back down when the panel folds.
- Right-click an app, file or folder for a menu: Save (Remove on a favourite) and Add to a word. Favourites head the Apps
  panel, above all apps, and are kept in `%APPDATA%\Glint\favourites.tsv`.
- The Apps panel has a row of categories (Tab, Shift+Tab or a click). They come from the list Windows' own Start
  menu uses, with Glint's rules for the many apps it does not know; what neither knows is under Other.
- Hold the left button on an app in the Apps panel to pick it up. Drop it on a category to move it there (kept in
  `%APPDATA%\Glint\categories.tsv`), or among the favourites, in any order. Rest on All to get from a category to
  the favourites. A favourite dropped below them leaves them; Esc puts the app back.
- In the Clipboard panel a click or Enter pastes an item; right-click it to paste, copy or delete it.
- An open `(` shows a faint `)` after the text: type it, or press Tab or Right at the end to take it. Maths
  works without it (`-6(2` is -12).
- Up/Down (Page Up/Page Down for first/last) move through results; Enter or a click opens the selected app.
- The field edits like a Windows text box: Left/Right, Ctrl for words, Shift to select, Home/End,
  Backspace/Delete (Ctrl for words), Ctrl+A/C/X/V, click to place the caret, drag or double-click
  to select. The caret blinks on the compositor (no timer in Glint). IME input is committed through
  WM_CHAR with the IME's own composition window placed at the caret.
- The tray icon (the Lens; Windows 11 may first place it under the ^ overflow) opens Glint
  on left click. Its right-click menu has Open, Look, Shortcut (Alt+Space, Ctrl+Space, Ctrl+Shift+Space,
  Alt+Shift+Space; a taken shortcut keeps the current one), Start with Windows (off until you turn
  it on; a per-user Run entry), Refresh apps and Quit.
- Settings are saved in `%APPDATA%\Glint\settings.ini`. Launching `glint.exe` again opens the
  running instance.
- Opening pops the glass in on a spring while the chips bud out of the bar's end; closing draws
  them back in as the glass shrinks and dissolves.
- Typing runs the chips into the bar like liquid (it reaches for each one, swallows it and pinches
  off) and then grows it into the results panel; clearing the query reverses it. Escape clears, then
  dismisses.
- Panels: hovering a chip previews it in the bar (its name and a Windows key + digit hint). A click on
  the chip, or Windows key + 1..4 while Glint is open, merges the chips into the bar and opens that
  panel; the same again, Escape or Backspace on an empty query goes back. Apps shows every installed
  app as a grid (typing filters it; arrows, Page Up/Down and the wheel move through it; Enter or a
  click opens the app). Clipboard lists the last 8 copies (text, images with a thumbnail, files),
  kept in memory only and forgotten when Glint quits; Enter pastes the selected copy into the window
  you were in, Delete removes it, typing filters. Copies an app marks as private (password managers
  do) are not kept. Windows notifies Glint of each copy, so nothing runs in between. Actions holds
  the PC's switches and controls, and your words (both below). Closing a panel folds it back with its items still drawn, clipped by
  the glass. Windows key + 1..4 belong
  to the taskbar, so Glint takes them with a low-level keyboard hook that exists only while it is
  open.
- The PC: the tiles on top of the Actions panel are switches (Dark mode, Do not disturb, Wi-Fi, Bluetooth) and controls (Lock,
  Sleep, Restart, Shut down, Empty bin). Click one, or go up to it with the arrows and press Enter or Space.
  - The volume is the slider above them: drag it, click where it should go, or turn the wheel over it. With it
    selected, Left and Right change it by 2 and Enter mutes, as does a click on the speaker. It follows the keyboard's
    own volume keys. In the main search, `volume` shows it and `volume 30` and Enter sets it.
  - A lit tile is on. They show how the PC is when Glint or the panel opens. What the PC does not have is left out;
    what cannot be used now (an empty bin, a radio switched off by the hardware) is dimmed.
  - Restart, Shut down, Empty bin and turning Bluetooth off ask first. Press Enter again or click the question to go
    ahead; Escape or a click elsewhere does not. Holding Enter down never answers.
  - Restart and Shut down never force an app to close, so Windows can still stop for unsaved work. Emptying the bin is
    for good.
  - Dark mode changes Windows and apps; Glint's own colour stays as set in its tray menu.
  - From three typed characters the main search finds them too, under This PC, in English and Spanish (`dark`,
    `silencio`, `reiniciar`).
- Words: a short word of yours brings up the things you put in it. Type `play` in the main search and its apps
  come first, under the word; `play mar` looks only inside it. Words are made in the Actions panel:
  - Type a new word and press Enter, then type to add apps, files, folders or a site (`example.com`). Steam games
    and Epic games are groups: each brings its launcher and every game installed, kept up to date by itself.
    Enter makes the word even when a switch has that name; click the switch, or go up to it, to flip it.
  - A word is letters and numbers, up to 12, starting with a letter. Capitals make no difference.
  - The switch (or Space with nothing typed) turns a word off without losing what it holds.
  - Drag a word to reorder the list, or press Alt+Up/Down. The same works for the things inside a word.
  - Right-click a word, or press F2 or Delete, to rename or delete it. Deleting asks once more. Inside a word,
    Delete takes the selected thing out. Escape or Backspace on an empty field goes back.
  - Shift+Enter opens everything in a word at once: with the word typed in the main search and nothing after it, on
    the selected word in the Actions panel, or inside a word. So does a click on Open all, at the end of the word's
    heading or in its right-click menu. Steam games and Epic games open only their launcher.
  - A word can hold settings as well: inside it, type `disturb`, `dark`, `wifi` or `bluetooth` to have them turned on
    or off, or `volume 40`. They are set first, and the rest opens
    once that is done, or after a second and a half; Escape in between opens nothing. Enter on one in the main search does only that one.
  - More than eight things to open, or turning Bluetooth off, asks first. What is missing is skipped, and nothing is
    put back afterwards.
  - Words are kept in `%APPDATA%\Glint\words.tsv`.
- Files: six chips for Windows' own folders (All, Documents, Pictures, Videos, Downloads,
  Folders; Tab, Shift+Tab, `/` or a click switch them). With nothing typed, All shows the files you
  open most as tiles over Windows' recent files; a folder chip shows that folder's recent and newest
  files; Folders shows Quick Access. Typing searches file names through the Windows Search index
  (the index Windows already keeps; Glint has none of its own), ranked by name and by how often you
  open each file. Enter opens, Ctrl+Enter shows the file in File Explorer, Ctrl+C copies it. If
  Windows Search is off, the panel says so and filters the recent files instead.
- The main search also finds files: from two typed characters, up to three matching files follow
  the apps in a small "Files" group, a moment after the apps (apps never wait for the index).
- Quick answers: the main search answers some queries itself, in a row above the apps.
  - Calculator: `2+2*3`, `150 + 10%`, `15% of 80`, `sqrt(2)`, `2^10`. Trigonometry is in degrees,
    `.` is the decimal mark, and a comma only groups thousands.
  - Unit conversions: `10 km in mi`, `72 f to c`, `5 lb`, `2 gb in mb`. A unit on its own converts
    to its usual partner. Volumes are US units, and data units step by 1024.
  - Time zones: `time in tokyo`, `3pm madrid in tokyo`, `15:30 london`. They use Windows' own zone
    rules, daylight saving included.
  - Enter copies the answer and closes Glint; Ctrl+C copies it and keeps Glint open.
  - From three typed characters, matching Windows Settings pages show in a "Settings" group;
    Enter opens the page.
- How often you open files is kept in `%APPDATA%\Glint\files.tsv` (path, count, last opened; at
  most 200 entries, counts halve every 14 days). It changes only when Glint opens a file or the
  Files panel reads Windows' recent list; nothing watches files in the background, and the files
  worker thread ends with the glass when Glint stays hidden.

## Installing and updating

- `Glint-Setup.exe` installs Glint for you only, without an administrator prompt, in `%LOCALAPPDATA%\Programs\Glint`.
  It needs Windows 11 22H2 or later. Installing over an older Glint keeps your settings, words and favourites; if Glint is
  running, it is asked to quit first.
- The tray menu shows the version. Its `Check for updates` looks for a newer one, asks before it downloads, checks that
  the file is the one that was published, installs it and opens Glint again. If anything goes wrong, the Glint you have
  stays.
- That is the only time Glint goes online, and nothing about you is sent.
- Uninstall it in Windows Settings, under Installed apps. It asks whether to delete your settings, words and favourites too.

## Looks

The tray menu's Look item switches between liquid and frosted glass (`look=liquid` or `look=frosted` in
`settings.ini`). Its Glass item sets how clear liquid glass is (`glass=default`, `halfway` or
`clear`), and Colour picks light or dark for either look (`colour=light` or `dark`). Screenshots see liquid Glint; tools that record through Desktop Duplication do not,
because Glint has to leave itself out of its own capture.


## How search ranks

Search covers installed apps: the list Start shows (Win32 shortcuts and packaged apps), read from
the shell's Apps folder on a worker thread at startup and again when Glint opens if the list is
over two minutes old. Ranking: exact name, then name or acronym prefix (`mhw` finds Monster Hunter
Wilds), then word prefix, then fuzzy matches close to the best score (nucleo-matcher). Enter or a
click launches the app the way Start does; icons come from the shell and are cached (up to 256).

The glass (GPU device and compositor) is created when Glint opens and released after it has been
hidden for 60 seconds, so a long-idle Glint holds no GPU resources.

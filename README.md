<div align="center">

<img src="docs/media/banner.webp" alt="The word glint is typed into a glass search bar, which melts into Glint's logo: a glass lens with gold light inside" width="100%">

<br>

**A fast little launcher for Windows 11, made of glass.**<br>
Press <kbd>Alt</kbd>+<kbd>Space</kbd>, type a few letters, and you're there.

[See it](#see-it) · [What it does](#what-it-does) · [Get Glint](#get-glint) · [Shortcuts](#shortcuts) · [Privacy](#privacy) · [Guide](docs/GUIDE.md)

</div>

---

## See it

<img src="docs/media/demo.webp" alt="Glint on a desktop: its round chips melt into the search bar one by one, and the bar opens into the Files panel, then into an answer" width="100%">

<p align="center"><sub>The real app, shown with invented apps and files.</sub></p>

- **Real glass.** Glint bends, frosts and tints whatever is behind it, live.
- **Everything flows.** The chips melt into the bar, and the bar grows into a panel. Nothing just appears.
- **Out of the way.** Hidden, it uses no measurable CPU and about 15 MB of memory, and it lets go of the graphics card after a minute.

## What it does

<table>
<tr>
<td width="50%" valign="top"><img src="docs/media/apps.webp" alt="The Apps panel: a grid of apps under a row of categories"><br><b>All your apps, in order</b><br>Sorted into categories by themselves. Pick an app up and drop it on another category, or among your favourites.</td>
<td width="50%" valign="top"><img src="docs/media/search.webp" alt="Searching for notes finds an app and two files"><br><b>Find apps and files</b><br>Forgiving search that knows initials too: <code>vsc</code> finds Visual Studio Code. Matching files follow right under the apps.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/media/files.webp" alt="The Files panel with frequent files as tiles and recent files below"><br><b>Pick up where you left off</b><br>The files you open most, the recent ones, and your main folders, one key apart.</td>
<td width="50%" valign="top"><img src="docs/media/clipboard.webp" alt="The Clipboard panel with a link, some code, an image and two files"><br><b>Paste something from earlier</b><br>Your last 8 copies: text, images and files. Enter pastes one where you were typing.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/media/pc.webp" alt="The Actions panel: a volume slider, round switches for dark mode, do not disturb, Wi-Fi and Bluetooth, and buttons to lock, sleep, restart, shut down and empty the bin"><br><b>Your PC at hand</b><br>Volume, dark mode, Do not disturb, Wi-Fi and Bluetooth. Lock, sleep, restart or shut down too; what can't be undone asks first.</td>
<td width="50%" valign="top"><img src="docs/media/word.webp" alt="Typing play brings up the three apps in that word, with Open all beside it"><br><b>One word opens it all</b><br>Give a short word to apps, files, sites and settings that go together. Type it, press <kbd>Shift</kbd>+<kbd>Enter</kbd>, and they all open. A word can bring up every Steam or Epic game you have, too.</td>
</tr>
</table>

**Quick answers**, right in the search bar: `15% of 80`, `10 km in mi`, `3pm madrid in tokyo`. Press Enter to copy the result.

**Straight to it.** Type `volume 30`, `dark` or `restart` in the search, or the name of a page in Windows Settings.

**Make it yours** from the tray icon: light or dark, tinted or clear glass, or a simpler frosted look.

## Get Glint

**[Download Glint for Windows 11](https://github.com/AnalogicGoose/Glint-Downloads/releases/latest/download/Glint-Setup.exe)** and open it. It needs version 22H2 or later, and no administrator password.

Glint waits in the tray, next to the clock. Right-click it there to change the shortcut, start it with Windows or pick a look.

### Windows will warn you

The first time, Windows shows a blue window saying **"Windows protected your PC"**. That is because Glint is not signed: the certificate that tells Windows who made an app costs money every year, and Glint is a free personal project. The warning means that Windows does not know Glint, not that it found something wrong.

If you got it from the link above, choose **More info**, then **Run anyway**. Your browser may ask whether to keep the file first.

Some PCs have Smart App Control on, which blocks apps like this without a way past it. We don't suggest turning it off just for Glint.

### Updates

Right-click the tray icon and choose **Check for updates**. Glint asks before it downloads anything, checks that the file is the one that was published, and opens again by itself. Your settings, words and favourites stay.

To remove Glint, go to Installed apps in Windows Settings. It asks whether to delete your settings too.

## Shortcuts

| Press | To |
|---|---|
| <kbd>Alt</kbd>+<kbd>Space</kbd> | Open or close Glint |
| <kbd>↑</kbd> <kbd>↓</kbd>, <kbd>Enter</kbd> | Choose, open |
| <kbd>Win</kbd>+<kbd>1</kbd> … <kbd>4</kbd> | Open a panel while Glint is open: Apps, Files, Actions, Clipboard |
| <kbd>Shift</kbd>+<kbd>Enter</kbd> | Open everything in a word |
| <kbd>Tab</kbd> | Next category or folder in a panel |
| <kbd>Ctrl</kbd>+<kbd>Enter</kbd> | Show a file in File Explorer |
| <kbd>Esc</kbd> | Clear, then close |

Drag Glint by its glass to move it, onto another screen too. Right-click an app, file or copy for more. The [guide](docs/GUIDE.md) covers everything.

## Privacy

- **Nothing about you is sent.** No account, no telemetry. Glint goes online only when you choose Check for updates, and then only to GitHub, to look for a newer version and download it if you say yes.
- **Copies are forgotten.** Clipboard history lives in memory and is gone when Glint quits. Copies that password managers mark as private are never kept.
- **No index of its own.** File search asks the one Windows already keeps.
- **The glass looks, and forgets.** To bend what is behind it, Glint reads the screen while it is open. The picture is never saved, and is dropped when Glint hides.

## Credits

The glass is [SparkGlass](https://github.com/AnalogicGoose/SparkGlass) (by Analogic Goose). Fuzzy matching is by [nucleo](https://github.com/helix-editor/nucleo). Built with Rust and [windows-rs](https://github.com/microsoft/windows-rs).

Glint is proprietary freeware — free to download and use under the [Glint License](LICENSE). All rights reserved.

<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Zenith Filer — a fast, themeable dual-pane file manager for Windows" />
</p>

<p align="center">
  <a href="https://github.com/sulkyjp/zenithFiler_update/releases/latest"><img src="https://img.shields.io/github/v/release/sulkyjp/zenithFiler_update?style=for-the-badge&label=Download&logo=windows&logoColor=white&color=0891B2&labelColor=0B1220" alt="Download the latest release" /></a>
  <a href="https://apps.microsoft.com/detail/9NT1B8XT11GB?mode=direct"><img src="https://img.shields.io/badge/Microsoft%20Store-Get%20it-0078D4?style=for-the-badge&logo=microsoft&logoColor=white&labelColor=0B1220" alt="Get it from Microsoft Store" /></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011-3B82F6?style=for-the-badge&labelColor=0B1220" alt="Windows 10 / 11" />
  <img src="https://img.shields.io/badge/Portable-no%20install-10B981?style=for-the-badge&labelColor=0B1220" alt="Portable, no install required" />
  <img src="https://img.shields.io/badge/Languages-10-8B5CF6?style=for-the-badge&labelColor=0B1220" alt="10 languages" />
  <a href="https://sulkyjp.github.io/zenithFiler_update/"><img src="https://img.shields.io/badge/Manual-Read%20online-22D3EE?style=for-the-badge&labelColor=0B1220" alt="Online manual" /></a>
</p>

<p align="center">
  <a href="#english"><img src="https://img.shields.io/badge/English-Read%20in%20English-22D3EE?style=flat-square&labelColor=0B1220" alt="English" /></a>
  &nbsp;
  <a href="#japanese"><img src="https://img.shields.io/badge/%E6%97%A5%E6%9C%AC%E8%AA%9E-%E6%97%A5%E6%9C%AC%E8%AA%9E%E3%81%A7%E8%AA%AD%E3%82%80-C084FC?style=flat-square&labelColor=0B1220" alt="日本語" /></a>
</p>

<p align="center">
  <img width="2344" height="964" alt="Zenith Filer main window" src="assets/main_window.png" />
</p>

<br>

<a id="english"></a>
<img src="assets/section_en.svg" width="100%" alt="English section" />

<p align="center">
  <a href="#highlights"><b>Highlights</b></a> ·
  <a href="#download"><b>Download</b></a> ·
  <a href="#free--pro"><b>Free &amp; Pro</b></a> ·
  <a href="#features"><b>Features</b></a> ·
  <a href="https://sulkyjp.github.io/zenithFiler_update/"><b>Manual</b></a> ·
  <a href="#latest-changes"><b>Latest changes</b></a> ·
  <a href="#license"><b>License</b></a> ·
  <a href="#feedback"><b>Feedback</b></a>
</p>

<a id="highlights"></a>

## Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ Fast</h3>
      Starts in about a second, and every operation runs asynchronously. Tuned on real measurements to stay responsive even on corporate PCs weighed down by antivirus software.
    </td>
    <td width="50%" valign="top">
      <h3>🧭 Never breaks your flow</h3>
      A ring launcher that opens around the cursor, a command palette that finds every action by name, and a shortcut for everything.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🖥 Terminal, macros &amp; AI inside</h3>
      Up to four ConPTY terminals that follow your folders, macros you build without code, and AI that can run fully locally with Ollama. Everything works with AI off.
    </td>
    <td width="50%" valign="top">
      <h3>🎨 Make it yours</h3>
      57 built-in themes, a community theme store, AI theme generation, and 150 achievements that unlock as you use it.
    </td>
  </tr>
</table>

<table>
  <tr>
    <td><img alt="Amber theme" src="assets/gallery_amber.png"/></td>
    <td><img alt="Crimson theme" src="assets/gallery_crimson.png"/></td>
    <td><img alt="Blueprint theme" src="assets/gallery_blue.png"/></td>
  </tr>
  <tr>
    <td><img alt="Beige theme" src="assets/gallery_beige.png"/></td>
    <td><img alt="Cream theme" src="assets/gallery_cream.png"/></td>
    <td><img alt="Rose theme" src="assets/gallery_rose.png"/></td>
  </tr>
</table>
<p align="center"><sub>Same app, different theme — switch with one click from 57 built-in themes</sub></p>

<a id="download"></a>

## Download

Three ways to get it — the app is the same in all of them:

<p align="center">
  <a href="https://apps.microsoft.com/detail/9NT1B8XT11GB?mode=direct"><img src="https://get.microsoft.com/images/en-us%20dark.svg" width="200" alt="Get it from Microsoft" /></a>
</p>

| How | Best for |
|---|---|
| **[Microsoft Store](https://apps.microsoft.com/detail/9NT1B8XT11GB?mode=direct)** | The easiest install. Updates arrive through the Store |
| **winget** — `winget install sulkyjp.ZenithFiler` | One line in a terminal |
| **ZIP** (below) | Portable: no install, runs from a USB stick, updates itself |

> [!WARNING]
> **Installed with winget?** Until the next release, please don't run `winget upgrade` for Zenith Filer. winget removes the install folder and reinstalls it, which deletes your settings, logs and backups. The app updates itself, so just use the in-app update.

<!-- download-table-en:begin -->
| File | Description |
|---|---|
| `ZenithFiler_v2.8.0.zip` | **Full** — includes the .NET runtime. Best for first-time installs or moving to a new machine |
| `ZenithFiler_v2.8.0_delta_from_2.7.0.zip` | **Delta** — only the files that changed since the previous version |
<!-- download-table-en:end -->

> [!TIP]
> **No installer.** Unzip and run `ZenithFiler.exe`. Settings stay next to the app, so it runs from a USB stick too. Once installed, it keeps itself current with automatic delta updates.
> Supported OS: Windows 10 / 11 (x64).

<a id="free--pro"></a>

## Free &amp; Pro

|  | Free | Pro |
|---|:---:|:---:|
| Browsing, file operations, terminal, themes, search | ✅ Unlimited | ✅ Unlimited |
| Exports, batch operations, folder sync, theme customization | Daily limit | ✅ Unlimited |
| Macros and AI features | Daily limit | ✅ Unlimited |

<p align="center">
  <a href="https://buy.polar.sh/polar_cl_u02Y6qn9QQJCPLre0LwBv58I8Ll2Cg7XYl7pj3PXcyt"><img src="https://img.shields.io/badge/Buy%20Pro-%2415%20one--time%2C%20tax%20included-0891B2?style=for-the-badge&labelColor=0B1220" alt="Buy Zenith Filer Pro — $15, one-time, tax included" /></a>
</p>

> [!NOTE]
> **$15, one-time, tax included.** Checkout is handled by [Polar](https://buy.polar.sh/polar_cl_u02Y6qn9QQJCPLre0LwBv58I8Ll2Cg7XYl7pj3PXcyt), which acts as the merchant of record. Your license key is emailed to you within 24 hours; enter it in Control Deck (`Ctrl+Shift+O`) → License.
> Buying from Japan? Use [Vector](https://www.vector.co.jp/soft/winnt/util/se528637.html) instead.

<a id="features"></a>

## Features

<sub>Click a category to expand it · Every feature is explained in the <a href="https://sulkyjp.github.io/zenithFiler_update/">online manual</a></sub>

<details open>
<summary><b>🧭 Reach features without moving your hand</b></summary>

| Feature | Description |
|---|---|
| Ring launcher | Press the left and right mouse buttons together and a ring of your 8 most-used actions opens around the cursor. Flick toward one and let go |
| Command palette | `Ctrl+Shift+P` finds and runs any action by name, description, or key — including actions with no shortcut bound |
| Keyboard shortcuts | Every action can be remapped, with JSON export and import. Shortcuts keep working during Japanese/IME input |
| Tabs and two panes | The A pane (center) and B pane (right), each with its own tabs. Single-pane mode is one click away |
| Working sets | Save an entire tab layout and restore it with one click |

</details>

<details>
<summary><b>📁 File management</b></summary>

| Feature | Description |
|---|---|
| File operations | Copy, move, delete, and rename with undo. Large copies and moves show a progress window with speed and time remaining, where each job can be paused or stopped |
| Drag and drop | Between panes and with other apps; right-drag to choose the action. Dropping onto a shortcut (.lnk) uses its target |
| Batch rename | Rename many files at once with a live preview |
| Batch timestamps & attributes | Change created/modified/accessed times and attributes of many items at once, previewing exactly what will change |
| Archives | Extract and compress ZIP and other formats from the right-click menu, including straight into the other pane |
| Folder compare & sync | Compare the folders in the A and B panes by size, time, or content hash, then sync A → B |
| Hash verification | Compute SHA-256 / SHA-1 / MD5 / CRC-32 and verify against a pasted value — the algorithm is detected automatically |
| FTP / SFTP / FTPS | Server folders open in a pane just like local ones |
| Phones and cameras | Browse MTP devices from the drive list |
| Thumbnails | Image and video thumbnails, freely resizable with `Ctrl+Wheel` |

</details>

<details>
<summary><b>🖥 Built-in terminal — up to 4 panes, ConPTY</b></summary>

| Feature | Description |
|---|---|
| A real shell | Runs cmd.exe or PowerShell through ConPTY, with correct ANSI 256-color and CJK character widths |
| Up to 4 at once | Four terminals can sit in the nav panes at the same time, each with its own working directory |
| Path sync | `cd` in the terminal moves the A or B pane with it; click a path in the output to open it in a pane |
| Shell integration | Persistent history with `Ctrl+R` search, jump between commands with `Ctrl+↑/↓`, input prediction, and error lines marked in red |
| Claude Code integration | Usage gauge, workspace picker, prompt history, and pasted images converted to file paths automatically |

</details>

<details>
<summary><b>🤖 AI integration (optional — every feature works with it off)</b></summary>

| Feature | Description |
|---|---|
| Providers | Claude / OpenAI / Azure OpenAI / Gemini / Ollama (local LLM) / Claude Code (CLI) |
| Fully local | With Ollama, nothing leaves your PC. Setup, model download, and server start/stop are handled by the app |
| File operations | AI-assisted renaming, folder organization suggestions, automatic folder creation, favorites cleanup |
| Analysis | Usage statistics analysis, tab-management suggestions, backup summaries |
| Generation | Themes, macros from a sentence, Stickman actions, and achievement titles |
| AI manual | Ask "how do I...?" and get an answer grounded in the manual |

</details>

<details>
<summary><b>⚙️ Macros</b></summary>

| Feature | Description |
|---|---|
| No-code building | Wire blocks together in Macro Studio, record your actual operations, or describe the macro in a sentence and let AI build it |
| JavaScript underneath | Full access to file operations and navigation through the `zen.*` API |
| Run your way | From the nav pane, the status bar, triggers, or repeatedly — and stop at any time |

</details>

<details>
<summary><b>🧩 Nav panes — about 20 views</b></summary>

| Feature | Description |
|---|---|
| Views | Favorites, directory tree (with Recycle Bin), recent files, browse history, search, sites (FTP/SFTP), macros, terminal, and more |
| Free layout | Put any view on either side, stack two views, or save the layout as a named preset |
| Detachable | Pop a view out into its own window and snap windows together |
| Automatic favorites | Folders you open often are suggested as favorites automatically |

</details>

<details>
<summary><b>🔍 Search</b></summary>

| Feature | Description |
|---|---|
| Indexed search | Full-text search powered by Lucene.NET, with Japanese morphological analysis |
| Content search | Fast grep powered by ripgrep |
| Presets and filters | 8 built-in presets plus your own; filter by size, date, and file type |
| Index updates | Real-time, scheduled, or manual; runs only when idle, with an eco mode |

</details>

<details>
<summary><b>👁 Preview and compare</b></summary>

| Feature | Description |
|---|---|
| Text and code | Live preview for .txt, .json, .bat, .ps1, and more |
| PDF / HTML / images | Paginated PDF, web pages, jpeg/png/gif/webp, and more |
| Office | Excel / CSV (with sheet selection), Word, PowerPoint |
| Text diff | Side-by-side comparison of two files |

</details>

<details>
<summary><b>🎨 Themes</b></summary>

| Feature | Description |
|---|---|
| 57 built-in themes | 5 categories: Standard / Lifestyle / Professional / Premium / RetroTech, including Plain — white and light gray with no theme color |
| Theme store | Download and rate community themes, or submit your own |
| AI theme generation | Generate a theme from a prompt like "dusk cyberpunk vibes" |
| Per-pane themes | Give the A pane, B pane, and nav panes different themes |
| Customization | Edit any of about 150 color keys; changes are saved separately and never overwrite the original |
| Random / schedule | A random theme on every launch, or automatic day/night switching |
| Fonts and icons | Set font and icon sizes per element |

</details>

<details>
<summary><b>🏆 Achievements & the Stickman mascot</b></summary>

| Feature | Description |
|---|---|
| 150 achievements | 15 categories × 10 tiers, unlocked naturally through everyday file operations |
| XP, levels, and titles | Level up as you work; AI writes you a title and a backstory |
| Stickman | A mascot living in the status bar that reacts to what you do. Its repertoire grows as you unlock achievements |
| Sync across PCs | Merge achievements from several PCs through a shared folder |

</details>

<details>
<summary><b>🪟 System integration</b></summary>

| Feature | Description |
|---|---|
| Automatic updates | Delta updates download only what changed |
| Background mode | Lives in the system tray and appears instantly with a global hotkey |
| Window snapping and presets | Snap to 8 layouts (halves and quarters), or save named positions and apply them on launch |
| Multi-monitor rescue | Brings the window back if a disconnected display leaves it off-screen |
| Explorer integration | The Windows context menu, including Windows 11-style entries — or the app's own menu |
| Box Drive | Detects Box paths and copies share links |
| 10 languages | English, Japanese, Chinese (Simplified/Traditional), Korean, German, Spanish, French, Russian, Portuguese — switch without restarting |
| Built-in manual | Per-feature manual and changelog inside the app |

</details>

<details>
<summary><b>📸 Screenshots</b></summary>

<br>
Stickman — a mascot whose repertoire grows as you unlock achievements<br>
<img alt="Stickman settings page" src="assets/stickman.png" />
<br><br>
The AI-generated title and backstory built from your achievements<br>
<img alt="Title history" src="assets/title_history.png" />
<br><br>
Two-pane mode<br>
<img width="1949" height="989" alt="Two-pane mode" src="https://github.com/user-attachments/assets/887c8d99-9d15-4324-8e98-695cc8a26dc2" />
<br><br>
Single-pane mode<br>
<img width="1949" height="989" alt="Single-pane mode" src="https://github.com/user-attachments/assets/5d8aaca4-77e9-4391-87c5-288e1fe9814b" />
<br><br>
Sending feedback from inside the app<br>
<img width="1758" height="989" alt="Sending feedback" src="https://github.com/user-attachments/assets/8c687bf5-a1e7-47f6-833f-f58199e5fb09" />
<br><br>
The built-in manual (follows the language setting)<br>
<img width="1386" height="910" alt="Manual" src="https://github.com/user-attachments/assets/17a139d7-330d-4a0e-be55-f38c875abfec" />
<br><br>
The app's own context menu and the Explorer-compatible menu<br>
<img width="318" height="378" alt="Context menu" src="https://github.com/user-attachments/assets/8e236a0b-6a1b-45a9-ac46-4a0450921a5e" />
<img width="644" height="307" alt="Menu switch" src="https://github.com/user-attachments/assets/b9409b21-eb70-4f77-8117-49fdcd7318b3" />
<br><br>
Automatic updates<br>
<img width="1948" height="936" alt="Automatic updates" src="https://github.com/user-attachments/assets/73b23852-1f9e-4928-a505-e4c1f0bf078d" />

</details>

<a id="latest-changes"></a>

## Latest changes

<details>
<summary><b>Show the notes for the latest release</b></summary>

<!-- latest-changes-en:begin -->
**[2.8.0] - 2026-12-21 : Retry what couldn't be copied or moved from the progress window; the drag tag now shows the destination and whether it moves or copies; added "Pick from screen" for themes, an alternate-row text color, a one-line way to match nav pane rows to the file list, search suggestions that narrow as you type, and a switch to turn off opening folders by hovering while dragging; fixes include the original file being lost when an overwriting extraction failed, failure reasons always blamed on ransomware protection, files that couldn't be grabbed while another app's drag was stuck, and the search box freezing when clicked**

### Added

- **Added "Pick from screen" to theme customization: click any spot in the window to narrow the list to the color items that paint it (#577)** [Preview 2.7.0.1] — A user building their own theme said it was hard to tell which color key applies to which part of the screen. Until now you could only go from an item to the screen (clicking an item flashes where it is used); finding the key for a color you were looking at meant comparing descriptions. "Pick from screen" briefly gives each color key its own distinguishable color, works out the keys from the color under your click, and narrows the list to them. Clicking on text gives both the text color and the background color. The colors return to normal afterwards, and Esc, a right-click or switching to another app also restores them. The theme file and your customizations are not changed. The "Theme Color Keys" page in the manual now also has screen maps made the same way (main window, navigation pane and Control Deck), so you can look up which key colors each numbered spot; when the screen changes, the maps are simply captured again. It takes about 0.2–0.3 seconds from the click until the list is narrowed. The distinguishing colors are not painted one key at a time; the whole set of theme colors is swapped in a single step, so there is no wait and the window doesn't freeze. It also finds the right keys on thin lines of text and icons, on a row that lights up under the cursor, when each pane has its own theme, and in lists that shade every other row
- **The text color of every other row in the file list can now be set with the theme color key `ListAlternateRowTextColor`, and text stays readable even when alternate rows are painted dark** [Preview 2.7.0.3] — A theme author asked: if the background of every other row can be changed, could the text on those rows get its own color too? Until now only the background of alternate rows changed, and the text kept the normal row color. Nothing checked that this text stayed readable, so it sank into alternate rows painted in a dark color. Writing `ListAlternateRowTextColor` in the `List` section now sets the normal text on alternate rows. If you leave it out, the text keeps the normal row color. Either way, if the text is too hard to read on the alternate row color, only its lightness is adjusted, keeping its hue. Normal rows are not affected. Rows under the cursor and selected rows still use their own text colors. With file-type colors on, names on alternate rows keep their type color, with the lightness adjusted for the alternate row. On alternate rows, built-in themes look the same as before. Also, when you drag onto a folder, the target row now shows its text in the selected-row text color as well (before, only its background took the selected-row color, and the text kept the normal color). In theme customization the key sits under "List Rows", and clicking alternate-row text with "Pick from screen" brings it up
- **The nav pane lists (Favorites, the folder tree, History, the tab list and so on) can now match the file list's rows with one line in a theme** [Preview 2.7.0.3] — A theme author asked for an easy way to apply the row look built for the file list to the nav pane and other lists. Until now the nav pane lists took their colors from six separate keys in `NavPane`, with different names and in a different place, so changing the file list's colors never reached them. Copying the keys over wasn't enough either: the nav pane's background differs from the file list's, and on many themes the row under the cursor almost disappeared. Writing `"Lists": "Uniform"` at the top level of a theme JSON now gives the nav pane lists the file list's background, text, row-under-cursor and selected-row colors. The nav pane background follows the file list background too, so the rows look the same as in the file list. Only the nav pane background changes: other places that share its color (`SidebarColor`), such as the Control Deck side menu and the terminal bars, keep their own color. This wins over values written in the `NavPane` keys, changing the file list's colors changes the nav pane as well, and removing the line brings the old look back. In theme customization, the "Match file list rows" switch in the Navigation Pane heading does the same without editing JSON. While it is on, the nav pane rows are grayed out with a note such as "← ListHoverColor" showing which file list color they come from. Windows that use the same list style as the nav pane, such as Batch Rename, Hash and Folder Compare, match as well. The "Frequent" and "Recently Added" boxes in Favorites aren't selected rows, so they keep the theme's own colors. The current tab in the tab list keeps the option highlight color (`OptionSelectedColor`). Built-in themes, and themes without this line, look the same as before
- **Search box suggestions (your search history) now narrow to what you type and show up to 8 entries (#582)** [Preview 2.7.0.3] — Clicking the search box used to list your whole history newest first (up to 100 entries), and typing didn't narrow it, so the entries you didn't need covered the list when you wanted to repeat an earlier search. Clicking now shows the 8 most recent searches, and typing keeps only the entries that contain what you typed. Entries that start with your words come first, then ones that contain them further in, and older entries among the 100 are included. Full-width and half-width characters, upper and lower case, and katakana and hiragana are treated as the same, and words separated by spaces must all match. The matched characters are colored, as in search result names. If nothing matches, the suggestions close, and Japanese input is matched once you confirm the conversion. With the keyboard, you can keep typing, pick with `↓` and `↑`, and press `Enter` to search; `Shift+Delete` removes the picked suggestion from the history (before, `↓` moved the keyboard focus into the suggestions, so anything you typed next went into the list). In Filter mode (Ctrl+I), suggestions stay hidden while you type, because the list itself narrows as you type. The conditions shown to the right of a suggestion (preset, size and date) now use the same icons as the condition tags on the search bar instead of text labels, so the preset name is no longer pushed out of view by a long label in languages such as German. The text of a picked suggestion was hard to read on some themes and is now fixed, and the command palette and shortcut settings now also match regardless of full-width/half-width characters and katakana/hiragana
- **You can now turn off opening folders and tabs by hovering over them while dragging files (#585)** [Preview 2.7.0.5] — A user asked for a setting to turn off the automatic opening that happens when you drag over a tab or folder. Settings now has "Open folders and tabs by hovering while dragging" under General → Mouse. When it is off, hovering over a folder in the list, a tab header, or the nav pane tree never opens anything. Dropping, the destination tag and highlight, and auto-scrolling at the edges work as before. It is on by default, as it was until now.
- **Items that couldn't be copied or moved can now be transferred again with Retry in the progress window, and a "n failed" tag appears in the bottom left (#586)** — Even once you knew why something failed, the only way to try again was to pick the same items and drag them again, sorting out what had been transferred and what hadn't. A failed row now has a Retry button that transfers only what failed, to the same destination with the same move or copy. If the transfer stopped partway after repeated failures, the untouched rest is included. Items already transferred aren't transferred again. When the only problem was permission, the same row also shows Continue as administrator (the same as the button in the notification at the bottom left; whichever you press, the transfer runs once). Under the reason, the row adds one line on what to sort out before retrying, such as closing the file in the app using it, or checking that the network connection is back. While failed rows remain, a "n failed" tag appears at the left of the status bar even with the window closed, and clicking it opens the window. The tag goes away when you retry, clear the rows with Clear finished in the window, or start another transfer after looking at them in the window. If a retry can't start (for example, when no tab has a folder open), the row stays and you are told. If "Copy progress window" is set to "Never", a notification with a View in window button stays until you click it instead of a window (if another notification that waits for a click is showing, such as Continue as administrator, it isn't replaced and the tag alone tells you). For keyboard users, "Open the file operations window" and "Retry failed copies and moves" are available in shortcut settings, the command palette, and the Tools → Copy and move jobs menu (neither has a default key). All of this is free

### Changed

- **While you drag files, the tag next to the cursor now says what will happen when you let go, as in "Move to Documents" or "Copy to USB (E:)", and breadcrumb levels are highlighted as drop targets (#574)** [Preview 2.7.0.1] — A user asked for a clearer display while dragging, since it was hard to tell where things would land and whether they would be moved or copied. The tag used to say "Drop N items to copy/move destination" no matter where the cursor was, and nothing was highlighted over the breadcrumb, so it was easy to overshoot and drop on the wrong level. Over a place you can drop on, the tag now shows the destination name and the action (move, copy, create shortcut, or open with a program), and it changes on the spot when you press `Ctrl`, `Shift` or `Alt`. The wording comes from the same decision as the cursor, so the tag and what actually happens always match. A breadcrumb level is highlighted with a tag in the bar's colors reversed, and the highlight follows you to the next level. When you are over a folder inside the one you are dragging, or trying to copy into a parent folder with the same name, the tag explains why you can't drop. Dropping on the folder you are already in without a key now shows the no-drop cursor, since nothing would happen (hold `Ctrl` to make a copy). The tag uses the same theme colors and text size as the app's tooltips, so it stays readable on dark themes. There is now a single tag wherever you start dragging, and it also shows the destination and action over tab headers, the tab "+" button (open in a new tab), the folder tree and Favorites ("Add to Favorites") in the navigation pane, and the navigation pane's tab list. Only one destination is highlighted at a time: a folder row in the list, the navigation pane's tree or Favorites gets an outline on top of the selection-colored fill (so you can tell it from the selected rows you are carrying within the same pane), dropping on the current folder or an empty area of the other pane outlines the inside of the list, and tabs and "+" get a ring. When the drop opens a new tab, "+" lights up instead of the tab under the cursor, so it isn't mistaken for moving into that tab. The outline color is chosen per theme to stand out against the background. The tag still appears with all effects off and in lightweight mode; only "Show drag adorner" turns it off. The same now goes for drags started in the navigation pane's tree and lists, which used to lose the tag when effects were turned off
- **More clues for slow start-ups: the log now breaks down the window frame set-up and says whether read-ahead ran on the first start-up of this version (#557)** [Preview 2.7.0.1] — On some PCs, the first start-up after a restart spent more than 2 s between the Windows window being created and the window being ready. The `window` line now splits that time into title-bar set-up (`titlebar`), the window frame (`ncarea`) and a second layout pass (`measure2` / `measured2`). The `[STARTUP-PREFETCH]` line now says whether this was the first start-up of this version (`first-run=`) and when reading ahead finished (`done-since-process-start=`), so one log line tells apart a start-up right after an update from one after read-ahead has learned what the app uses. A new `[WEBVIEW2-WARMUP]` line records how long the terminal display took to get ready after the window appeared. Start-up behaviour and speed are unchanged. See "Start-up time" in "Log Specification"
- **Reading components ahead at the start of start-up now runs at background priority and stops once the window appears (#557)** [Preview 2.7.0.2] — On one PC, in the first start-up after a restart, reading ahead kept running for nearly 12 s and the window did not appear any sooner. With the disk fully busy, components the start-up needed right away were waiting behind components it would only need later. Reading ahead, including its disk reads, now runs at background priority, so whatever the start-up needs at that moment always goes first. Once the window appears, components not yet read are skipped. On PCs with capacity to spare, start-up is as fast as before. The `[STARTUP-PREFETCH]` line now also says whether background priority could be used (`io=`) and how many components were skipped because the window appeared (`stopped-at-reveal=`)
- **When a drag can't start, the log now also records the last drag that came in from another app, whether the app runs as administrator, which app owns the shell drag image, and any move or copy in progress; the manual now explains how to recover (#578)** [Preview 2.7.0.3 → 2.7.0.4] — A user reported that after grabbing a file while another app was still moving it, nothing could be dragged until they restarted the PC. The next time this happens, one log line should narrow down what was left holding the drag. For drags coming in from other apps, only the time they entered and whether they were dropped or left the window are kept. Any move or copy this app was running at that moment is recorded too, along with whether it stayed on the same drive (done instantly) or crossed drives (contents still being copied), so it shows whether grabbing a file still in transit played a part. The log is written only when a drag is refused. The "Drag & Drop" article now has a "When a drag won't start" section that lists what to try before restarting: quit the app you were dragging from, restart Windows Explorer, then sign out and back in
- **"Attach recent error log" and "Attach system information" in Feedback now say what is sent and how much, and the reply box says what a reply carries (#584)** [Preview 2.7.0.4] — A user asked how much of their activity the attachments include, whether file names are in them, and whether restarting the app clears them. The description only said "Automatically collected logs are from recent activity", without a count, a time span, or a word about paths. The log description now says it sends up to 8 recent warnings and errors (repeats are counted, not listed again), each with the 3 log lines before it, picked from the logs kept on the PC (the latest 31 days the app was used), and that they can contain folder paths and file names (your Windows user name in paths is hidden). The system information description lists the 9 items it sends and says it has no activity history or file names. Under the reply box, a line says a reply carries only the text you write, without system info or logs. The Privacy article of the manual is also corrected where it differed from what the app does ("up to five", what happens when you change the category, and what is added to replies)

### Fixed

- **Fixed the hidden nav pane no longer appearing when you move to the window edge, since 2.7.0 (#567)** [Preview 2.7.0.1] — This was a regression from the 2.6.0.4 change that stopped the pane from appearing over the top bars or while a mouse button is held. To find where the cursor is, the app picked up the transparent outline drawn over the whole window (used for the Premium border), so every position was judged to be "outside the file list". The pane therefore never appeared, whatever the delay setting (Standard, Longer, Only when touching the edge) or theme. The check now skips overlays that do not take mouse input, and when it cannot tell what the cursor is over it lets the pane appear, so future overlays cannot bring back "I moved to the edge and nothing happened". The pane still stays hidden over the title bar, menu bar, status bar, tab strip and the bands above the list (toolbar, address bar, column headers), and while a button is held. It could also appear over the column headers; the top of the list is now measured from where the rows start. Horizontal scrolling with a tilt wheel was hitting the same transparent outline and doing nothing; that is fixed too
- **Fixed the child count on top-level group rows and the descriptions on regular rows in the Favorites tree being too faint to read (#575)** [Preview 2.7.0.1] — Top-level group rows are drawn on a dark band, and their name, expand arrow and description already used a color readable on it, but the child count (such as "3") kept a color that sank into the band, at 1.67:1 in the standard theme. The child count now uses the row text color on the band. Descriptions on regular rows (such as "(Travel and records)") layered 70% opacity on top of the secondary text color, falling below the 3:1 needed for readable notes (2.15:1 standard, 2.41:1 Nightfall). They are now dimmed by the secondary color alone, matching the descriptions in the A-Z list
- **Fixed theme colors written without the leading # (for example "a50000") being silently ignored, which made the key look like it had no effect (#577)** [Preview 2.7.0.1] — A user building their own theme reported that setting ListTextColor and similar keys didn't change the list text. Color values were only read when they started with #, and anything else was dropped without notice. The missing # is now added when reading. Colors typed without # in the theme customization screen also take effect and are saved with the # added. A value that still can't be read is treated as if the key were left out, so it inherits the parent color, and the theme, key and value are written to the log on one line. The theme color key list in the manual now also marks the six keys that aren't currently used on screen
- **Fixed files no longer being draggable from anywhere in the app, with no explanation, while another app's drag was left unfinished (#578)** [Preview 2.7.0.2] — A user reported that after trying to drag a file that was being moved, dragging stopped working from every tab. While another app on the same screen is in the middle of a drag, Windows refuses to start a new one. If that other drag gets stuck and never finishes, every drag you start here is refused, and restarting the app does not help. Until now the app said nothing when this happened, so grabbing a file simply did nothing. Now it tells you that the drag could not start, and that you can still move files with cut (`Ctrl+X`) and paste (`Ctrl+V`). The notice is a toast rather than a status bar message, so it stays visible while a move or copy is showing its progress in the status bar. If a toast that waits for you to press its button (such as "Continue as administrator") is showing, the notice holds back so that toast is not replaced, and appears the next time a drag is refused. While drags keep being refused, it appears at most once a minute. Reordering nav pane icons, toolbar buttons and project sets no longer shows an error window in this situation either, and gives the same notice. To trace the cause next time, the log now records in one line where the drag started, the previous drag, and which apps owned the foreground window and the mouse capture at that moment. Repeated refusals are summarized with a count instead of one line each
- **Fixed the app freezing for 1–3 s each time you clicked the search box, which made typing a filter sluggish (#579)** [Preview 2.7.0.2] — A user reported that typing into the filter box was so slow it was unusable. Each click on the search box reloaded the search history (up to 100 entries) and rebuilt every row of the suggestion list, so the more history you had the slower it got, and clicking again froze it again. Suggestions now build only the rows you can see, and the history is reloaded only when it has changed. Every open tab also stopped reloading the history after each search. Also fixed: freeze reports in the log could name an operation that had long finished (such as `op=Up`), and in the log attached to feedback, the line recording where the app was stuck could be pushed out by later warnings
- **Fixed the main window ignoring clicks (with a warning beep) after closing an error such as "Could not open the file" when two message windows overlapped (#580)** [Preview 2.7.0.2] — A user reported that after closing a time-out error, the mouse stopped working while the keyboard still did. Message and confirmation windows reused a single window, so when a second one was needed while the first was waiting for an answer, the outer wait never ended and the main window stayed disabled. Opening a slow file again before it had opened could make two failures overlap like this. A second window is now opened just for that call, so the main window works again whichever one you close first. Rename, text input and overwrite confirmation windows work the same way, so copying or moving no longer gets stuck either. Also, trying to open a file that is still opening now shows "Still opening. Waiting for the app to respond" instead of starting it a second time (from the file list and from Favorites)
- **When opening a file timed out waiting for the app, the app no longer stops you with a "Could not open the file" window; it now says the file may still open in a moment (#581)** [Preview 2.7.0.3] — Based on a report that the file sometimes opened after the error. When the associated app starts slowly, Windows gives up waiting and reports a time-out, but the app often opens the file a little later, contradicting the error. Opening from the file list, Favorites, recent files, new files, inside an archive, Quick Jump, the statistics recent files and "Edit" now all report it the same way. Cancelling yourself (for example at an elevation prompt) shows nothing. When "Edit" times out, the file is no longer launched a second time with the normal open. When a file really cannot be opened (not found, no permission), the reason is shown as before. Also, opening from Quick Jump or the statistics recent files no longer freezes the main window while a slow app starts. And when two confirmation windows overlapped and the outer one was answered first, the last window no longer hides before the main window is usable again (a window you answer also disappears right away when windows of different kinds overlap, such as a confirmation during a rename)
- **Fixed double-clicking a selected row sometimes starting a rename instead of opening the file when "Rename with a slow second click" is on (#583)** [Preview 2.7.0.3] — A user reported that renames started even though they never meant to slow-click, so they ended up double-clicking again and again. When you double-clicked a row that was already selected, the first click counted as a slow second click after the earlier one, and the name box appeared the moment you let go. The second click then landed in the name box and the file did not open. As in File Explorer, the rename now starts only after the double-click time has passed since you let go; if another click comes in that time, it is treated as a double-click and the file opens. A key, the wheel, a right-click or a change of selection during the wait also stops the rename. The click interval is measured from when you actually pressed, even if the app was busy and handled the click late
- **Fixed the source app (such as File Explorer or Everything) pausing while you dragged files from it over Favorites in the nav pane (#578)** [Preview 2.7.0.4] — Found while looking into a report of a drag left stuck in another app. Over Favorites, every mouse move checked that each dragged file really existed. That check runs during the source app's turn, so with files on Box, OneDrive or a network share the source app stalled each time. Now, while the mouse is moving, only the shape of the paths decides whether Favorites accepts them, and whether the files exist is checked in the background after you drop. Items that can't be found are no longer dropped silently: a "Path not found" notice shows the path (added to the "n items added" notice when only some are missing). Also, dropping files on Favorites did not say what it had done to the source app, so the source could get back the "move" it allowed. It now always answers "copy": adding a favorite never moves a file, so the source app can no longer read it as moved and delete the original
- **Fixed replies to feedback and the note added to "Still happening" being sent with your Windows user name in paths left as written (#584)** [Preview 2.7.0.4] — New feedback replaces the user name after `C:\Users\` with `<user>` in the title, description and logs before sending, and the page says so. Replies and the "Still happening" note skipped this step, so a path you wrote arrived as is. They are now hidden by the same rule before sending, and the copy kept in your history is the hidden text. The note on the page now mentions replies too. The send preview for new feedback also showed the title and description as written; it now shows them hidden the same way they are sent, so you can see what gets hidden before sending
- **Fixed failed copies and moves being blamed on Windows ransomware protection even when the network had dropped or permission was missing; the notice now gives the real reason in one sentence (#479)** [Preview 2.7.0.5] — A user reported a ransomware protection warning when the network had simply been unstable. Until now, every denied item, and every item that also failed when retried through Windows' own copy, was blamed on ransomware protection without checking, and even a single failure said "Stopped" and "1 files in a row were denied". The app now works out the reason from the error code and adds it to the status bar notice, such as "The network connection may have been lost (Not transferred: 1)": a lost network connection, a file in use by another app, not enough space, or access denied. The ransomware protection guidance appears only when that protection is turned on in Windows and the item was denied in a protected folder (Documents, Pictures and so on, plus folders you added). When the app stops after 3 failures in a row, the notice gives the reason too
- **Fixed "Continue as administrator" not appearing after a copy or move to a place that needs permission, such as `C:\Program Files`, failed (#479)** [Preview 2.7.0.5] — Found while looking into the report above. Because every denied item was blamed on ransomware protection, the button did not appear even when running as administrator would have worked. It now appears when missing permission is the only reason. If the app stopped after 3 failures in a row, the items it had not started are carried too. If the retry as administrator itself fails, the notice gives the reason instead of saying it was canceled. It does not appear for items denied on a network location, because becoming administrator on this PC does not help there. This notice was also still in English in 8 languages and is now translated
- **Fixed the reasons shown when undoing a move, deleting, renaming or creating something fails (#479)** [Preview 2.7.0.5] — When an undo or redo failed, the notice only said that it failed. It now adds the reason, such as a file in use or a lost network connection. When a new folder or file could not be created inside OneDrive or Box, the message blamed a cloud sync lock even when permission was missing; it now does so only when the item was really in use. For deletes and renames, a lost network connection is now reported as such, and a folder guarded by ransomware protection brings up that guidance. The window also no longer freezes while the app looks up the reason
- **Fixed items being counted as copied when the source had disappeared partway through a copy, such as when a network share dropped or the file was deleted elsewhere (#479)** [Preview 2.7.0.5] — Found while looking into the report above. If the source could not be seen when its turn came, the app did nothing, moved on, and still counted it in "n items copied". Deleting the originals after seeing that notice could have lost files. Such an item now counts as not transferred, with the reason. The app also used to stop and say "3 failures in a row" when the 3 failures were scattered; it now stops only when they really are in a row
- **Dragging files past a tab or folder no longer switches to it or opens it by accident, and rows no longer move in the list while you are dragging (#585)** [Preview 2.7.0.5] — A user reported that passing over a tab or folder quickly sometimes opened it, that folders kept opening one level after another, and that a change in the sort order could open the wrong folder. There were four causes. The tab strip kept counting the hover time after the cursor left, so brushing the same tab more than a second later switched to it at once. When the window stalled for a moment, the stall counted as hover time. If you released the button just before a folder opened, the list could still move into that folder after the drop. And once a folder opened, whichever folder landed under the motionless cursor started counting too, so the list went one level deeper about every second. Now leaving always restarts the count, only time actually spent hovering counts, and after something opens nothing else does until you move the cursor a little. Hovering for about a second still opens folders in the list, tabs, and branches in the nav pane tree as before. In addition, re-sorting by size, and reloading the list because the folder changed or an earlier move finished, now wait until you let go and then happen once, so the row you are aiming at doesn't move and send your files to the wrong folder.
- **Fixed usage statistics not being recorded until the app was restarted if the first write failed partway (#570)** — The statistics tables are created on the first write. If that write failed and the table creation was undone with it, the app still treated the tables as created, so every later write failed. The next write now creates them again. File operations were not affected.
- **Fixed the file you chose to replace sometimes being deleted when extracting an archive with "Overwrite" failed (#587)** — A user reported that extracting a large Excel file over an existing one on a shared folder failed with "Could not extract", and the original file was gone. When overwriting, the app emptied the original before writing and, on failure, deleted that same file as a partial write. It now writes to a hidden temporary file in the same folder and swaps it in only after the contents are checked. If the network drops or the contents are damaged, the original stays as it was. The same now applies to archives that Windows extracts (such as 7z and RAR), to items taken out of an archive, and to downloads from SFTP and FTP servers. Overwriting a hidden file no longer deletes it either. The failure notice now gives a reason such as "The network connection may have been lost" or "Another app is using the file" and says the file you were replacing was left as it was. When other items were extracted, the notice now includes the first reason too (before, it gave only a count, or a hexadecimal code for archives that Windows extracts). A single item using an unsupported compression method no longer stops the whole extraction. Extracting to a shared folder (\\server\share) no longer sometimes leaves the temporary working folder behind.
- **Fixed failures going unnoticed after you closed the copy and move progress window (#586)** — A user reported that once the window was closed, later failures only showed in the status bar for 6 seconds and couldn't be checked afterwards. If anything can't be transferred, the window now opens again (without taking focus from what you are doing), and its row shows the reason and the names of what wasn't transferred (up to 3). The row stays, even when you start another transfer, until you close the window. If "Copy progress window" is set to "Never", no window opens, as before (instead, a notification stays until you click it; see the Added entry above).

> See [Releases](https://github.com/sulkyjp/zenithFiler_update/releases) for the full history.
<!-- latest-changes-en:end -->

</details>

<a id="license"></a>

## License

Zenith Filer is **proprietary software, not open source**. © 2024-2026 K.AKASAKA. All rights reserved.

- Free to download and try. **Personal and commercial use** are both allowed
- **One license key per person** — install it on the devices you use yourself, one at a time
- Redistribution, resale, and reverse engineering are not permitted

Read the full terms in the [EULA](EULA_en.md) · Summary: [LICENSE](LICENSE.md)

<sub>Windows is a trademark of the Microsoft group of companies. Claude, OpenAI, Azure, Gemini, Ollama, Box, and other product and company names mentioned are trademarks or registered trademarks of their respective owners. Zenith Filer is an independent product and is not affiliated with or endorsed by them.</sub>

<a id="feedback"></a>

## Feedback

> [!IMPORTANT]
> Please send requests and bug reports from **inside the app: Settings → Feedback**. No account is needed. This repository only hosts the release files and is not monitored as a support channel.

- **Replies reach you in the app**, under *Feedback history*
- **When a fix ships, the app asks whether it worked**, so a report is followed through to the end

**Enjoying Zenith Filer?** A like or a short review on [AlternativeTo](https://alternativeto.net/software/zenith-filer/about/) helps other people looking for a file manager find it.

<p align="right"><a href="#japanese">日本語のご案内へ ↓</a></p>

<br>

<a id="japanese"></a>
<img src="assets/section_ja.svg" width="100%" alt="日本語のご案内" />

<p align="center">
  <a href="#ja-highlights"><b>特長</b></a> ·
  <a href="#ja-download"><b>ダウンロード</b></a> ·
  <a href="#ja-pro"><b>無料版と Pro</b></a> ·
  <a href="#ja-features"><b>主な機能</b></a> ·
  <a href="https://sulkyjp.github.io/zenithFiler_update/ja/"><b>マニュアル</b></a> ·
  <a href="#ja-changes"><b>最新の変更履歴</b></a> ·
  <a href="#ja-license"><b>ライセンス</b></a> ·
  <a href="#ja-feedback"><b>フィードバック</b></a>
</p>

<a id="ja-highlights"></a>

## 特長

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⚡ 速い</h3>
      起動は約 1 秒、すべての操作を非同期で処理。ウイルス対策ソフトで重い社用 PC でも軽快に動くよう、実測にもとづいて最適化しています。
    </td>
    <td width="50%" valign="top">
      <h3>🧭 手を止めずに届く</h3>
      カーソルのまわりに開くリングランチャー、名前で全機能を探せるコマンドパレット、すべての操作に割り当てられるショートカット。
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🖥 ターミナル・マクロ・AI が中にある</h3>
      フォルダに追従する ConPTY ターミナルを最大 4 面、コードを書かずに作れるマクロ、Ollama なら完全ローカルで動く AI。AI をオフにしても全機能そのまま使えます。
    </td>
    <td width="50%" valign="top">
      <h3>🎨 育てられる</h3>
      内蔵テーマ 57 種、コミュニティのテーマストア、AI によるテーマ生成、使い込むほど解除される実績 150 種。
    </td>
  </tr>
</table>

<a id="ja-download"></a>

## ダウンロード

入れ方は 3 つあります（中身はどれも同じです）。

<p align="center">
  <a href="https://apps.microsoft.com/detail/9NT1B8XT11GB?mode=direct"><img src="https://get.microsoft.com/images/ja%20dark.svg" width="200" alt="Microsoft から入手" /></a>
</p>

| 入れ方 | 向いている人 |
|---|---|
| **[Microsoft Store](https://apps.microsoft.com/detail/9NT1B8XT11GB?mode=direct)** | いちばん手軽。更新は Store から届きます |
| **winget** — `winget install sulkyjp.ZenithFiler` | ターミナルで 1 行 |
| **ZIP**（下の表） | ポータブル。インストール不要・USB メモリから使え、更新はアプリが自分で行います |

> [!WARNING]
> **winget で入れた方へ**: 次の版が出るまで、Zenith Filer では `winget upgrade` を使わないでください。winget が入れたフォルダを消して入れ直すため、設定・ログ・バックアップが消えてしまいます。更新はアプリが自分で行うので、アプリの中の更新を使ってください。

<!-- download-table-ja:begin -->
| ファイル | 説明 |
|---|---|
| `ZenithFiler_v2.8.0.zip` | **完全版** — .NET ランタイム同梱。初回導入や環境移行に |
| `ZenithFiler_v2.8.0_delta_from_2.7.0.zip` | **差分版** — 前バージョンから変更されたファイルのみ |
<!-- download-table-ja:end -->

> [!TIP]
> **インストール不要。** ZIP を展開して `ZenithFiler.exe` を起動するだけです。設定はアプリの隣に保存されるので、USB メモリからも使えます。導入後は差分の自動アップデートで最新に保たれます。
> 対応 OS: Windows 10 / 11（x64）

<a id="ja-pro"></a>

## 無料版と Pro

|  | 無料版 | Pro |
|---|:---:|:---:|
| 閲覧・ファイル操作・ターミナル・テーマ・検索 | ✅ 無制限 | ✅ 無制限 |
| 書き出し・一括処理・フォルダ同期・テーマのカスタマイズ | 1 日の回数制限 | ✅ 無制限 |
| マクロ・AI 機能 | 1 日の回数制限 | ✅ 無制限 |

> [!NOTE]
> **Pro ライセンスは [Vector](https://www.vector.co.jp/soft/winnt/util/se528637.html) で購入できます**（Vector からのダウンロードも可能です）。

<a id="ja-features"></a>

## 主な機能

| 分野 | できること |
|---|---|
| 🧭 手を止めずに届く | リングランチャー（左右ボタン同時押し）、コマンドパレット（`Ctrl+Shift+P`）、全操作のキー割り当て、ワーキングセット |
| 📁 ファイル管理 | 取り消し付きのファイル操作と進捗ウィンドウ、一括リネーム、日時・属性の一括変更、書庫の展開・圧縮、フォルダ比較・同期、ハッシュ照合、FTP / SFTP / FTPS、スマホ・カメラの閲覧、画像・動画サムネイル |
| 🖥 内蔵ターミナル | ConPTY で最大 4 面、ペインとのパス連動、コマンド履歴の検索、Claude Code 連携 |
| 🤖 AI 連携 | Claude / OpenAI / Azure OpenAI / Gemini / Ollama / Claude Code。AI リネーム、フォルダ整理、文章からのマクロ生成、AI マニュアル |
| ⚙️ マクロ | Macro Studio のブロック組み立て・操作の記録・文章からの生成。中身は JavaScript |
| 🧩 ナビペイン | 約 20 のビューを好きな位置へ、2 段重ね、別ウィンドウへの切り離し、よく開くフォルダの自動お気に入り |
| 🔍 検索 | Lucene.NET と日本語形態素解析による全文検索、ripgrep による内容検索、プリセットとフィルタ |
| 👁 プレビュー | テキスト・コード、PDF、HTML、画像、Excel / CSV / Word / PowerPoint、テキスト差分 |
| 🎨 テーマ | 内蔵 57 種（テーマカラーを持たない白とライトグレーの Plain も）、テーマストア、AI 生成、ペイン別テーマ、約 150 の色キーの編集 |
| 🏆 実績と Stickman | 実績 150 種、XP・レベル・AI が授ける二つ名、操作に反応するマスコット |
| 🪟 システム統合 | 差分自動アップデート、タスクトレイ常駐、ウィンドウスナップと配置プリセット、Explorer のメニュー、Box Drive、10 言語 |

<sub>各機能の詳細は、<a href="https://sulkyjp.github.io/zenithFiler_update/ja/">オンラインのマニュアル</a>（アプリ内のマニュアルと同じ内容）をご覧ください。</sub>

<a id="ja-changes"></a>

## 最新の変更履歴

<details>
<summary><b>最新リリースの内容を表示</b></summary>

<!-- latest-changes-ja:begin -->
**[2.8.0] - 2026-12-21 : コピー・移動で運べなかったものを窓の［再試行］で運び直せるようにし、ドラッグ中の札に行き先と移動／コピーを出し、テーマの「画面から選ぶ」・交互の行の文字色・ナビペインの行をファイル一覧にそろえる 1 行・検索欄の候補の絞り込み・ドラッグで待つと開く動きのオフを足し、書庫の上書きの展開で元のファイルが消える・失敗の理由の決めつけ・ほかのアプリのドラッグが残るとファイルを掴めない・検索欄を押すと止まるのを直した**

### Added

- **テーマのカスタマイズに「画面から選ぶ」を足し、画面の気になる所をクリックすると、そこを塗っている色の項目に一覧を絞れるようにしました (#577)** 〔先行版 2.7.0.1〕 — 自作のテーマを作っている方から、テーマの色キーが画面のどこに当たるのか分からないとご意見をいただきました。これまでは色の項目を押すと使われている場所が光る「項目 → 画面」の向きしかなく、画面で見ている色からキーを探すには説明を読み比べるしかありませんでした。「画面から選ぶ」を押すと、選ぶ間だけ色キーごとに見分けのための色を当て、クリックした点の色からキーを割り出して一覧を絞ります。文字の上を押せば文字の色と地の色の両方が出ます。終わると色は元に戻り、Esc・右クリック・別のアプリへ移る、のどれで終えても元へ戻ります。テーマのファイルとカスタマイズの値は書き換えません。マニュアルの「テーマの色キー一覧」にも、同じしくみで撮った「画面の地図」（メインの窓・ナビペイン・Control Deck）を載せ、画面のどこがどのキーかを番号と説明で引けるようにしました。画面が変わっても撮り直すだけで、図が古くなりません。クリックしてから一覧が絞られるまでは 0.2〜0.3 秒ほどです。見分けの色は 1 色ずつ塗らず、テーマの色の組を丸ごと 1 回で差し替えて当てるので、待たされず画面も固まりません。文字やアイコンの細い線の上、カーソルを置いて明るくなった行の上、ペインごとに別のテーマを当てているとき、1 行おきに色を変える一覧の上でも、その場所のキーが出ます
- **一覧の 1 行おきの行の文字色を、テーマの色キー `ListAlternateRowTextColor` で決められるようにし、交互の行を濃く塗っても文字が読めるようにしました** 〔先行版 2.7.0.3〕 — 自作のテーマを作っている方から、1 行おきの行の地の色を変えられるなら、その行の文字の色も別に決めたいとご要望をいただきました。これまで交互の行は地の色だけが変わり、文字は通常の行と同じ色のままでした。交互の行の文字の読みやすさを確かめる仕組みも無く、交互の行を濃い色で塗ると文字が沈んでいました。`List` セクションに `ListAlternateRowTextColor` を書くと、交互の行の通常の文字がその色になります。書かなければ通常の行と同じ色のままです。どちらの場合も、交互の行の色に対して読めない濃さなら、色合いを保ったまま明るさだけを自動で直します。通常の行の文字は変わりません。カーソルを置いた行と選んだ行は、これまでどおりそれぞれの文字色で出ます。ファイルの種類ごとの色分けをオンにしているときも、交互の行の名前は種類の色のまま、交互の行の色に合わせた明るさで出します。交互の行について、同梱のテーマの見え方は変わりません。あわせて、フォルダの上へ運んだときの行き先の行は、文字も選んだ行の文字色で出るようにしました（これまでは地だけが選んだ行の色になり、文字は通常の色のままでした）。カスタマイズの画面では「一覧の行」の下に並び、「画面から選ぶ」で交互の行の文字を押すとこのキーが出ます
- **ナビペインの一覧（お気に入り・フォルダのツリー・履歴・タブの一覧など）の行を、テーマの 1 行でファイル一覧の行にそろえられるようにしました** 〔先行版 2.7.0.3〕 — 自作のテーマを作っている方から、ファイル一覧のために作った行の見た目を、ナビペインなどほかの一覧にもそのまま当てたいとご要望をいただきました。これまでナビペインの一覧は、名前も置き場も違う `NavPane` の 6 つのキーで別に決まり、ファイル一覧の色を変えても届きませんでした。キーを書き写しても、ナビペインの地はファイル一覧の地と違うので、多くのテーマでカーソルを置いた行がほとんど見えなくなります。テーマの JSON の一番外側に `"Lists": "Uniform"` と書くと、ナビペインの一覧の地・文字・カーソルを置いた行・選んだ行が、ファイル一覧と同じ色で出ます。ナビペインの地もファイル一覧の地にそろえるので、見え方もファイル一覧と同じになります。そろえるのはナビペインの地だけで、同じ地の色（`SidebarColor`）を使う Control Deck の左メニューやターミナルの帯などは元の色のままです。`NavPane` のキーに書いた値より優先し、ファイル一覧の色を変えればナビペインも一緒に変わります。1 行消せば元に戻ります。カスタマイズの画面では、「ナビペイン」の見出しの「ファイル一覧の行にそろえる」で同じことができ、JSON を書かなくても使えます。オンの間、ナビペインの行は灰色になり、どのファイル一覧の色から決まっているかが「← ListHoverColor」のように添えられます。一括リネーム・ハッシュ・フォルダ比較など、ナビペインと同じ一覧の作りを使う画面もそろいます。お気に入りの「よく使う」「最近追加」の枠は選んだ行ではないので、テーマ自身の色のまま描きます。タブの一覧で今のタブを示す色は、選択肢の色（`OptionSelectedColor`）のままです。同梱のテーマと、この 1 行を書かないテーマの見た目は変わりません
- **検索欄の候補（検索の履歴）を、打った文字に合うものだけに絞って 8 件まで出すようにしました (#582)** 〔先行版 2.7.0.3〕 — これまでは検索欄を押すと履歴を新しい順に全部（最大 100 件）出し、打っても絞らなかったので、前に探した語をもう一度探したいときに、関係のない履歴に一覧を塞がれていました。押したときは新しい順の 8 件を出し、文字を打つと、その文字を含む履歴だけに絞ります。打った語で始まる履歴を先に、語の途中に含むものを後に並べ、100 件のうち古い履歴も対象にします。全角と半角、大文字と小文字、カタカナとひらがなは同じものとして当て、空白で区切るとすべての語を含む履歴だけが残ります。当たった文字には検索結果の名前と同じく色が付きます。合う履歴が無ければ候補は閉じ、日本語は変換を確定してから絞ります。キーボードでは、文字を打ったまま `↓` `↑` で選んで `Enter` で探せるようにし、選んだ候補は `Shift+Delete` で履歴から消せるようにしました（これまでは `↓` を押すと選ぶ先が候補へ移り、そのあと打った文字が候補の一覧に入っていました）。抽出（Ctrl+I）では、打つたびに一覧そのものが絞られるので、打っている間は候補を出しません。あわせて、候補の右に出す条件（プリセット・サイズ・日付）は見出しの文字をやめて検索バーの条件の札と同じアイコンにし、ドイツ語などで見出しだけで列が埋まってプリセットの名前が見えなかったのを直しました。選んだ候補の文字が一部のテーマで読みにくかったのも直し、コマンドパレットとショートカットの設定でも、全角と半角・カタカナとひらがなを区別せずに探せるようにしました
- **ファイルを掴んだまま待つとフォルダやタブが開く動きを、設定でオフにできるようにしました (#585)** 〔先行版 2.7.0.5〕 — 「タブやフォルダの上へドラッグしたときに自動で開く機能を、オフにできる設定がほしい」とご要望をいただきました。設定の 基本設定 →「マウス操作」に「ドラッグしたまま待つとフォルダやタブを開く」を足しました。オフにすると、一覧のフォルダ・タブの見出し・ナビペインのツリーのどこで待っても開きません。落とす動き、行き先の札と強調、端へ寄せたときの自動スクロールは変わりません。既定は今までどおりオンです。
- **コピー・移動で運べなかったものを、進み具合の窓の［再試行］で運び直せるようにし、左下に「失敗 n」の札を出すようにしました (#586)** — 運べなかった理由が分かっても、これまでは同じものをもう一度選んでドラッグし直すしかなく、運べた分と運べなかった分を見分けて選び直す手間がかかりました。失敗の行に［再試行］を置き、押すと運べなかったものだけを、同じ行き先へ同じ移動／コピーで運び直します。続けて失敗して途中で止めたときは、手を付けていなかった残りも一緒に運びます。運べた分はもう一度運びません。権限が足りなかっただけなら、同じ行に［管理者として続行］も出ます（左下の知らせのボタンと同じもので、どちらを押しても 1 回だけ運びます）。行の理由の下には、ほかのアプリで開いていれば「閉じてから」、ネットワークなら「接続が戻ったのを確かめてから」のように、押す前に片付けることを 1 行添えます。失敗の行が残っている間は、窓を閉じていても、ステータスバーの左に「失敗 n」の札が出て、押すと窓が開きます。札は、［再試行］で運び直すか、窓の［終わった分を消す］で片付けるか、窓で見たあとに次の転送を始めると消えます。運び直しを始められなかったとき（フォルダを開いているタブが無いなど）は、行を消さずに残して知らせます。「コピー中のウィンドウ」を「出さない」にしている人には、窓の代わりに押すまで残る知らせ［窓で見る］を出します（［管理者として続行］など、ほかの押すまで残る知らせを出しているときは上書きせず、札だけで知らせます）。キーボードで使う人のために、「ファイル操作の窓を開く」と「失敗したコピー・移動を再試行」をショートカットの設定とコマンドパレット、メニューの「ツール → コピー・移動」に足しました（どちらも既定のキーは無し）。どれも無料です

### Changed

- **ファイルをドラッグしている間、カーソルの横の札に「資料 へ移動」「USB (E:) へコピー」のように離したときに起きることを出し、パンくずの階層も行き先として強調するようにしました (#574)** 〔先行版 2.7.0.1〕 — 利用者の方から「ドラッグ中の表示が分かりにくい。どこに落ちるのか、移動なのかコピーなのか分からない」とご要望をいただきました。これまでの札は「5件の項目をコピー/移動先にドロップしてください」のまま変わらず、パンくずの階層の上では何も強調されなかったので、行き過ぎて違う階層へ落とすことがありました。札は、落とせる先の上では行き先の名前と操作（移動・コピー・ショートカットの作成・実行ファイルで開く）を出し、`Ctrl`・`Shift`・`Alt` を押すとその場で変わります。言葉はカーソルの形と同じ判定から作るので、札と実際の操作が食い違いません。パンくずの階層は、帯の文字と地を入れ替えた札で強調し、隣へ移れば強調も移ります。運んでいるフォルダの中と、同じ名前の親フォルダへのコピーでは、落とせない理由を札に出します。今いるフォルダへキーを押さずに落とそうとしたときは、何も起きないので禁止のカーソルにしました（`Ctrl` でコピーにすれば複製できます）。札はアプリのツールチップと同じテーマの色と文字の大きさで描き、暗いテーマでも読めるようにしました。札はどこから掴んでも同じ 1 枚で、タブの見出し・タブの「＋」（新しいタブで開く）・ナビペインのフォルダのツリー・お気に入り（「お気に入りに追加」）・ナビペインのタブの一覧の上でも、行き先と操作を出します。行き先の強調も画面に 1 つだけにそろえました。一覧のフォルダの行とナビペインのツリー・お気に入りの行は選択の色の面に縁を添え（同じペインの中で運ぶとき、運んでいる選択中の行と見分けられるように）、今いるフォルダや隣のペインの空いた所に落とすときは一覧の内側に縁を、タブと「＋」には輪を出します。新しいタブで開くときは「＋」を光らせ、指しているタブへ運ぶのと取り違えないようにしました。縁の色はテーマごとに地の色から読める色を選びます。札は演出をすべてオフにしたときと軽量モードでも出ます（消すのは「ドラッグアドーナーを表示する」だけ）。ナビペインのツリーや一覧から掴んだときも同じで、これまでのように演出の設定で消えることはありません
- **起動が遅いときの手がかりを増やし、ウィンドウの枠の準備の内訳と、起動の初めの先読みがこの版で初めての起動だったかをログに残すようにしました (#557)** 〔先行版 2.7.0.1〕 — PC を再起動したあとの最初の起動で、Windows のウィンドウができてから表示の準備が済むまでに 2 秒以上かかる例がありました。この間を、タイトルバーの準備（`titlebar`）・ウィンドウの枠（`ncarea`）・2 回目の配置の計算（`measure2` / `measured2`）に分けて `window` の行に残します。`[STARTUP-PREFETCH]` の行には、この版で初めての起動か（`first-run=`）と、先に読み終えた時刻（`done-since-process-start=`）を足しました。更新した直後の起動なのか、先読みが前回の部品を覚えたあとの起動なのかを、ログの 1 行で見分けられます。ウィンドウが出たあと、ターミナルの表示の準備にかかった時間も `[WEBVIEW2-WARMUP]` の行に残します。起動の動きと速さは変わりません。見方は「ログ仕様」の「起動にかかった時間」にあります
- **起動の初めに部品を先に読む処理を「裏」の優先度にし、ウィンドウが出たら残りを読まないようにしました (#557)** 〔先行版 2.7.0.2〕 — PC を再起動した直後の最初の起動で、先に読む処理が 12 秒近く走り続け、ウィンドウが出るまでの時間が縮まなかった例がありました。ディスクが手いっぱいのときに、起動そのものが今使う部品が、あとで使う部品の読み込みの後ろで待っていたためです。先に読む処理はディスクの読み込みも含めて「裏」の優先度で動かし、起動が今使う部品を必ず先に通します。ウィンドウが出たら、まだ読んでいない部品は読みません。余裕のある PC では、これまでどおり起動が速くなります。`[STARTUP-PREFETCH]` の行には、裏の優先度で動かせたか（`io=`）と、ウィンドウが出て読まずにやめた数（`stopped-at-reveal=`）を足しました
- **ドラッグを始められなかったときのログに、外のアプリから運び込んだ直前のドラッグと、管理者として動いているか、シェルのドラッグの画像の持ち主、そのとき進めていた移動・コピーを足し、マニュアルに戻し方を載せました (#578)** 〔先行版 2.7.0.3 → 2.7.0.4〕 — 「ほかのアプリでファイルを運んでいる最中に掴んだら、PC を再起動するまでドラッグできなかった」とご報告をいただきました。何がドラッグを握ったまま残ったのかを、次に起きたときのログ 1 行で絞れるようにします。外から窓に入ったドラッグは、入った時刻と、落ちたか・窓から出たかだけを覚えておきます。そのときこのアプリが移動やコピーを進めていたかも、同じドライブの中（一瞬で終わる）か別のドライブ（中身を写す間がある）かとともに残すので、「運んでいる途中のファイルを掴んだ」ことが関わったかを見分けられます。ログに書くのは断られたときだけです。マニュアルの「ドラッグ＆ドロップ」に「ドラッグが始まらないとき」を足し、PC を再起動しなくても済むよう、直前のアプリを終える → エクスプローラーを再起動する → サインインし直す、の順を載せました
- **フィードバックの「直近のエラーログを添付」と「システム情報を添付」に、何を何件送るのかを書き、返信欄の下には返信で届くものを出すようにしました (#584)** 〔先行版 2.7.0.4〕 — 利用者の方から、添付される情報にはどこまでの操作が入るのか、ファイルの名前は入るのか、再起動すると消えるのか、とご質問をいただきました。これまでの説明は「自動収集されるログは直近のものです」だけで、件数も期間も、パスが入ることも書いていませんでした。ログの説明には、最近の警告とエラーを最大 8 種類（同じものは回数にまとめる）と、それぞれの直前の記録 3 行を送ること、手元に残る記録（使った日のうち新しい 31 日分）から選ぶこと、開いたフォルダのパスやファイル名が入りうること（パスの中の Windows のユーザー名は伏せる）を書きました。システム情報の説明には、送る 9 項目と、操作の履歴やファイル名を含まないことを書きました。返信欄の下には、返信には書いた文だけが届き、システム情報やログは付かないことを出します。マニュアルの「プライバシー」の記事も、実際の動きと食い違っていた所（「5 件まで」・種類を変えたときの戻り方・返信に添えるもの）を直しました

### Fixed

- **隠したナビペインが、2.7.0 から端に寄せても出てこなくなっていたのを直しました (#567)** 〔先行版 2.7.0.1〕 — 2.6.0.4 で、上の帯やボタンを押している間は出さないようにした変更の後退です。カーソルの居場所を調べるとき、窓の全体にかぶさっている透明の外周線（Premium の縁取り用）に当たってしまい、どこを指しても「ファイルの一覧の外」と判定されていました。そのため、待ちの設定（標準・長め・端に触れたときだけ）やテーマにかかわらず、端に寄せても出ませんでした。居場所は、当たり判定を持たない重ね物を飛ばして調べます。さらに、何の上か言い切れないときは出す側に倒すようにし、今後どこに重ね物が足されても「端に寄せたのに出ない」に戻らないようにしました。出さないのは、タイトルバー・メニューバー・ステータスバー・タブの帯・一覧より上の帯（ツールバー・アドレスバー・列の見出し）の上と、ボタンを押している間だけです。列の見出しの上で出てしまうことがあったのも、一覧の上端を明細の始まりから測るようにして直しました。マウスのチルト（横に倒す）での横スクロールも同じ透明の縁に当たって効いていなかったので、あわせて直しました
- **ナビペインのお気に入りの木で、いちばん上のグループの行の子の数と、ふつうの行の説明が、薄すぎて読めなかったのを直しました (#575)** 〔先行版 2.7.0.1〕 — いちばん上のグループの行は濃い帯で描いていて、名前・展開の矢印・説明は帯の上で読める色にしていましたが、子の数（「3」など）だけが帯に沈む色のままで、標準のテーマでは 1.67:1 とほとんど見えませんでした。子の数も帯の上では行の文字の色で描きます。ふつうの行の説明（「(旅行と記録)」など）は、補足の色にさらに 7 割の不透明度を重ねていて、注記として読める濃さ（3:1）を割っていました（標準 2.15:1・Nightfall 2.41:1）。補足の色だけで薄めるようにし、ABC 順の一覧の説明と同じ濃さにそろえました
- **テーマの JSON で色を「a50000」のように # を付けずに書くと、その色が黙って捨てられ、キーが効かないように見えていたのを直しました (#577)** 〔先行版 2.7.0.1〕 — 自作のテーマを作っている方から、ListTextColor などの値を書いても一覧の文字が変わらないとご報告をいただきました。色の値は # から始まる形しか読んでおらず、# の無い値は何も知らせずに捨てていました。いまは # を補って読みます。カスタマイズの画面の色の欄に # を付けずに打った色も、同じように画面に効き、補った形で保存されます。読めない値は書かなかったのと同じ扱いにして親の色を受け継ぎ、どのテーマのどのキーのどの値かをログに 1 行残します。あわせて、マニュアルの色キーの一覧で、いまは画面で使われていない 6 つのキーにその旨を示しました
- **ほかのアプリのドラッグが終わらずに残っているとき、アプリのどこからもファイルを掴めなくなり、理由も分からなかったのを直しました (#578)** 〔先行版 2.7.0.2〕 — 移動中のファイルを掴もうとしたあと、どのタブからもドラッグが始まらなくなったとご報告をいただきました。Windows は、同じ画面のほかのアプリでドラッグが進んでいる間、新しいドラッグを始める前に断ります。ほかのアプリのドラッグが何かの拍子に終わらずに残ると、こちらは何度掴んでも始まらず、アプリを起動し直しても戻りません。これまでは断られても何も知らせず、掴んでも黙って何も起きませんでした。いまは断られたとき、ドラッグを始められなかったことと、切り取り（`Ctrl+X`）と貼り付け（`Ctrl+V`）なら運べることをトーストで知らせます。移動やコピーの進み具合がステータスバーに出ている最中でも見えるように、ステータスバーではなくトーストにしました。「管理者として続行」のような、押すまで残るトーストが出ているときは、それを消さないよう知らせを控え、次に断られたときに出します。知らせは続けて断られている間は 1 分に 1 回までです。ナビペインのアイコンの並べ替え・ツールバーの設定・プロジェクトセットの並べ替えも、断られたときにエラーの窓を出さず、同じように知らせます。あわせて、次に起きたときに原因まで追えるよう、どこから掴んだか・直前のドラッグ・そのとき前にあった窓とマウスを握っていた窓のアプリをログに 1 行残します。続けて断られた分は 1 行ずつ書かず、回数をまとめて残します
- **検索欄を押すたびに 1〜3 秒止まり、絞り込みの入力が重かったのを直しました (#579)** 〔先行版 2.7.0.2〕 — 絞り込みの欄に打とうとすると使い物にならないほど重い、とご報告をいただきました。検索欄を押すたびに、検索の履歴（最大 100 件）を読み直し、候補の一覧を全部の行で作り直していました。履歴が多いほど重くなり、押し直すとまた止まっていました。候補は見えている行だけを作り、履歴が変わったときだけ読み直すようにしました。検索するたびに、開いているタブの数だけ履歴を読み直していたのもやめました。あわせて、固まったときのログに、とうに終わった操作の名前（`op=Up` など）が残って原因が分からなかったのと、フィードバックに添えるログで、固まった所を記録した行が後の警告に押し出されていたのを直しました
- **「ファイルを開けませんでした」などの確認の窓が重なると、閉じたあとも本体の窓がクリックを受け付けなくなる（警告音が鳴る）のを直しました (#580)** 〔先行版 2.7.0.2〕 — 時間切れのエラーを閉じたあと、マウスが効かなくなり、キーボードだけが効くとご報告をいただきました。確認や警告の窓は 1 枚を使い回していて、答えを待っている間にもう 1 枚出そうとすると、外側の待ちが終わらず、本体の窓が操作できないまま残っていました。開くのが遅いファイルを待ちきれずにもう一度開くと、2 回分の失敗が重なってこの形になります。答えを待っている最中に次の窓が要るときは、その分だけ別の窓を出すようにしたので、どの順に閉じても本体の窓は元どおり操作できます。名前の変更・文字の入力・上書きの確認の窓も同じように直したので、コピーや移動が途中で止まったままになることもありません。あわせて、開いている途中の同じファイルをもう一度開こうとしたときは、2 回目は始めずに「まだ開いています。アプリの応答を待っています」と知らせます（一覧とお気に入りから開くとき）
- **ファイルを開くときにアプリの応答待ちが時間切れになると、「開けませんでした」と言い切って止める窓を出していたのを、止めずに「少しあとに開くことがあります」と知らせるようにしました (#581)** 〔先行版 2.7.0.3〕 — 時間切れのあとでファイルが開くこともある、とのご報告から直しました。関連付けのアプリの起動が遅いと、Windows は応答を待ちきれずに時間切れを返しますが、アプリはそのあと遅れて開くことが多く、エラーと食い違っていました。一覧・お気に入り・最近のファイル・新着・書庫の中・クイックジャンプ・統計の最近のファイル・「編集」で開く、のどこから開いても同じ知らせ方にそろえました。昇格の確認などで自分で取り消したときは、何も出しません。「編集」で開くのが時間切れになったとき、ふつうの開き方でもう一度起動して 2 回分が重なることもなくなりました。見つからない・権限が無いなど本当に開けないときは、今までどおり理由を出します。あわせて、クイックジャンプと統計の最近のファイルから開くとき、応答の遅いアプリの起動を待つ間に本体が固まっていたのも直しました。確認の窓が 2 枚重なり、先に開いていたほうから答えたとき、最後の窓が本体を操作できる状態に戻す前に隠れていたのも直しました（名前の変更と確認の窓のように種類が違う窓が重なっても、答えた窓はその場で消えます）
- **「ゆっくりクリックで名前を変更する」をオンにしていると、選んである行のダブルクリックが名前の変更になって開けないことがあったのを直しました (#583)** 〔先行版 2.7.0.3〕 — ゆっくりクリックしたつもりは無いのに名前の変更になり、何度もダブルクリックしてしまう、とご報告をいただきました。選んである行をダブルクリックすると、その 1 回目が「前のクリックからゆっくり押した 2 回目」と判定され、離した瞬間に名前の入力欄が出ていました。2 回目のクリックは入力欄に吸われて、ファイルは開きませんでした。エクスプローラーと同じく、離したあとダブルクリックの間隔だけ待ってから名前の変更を始め、その間に次のクリックが来たらダブルクリックとして開くようにしました。待つ間にキー・ホイール・右クリックがあったときや、選択が変わったときも始めません。クリックの間隔は、アプリが忙しくてクリックの処理が遅れても、実際に押した時刻で測ります
- **外からファイルを持ってナビペインのお気に入りの上を通ると、ドラッグ元のアプリ（エクスプローラーや Everything など）がしばらく止まることがあったのを直しました (#578)** 〔先行版 2.7.0.4〕 — ドラッグがほかのアプリに残ったご報告を調べる中で見つけました。お気に入りの上では、マウスが動くたびに、運んでいるファイルが本当にあるかを全部確かめていました。この確かめはドラッグ元のアプリの手番の中で行われるため、Box・OneDrive・ネットワークの上のファイルでは、そのたびにドラッグ元が止まっていました。いまは、マウスが動いている間はパスの形だけで受けるかを決め、ファイルがあるかは落としたあとに裏で確かめます。見つからないものがあったときは、黙って外さずに「パスが見つかりません」とそのパスを知らせます（一部だけ見つからないときは「n 件追加」に添えます）。あわせて、お気に入りへ落としたとき、ドラッグ元のアプリに返す答えを決めておらず、ドラッグ元が許していた「移動」をそのまま返しうる作りだったのを、「コピー」と返すように直しました。お気に入りへの登録でファイルは動かないので、ドラッグ元が「移された」と受け取って元を消すおそれをなくしました
- **フィードバックの返信と「まだ直っていない」に添えた説明で、文の中の Windows のユーザー名を伏せずに送っていたのを直しました (#584)** 〔先行版 2.7.0.4〕 — 新しく送るフィードバックでは、件名・説明・ログのどれでも `C:\Users\` の後ろのユーザー名を `<user>` に置き換えてから送り、画面にもそう書いていました。ところが返信と「まだ直っていない」に添えた説明だけはこの置き換えを通らず、書いたパスがそのまま届いていました。返信と説明も同じ決まりで伏せてから送り、手元の履歴にも伏せた文を残すようにしました。画面の案内にも「返信」を書き足しました。あわせて、新しく送るときの送信プレビューが書いたままの件名と説明を出していたので、送るときと同じに伏せた文を出すようにしました。送る前に、何が伏せられるかをそのまま確かめられます
- **コピー・移動に失敗したとき、ネットワークの切断でも権限の不足でも「ランサムウェア防止に阻まれている可能性があります」と出ていたのを直し、本当の理由を 1 文で知らせるようにしました (#479)** 〔先行版 2.7.0.5〕 — ネットワークが不安定なだけだったのに、ランサムウェア防止の警告が出た、とご報告をいただきました。これまでは、拒否された失敗も、Windows のコピーへやり直して止まった失敗も、理由を確かめずにすべてランサムウェア防止のせいにしていて、1 件の失敗でも「中止しました」「1 件続けて拒否されました」と出していました。いまは失敗の番号から理由を見分け、「ネットワークの接続が切れた可能性があります（1 件を運べませんでした）」のように、ネットワークの切断・ほかのアプリが使用中・空き容量の不足・アクセスの拒否のどれかをステータスバーの知らせに添えます。ランサムウェア防止の案内は、Windows でその保護がオンになっていて、守られたフォルダ（ドキュメント・ピクチャなどと、自分で足した場所）で拒否されたときだけ出します。3 件続けて失敗して止めたときも、止めた理由が出ます
- **`C:\Program Files` など権限の要る場所へコピー・移動して失敗したときに、「管理者として続行」が出なくなっていたのを直しました (#479)** 〔先行版 2.7.0.5〕 — 上のご報告を調べる中で見つけました。拒否された失敗をすべてランサムウェア防止のせいにしていたため、昇格すれば通る失敗でもボタンが出ていませんでした。権限の不足だけが理由のときに、ボタン付きの知らせが出るようにしました。3 件続けて失敗して途中で止めたときは、まだ運んでいなかった残りもまとめて運び直します。管理者としての運び直しに失敗したときは、「取りやめました」ではなく理由を出します。ネットワークの上の拒否は、この PC で管理者になっても通らないので出しません。あわせて、この知らせが英語のまま残っていた 8 言語に訳を入れました
- **移動を元に戻せなかったときや、削除・名前の変更・新規作成に失敗したときの理由も、正しく出るようにしました (#479)** 〔先行版 2.7.0.5〕 — 元に戻す・やり直しに失敗したときは「元に戻せませんでした」だけで、理由が分かりませんでした。使用中・ネットワークの切断などの理由を添えます。OneDrive や Box の中で新しいフォルダ・ファイルを作れなかったときは、権限の不足でも「クラウド同期のロックが原因の可能性があります」と出ていたので、本当に使用中で断られたときだけ出すようにしました。削除と名前の変更では、ネットワークの切断なら切断と、ランサムウェア防止に守られたフォルダならその案内を出します。失敗の理由を調べる間に画面が止まることもなくしました
- **コピーの途中で元のファイルが見えなくなったとき（共有が切れた・ほかで消された）に、運べていないのに「コピーしました」の件数に入れていたのを直しました (#479)** 〔先行版 2.7.0.5〕 — 上のご報告を調べる中で見つけました。コピーを始めるときに元が見えないと、何もせずに次へ進み、その分も「n 件コピーしました」に数えていました。全部写せたと思って元を消すと、ファイルを失うおそれがありました。いまは運べなかった 1 件として数え、理由を知らせます。あわせて、飛び飛びの 3 件の失敗でも「3 件続けて」として止まっていたのを、本当に続いたときだけ止めるようにしました
- **ファイルを掴んだままタブやフォルダを通り過ぎただけで、勝手に切り替わったり開いたりすることがあったのを直し、掴んでいる間は一覧の行の並びが変わらないようにしました (#585)** 〔先行版 2.7.0.5〕 — 「素早く通過しただけで開くことがある。続けて奥へ開いていったり、並びが変わって狙いと違うフォルダが開いたりする」とご報告をいただきました。原因は 4 つありました。タブの帯から外れても待った時間を数えるのをやめておらず、1 秒以上あとに同じタブをかすめると、その瞬間に切り替わっていました。画面が一瞬詰まると、その時間まで「待っていた」と数えていました。開く直前に手を離しても、落としたあとに一覧がそのフォルダへ移ることがありました。フォルダが開くと、止めたままのカーソルの下に来た別のフォルダを数え始め、約 1 秒ごとに奥へ入っていました。いまは外れたら必ず数え直し、そこで待っていた時間だけを数え、開いたあとはカーソルを少し動かすまで次を数えません。約 1 秒待つと開く動きは、一覧・タブ・ナビペインのツリーのどれも今までどおりです。あわせて、サイズ順の並べ直しと、フォルダの変化や前の移動の終わりによる一覧の読み直しは、掴んでいるものを離してから 1 回だけ行います。狙った行が動いて、違うフォルダへ落とすことを防ぎます。
- **統計の記録を初めて書く回が途中で失敗すると、アプリを起動し直すまで記録が書けなくなることがあったのを直しました (#570)** — 統計の表は初めて書くときに作ります。その回が失敗して表づくりごと取り消されても、アプリは「作った」と覚えたままにしていたため、そのあとの書き込みがすべて失敗していました。次の書き込みで作り直すようにしました。ファイルの操作には影響していません
- **書庫を展開して同じ名前のファイルに「上書き」を選んだとき、展開に失敗すると、上書きするはずだった元のファイルまで消えることがあったのを直しました (#587)** — 共有フォルダで大きな Excel を上書きで展開していて、「展開できません」と出たあとに元のファイルが消えていた、とご報告をいただきました。上書きのときに元のファイルを空にしてから書き、失敗すると書きかけとして同じファイルを消していたのが原因です。これからは、同じフォルダの隠した一時ファイルに書き切り、中身の検査まで済んでから差し替えます。途中で回線が切れても、中身が壊れていても、元のファイルは元のまま残ります。ZIP・TAR だけでなく 7z・RAR など Windows の機能で展開する書庫、書庫の中から選んで取り出すとき、SFTP・FTP のサーバーから取り込むときの上書きも同じ形にしました。隠しファイルへの上書きで元のファイルが消えていたのも直しています。失敗の知らせには「ネットワークの接続が切れた可能性があります」「ほかのアプリが使用中です」のような理由と、上書きしようとしたファイルを元のまま残したことを出します。ほかの項目は展開できたときも、最初の 1 件の理由を添えます（以前は件数だけ、Windows の機能で展開する書庫では 16 進のコードでした）。対応していない圧縮方式の項目が 1 つあるだけで、展開全体が止まっていたのも直しました。共有フォルダ（\\server\share）へ展開したとき、作業用の仮置きのフォルダを消せずに残すことがあったのも直しています
- **コピー・移動の進み具合の窓を閉じたあとに運べなかったものがあると、気づけなかったのを直しました (#586)** — 窓を閉じると、そのあとの失敗はステータスバーに 6 秒出るだけで、あとから確かめられない、とご報告をいただきました。これからは、運べなかったものがあると窓がまた開き（作業中の画面の焦点は奪いません）、その行に理由と運べなかったものの名前（3 件まで）を出します。この行は、窓を閉じるまで次の転送を始めても消えません。「コピー中のウィンドウ」を「出さない」にしている人には、今までどおり窓を出しません（代わりに、押すまで残る知らせで知らせます。上の Added の項目）

> 過去の変更履歴は [Releases](https://github.com/sulkyjp/zenithFiler_update/releases) を参照してください。
<!-- latest-changes-ja:end -->

</details>

<a id="ja-license"></a>

## ライセンス

Zenith Filer は**著作者が権利を持つ商用ソフトウェアで、オープンソースではありません**。© 2024-2026 K.AKASAKA. All rights reserved.

- 無料でダウンロードして試せます。**個人でも仕事でも**使えます
- **ライセンスキーは 1 人に 1 本**。自分で使う PC に入れられ、同時に使うのは 1 台までです
- 再配布・転売・リバースエンジニアリングは禁止です

全文は[使用許諾契約書（EULA）](EULA_ja.md)、要約は [LICENSE](LICENSE.md) をご覧ください。

<sub>Windows は Microsoft グループの商標です。Claude・OpenAI・Azure・Gemini・Ollama・Box など、記載の製品名・会社名は各社の商標または登録商標です。Zenith Filer は独立した製品であり、これらの会社と提携しておらず、推奨も受けていません。</sub>

<a id="ja-feedback"></a>

## フィードバック

> [!IMPORTANT]
> 要望・不具合は、**アプリ内の「設定 → フィードバック」**からお送りください。アカウント登録は不要です。このリポジトリは配布物を置くためだけのもので、問い合わせ窓口ではありません。

- 作者からの回答が**アプリ内の「フィードバック履歴」に届きます**
- 修正版が出ると「直った／まだ直っていない」を知らせるボタンが出るので、**最後まで追えます**

<p align="right"><a href="#english">↑ Back to English</a></p>

---

<p align="center">
  <sub>© 2024-2026 K.AKASAKA · <a href="LICENSE.md">License</a> · <a href="https://github.com/sulkyjp">sulkyjp</a> · <a href="#english">English</a> · <a href="#japanese">日本語</a></sub>
</p>

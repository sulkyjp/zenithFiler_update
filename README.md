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
| `ZenithFiler_v2.7.0.zip` | **Full** — includes the .NET runtime. Best for first-time installs or moving to a new machine |
| `ZenithFiler_v2.7.0_delta_from_2.6.0.zip` | **Delta** — only the files that changed since the previous version |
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
**[2.7.0] - 2026-12-06 : Statistics rebuilt as a graph page showing everything recorded, with daily, weekly and monthly reports, a timesheet (CSV) and AI-written drafts; reorder tabs by dragging in the tab list, your own right-click items, a new-files mark on background tabs and an achievements chart; faster startup again; fixes include Share and Open with doing nothing and the status shown while moving files**

### Added

- **The Statistics page in Control Deck is now a page of charts that shows everything the app records, and the app now also records when and where you start actions and how long you actively use it (#570)** — From the request to see usage statistics in much more detail, "showing everything you collect, with plenty of charts". Before, the page only had per-feature counts and lists of frequent folders and recent files, and much of what was recorded (time spent in tabs, search history and more) could not be seen. Statistics now live on the one Statistics page; chips at the top jump to Overview, Features, Time and folders, Files, Search, AI, and Raw data, and the period (7 days to All) applies to every chart. Overview has cards for actions today, actions in the period (with the change from the previous period), days in a row and active time, a bar chart per day, and a day-of-week × time-of-day heat map. Drag on the bar chart to filter the whole page to that range, or click a category in the donut or a feature in the ranking to filter by it (Esc to go back). Charts open larger with "View larger" at the top right of their card: donuts write each slice's name, count and share outside the ring and join them with leader lines; the per-day bar chart adds every date, weekend bands, the average over active days, the busiest and quietest days, and a 7-day moving average; the day-of-week × time-of-day map adds the count in each cell and totals per day and per hour; and the feature ranking adds category colors and shares. Actions in the period and active time open as lines with the previous period overlaid (← → for the next chart, Esc to close). The ranking now shows every recorded feature, including 51 that were not shown before, along with where you started actions from (keyboard, palette, menu bar, right-click, toolbar, buttons and so on) and actions you often do with the mouse but never with a key. Raw data shows every recorded table exactly as stored, and can export it to CSV. The new records build up day by day from this version ("Recording since" is shown). Time in folders counts the time you actively used the app, credited to the folder open at that moment (time with the app merely left open, or a folder you moved to inside the same tab being credited to the wrong one, is not included). For the upcoming daily and monthly reports, the files you opened and the terms you searched are also kept per day, along with when recording was paused or resumed; clearing recent files or search history clears these too. Everything stays on this PC and is never sent; you can stop it with "Record usage". The page shows the previous values right away and eases to the recounted ones in the background; when you come back within 5 minutes of leaving it, it shows what it had right away and, if you did anything in the meantime (actions, copies, searches and so on), recounts that in the background too, and since statistics are a helper feature, they are kept from slowing the app down: recording an action only counts it in memory, writes happen only when something has been recorded (nothing is written to disk while you are idle), recording starts 10 seconds after the window appears, and the page reads only the selected period and does its counting in the background
- **The Statistics page now has Time and folders, Files, and Search sections, and the app now records how much you copy and move and how fast, how fast folders open, and how fast searches run and what they find (#570)** — The next part of the Statistics page. Time and folders shows the top 20 folders by time spent and your time by location (local, network, cloud, removable). Files shows the data copied per day, copy speed by route (such as local → network), the results of copies and moves (completed, canceled, failed) and what was done when a name already existed, folder open speed by location and its distribution, the top 20 slow-to-open folders, the files you open most and their types, the view mode remembered per folder, and the largest folders whose size has been measured. Search shows searches per day, counts and speed by type (standard, index, content, Windows Search), the share with no results and the number canceled, and your frequent search terms. Every chart opens with "View larger", and the period and dragging on the bar chart filter them too. Each copy or move keeps the location types, number of files, size, time and result, but not the source or destination paths. Folder open speed is counted per location type, and a folder's path is kept only when opening it took 1 second or more (refreshes and tabs restored at startup aren't counted). Each search keeps its type, location type, time and number of results, but not what you searched for. All of it stays on this PC, and anything older than 2 years is summarized or deleted. Recording only counts in memory; the location type is worked out in the background when the records are written. The amount copied and the copy speed leave out files skipped because of a name clash, and the time spent on the confirmation screen before copying or paused
- **The Statistics page now has a Daily report section that builds a report from the work you touched, your timeline, the files you opened and the words you searched for, ready to copy or export (#571)** — From a request: "Could the statistics also generate daily and monthly reports automatically? Not something pointless, but something that makes people more productive." The Daily report is the second section of the Statistics page, with previous day, next day and today. It groups the folders you worked in within this app by work and shows the share of each work (bars), a timeline that joins the work you spent most time on in each 15-minute slot, the files you opened per work, and your searched words. A work is decided in this order: a registered work (a name and the folders it covers), a favorite folder, and otherwise two levels below a drive, a share or a user folder; a mapped drive and its `\\server\share` path count as the same work. User folders appear as "Documents\…", so paths containing your user name aren't shown. Time means time spent working in this app, not time at the PC, so the report shows only shares; the actual length appears only when you hover over a bar. The note and working-hours fields are saved for that day. Use Copy (plain text), Copy as Markdown, or Export… (`.md` / `.txt`) to send or keep it as is. A setting lets you leave out file names and searched words, in which case only the number of files per work is included. Main actions are shown on screen only and never copied. Days when recording was paused say so in one line. The free version uses the first 3 registered works; the 4th and later are used with Pro. You can also open it with "Open today's daily report" in the command palette. Records stay on this PC and are never sent anywhere. Only that day's records are read, and the grouping runs in the background. A mapped drive (such as a home drive) is grouped two levels down from that drive, and a folder named after your user name under a share is not shown in the name. Work hours can be typed with full-width digits. When you come back to the page, today's report is counted again, and if the date has changed it moves to today's report
- **The Daily report on the Statistics page can now switch to weekly and monthly reports, shows estimated hours per work, and can export a timesheet (CSV) (#571)** — Choose Daily, Weekly or Monthly at the top of the section to see a week (starting Monday) or a month at a time. It shows the days worked and the number of works (with the previous period's numbers), each work's share and the change from the previous period, estimated hours, active time per day, day and hour, the files opened most per work, and the notes written in the period. Estimated hours split each day's working hours (or the default working hours if none were entered) by that day's share of work in 0.25-hour steps and add them up, so each day's total matches the working hours. Timesheet (CSV)… exports a table with days as rows and works as columns in a form Excel opens correctly (UTF-8 with BOM). You can also copy it (plain text or Markdown) or export it as `.md` / `.txt`. Viewing and copying weekly and monthly reports aren't counted. In the free version, file exports and timesheets are limited to 3 a day, and re-exporting the same period on the same day counts once. You can also open it with "Open this month's report" in the command palette. Records stay on this PC and are never sent anywhere. Days where you entered 0 work hours (days off) get no man-hours. Work names in the timesheet that start with "=", "+", "-" or "@" get a leading "'" so Excel does not read them as formulas
- **Daily, weekly and monthly reports on the Statistics page can now be written up by generative AI (#571)** — Press "Write daily report with AI" below the report ("Write weekly report with AI" / "Write monthly report with AI" for weekly and monthly reports) to get a draft you can paste, built from that day's or period's data. A daily report covers what you did per work, observations (focused stretches and fragmented time) and a line for tomorrow; weekly and monthly reports cover a summary, trends per work, changes from the previous period, how you worked and exactly 3 suggestions. Anything inferred from file names is written as an inference. You choose what to send in three steps. The default, "Replace names", sends work names as tokens like `[W1]` and puts the names back in the reply; file names, locations and searched words aren't sent, and files are sent only as counts and types. "Names" also sends names, file names and searched words, and "Everything" also sends each work's folder location. The first time you send, and whenever you widen what to send, the full text to be sent is shown first. Otherwise a summary of what is and isn't sent appears above the button, and "See what will be sent" shows the full text at any time. Data is sent only when you press the button, to the provider chosen on the Generative AI page. The result is kept on your PC and shown again without resending when you reopen the report ("Rewrite with AI" writes it again). The free version allows 2 a day, and failed attempts aren't counted
- **You can now drag rows in the tab list at the right end of the tab bar to reorder tabs, and move tabs left and right with `Ctrl+Shift+PageUp` / `PageDown` (#569)** [Preview 2.6.0.4] — From the request to move tabs around more freely, since dragging in the tab list did nothing. Drag a row up or down in the tab list and a line shows between rows; drop it to reorder. The list stays open after a drag, so you can keep going, and it scrolls when you move to its top or bottom edge. You can also drop a row on the other pane's tab bar or tab list, or on the nav pane's Tab List. The keys move the open tab one place left or right (nothing happens at either end), and the same is on the tab's right-click menu ("Move left" / "Move right") and in the command palette
- **You can now add your own items to the app's own right-click menu that start a program of your choice (#568)** [Preview 2.6.0.4] — A user asked to bring WinMerge's "Compare" and per-purpose "Open with" editors into the app's own menu, which opens faster and takes fewer steps, and to give them one-letter keys. Under General, "My right-click menu items" → "Edit…" lets you create items with a name, program, arguments, when to show them (files or folders, extensions, how many are selected) and a one-letter key. Arguments can use `{path}` (the first selected item), `{paths}` (all of them), `{dir}` (the current folder), `{other}` (the other pane's folder) and `{otherSelected}` (what is selected in the other pane), and paths are passed in quotes. With WinMerge you can compare two selected files, or compare what is selected in panes A and B in one step (instead of "Select Left" then "Compare"). Items appear right below the "Open" group; the key is shown after the name, like "(W)", and runs the item while the menu is open. You can also group them under a "My items ▸" submenu. Nothing is asked of Windows, so the menu still opens instantly. The free version shows the first 3 items in the menu; Pro has no limit
- **A ✨ now appears on a tab when a new file arrives in its folder while you are not looking at it (#566)** [Preview 2.6.0.4] — A user asked for a way to notice new files in a folder that a script keeps dropping files into, while it sits open in a tab. The ✨ next to file names only shows once you open the folder, so when a new file or folder arrives (created, or renamed into its final name) in the folder of a tab you are not looking at, a small ✨ now appears on the tab header and in the nav pane's Tab List. It clears when you open the tab or move that tab to another folder. Files that disappear before you look, Office work files (starting with `~$`), and `.tmp` files are not counted, and a file that is only rewritten does not count. Hover the mark to see how many arrived and the latest name and time. Files that arrive while the app is minimized are marked too. The mark does not animate. Turn it off with "Mark background tabs with new arrivals" in Control Deck → Tabs (on by default)
- **The Challenges page now shows a chart of how many achievements you have earned over time (#562)** [Preview 2.6.0.3] — A new "Achievement progress" card in the top row plots earned achievements (up to the total) against the date, so you can see when and how many you earned. Hover over a point to see the achievements earned that day. Achievements earned before completion dates were recorded are grouped at the start of the line as "Before records". The top row now also lines up with the right edge of the 10 achievement cards below (in a narrow window the card is left out and the row stays as before)
- **The XP ranking view now shows the author's level and title for reference (#561)** [Preview 2.6.0.3] — A small line, "For reference, the author: Lv.…", appears below the distribution. The author's PC is still left out of the ranks, totals and distribution, so your rank does not change
- **Icon view spacing can now be set to "Compact" (#560)** [Preview 2.6.0.3] — A user considering a switch from File Explorer told us they always use extra large icons, but at the same size Zenith Filer showed only a few folders. Comparing the two, at extra large (256) the same list area fully showed 12 items in File Explorer (4 columns × 3 rows) and 6 in Zenith Filer (3 columns × 2 rows), because Zenith Filer reserves room for names up to 4 lines plus a type and size line. In Control Deck → Appearance → Display, set "Icon view spacing" to "Compact": names wrap to 2 lines (longer names end in "…"), the type and size line is hidden, folder and document icons fill their box, and item spacing comes close to File Explorer's. At extra large, the same area now fits 12 items in 4 columns × 3 rows. Hover over an item to see its full name and details in the tooltip. You can also choose it from the right-click "View" menu, the menu bar's "View ▸ Layout", and the command palette ("Icon view spacing"); it applies to all panes and tabs right away. The default stays "Standard", so nothing changes unless you choose it

### Changed

- **An auto-hidden nav pane no longer pops out when you are not aiming for it, and you can choose how long it waits (#567)** [Preview 2.6.0.4] — A user who keeps the left nav pane hidden told us it got in the way when working between the menu and the path at the top, and when handling files with the mouse. It used to open based only on the distance from the window edge, so it also opened at the left end of the menu bar and address bar, and when dragging a selection toward the edge. It now never opens over the top band from the menu bar to the address bar (or the column headers), the title bar, the tab bar or the status bar, nor while a mouse button is held down (moving to the edge at the height of the file list opens it as quickly as before). While it is about to open, a thin line appears at the edge and fills up until it opens (stronger the closer you are to the edge); move away before it fills and it stays hidden. "Delay before a hidden nav pane appears" under General offers Standard (as before), Longer and Only at the very edge
- **The feature list on the Control Deck "License" page now covers the current features, and each of its two cards is grouped by purpose (#565)** [Preview 2.6.0.3] — It used to list only the features with a daily limit on two cards, "Basic features" and "AI features", and left out the features that only work with Pro (editing the toolbar and the Ring Launcher, per-area text size, Stickman's Pro behaviors and screen capture). The two cards stay side by side; Basic features is now grouped into File operations, Export, Organizing your work, Appearance and customization and **Pro only**, and AI features into Organize and suggest, Look up and summarize, Create and chat, and Macros. Pro-only features show a lock in the free version and a green check with Pro. Each feature tile now shows its icon on a tinted background and "left/limit" on the right (∞ with Pro), and the macro AI features have moved to AI features. Working Set also shows how many sets the free version keeps (5)
- **In the Control Deck list on the left, the Theme Store now sits right below "Theme" and the Stickman Store right below "Stickman" (#564)** [Preview 2.6.0.3] — Both stores used to be grouped under the "Collection" heading, away from the Theme and Stickman pages. They now sit next to the page they belong to, so you can find them together. "Collection" now holds Challenges, Rewards and Statistics. The "Options" menu in the menu bar follows the same order
- **Small descriptions, notes and body text are now easier to read by default (#563)** [Preview 2.6.0.3] — Descriptions in settings and dialogs (11px) and notes (9–10.5px) were smaller than the smallest text Windows uses (12px), and users found them hard to read. Body text and descriptions are now at least 12px and notes at least 11px. This applies across the app; text in the window frame (status bar, title bar and so on) and the item rows of the file list are unchanged. If you have set text-size scales, they are applied on top of this new standard. The recommended size profiles have been toned down so that people using them see roughly the same sizes as before
- **The log now breaks down the time between creating the window and the window being ready, to help track down slow start-ups (#557)** [Preview 2.6.0.1] — On the first start after restarting the PC, one report showed more than 4 seconds between the window being created and it being ready to show. The delay does not happen on our own PCs, so the app now writes one `[STARTUP-TIMING] since-process-start: window` line per start-up, giving the time of each step (creating the window, the background effect, the first layout pass, the first frame drawn) counted from when the app's process was created. Start-up itself behaves and performs as before. How to read the line is in "Log Specification" under "Start-up time"
- **Start-up does even less work before the window appears, so the window shows sooner and the app is lighter right after it appears (#557)** [Preview 2.6.0.2] — Work that is not needed until later no longer runs before the window appears: the language list (which used to read all 10 language files, about 7 MB, in full just to use their names) is now built when you open the Language page in Settings, reading only the top of each file. The icon shape data (about 6.8 MB) is prepared in the background at the very start. In the navigation pane, Favorites, Tree, History, Index Search and Properties are created before the window only if they are on screen; the rest are created when the app is idle after the window appears (opening one before then creates and shows it on the spot). When generative AI is turned off, the navigation pane's AI Folder Analysis and AI Tab Management are no longer prepared in the background after the window appears either (on the first start after restarting the PC, one report showed the screen freezing for about 3 seconds right after the window appeared). They still open as before, and turning AI on prepares them on the spot. In our own measurements (before and after alternated, 5 times each, with freshly copied files), the time until the window appears dropped by about 0.23 s from the language list, about 0.1 s from the icon data and about 0.1 s from the navigation pane views. Behaviour and appearance are unchanged
- **Start-up now reads the components used by the previous start-up ahead of time in the background, so the window appears sooner (#557)** [Preview 2.6.0.3] — After the window appears, the app records which components (DLLs) were loaded up to that point, in `startup.modules` in the data folder (rewritten only when the list changes). On the next start-up, two background workers read those components from the very beginning, so the time spent waiting for the antivirus scan and the disk overlaps with building the window. This helps most on the first start-up after an update or after restarting the PC. The components are only read, never run, and nothing happens when there is no list yet (such as the very first start-up) or the list is not in the expected format. In our own measurements (before and after alternated, 5 times each), the time until the window appears dropped by about 0.5 s with freshly copied files (from about 2.3 s to about 1.8 s). Back-to-back start-ups (when the files are already warm) and start-ups limited to a single CPU core are unchanged (not slower). The result is written as a `[STARTUP-PREFETCH]` line in the log (see "Start-up time" in "Log Specification"). Behaviour and appearance are unchanged
- **The contents of the search-condition pop-ups (Scope, Size, Date and Preset) are now built the first time you open them, so each pane takes less work to prepare at start-up (#557)** [Preview 2.6.0.3] — Every time a pane (tab) view was built, the contents of these four pop-ups were built too, even though they are not used until opened (about a quarter of that view's parts). They are now built the first time you open them and reused after that (what you typed is still kept, as before). Showing a tab for the first time skips this work as well. In local measurements (before and after alternated, five times each, in the same session), preparing the left and right pane views at start-up got about 0.04 s faster on a start-up with fresh files and about 0.07 s faster on a repeated start-up (the difference in when the window appears is within the normal variation). Opening a pop-up for the first time adds a few milliseconds each. Behaviour is unchanged. One thing looks different: a pop-up opened for the first time after you switch themes now draws its divider lines in the new theme's colour (previously they kept the colour of the theme the app started with)

### Fixed

- **Fixed AI usage analysis receiving empty time-in-tab data (#571)** — When a tab visit was closed, the start time used to look up the record did not match the one stored, so no end time or duration was ever saved, and AI usage analysis could not use how long you stayed in your frequent folders. The same start time is now used for both. While "Record usage" is off, these visits are not recorded either
- **Fixed dragging a tab within the same pane sometimes showing × and not reordering it (#569)** [Preview 2.6.0.4] — The tab bar was assumed to be a fixed height from the top of the pane, so with the menu bar always shown (which pushes the tab bar down), with multi-row tabs, or with larger text, the tab bar itself counted as "outside the tab bar". The tab bar's area is now measured from the bar itself. With multi-row tabs, a tab now lands in the row you drop it on (it used to go into the first row even when dropped on the second), and the insertion line is drawn only across that row
- **Fixed "Share" in the right-click menu doing nothing (#558)** [Preview 2.6.0.1] — Windows' share dialog was being requested in a way that could not say which window it belongs to, so nothing happened. The Windows share dialog (send to a nearby PC, a contact or an app) now opens over the app window and receives the selected file
- **Fixed "Open with" in the right-click menu doing nothing (#558)** [Preview 2.6.0.1 → 2.6.0.2] — The call that shows Windows' "choose an app" dialog was being cleaned up before the dialog could appear, so nothing happened and no error was shown. The dialog now opens, the same as in File Explorer, and you are notified if it cannot be opened. In preview 2.6.0.1, files that already have an app assigned (such as `.txt`) showed "could not be opened" instead; this has been fixed
- **Fixed "Open in text editor" sometimes opening nothing when no editor is set (#558)** [Preview 2.6.0.1] — With no editor set, the file opens in the app Windows uses for `.txt`. When that app's location could not be found, Zenith Filer tried the "Edit" action instead, which does not exist when the `.txt` default is a Store app (such as the new Notepad), so nothing opened. It now opens in Notepad in that case
- **Fixed the tab strip keeping its old height after closing tabs reduced the number of rows in multi-row tab mode (#559)** [Preview 2.6.0.2] — With the setting that matches the tab strip height between the left and right panes (on by default), the matched height held the strip in place, so the app did not notice that a row had gone. Pressing `Alt` used to restore it. The strip now shrinks to fit the remaining rows as soon as you close a tab
- **Fixed the Pro badge (lock) on navigation pane views showing on Index Search, Terminal and Favorites, which are free to use without limits, and not on Macros, whose runs are limited (#573)** — This is the lock shown on the navigation pane icon bar, view headers and view list when "Show AI / Pro badges" is on. Index Search and Terminal have been free to use without limits since an earlier version, but the list of views that get a lock was out of date. Favorites itself is free (only organizing with AI has a limit, and that shows the AI badge). The lock now appears only when, in the free edition, the view's main action (Working Sets, running macros, AI Manual, AI Folder Organizer, AI Tab Management) has a usage limit, and it is decided from the free-usage limits themselves, so it will not drift again
- **Fixed the status bar showing "Scanning (x)" while moving files, which did not say what was going on; it now says "Moving" and shows what is being moved (#572)** — From the feedback that, with the progress dialog closed, "Scanning (x)" appears at the bottom of the window while moving files, but it is not clear what is being scanned, so something like "Moving" would be better. Moving does not scan anything, yet the "Scanning" shown at the start stayed until the first item finished moving, and when moving one large folder to another drive it stayed until the end. Moving now shows "Moving 0 / x..." from the start, and switches to "Moving item 1 of x... — name" as soon as it starts on each item. Copying does count the size to copy first, to show the percentage and time left, so during that step it shows "Preparing to copy — counting the size to copy"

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
| `ZenithFiler_v2.7.0.zip` | **完全版** — .NET ランタイム同梱。初回導入や環境移行に |
| `ZenithFiler_v2.7.0_delta_from_2.6.0.zip` | **差分版** — 前バージョンから変更されたファイルのみ |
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
**[2.7.0] - 2026-12-06 : 統計を、記録をすべて見られるグラフのページに作り直して日報・週報・月報と工数表（CSV）と生成 AI の下書きを足し、タブ一覧のドラッグでの並べ替え・右クリックの自分の項目・裏のタブの新着の印・実績の推移のグラフを足し、起動をさらに速くし、共有・プログラムから開くが何も起きないのと移動中の表示を直した**

### Added

- **Control Deck の「統計」を、取っている記録をすべて見られるグラフのページに作り直し、機能を使った時間帯・どこから操作したか・触っていた時間などを新しく記録するようにしました (#570)** — 「稼働統計をもっと詳しく見たい。取っているものをぜんぶ見せるくらいに、グラフをふんだんに」という声から。これまでは機能ごとの回数と、よく開くフォルダ・最近のファイルの表だけで、記録はしているのに見られないもの（タブにいた時間・検索の履歴など）も多くありました。統計は「統計」のページ 1 枚にまとめ、上の帯の札で概要・機能・時間とフォルダ・ファイル・検索・AI・生データへ飛べます。期間（7 日〜すべて）はページのすべてのグラフに効きます。概要には今日の操作・期間の操作（前の期間との差）・続けて使った日数・触っていた時間などのカードと、日ごとの棒グラフ、曜日と時間帯の濃淡の表を置きました。棒グラフをドラッグするとその期間で、種類のドーナツや機能の順位を押すとその種類・機能で、ページ全体を絞り込めます（Esc で戻ります）。グラフは札の右上の「大きく見る」で大きく開けます。ドーナツは切れの外に名前・回数・割合を書いて引き出し線で結び、日ごとの棒にはすべての日付・週末の帯・使った日の平均の線・いちばん多い日と少ない日・7 日の移動平均の線を、曜日と時間帯の表には各ますの回数と曜日ごと・時間ごとの合計を、機能の順位には種類の色と割合を足して出します。期間の操作と触っていた時間は、前の期間を重ねた線で開きます（← → でとなりのグラフ、Esc で閉じます）。機能の順位には、前は出していなかった 51 種類も含めて記録しているすべての機能を出し、どこから操作したか（キー・パレット・メニューバー・右クリック・ツールバー・ボタンなど）の割合と、マウスでよく使うのにキーを使っていない操作を出します。生データでは手元の記録の表をすべてそのまま見られ、CSV に書き出せます。新しい記録は、この版から日ごとに積み上がります（「記録を始めた日」を出します）。フォルダにいた時間は、アプリを前に出して触っていた時間を、そのとき開いていたフォルダに付けて数えます（つけっぱなしの時間や、タブの中で移った先の取り違えは入りません）。この先の日報・月報のために、その日に開いたファイルと検索した語も日ごとに残し、記録を止めた・始めた時刻も残します。最近使ったファイル・検索の履歴を消すと、こちらも一緒に消えます。記録はこの PC の中だけで、外へは送りません。「稼働の記録を取る」で止められます。開くときは前回の値をすぐ出し、裏で数え直して滑らかに寄せます。ページを離れて 5 分以内に戻ったときは、出していた値をすぐ出し、離れている間に操作・コピー・検索などをしていればそれも裏で数え直します。統計は補助機能なので、本体の操作を遅くしないようにしました。記録 1 回の手間は手元で数えるだけにし、書くのは記録がたまったときだけ（触っていない間はディスクに書きません）、記録を始めるのは起動して窓が出た 10 秒後、ページを開いたときに読むのは選んだ期間の分だけで、集計は裏で行います
- **統計のページに「時間とフォルダ」「ファイル」「検索」の節を足し、コピー・移動の量と速さ・フォルダを開く速さ・検索の速さと結果を新しく記録するようにしました (#570)** — 統計のページの続きです。時間とフォルダには、いた時間の長いフォルダの上位 20 と、ローカル・ネットワーク・クラウド・リムーバブルごとにいた時間を出します。ファイルには、日ごとにコピーした量、経路（ローカル→ネットワークなど）ごとのコピーの速さ、コピー・移動の結果（完了・取り消し・失敗）と同じ名前があったときにどうしたか、場所ごとのフォルダを開く速さとその分布、開くのが遅いフォルダの上位 20、よく開いたファイルとその種類、フォルダごとの表示の形、大きさを測ったことのある大きいフォルダを出します。検索には、日ごとの回数、種類（通常・インデックス・中身・Windows Search）ごとの回数と速さ、結果が 0 件だった割合と取り消した回数、よく検索した言葉を出します。どのグラフも「大きく見る」で開け、期間と棒グラフのドラッグでの絞り込みが効きます。コピー・移動は 1 回ごとに場所の種類・件数・量・時間・結果を残し、コピー元と先のパスは残しません。フォルダを開く速さは場所の種類ごとにまとめて数え、1 秒以上かかったときだけそのフォルダのパスを残します（読み直しと起動時のタブの復元は数えません）。検索は 1 回ごとに種類・場所の種類・時間・件数を残し、検索した語は残しません。どれもこの PC の中だけで、2 年より古いものはまとめるか消します。記録 1 回の手間は手元で数えるだけで、場所の種類を調べるのは書き込むときに裏で行います。コピーした量と速さには、同じ名前で飛ばした分と、運ぶ前の確認の画面・一時停止の時間を入れません
- **統計のページに「日報」の節を足し、その日に触れた仕事・時間の流れ・開いたファイル・検索した語から日報を作って、コピーや書き出しができるようにしました (#571)** — 「統計の派生として、日報と月報を自動で作れないか。作って意味がないものではなく、生産性が上がるものに」という声から。統計のページの 2 番目の節に「日報」を置き、前の日・次の日・今日で日を選べます。このアプリで触っていたフォルダを仕事ごとにまとめ、仕事の割合（横棒）、15 分ごとにいちばん長くいた仕事をつないだ時間の流れ、仕事ごとの開いたファイル、検索した語を出します。仕事は、登録した仕事（名前と含めるフォルダ）、お気に入りのフォルダ、それ以外はドライブ・共有・ユーザーのフォルダから 2 階層の順に決まり、割り当てドライブと `\\server\share` の書き方は同じ仕事になります。ユーザーのフォルダは「ドキュメント\…」の形で出し、ユーザー名の入ったパスは出しません。時間はこのアプリで触っていた時間で、PC の前にいた時間ではないため、本文には割合だけを出し、実際の長さは横棒に指を置いたときだけ出します。ひとこと欄と勤務時間の欄はその日の分として残ります。「コピー」（文章）・「Markdown でコピー」・「書き出す…」（`.md`／`.txt`）で、上司への報告や記録にそのまま使えます。設定でファイル名と検索した語を入れないようにでき、そのときは仕事ごとのファイルの件数だけになります。「主な操作」は画面にだけ出し、コピーには入れません。記録を止めていた日は、その旨を 1 行出します。無料版は登録した仕事の上から 3 つを使い、4 つ目からは Pro で使われます。コマンドパレットの「今日の日報を開く」からも開けます。記録はこの PC の中だけで、外へは送りません。読むのはその日の分だけで、まとめは裏で行います。割り当てドライブ（ホームドライブなど）はそのドライブから 2 階層でまとめ、共有の下のユーザー名のフォルダは名前に出しません。勤務時間は全角の数字でも書けます。開き直すと今日の日報は数え直し、日付が替わっていれば今日の日報に移ります
- **統計のページの「日報」を週報・月報に切り替えられるようにし、仕事ごとの工数の目安を出して工数表（CSV）に書き出せるようにしました (#571)** — 日報の節の上で「日報・週報・月報」を選ぶと、週（月曜始まり）や月の単位でまとめて見られます。稼働した日と触れた仕事の数（前の期間の数を添えます）、仕事ごとの割合と前の期間との差、工数の目安、日ごとの触っていた時間、曜日と時間帯、仕事ごとのよく開いたファイル、その期間に書いたひとことの一覧を出します。工数の目安は、日ごとに「その日の勤務時間（書いていなければ既定の勤務時間）× その日の仕事の割合」を 0.25 時間刻みで配って足したもので、日の合計は勤務時間に合います。「工数表（CSV）…」で、行が日・列が仕事の表を Excel で開ける形（BOM 付き UTF-8）で書き出せます。コピー（文章・Markdown）と `.md`／`.txt` の書き出しもできます。週報・月報を見る・コピーするのは回数に数えません。ファイルへの書き出しと工数表は無料版で 1 日 3 回までで、同じ日に同じ期間を出し直しても 1 回と数えます。コマンドパレットの「今月の月報を開く」からも開けます。記録はこの PC の中だけで、外へは送りません。勤務時間に 0 と書いた日（休み）は工数を配りません。工数表の仕事の名前が「=」「+」「-」「@」で始まるときは、Excel が式として読まないように頭に「'」を付けます
- **統計のページの日報・週報・月報を、生成 AI に文章にしてもらえるようにしました (#571)** — 日報の節の下の「AI で日報を書く」（週報・月報では「AI で週報を書く」「AI で月報を書く」）を押すと、その日・期間の材料から、そのまま貼れる下書きを書きます。日報は仕事ごとの「今日やったこと」・気づき（集中できた時間・細切れの時間）・明日へのひとこと、週報・月報はまとめ・仕事ごとの傾向・前の期間との違い・働き方・改善の提案 3 つです。ファイル名から推し量ったことは推し量りと分かる書き方にします。送る範囲は 3 段から選べます。はじめは「名前を置き換える」で、仕事の名前を `[W1]` などに置き換えて送り、返ってきた文で名前に戻します。ファイル名・場所・検索した語は送らず、ファイルは数と種類だけを送ります。「名前まで」は名前・ファイル名・検索した語も、「すべて」は仕事のフォルダの場所も送ります。初めて送るときと送る範囲を広げたときは、送る中身の全文を見せてから送ります。ほかのときもボタンの上に送るもの・送らないものを出し、「送る中身を見る」でいつでも全文を見られます。送るのはボタンを押したときだけで、送り先は「生成 AI」のページで選んだ使い先です。できた文は PC の中に残り、もう一度開けば送り直さずに出ます（「AI で作り直す」で書き直せます）。無料版は 1 日 2 回までで、書けなかったときは数えません
- **タブバーの右端のタブ一覧で、行をドラッグしてタブを並べ替えられるようにし、`Ctrl+Shift+PageUp`／`PageDown` でタブを左右へ動かせるようにしました (#569)** 〔先行版 2.6.0.4〕 — 「タブを柔軟に動かしたい。タブ一覧でドラッグしてもうまくいかない」というご指摘から。タブ一覧の行を上下にドラッグすると行と行の間に線が出て、落とした位置へ並べ替わります。ドラッグしたあとも一覧は開いたままなので、続けて並べ替えられます。上下の端に寄せると一覧が流れます。一覧の行は、反対のペインのタブバーやタブ一覧、ナビペインの「タブ一覧」へも落とせます。キーは、開いているタブを左右へ 1 つ動かします（端では動きません）。タブの右クリックの「左へ動かす」「右へ動かす」とコマンドパレットからも使えます
- **右クリックの独自メニューに、決めたプログラムを起動する自分の項目を足せるようにしました (#568)** 〔先行版 2.6.0.4〕 — 利用者の方から「WinMerge の『比較』や、目的ごとのエディタの『～で開く』を独自メニューに足したい。独自メニューなら表示が速く手順も少ない。英字 1 文字のキーも割り当てたい」とご要望をいただきました。基本設定の「右クリックメニューの自分の項目」の「編集…」で、名前・プログラム・引数・出す条件（ファイルかフォルダか・拡張子・選んでいる数）・英字 1 文字のキーを決めた項目を作れます。引数では `{path}`（選んだものの 1 つ目）・`{paths}`（すべて）・`{dir}`（今のフォルダ）・`{other}`（反対のペインのフォルダ）・`{otherSelected}`（反対のペインで選んでいるもの）が使え、パスは引用符で囲んで渡します。WinMerge なら、2 つ選んで比べるほか、A と B のペインで選んだものを 1 手で比べられます（「左に追加」→「比較」の代わり）。項目は「開く」のまとまりのすぐ下に並び、キーは名前の後ろに「(W)」の形で出て、メニューを開いてからその文字で実行できます。「自分の項目 ▸」のサブメニューにまとめることもできます。Windows に問い合わせないので、メニューは速く開いたままです。無料版でメニューに出るのは上から 3 個までで、Pro では上限がありません
- **裏のタブのフォルダに新しいファイルが届いたら、そのタブの見出しに ✨ を出すようにしました (#566)** 〔先行版 2.6.0.4〕 — 利用者の方から「急ぎ対応したいファイルが置かれるフォルダをタブで開いておき、新着が分かると便利」とご要望をいただきました。ファイル名の ✨ はそのフォルダを開いていないと見えないので、開いていないタブのフォルダに新しいファイルやフォルダが届く（できる・名前が変わってその名前で着く）と、タブの見出しとナビペインの「タブ一覧」に小さな ✨ が出ます。タブを開くか、そのタブで別のフォルダへ移ると消えます。見ていないうちに消えたファイルや、Office の作業用（`~$` で始まる）・`.tmp` は数えません。中身の書き換えだけでは出ません。印にマウスを乗せると、件数と最新のファイル名と時刻が出ます。アプリを最小化している間に届いた分も、戻ると印が付いています。印は動かしません。Control Deck → タブ の「裏のタブに新着の印を出す」で切れます（既定はオン）
- **チャレンジのページに、実績の取得数の推移のグラフを置きました (#562)** 〔先行版 2.6.0.3〕 — 上の段に「実績の推移」のカードを足し、横軸が日付・縦軸が達成した実績の数（上限は総数）の線で、いつどれだけ実績を取ってきたかを眺められます。点にマウスを乗せると、その日に達成した実績の名前が出ます。達成日を記録する前に達成した分は「記録前」として線の始まりにまとめます。あわせて上の段の右端を、下の実績のカードの 10 列の右端にそろえました（窓が狭いときはカードを出さず、今までの並びのままです）
- **XP ランキングの画面に、参考として作者のレベルと二つ名を出すようにしました (#561)** 〔先行版 2.6.0.3〕 — 分布の下に「参考：作者は Lv.…」と小さく 1 行で出ます。作者の端末は今までどおり順位・人数・分布には含めず、利用者の順位は変わりません
- **アイコン表示の間隔を「詰める」にできるようにしました (#560)** 〔先行版 2.6.0.3〕 — エクスプローラーからの乗り換えを考えている方から「いつも特大アイコンで使っているが、同じ大きさにするとフォルダが少ししか見えない」という要望をいただきました。比べると、特大（256）で同じ大きさの一覧の枠に全部見えている項目は、エクスプローラーが 4 列 × 3 行の 12 個、Zenith Filer が 3 列 × 2 行の 6 個でした。名前を 4 行まで出す帯と、種類・大きさの行の分を取っていたためです。Control Deck →「見た目」→「表示」の「アイコン表示の間隔」で「詰める」を選ぶと、名前は 2 行まで（長い名前は「…」で省略）、種類と大きさの行は出さず、フォルダや文書の絵は枠いっぱいに描き、項目の間隔をエクスプローラーに近づけます。特大で同じ枠に 4 列 × 3 行の 12 個が並びます。名前の全文と詳しい情報は、項目にマウスを乗せると出るヒントで見られます。右クリックの「表示」、メニューバーの「表示 ▸ 表示の形」、コマンドパレット（「アイコン表示の間隔」）からも選べ、すべてのペインとタブにその場で効きます。既定は今までどおりの「標準」で、選ばなければ見た目は変わりません

### Changed

- **自動的に隠したナビペインが、狙っていないときに出てこないようにし、出るまでの待ちを選べるようにしました (#567)** 〔先行版 2.6.0.4〕 — 利用者の方から「左ナビペインを隠して使っているが、上のメニューからパスの辺りを操作するときと、マウスでファイルを操作するときに出てきて邪魔」とご指摘をいただきました。これまでは窓の端からの距離だけで出していたので、メニューバーやアドレスバーの左端、範囲選択で端へ引いたときにも出ていました。メニューバーからアドレスバーまでの上の帯（と列の見出し）、タイトルバー・タブの帯・ステータスバーの上では出さず、マウスのボタンを押している間も出さないようにしました（ファイル一覧の高さで端に寄せれば、今までと同じ速さで出ます）。出かかっているときは端に細い線が出て、出るまでのあいだに満ちます（端に近いほど濃い）。線が満ちる前に離れれば出ません。基本設定の「隠したナビペインが出るまでの待ち」で、標準（今まで）・長め・端に触れたときだけ、から選べます
- **Control Deck の「ライセンス」の機能の一覧を今の機能にそろえ、左右のカードの中を用途ごとに分けました (#565)** 〔先行版 2.6.0.3〕 — これまでは 1 日の回数に上限がある機能だけを「基本機能」「AI 機能」の 2 枚に並べていて、Pro でないと使えない機能（ツールバーとリングランチャーの編集・場所ごとの文字の大きさ・Stickman の Pro 行動・画面キャプチャ）は載っていませんでした。左右 2 枚の形はそのままに、基本機能はファイル操作・書き出し・作業の整理・見た目とカスタマイズ・**Pro 専用**、AI 機能は整理と提案・調べる・まとめる・作る・話す・マクロに分けました。Pro 専用は無料版で錠前、Pro で緑の印が付きます。機能のタイルはアイコンの下地と「残り/上限」（Pro は ∞）を右に出す形に整え、マクロの AI も AI 機能へ移しました。ワーキングセットには、無料版で保持できる数（5 個）を添えました
- **Control Deck の左の並びで、テーマストアを「テーマ」のすぐ下に、Stickmanストアを「Stickman」のすぐ下に移しました (#564)** 〔先行版 2.6.0.3〕 — これまでストアは 2 つとも「コレクション」の見出しにまとまっていて、テーマや Stickman のページから離れていました。元のページとストアを続けて見つけられるよう、セットで並べました。「コレクション」はチャレンジ・報酬コレクション・統計の 3 つになります。メニューバーの「設定」の並びも同じです
- **説明文・注記・本文の小さな文字を、標準で読みやすい大きさにしました (#563)** 〔先行版 2.6.0.3〕 — 設定画面やダイアログの説明文（11px）と注記（9〜10.5px）は、Windows のいちばん小さい文字（12px）より小さく、読みにくいという声がありました。本文と説明文は 12px、注記は 11px を下限にしました。アプリ全体に効き、画面の枠の文字（ステータスバー・タイトルバーなど）と一覧の項目の行は変わりません。文字の大きさの倍率を決めている人は、この標準の上に倍率が掛かります。おすすめの設定は、選んでいる人の見た目が今とほぼ同じになるよう倍率を下げました
- **起動が遅いときの手がかりとして、ウィンドウを作ってから表示の準備が済むまでの内訳をログに残すようにしました (#557)** 〔先行版 2.6.0.1〕 — PC を再起動したあとの最初の起動で、ウィンドウを作り終えてから表示の準備が済むまでに 4 秒以上かかる例がありました。手元の PC では同じ遅れが起きないため、どの段階（ウィンドウの作成・背景の効果・最初の配置の計算・最初の描画）で待っているかを、起動 1 回につき 1 行、`[STARTUP-TIMING] since-process-start: window` の行に、アプリのプロセスが立ち上がってからの時刻で残します。起動の動きと速さは変わりません。見方は「ログ仕様」の「起動にかかった時間」にあります
- **ウィンドウを出す前の準備をさらに減らし、ウィンドウが出るまでを短くし、出た直後の動きを軽くしました (#557)** 〔先行版 2.6.0.2〕 — 使うときまで要らない準備を、ウィンドウを出す前から外しました: 言語の一覧（10 言語・約 7MB のファイルを丸ごと読み、名前だけを使っていた）は、設定の「言語」のページを開いたときに、各ファイルの先頭だけを読んで作ります。アイコンの形のデータ（約 6.8MB）は、起動の初めに裏で用意します。ナビペインのお気に入り・ツリー・履歴・インデックス検索・プロパティは、表示しているものだけをウィンドウの前に作り、残りはウィンドウが出たあとの手すきのときに作ります（その前に開いても、その場で作って表示します）。また、生成 AI をオフにしているときは、ナビペインの「AI フォルダ整理」「AI タブ管理」も、ウィンドウが出たあとに裏で準備しないようにしました（PC を再起動したあとの最初の起動で、ウィンドウが出た直後に画面が約 3 秒止まる例がありました）。開けば今までどおり表示され、生成 AI をオンにするとその場で準備します。手元の計測（同じ時間帯に前後を交互に 5 回ずつ・新しいファイルの起動）で、ウィンドウが出るまでが、言語の一覧で約 0.23 秒、アイコンのデータで約 0.1 秒、ナビペインのビューで約 0.1 秒短くなりました。動きと見た目は変わりません
- **前の起動で使った部品を、起動の初めに裏で先に読んでおき、ウィンドウが出るまでを短くしました (#557)** 〔先行版 2.6.0.3〕 — ウィンドウが出たあと、そこまでに読み込んだ部品（DLL）の一覧を、データのフォルダの `startup.modules` に覚えておきます（中身が変わったときだけ書き直します）。次の起動では、起動の初めから裏の 2 本の処理でその部品を先に読んでおき、ウイルス対策ソフトの検査やディスクの読み込みを待つ時間を、画面を作る処理と重ねます。更新したあとや PC を起動し直したあとの最初の起動ほど効きます。部品は読むだけで動かさず、一覧が無いとき（初めての起動など）や形が合わないときは何もしません。手元の計測（同じ時間帯に前後を交互に 5 回ずつ）で、新しいファイルの起動ではウィンドウが出るまでが約 0.5 秒（約 2.3 秒 → 約 1.8 秒）短くなりました。続けて起動したとき（ファイルが温まっているとき）と、CPU を 1 つだけにした起動では変わりません（遅くもなりません）。結果はログの `[STARTUP-PREFETCH]` の行に出ます（「ログ仕様」の「起動にかかった時間」）。動きと見た目は変わりません
- **検索の条件のポップアップ（範囲・サイズ・更新日・プリセット）の中身を、初めて開くときに作るようにし、起動のときの画面の準備を軽くしました (#557)** 〔先行版 2.6.0.3〕 — ペイン（タブ）ごとの画面を作るとき、開くまで使わない 4 つのポップアップの中身も毎回作っていました（その画面の部品のおよそ 4 分の 1）。今は初めて開いたときに作り、2 回目からはそのまま使います（打った値も今までどおり残ります）。タブを初めて表示するときも、この準備を省きます。手元の計測（同じ時間帯に前後を交互に 5 回ずつ）で、起動のときの左右のペインの画面の準備が、新しいファイルの起動で約 0.04 秒、続けて起動したときで約 0.07 秒短くなりました（ウィンドウが出るまでの差はぶれの内）。初めて開くときに増える時間は 1 つあたり数ミリ秒です。動きは変わりません。見た目は 1 か所だけ変わります: テーマを切り替えてから初めて開いたポップアップの区切り線が、切り替えたあとのテーマの色になります（以前は起動したときのテーマの色が残っていました）

### Fixed

- **AI 稼働統計分析に、タブを見ていた時間が空のまま渡っていたのを直しました (#571)** — タブを見ていた区間を締めるとき、始めの時刻を記録と照らし合わせる値が食い違っていて、終わりの時刻と長さが 1 件も記録されていませんでした。そのため AI 稼働統計分析は、よく見ているフォルダの滞在時間を使えていませんでした。始めの時刻を同じ値で記録・照合するようにしました。「稼働の記録を取る」を止めているときは、この区間も記録しません
- **同じペインの中でタブをドラッグしても × になり、並べ替えられないことがあったのを直しました (#569)** 〔先行版 2.6.0.4〕 — タブの帯の範囲を「ペインの上端から一定の高さ」と決めていたため、メニューバーを常に出しているとき（帯がその下にずれる）・タブを多段にしたとき・文字を大きくしたときに、帯の上でも「帯の外」と判定されていました。帯の範囲を実際の帯から測るようにしました。多段のときは、落とした段の中に入るようにしました（前は 2 段目に落としても 1 段目に入っていました）。挿入の線もその段の高さだけに引きます
- **右クリックの「共有」を選んでも、何も起きなかったのを直しました (#558)** 〔先行版 2.6.0.1〕 — Windows の共有の画面を、どの窓の上に出すかを渡せない呼び方で出そうとしていたため、何も起きていませんでした。アプリの窓の上に Windows の共有の画面（近くの PC・連絡先・アプリへ送る）が出て、選んだファイルを渡すようにしました
- **右クリックの「プログラムから開く」を選んでも、何も起きなかったのを直しました (#558)** 〔先行版 2.6.0.1 → 2.6.0.2〕 — Windows の「アプリを選ぶ」画面を出す呼び方が、画面が出る前に片付けられていて、エラーも出ずに何も起きていませんでした。エクスプローラーと同じく、アプリを選ぶ画面が出るようにしました。開けなかったときは知らせます。先行版 2.6.0.1 では、`.txt` など開くアプリが決まっているファイルで「開けませんでした」になっていました。直しました
- **「テキストエディタで開く」で、エディタを設定していないと何も開かないことがあったのを直しました (#558)** 〔先行版 2.6.0.1〕 — 設定が空のときは、Windows で `.txt` を開くアプリで開きます。そのアプリの場所が分からないときは「編集」の操作で開こうとしていましたが、`.txt` の既定がストアのアプリ（新しいメモ帳など）だとその操作が無く、開けませんでした。今は、分からなければメモ帳で開きます
- **タブを複数段で表示しているとき、タブを閉じて段が減っても、タブの帯の高さが前の段数のまま残っていたのを直しました (#559)** 〔先行版 2.6.0.2〕 — 左右のペインでタブの帯の高さを揃える設定（既定でオン）のとき、揃えた高さが帯を押さえていて、段が減ったことに気づけていませんでした。`Alt` を押すと戻っていました。今はタブを閉じるとすぐ、段の数に合った高さになります
- **ナビペインのビューの Pro のバッジ（錠前）が、無料でも回数の制限なく使えるインデックス検索・ターミナル・お気に入りに出ていて、実行の回数に制限のあるマクロには出ていなかったのを直しました (#573)** — 「AI / Pro バッジを表示する」をオンにしたときに、ナビペインのアイコンバー・見出し・ビューの一覧に出す錠前の話です。インデックス検索とターミナルは以前の版から無料でも回数の制限なしに使えるようにしていましたが、錠前を出すビューの一覧が古いままでした。お気に入りは、ビュー自体は無料です（AI で整理するところだけ回数があり、そちらは AI のバッジが出ます）。錠前は、無料版でそのビューの主な操作（ワーキングセット・マクロの実行・AI マニュアル・AI フォルダ整理・AI タブ管理）に回数の制限があるときだけ出し、無料の回数の決まりから決めるので、今後もずれません
- **ファイルを移動している間、画面の下に「スキャン中（x 件）」と出ていて何をしているのか分からなかったのを直し、「移動中」と今移しているものを出すようにしました (#572)** — 「ファイル移動中に表示ダイアログを消していると、画面下部に『スキャン中（x 件）』と出るが、何をスキャンしているのか分からないので移動中などの表示が良いのでは」という声から。移動では何もスキャンしていないのに、始めに出した「スキャン中」が 1 件目の移動が終わるまで残っていて、別のドライブへ大きなフォルダを 1 つ移すときは最後までそのままでした。移動は始めから「移動中（0 / x 件）」と出し、1 件ずつ取りかかった時点で「1 / x 件目を移動中 — 名前」に替えます。コピーでは、始めに運ぶ量（合計の大きさ）を数えて割合と残り時間を出しているので、その間は「コピーの準備中 — 運ぶ量を数えています」と出します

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

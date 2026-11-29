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
| `ZenithFiler_v2.6.0.zip` | **Full** — includes the .NET runtime. Best for first-time installs or moving to a new machine |
| `ZenithFiler_v2.6.0_delta_from_2.5.0.zip` | **Delta** — only the files that changed since the previous version |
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
**[2.6.0] - 2026-11-29 : Faster startup (especially the first start after an update or a PC restart) with a small "starting" window when it takes a while; a choice of where the search bar goes; AI model lists built from what each provider offers today; and the menu bar and search bar now stay on one row in a narrow pane**

### Added

- **With a menu open on the menu bar, pointing at another heading now switches to its menu (#550)** [Preview 2.5.0.1] — Until now you had to click a heading to switch, unlike standard Windows menus (the open menu holds the mouse, so the headings never learned the pointer was over them). Since tastes differ, you can turn it off with "While a menu is open, switch menus just by pointing at another heading" under Menu bar on the Display page of the Control Deck; when off, menus switch only on click (on by default)
- **You can now choose where the search bar goes, keep it hidden until Ctrl+F, and set its length (#552)** [Preview 2.5.0.1] — A user abroad asked for a way to keep the top area small when using larger text: put the search bar in the toolbar, or hide it and call it with Ctrl+F. "Search bar position" under Control Deck → Features → Search offers Toolbar row (default), Second row (side-by-side panes only), Second row (always), and two Hidden choices: Ctrl+F shows it on the toolbar row, or on a second row. When hidden, Ctrl+F and the other search keys, or a 🔍 button on the toolbar, show it and move the cursor into it: either at the right end of the toolbar row (the row keeps its height, so the list doesn't move) or on a second row of its own (the list moves down a row, but the box and filters get the full width). It hides again when you leave it empty or press Esc while it's empty, and stays while search results are showing. "Search bar length" sets its length on the toolbar row to Auto or a fixed 200–800. If you had "Move search bar to second row in dual-pane mode" on, you get "Second row (side-by-side panes only)"

- **Generative AI: the model list now comes from what each provider offers today (#555)** [Preview 2.5.0.3] — The list used to be built into the app, so when a provider replaced its models it stayed out of date until the next release (that is also why nobody noticed that Claude's default model had been retired). The button to the right of the model box in Control Deck → AI fetches the current list from Claude, OpenAI, Gemini or Ollama (Claude now has the button too). The list has two parts, "Recommended" and "All (newest first)": for Claude and Gemini the recommendations are the newest model of each tier (Opus, Sonnet, Haiku / Pro, Flash, Flash-Lite), and for OpenAI and Ollama they are the models the app suggests that are available right now. Each row shows the display name (for example Claude Opus 5.5), and the default model is marked "default". Models that can't write text (embeddings, speech, images, moderation and so on) are left out, and dated snapshots are folded into their plain name. The fetched list is kept in `data\ai_models.json` (no keys are written) and shows up again next time, and the line under the box tells you when it was fetched (or that it is the app's built-in suggestions if you haven't fetched it yet). Also, fetching the list again no longer silently switches you to the first model when the one you chose isn't in the list; your choice is kept

- **Generative AI: the model list now refreshes itself when you open the page, and you are told when the model you use is gone (#555)** [Preview 2.5.0.4] — When you open Control Deck → AI and the list was fetched more than 7 days ago, it is fetched again in the background (Claude, OpenAI and Gemini when a key is set, and Ollama; never during startup). If the model you use isn't in the new list, a line under the model box says "X isn't in the current list (it may have been retired). Suggested: Y", and "Use this" switches to it. The suggestion is the known successor of a retired model, otherwise the newest model of the same tier (Opus, Sonnet, Haiku / Pro, Flash, Flash-Lite), otherwise the default model. Prices can differ a lot, so the app never switches on its own. When an AI feature fails because the model can't be found, a notice names the model and offers a "Choose a model" button that opens the AI page (once per model)
- **When the app is slow to start, a small window now shows that it is starting (#557)** — The first start after an update or a PC restart can take more than ten seconds on a slow PC before the window appears, and nothing was shown in the meantime, so it was hard to tell whether the app had started at all. Only when the window has not appeared 3 seconds after launch, a small window with the app's icon and name and a thin line running from left to right now appears in the middle of where the window was last time (on the monitor with the mouse pointer on the very first launch). It closes once the window has appeared and been drawn, and does not appear on normal starts (when the window appears within 3 seconds). It does not jump in front of other apps or show on the taskbar, so you can keep working in other apps while you wait. Its colors follow Windows' app mode (light or dark), and the line stays still if Windows' "Animation effects" is turned off. It also appears in the Store version and the version installed with winget

### Changed

- **The menu bar now stays on one row in a narrow pane instead of wrapping onto two (#550)** — When a pane was too narrow, the menu bar headings wrapped onto a second row, making the strip above the tabs one row taller. Like the pane toolbar, headings that don't fit are now hidden from the right and a » button appears at the right end. Click » to list the hidden headings; each opens its menu with ▸. With the keyboard (← → to move between headings, or the underlined letter to open one), hidden headings open from under ». The menu bar shown temporarily with Alt or F10 works the same way

- **Faster startup, especially the first start after an update or a PC restart (#557)** — Most of the delay on the first start was Windows Defender scanning the app's parts (DLLs) as new files. The app now loads fewer parts and does less work before its window appears: the CPU-idle check no longer uses Windows performance counters (which took 1.3 seconds and loaded 20–30 parts) but a light call instead, the database for search history and the like is prepared in the background at the very start rather than while the window is being built, and the terminal's parts are created the first time you open a terminal tab. In our measurements (5 alternating runs each), the first start after an update went from 2.9 to 2.7 seconds and a normal start from 1.9 to 1.7 seconds. On top of that, the Japanese language file (about 750 KB) is now read once instead of twice, the file for other languages is read in the background from the very start, the settings file reuses its reading setup instead of rebuilding it every time, and the tray icon and update check are prepared after the window appears. This made the first start after an update about 0.2 seconds shorter again (3.0 to 2.8 seconds in the same measurement). Also, while generative AI is turned off, the AI Manual in the nav pane is no longer prepared in the background after startup (on a slow PC this kept the window busy for about a second right after it appeared). The AI Manual still appears as before when you open it, and it is prepared right away when you turn generative AI on. Nothing works or looks different

- **Generative AI: the maximum answer length now also follows each model's limit from the provider's list (#555)** — Until now only models in the app's built-in table had their limit matched, and new models not in the table were asked without checking. Claude and Gemini return each model's output limit with the list, so requests now use the smaller of that and the table. Claude answers are received in one piece, so even new Claude models are capped at 16K tokens (to avoid timeouts)

- **The menu bar settings moved from the Shortcuts page to the Display page (#550)** [Preview 2.5.0.1] — "Show the menu bar with Alt or F10", "Always show the menu bar" and "Describe menu items on hover" sat on the key-binding page, where they were hard to find. They are about how the menu bar looks and appears, so Control Deck → Appearance → Display now has a Menu bar group with these and the new setting above. Your values carry over
- **The search bar now stays on the toolbar row in narrow panes (#552)** [Preview 2.5.0.1] — Until now, a pane narrower than 1000 always pushed the search bar down to a second row, whatever the setting said, so many people with two panes side by side on a Full HD screen had an extra row at the top. The reason was the search history list: it opened at the width of the search box, so in a short box the × on each entry was cut off. The history list now opens at least one entry wide and extends left from the right end of the box, so the search bar stays on one row unless the pane is too narrow even for the compact bar (under 480), and the list gets one row more. Buttons that don't fit still go under "≫"

### Fixed

- **Moving the caret with ← → while renaming in Details view no longer makes the text jump up and down (#551)** [Preview 2.5.0.1] — Rows in Details view have a fixed height, and the rename box ended up shorter than one line of text, so on every key press the box scrolled about 3 px up or down to keep the caret in view. Names are a single line, so the box no longer scrolls vertically, and in Details view it now uses the cell's top and bottom padding too (so the text isn't cut off)

- **Installing with winget: `winget upgrade` no longer wipes your settings and indexes, and winget now sees the version the app updated itself to (#553)** [Preview 2.5.0.2] — winget extracts Zenith Filer under `%LocalAppData%\Microsoft\WinGet\Packages\`, and on every `winget upgrade` or `winget uninstall` it deletes that whole folder and installs again. Settings, logs, backups and indexes used to live in that folder's `data`, so `winget upgrade` reset everything. On top of that, when the app updated itself, winget's record still showed the version you first installed, so `winget upgrade` kept offering the same version and invited that reinstall. When installed with winget, Zenith Filer now keeps its settings and data in `%LocalAppData%\ZenithFiler\data`. The first time this version starts, it moves them there from the old `data` once, automatically (a move on the same drive, so it takes no time; anything that can't be moved is copied; the program, languages and manual stay where they are). After the app updates itself, it also sets winget's record to the current version once startup has settled, so `winget list` shows the right version and `winget upgrade` no longer lists it. Automatic updates keep working. Nothing changes if you extracted the ZIP yourself or use the Microsoft Store version

- **Generative AI: choosing Claude no longer fails to answer or to validate the API key, and every provider's model list and default now match what the providers offer today (#555)** [Preview 2.5.0.3] — The model Claude used by default (Claude Sonnet 4, `claude-sonnet-4-20250514`) was retired by Anthropic on June 15, 2026. The default is now Claude Opus 5.5, and you can choose Opus 5.5, Sonnet 5.5 or Haiku 5.5 (ordered by capability and price; Haiku 5.5 costs 1/40 of Opus 5.5 and is plenty for light tasks such as suggesting file names). To match the current models, the temperature is no longer sent, and answers are read correctly even when the model puts its thinking first, with a minimum output limit so the thinking cannot use it all up (you are only charged for what is used). Validating the API key now just looks up the model, which costs nothing. Old model names you saved are switched automatically to the current model of the same tier. The other providers were checked the same way, and models that are retired or about to be retired are gone from the lists: OpenAI and Azure OpenAI now default to gpt-6-luna instead of gpt-4o (retired on January 14, 2027) and list gpt-6-luna, gpt-6.1-terra, gpt-6.1-sol, gpt-5.4 and gpt-5.4-mini. Gemini now defaults to gemini-3.6-flash and drops 2.5 Flash and 2.5 Pro, which are retired on December 1, 2026 (saved names are switched to their current successor). Ollama's default and recommendations move from Gemma 2 to gemma3:4b, qwen3:4b, gemma3:1b and gemma4:e2b

- **Zenith Link: your Zenith Deck keyboard no longer switches to its Zenith Filer layer while Zenith Filer isn't in front (#556)** [Preview 2.5.0.3] — Whether the app was in front was remembered only from the "app activated / deactivated" notices, and it started out as "in front". When Zenith Filer started without coming to the front (auto start, minimized, behind another app), the "deactivated" notice never came, so it kept telling the keyboard it was in front. Now it checks, every time it sends, whether the window in front belongs to Zenith Filer. Settings, Control Deck and dialogs such as Rename keep it in front; the desktop, the Start menu and other apps do not

- **Generative AI: leaving the model box empty now uses the default model instead of failing (#555)** [Preview 2.5.0.4] — With an empty box, the request was sent for a model literally named "(default)" (and Claude Code got `--model (default)`). As the manual says, an empty box now uses the provider's default model (Claude Code's own default for Claude Code)

- **Clicking the empty space to the right of a checkbox's text no longer toggles it (#554)** — The clickable area of checkboxes stretched to the right edge of the row, so, for example, clicking an empty part of the row in Control Deck → AI could turn off "Enable AI features". Now only the box and its text (and the gap between them) toggle it. Nothing looks different, and it applies to almost every checkbox in the app

- **With a disconnected network drive or an unresponsive share (such as a NAS) in your tabs, favorites or index targets, the window no longer freezes or takes a long time to become usable after startup (#557)** — The index update that starts 3 seconds after startup checked whether each target folder exists as part of the window's own work, so one unresponsive share froze the window for about 20 seconds. That check is now waited for in the background. Favorites were all checked one after another before any icon was shown, so one unresponsive share held up the icons of every other favorite; such places are now checked separately and each icon appears as soon as its check finishes. Checking whether tab folders exist could also tie up the background threads on an unresponsive share and delay the rest of startup on PCs with few CPU cores; such places are now checked on threads of their own. Simulating a PC with few cores here, the time until the window was usable went from 4.3 to 0.7 seconds. Shares that are slow but do respond are still waited for until the check finishes (they are not treated as missing)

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
| `ZenithFiler_v2.6.0.zip` | **完全版** — .NET ランタイム同梱。初回導入や環境移行に |
| `ZenithFiler_v2.6.0_delta_from_2.5.0.zip` | **差分版** — 前バージョンから変更されたファイルのみ |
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
**[2.6.0] - 2026-11-29 : 起動を速くし（とくに更新や PC の再起動のあとの最初の起動）、遅いときは起動中と分かる小さな窓を出すようにし、検索バーの置き場を選べるようにし、生成 AI のモデルの一覧を各社が今出しているものから作るようにし、狭いペインでもメニューバーと検索バーを 1 行に収めました**

### Added

- **メニューバーでプルダウンを開いたまま、ほかの見出しにマウスを乗せるだけで切り替わるようにしました (#550)** 〔先行版 2.5.0.1〕 — これまでは見出しをクリックしないと切り替わらず、Windows の標準のメニューと手触りが違っていました（開いたプルダウンがマウスを握るので、見出しにマウスが乗ったことが伝わっていなかった）。好みが分かれる動きなので、Control Deck →「見た目」→「表示」の「メニューバー」にある「メニューを開いているときは、見出しに乗せるだけで切り替える」でオフにでき、オフにするとクリックしたときだけ切り替わります（既定はオン）
- **検索バーの置き場を選べるようにし、ふだんは出さずに Ctrl+F で呼ぶ形と、長さを決める設定を足しました (#552)** 〔先行版 2.5.0.1〕 — 海外の利用者の方から「文字を大きくすると上の段が場所を取り、一覧が狭くなる。検索バーをツールバーの中に置いたり、隠して Ctrl+F で呼んだりしたい」という要望をいただきました。Control Deck →「機能」→「検索」の「検索バーの置き場」で、ツールバーの段（既定）・2 段目（左右 2 画面のとき）・2 段目（いつも）・出さない（Ctrl+F でツールバーの段に出す）・出さない（Ctrl+F で 2 段目に出す）から選べます。「出さない」では、Ctrl+F などの検索のキーかツールバーに出る 🔍 で検索バーを出して入力欄へ移ります。出し場所は、ツールバーの段の右端（段の高さは変わらないので一覧は動きません）か、2 段目に 1 行ぶん（一覧が 1 行下がる代わりに、入力欄と条件を幅いっぱいに使えます）から選べます。空のまま離れるか空で Esc を押すと隠れ、検索の結果を出している間は出したままです。「検索バーの長さ」で、ツールバーの段にあるときの長さを自動か 200〜800 の決めた長さにできます。今の「2画面モード時に検索バーを2段目に移動」をオンにしていた人は「2 段目（左右 2 画面のとき）」に引き継ぎます

- **生成 AI のモデルの一覧を、各社が今出しているモデルから作るようにしました (#555)** 〔先行版 2.5.0.3〕 — これまでの一覧はアプリに決め打ちで入っていて、各社がモデルを入れ替えても次の版まで古いままでした（Claude の既定のモデルが提供終了になっていたのも、これで気づけませんでした）。Control Deck → 生成AI のモデルの欄の右のボタンで、Claude・OpenAI・Gemini・Ollama から今の一覧を取ります（Claude にもボタンが付きました）。一覧は「おすすめ」と「すべて（新しい順）」の 2 段で、おすすめは Claude と Gemini では格（Opus・Sonnet・Haiku／Pro・Flash・Flash-Lite）ごとのいちばん新しいモデル、OpenAI と Ollama ではアプリが勧めるモデルのうち今使えるものです。行には表示名（例: Claude Opus 5.5）と、既定のモデルには「既定」が付きます。文章を書くのに使えないモデル（埋め込み・読み上げ・画像・監視用など）は外し、日付つきの控えは名前だけのものにまとめます。取った一覧は `data\ai_models.json` に残り（鍵は書きません）、次に開いたときも出ます。欄の下には、一覧をいつ各社から取ったか（まだなら、アプリに入っている候補であること）が出ます。また、一覧を取り直したとき、選んでいたモデルが一覧に無いと黙って先頭のモデルに替えていたのをやめ、選んだまま残すようにしました

- **生成 AI のモデルの一覧を、ページを開いたときに自動で新しくし、使っているモデルが無くなったら知らせるようにしました (#555)** 〔先行版 2.5.0.4〕 — Control Deck → 生成AI を開いたとき、前に一覧を取ってから 7 日を過ぎていれば裏で取り直します（鍵のある Claude・OpenAI・Gemini と、Ollama。起動の途中では取りに行きません）。取り直した一覧に、使っているモデルが無ければ、モデルの欄の下に「〇〇 は今の一覧にありません（提供が終わった可能性があります）。おすすめ: △△」と出し、［これにする］で替えられます。おすすめは、提供が終わったモデルの後継が分かっていればそれ、無ければ同じ格（Opus・Sonnet・Haiku／Pro・Flash・Flash-Lite）のいちばん新しいモデル、それも無ければ既定のモデルです。値段が大きく違うこともあるので、勝手には替えません。AI の機能を使ったときに「モデルが見つからない」で失敗したときは、そのモデルの名前と［モデルを選び直す］のボタンの付いた知らせを出します（押すと生成AI のページが開きます。同じモデルについては 1 回だけ）
- **起動に時間がかかっているときは、起動中であることが分かる小さな窓を出すようにしました (#557)** — 更新したあとや PC を起動し直したあとの最初の起動は、遅い PC ではウィンドウが出るまで十数秒かかることがあり、その間は何も出ないので、起動したのかどうか分かりませんでした。起動を始めてから 3 秒たってもウィンドウが出ないときだけ、アプリのアイコンと名前、左から右へ流れる細い線の小さな窓を、前回ウィンドウがあった場所の真ん中に出します（初めての起動ではマウスのあるモニタ）。ウィンドウが出て描き終わると消えます。ふだんの起動（3 秒より早くウィンドウが出る）では出ません。ほかのアプリの前に割り込まず、タスクバーにも出ないので、待つ間にほかのアプリで作業できます。色は Windows のアプリのモード（明るい・暗い）に合わせ、Windows の「アニメーション効果」をオフにしていると線は止まります。ストア版・winget で入れた版でも出ます

### Changed

- **狭いペインでも、メニューバーを 2 行に折り返さず 1 行のまま出すようにしました (#550)** — ペインの幅が足りないとき、メニューバーの見出しが 2 行に折り返し、タブの帯の上が 1 行ぶん高くなっていました。ペインのツールバーと同じく、入りきらない見出しは右から隠し、右端に » を出すようにしました。» を押すと隠れた見出しが並び、▸ でそれぞれのメニューが開きます。キーで操作するとき（← → で見出しを移る・見出しの下線の文字で開く）は、隠れた見出しも » の下から開きます。Alt・F10 で一時的に出すメニューバーも同じです

- **起動を速くしました。特に、更新したあとや PC を起動し直したあとの最初の起動が短くなります (#557)** — 最初の起動の遅れの大半は、配布物の部品（DLL）が新しいファイルとして Windows Defender に検査される時間でした。そこで、窓を出す前に読む部品と仕事を減らしました: CPU の暇を見る仕組みを、Windows のパフォーマンスカウンター（読むだけで 1 回 1.3 秒かかり、20〜30 個の部品を読み込む）から、軽い呼び出しに替えました。検索履歴などのデータベースは、窓を作る処理の途中ではなく、起動の初めに裏で準備します。ターミナルの部品は、ターミナルのタブを初めて開いたときに作ります。手元の計測（同じ時間帯に交互に 5 回ずつ）で、更新のあとの最初の起動が 2.9 → 2.7 秒、ふだんの起動が 1.9 → 1.7 秒になりました。続けて、日本語の言語ファイル（約 750KB）を 2 回読んでいたのを 1 回にし、日本語以外の言語のファイルは起動の初めから裏で読むようにしました。設定ファイルの読み書きの準備は毎回作り直さずに使い回し、トレイのアイコンと更新の確認の準備は窓が見えてから始めます。この分で、更新のあとの最初の起動がさらに約 0.2 秒短くなりました（同じ計測で 3.0 → 2.8 秒）。また、生成 AI をオフにしているときは、ナビペインの AI マニュアルを起動のあとに裏で準備しないようにしました（遅い PC では、ウィンドウが出た直後に約 1 秒、画面の処理がこの準備に使われていました）。AI マニュアルを開けば今までどおり表示され、生成 AI をオンにするとその場で準備します。動きと見た目は変わりません

- **生成 AI に頼む答えの長さの上限を、各社の一覧が返すモデルごとの上限でも決めるようにしました (#555)** — これまでは、アプリに入っている表に載っているモデルだけ上限を合わせていて、表に無い新しいモデルは上限を確かめずに頼んでいました。Claude と Gemini は、一覧を取ると各モデルの出力の上限も返すので、表とその値の小さいほうで頼みます。Claude は、答えを一度にまとめて受け取る頼み方なので、新しいモデルでも 16K トークンで頭打ちにします（時間切れを避けるため）

- **メニューバーの設定を、ショートカットキーのページから「表示」のページへ移しました (#550)** 〔先行版 2.5.0.1〕 — 「Alt や F10 でメニューバーを出す」「メニューバーを常に出す」「メニューの項目に乗せると説明を出す」がキーの割り当てのページにあり、どこにあるか見つけにくいという声がありました。メニューバーは見た目と出し方の設定なので、Control Deck →「見た目」→「表示」に「メニューバー」のまとまりを作り、上の新しい設定と合わせて 4 つを並べました。設定の値はそのまま引き継がれます
- **狭いペインでも、検索バーをツールバーの段に置いたままにしました (#552)** 〔先行版 2.5.0.1〕 — これまでは、ペインの幅が 1000 未満だと設定に関わらず検索バーを 2 段目に下ろしていて、フル HD の画面を左右 2 画面にした多くの人で、上の段が 1 段多くなっていました。下ろしていたのは、検索の履歴の一覧を検索欄と同じ幅で開くので、欄が短いと履歴の × が見切れるためでした。履歴の一覧を、欄が短くても 1 行ぶんの幅で開き、欄の右端から左へ広げるようにしたので、詰めた検索バーも並ばないほど狭いとき（480 未満）を除いて 1 段のままになり、一覧に使える高さが 1 段ぶん増えます。入りきらないボタンは今までどおり「≫」にまとまります

### Fixed

- **詳細表示で名前を変えている最中に、キャレットを ← → で動かすと文字が上下にがたがた動いていたのを直しました (#551)** 〔先行版 2.5.0.1〕 — 詳細表示の行の高さは決まっていて、名前を変える欄が文字の 1 行より低くなっていました。そのため、キャレットを見せようとして欄の中が 1 回押すごとに縦に 3px ほど行き来していました。名前は 1 行なので欄の中を縦に動かさないようにし、詳細表示では名前を変える欄が名前の欄の上下の余白まで使うようにしました（文字の上下も切れません）

- **winget で入れたとき、`winget upgrade` で設定やインデックスが全部消えていたのと、アプリが自分で更新しても winget では古い版のままに見えていたのを直しました (#553)** 〔先行版 2.5.0.2〕 — winget は Zenith Filer を `%LocalAppData%\Microsoft\WinGet\Packages\` の下に展開し、`winget upgrade` と `winget uninstall` のたびにそのフォルダを丸ごと消して入れ直します。これまでは設定・ログ・バックアップ・インデックスをそのフォルダの `data` に置いていたので、`winget upgrade` で初期状態に戻っていました。しかも、アプリが自分で新しい版に更新しても winget の記録は入れたときの版のままだったため、`winget upgrade` に同じ版が出て、入れ直しを誘っていました。winget で入れた版は、設定やデータを `%LocalAppData%\ZenithFiler\data` に置くようにしました。この版を初めて起動したときに、今の `data` から一度だけ自動で移します（同じドライブの中の移動なので一瞬で済み、移せないものは写します。アプリ本体・言語・マニュアルはそのまま）。また、アプリが自分で更新したあとは、起動が落ち着いてから winget の記録の版を今の版に合わせるので、`winget list` に今の版が出て、`winget upgrade` に出なくなります。自動更新はこれまでどおり使えます。ZIP を展開して使っている場合と Microsoft Store 版は変わりません

- **生成 AI で Claude を選んでいると、答えが返らず API キーの確認も通らなかったのを直し、各社のモデルの一覧と既定を今の提供に合わせました (#555)** 〔先行版 2.5.0.3〕 — Claude の既定にしていたモデル（Claude Sonnet 4・`claude-sonnet-4-20250514`）は 2026 年 6 月 15 日に Anthropic の提供が終わっていました。既定を Claude Opus 5.5 にし、選べるモデルを Opus 5.5・Sonnet 5.5・Haiku 5.5 にしました（賢さと値段の順。Haiku 5.5 は Opus 5.5 の 40 分の 1 の値段で、ファイル名の提案のような軽い用途なら十分です）。今のモデルに合わせて、温度（temperature）は送らず、考える過程を先に付けた返事からも答えを読み取り、考える過程だけで出力の上限を使い切らないよう上限に下限を設けました（料金は使った分だけです）。API キーの確認は、モデルの情報を取るだけの料金のかからない問い合わせにしました。前に保存した古いモデルの名前は、同じ格の今のモデルへ自動で読み替えます。ほかの各社も同じように確かめ、提供が終わる・終わったモデルを一覧から外しました: OpenAI と Azure OpenAI は既定を gpt-4o（2027 年 1 月 14 日に終了）から gpt-6-luna にし、一覧を gpt-6-luna・gpt-6.1-terra・gpt-6.1-sol・gpt-5.4・gpt-5.4-mini にしました。Gemini は既定を gemini-3.6-flash にし、2026 年 12 月 1 日に終わる 2.5 Flash・2.5 Pro を外しました（保存した名前は今の後継へ読み替えます）。Ollama は既定とおすすめを Gemma 2 から gemma3:4b・qwen3:4b・gemma3:1b・gemma4:e2b にしました

- **Zenith Link: Zenith Filer を前面にしていないのに、自作キーボード（Zenith Deck）が Zenith Filer 用の層に切り替わることがあったのを直しました (#556)** 〔先行版 2.5.0.3〕 — 前面かどうかを「アプリが前に出た・裏に回った」の知らせだけで覚えていて、その最初の値が「前面」でした。自動起動・最小化・ほかのアプリの裏などで、前に出ないまま起動すると「裏に回った」の知らせが一度も来ないので、裏にいても「前面」と送り続けていました。今は、送るたびに今の前面の窓が Zenith Filer のものかを確かめます。設定・Control Deck・名前の変更などのダイアログを開いている間は前面のまま、デスクトップ・スタートメニュー・ほかのアプリでは前面でないと送ります

- **生成 AI のモデルの欄を空にすると、既定のモデルを使わずに失敗していたのを直しました (#555)** 〔先行版 2.5.0.4〕 — 欄が空のとき、「(default)」という名前のモデルとして各社へ頼んでいました（Claude Code では `--model (default)` を付けていました）。マニュアルのとおり、空ならその社の既定のモデル（Claude Code は Claude Code 側の既定）を使います

- **チェックボックスの文字より右の、何も無い所をクリックしても、チェックが切り替わっていたのを直しました (#554)** — チェックボックスの当たり判定が行の右端まで広がっていたため、たとえば Control Deck → 生成AI で、行の空いた所をクリックしただけで「AI 機能を有効にする」のチェックが外れることがありました。押して切り替わるのは、四角と文字（とその間）だけになります。見た目は変わりません。アプリのほとんどのチェックボックスに効きます

- **切れたネットワークドライブや応答しない共有（NAS など）を、タブ・お気に入り・インデックスの対象に入れていると、起動のあとに画面が固まったり、操作できるまで長くかかったりしていたのを直しました (#557)** — 起動の 3 秒後に始まるインデックスの更新が、対象のフォルダがあるかを画面の処理の中で確かめていたので、応答しない共有が 1 つあると、画面が 20 秒ほど固まりました。この確かめは裏で待つようにしました。お気に入りは、全部を順に確かめてからアイコンを出していたので、応答しない共有が 1 件あると、ほかのお気に入りのアイコンもそこで待たされました。そうした場所だけを別に確かめ、確かめ終わったものからアイコンを出します。タブの存在確認も、応答しない共有で裏の処理を受け持つスレッドが塞がり、CPU のコアが少ない PC では起動の続きが遅れていたので、そうした場所の確かめは専用のスレッドで行います。手元で CPU の少ない PC に見立てて測ると、操作できるようになるまでが 4.3 → 0.7 秒になりました。遅くても応答する共有は、今までどおり確かめ終わるまで待ちます（無いものとして飛ばしません）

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

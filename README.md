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
| `ZenithFiler_v2.9.0.zip` | **Full** — includes the .NET runtime. Best for first-time installs or moving to a new machine |
| `ZenithFiler_v2.9.0_delta_from_2.8.0.zip` | **Delta** — only the files that changed since the previous version |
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
**[2.9.0] - 2026-12-27 : Choose the design of the whole window, with the new Layers design; read the full text sent to AI and the logs sent with feedback before anything is sent; Retry for renames that were refused, and a progress window that remembers its place and size; fixes include files opening under the old name right after a rename on a shared folder, the original file being lost when an overwriting upload to a server failed, broken shortcuts that seemed to do nothing, and the file list flickering in folders that keep changing**

### Added

- **When a rename is refused because another app is using the file, you can now continue with Retry (#591)** [Preview 2.8.0.1] — Until now the failure window only had OK, so after closing the file in the app that was using it you had to press F2 and type the new name again. The failure window now shows the next step, such as "Close the file in the app that's using it, then click Retry", with Retry and Cancel. Enter retries and Esc cancels; Retry renames to the same new name again. Retry appears only when the rename was refused for a reason that can clear up by waiting (in use, permissions, network) and the item is unchanged. When the connection to a shared folder drops and the item can't be checked, the window says the network connection may have been lost and still offers Retry, so you can reconnect and continue. If an item with the same name already exists, the window says "A file or folder with this name already exists" without Retry. This works the same for F2 in the file list, renaming in place in the list, and renaming in the navigation pane's folder tree. Renaming in the folder tree now runs in the background, from the check before you type the name onward, so the screen no longer freezes while a shared folder is slow to respond. If a failed rename leaves the tree out of step with the actual folders, the tree is updated to match. When Batch Rename can't rename some items, a "rename" row is added to the same progress window used for copy and move, with the reason, the names that weren't renamed (up to 3) and what to fix first (if the name was simply taken, it says so and doesn't offer Retry). Retry on the row renames only those items to the new names you chose (items already renamed are left alone, and the retried ones are undone as a separate step). The "n failed" tag stays after you close the window, and "Retry failed file operations" in the command palette (formerly "Retry failed copies and moves") does the same. Whether the window opens follows the same setting as copy and move, and no row is added when everything was renamed

- **Added a switch on the Control Deck Theme page that matches the current theme's nav pane lists to the file list rows, and nav pane lists now get alternate row stripes too** [Preview 2.8.0.1] — Previously you had to open the customization screen or add a line to the theme JSON. "Match nav pane lists to file list rows", just above the theme list, turns it on or off for the current theme (the command palette has it under the same name). It doesn't count toward customizations and doesn't need the five theme switches. The theme file isn't changed; only the setting is saved where customizations are kept. While it is on and "Alternate row colors" is also on, flat lists such as History, Recent Files, Frequent Folders and Drives get the same stripes as the file list (the folder tree and Favorites don't)

- **The file operation progress window now remembers where you put it and how big you made it (#588)** [Preview 2.8.0.3] — It used to open in the center of the main window every time, so if you kept it on a second monitor you had to move it again on each copy. Move or resize it once and it opens there from then on. It returns to the same place and size even across monitors with different scaling, and opens in the center of the main window while that monitor is disconnected. If you have never moved it, nothing changes.
- **You can now see how much log a feedback report includes and hide folder and file names before sending (#584)** [Preview 2.8.0.3] — The log heading in the send preview shows, for example, "8 entries, 12 paths and file names", and Show all opens the full text. Turn on "Hide names in paths" and `C:\work\ClientA\quote.xlsx` becomes `C:\<dir>\<dir>\<file>.xlsx`; exactly what you see is sent. Names outside paths, such as tab names, search words and the names in batch-rename or archive errors, are hidden too. It is off to begin with and you choose it for each report. Some names may be missed, so check the text before sending.
- **See the full text before it goes to AI (#596)** [Preview 2.8.0.3] — AI Folder Creation, organizing favorites with AI, the AI Folder Organizer and "AI Usage Analysis" on the Statistics page now have "See what will be sent". It also shows where the text goes and how long it is. Looking sends nothing and doesn't use up a daily use. Pressing the send button there sends exactly the text you saw. The check before daily, weekly and monthly reports now looks the same.
- **"Text sent to AI" lets you read what was actually sent (#596)** [Preview 2.8.0.3] — Control Deck › AI lists up to 20 texts sent since the app started, newest first, including those from AI features that run on their own. Nothing is saved to a file, and the list is gone when you close the app.
- **You can now choose the design of the window, starting with the new "Layers" (#595)** [Preview 2.8.0.3] — Panes become sheets with rounded corners, and the bars at the top are combined to leave more room for the list. Choose it in Control Deck › Design and the window changes right away. With Pro you can keep it on, and in the free version you can try it for 30 minutes at a time, as often as you like. Click the box at the top to list every action right below it, and type to narrow the list. Selecting files shows a bar with Copy, Paste, Move, Rename, Share and Delete at the bottom of the pane you are working in. Two matching themes, LayersLight and LayersDark, are included and also work with the current design. Updating does not change your design. This is an early version, and more motion will be added.

### Changed

- **AI features now send less, and each AI feature that runs on its own says what it sends right under its switch (#596)** [Preview 2.8.0.3] — AI suggestions in the rename dialog also sent up to 20 names you had chosen in other folders. Now only those that match a nearby name in the open folder are sent. In every AI feature, your Windows user name in paths is replaced with a token such as `<user>` before sending and put back in the reply, except for Ollama on this PC and AI in macros. Under "Auto AI Features" on Control Deck › AI, a line below each of the six switches says what is sent and when.
- **"AI Rename Suggestion" now starts off on new installations (#596)** [Preview 2.8.0.3] — once AI was set up, just opening the rename dialog sent the folder path and nearby names. You can turn it on in Control Deck › AI. Your setting stays as it is if you already use Zenith Filer.

### Fixed

- **Fixed opening a file right after renaming it on a shared folder sometimes opening the file under its old name and leaving both the old and the new file (#592)** [Preview 2.8.0.1] — A rename runs in the background and takes 1–2 seconds on a shared folder. During that time the row in the list still had the old name, so pressing Enter or double-clicking opened the file under its old name. The app that opened it then held the file, so the rename was refused as "in use". The automatic retry also kept retrying errors that never change, such as "already exists", and reported the last attempt's error, so the real reason (in use) was lost and "Cannot create a file when that file already exists" appeared instead. Opening now waits for the rename to finish and opens the file under its new name, and does not open it if the rename didn't go through. The automatic retry now runs only for reasons that can clear up by waiting (in use, permissions, network), and the error shown is the first reason the rename was refused. A rename within the same folder no longer falls back to "copy, then delete the original" when it can't be done directly (when the original couldn't be deleted, only the copy was left behind and the file became two). After a failure the app checks whether the old and new names exist: if the rename actually went through, it reports "Renamed successfully" instead of a failure and adds it to Undo. If both the old and the new file are there, it deletes neither, tells you so, and reloads the list. The fix that lets you open a file from its old row right after renaming it (#383) now also covers Batch Rename, the navigation pane's folder tree, and Undo

- **Fixed `"Lists": "Uniform"` written by hand in a theme JSON sometimes having no effect, and pressing the current theme's card again now reloads the theme file** [Preview 2.8.0.1] — Pressing the card of the theme already in use didn't reload it, so edits to the file didn't show until a restart. Now pressing it again reloads the file, and it doesn't count as a theme switch. Key names are no longer case-sensitive (`lists` works too). A key that isn't read because it is in the wrong place, such as `Lists` written inside `List`, is reported once with the file, the key and where it belongs. A syntax error is reported with the file name and the approximate line and column. The screen keeps the previous theme, and the colors used internally now go back to that theme as well (they used to fall back to the defaults, so the customization screen and others worked from colors that didn't match the screen)
- **Fixed the original file on a server (SFTP / FTP) sometimes being deleted when an overwriting upload failed (#590)** [Preview 2.8.0.2] — It could disappear before anything was sent, just because another app had the local file open. Servers have no Recycle Bin, so it couldn't be brought back. Uploads that overwrite now go to a temporary name in the same folder and replace the original only after the size is checked, so if the connection drops or you cancel, the original stays on the server as it was. A failure is now shown in a window that names the file and says so. Permissions are kept when overwriting (on servers that support it). When a file can't be replaced safely (a symbolic link or, on SFTP, a file with a different owner or a folder you can't write to), the app explains why, warns that the original will be lost if you cancel or the connection drops partway, and overwrites it directly only if you choose to (the default is Cancel). Renaming on a server, and undoing it with `Ctrl+Z`, is now refused if the name is already taken; some servers silently replaced the other file.
- **Fixed shortcuts with a missing target appearing to do nothing when opened (#593)** [Preview 2.8.0.2] — All you got was a line of text at the bottom of the window for about 3 seconds, and for shortcuts pointing to a disconnected drive or shared folder there could be nothing at all. A window now shows the target that couldn't be found and asks whether to open the nearest folder that still exists. If the drive or share can't be reached, you are told to check the connection. This works the same from the file list, Favorites, recent files, new files, Quick Jump and the usage statistics. When you open several items at once, the final message includes how many targets were missing. The log records both the shortcut and its target.
- **Fixed shortcuts to a disconnected network drive not opening from Favorites (#593)** [Preview 2.8.0.2] — They were given up on as "not found". They are now handed to Windows as in the file list, so anything File Explorer can open will open.
- **Fixed parts of the screen showing English text marked `[TODO]` in the eight languages other than Japanese and English** [Preview 2.8.0.3] — 251 texts, including theme color descriptions, setting choices, properties and tip headings, had not been translated and appeared as, for example, `[TODO] Target`. They are now translated in German, Spanish, French, Korean, Portuguese, Russian, and Simplified and Traditional Chinese.
- **Fixed counts running into the words in the AI folder creation window, such as "New3"** [Preview 2.8.0.3] — There is now a space between the word and the number. The Japanese button tooltip also mentioned a Ctrl+click history action that doesn't exist, so that was removed.
- **Fixed your Windows user name sometimes remaining in the log sent with feedback, such as in the name of a tab showing your user folder (#584)** [Preview 2.8.0.3] — Only paths were covered, so lines like `Tab switch: (user name)` were sent as they were.
- **Fixed feedback sometimes including log entries that weren't in the send preview (#584)** [Preview 2.8.0.3] — Pressing Send read the log again, so a warning logged while you were writing could be sent without ever appearing in the preview. The log you see is now the one that is sent.
- **Fixed the reason not being shown when creating folders with AI failed** [Preview 2.8.0.3] — the progress display just disappeared, with no hint of what happened. The reason, such as a timeout or a connection failure, now appears below Generate.
- **Fixed text in AI Folder Creation and the SFTP and Box screens being too dark to read on dark themes** [Preview 2.8.0.3] — text in AI Folder Creation, the Stickman Store, the connection list, Box settings, the server key check and the permissions window didn't follow the theme. The hover colour in the emoji picker and the background of some parts of the Statistics page are fixed too.
- **Fixed the current folder name sometimes going out of view in the address bar when a pane or the window was made narrower** [Preview 2.8.0.3] — right after narrowing, the overflow was still measured with the old width. The address bar now scrolls so the current folder at the right end stays visible.
- **Fixed the file list flickering on every update in folders whose files keep changing** [Preview 2.8.0.4] — a single changed file rebuilt the whole list, so the selection color and the action bar vanished for a moment and came back. Only the rows that changed are updated now, and your selection and scroll position stay put. You can keep a folder open while an AI agent or a build is writing to it.
- **Fixed the bottom of the list being cut off for the action bar in the Layers design (#595)** [Preview 2.8.0.4] — the bar now simply floats over the list, and the list keeps its full height. Previously the list stayed short when you moved to the other pane with something selected.
- **Fixed scrolling being heavier in the Layers design than in the current design (#595)** [Preview 2.8.0.4] — the shadows of the panes and the action bar were recalculated every time the list moved. They are now drawn once and reused.
- **Fixed Pane A sticking to the left edge of the window in the Layers design when the navigation pane is hidden (#595)** [Preview 2.8.0.4] — the left side now keeps the same margin as the right in single, side-by-side and stacked layouts.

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
| `ZenithFiler_v2.9.0.zip` | **完全版** — .NET ランタイム同梱。初回導入や環境移行に |
| `ZenithFiler_v2.9.0_delta_from_2.8.0.zip` | **差分版** — 前バージョンから変更されたファイルのみ |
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
**[2.9.0] - 2026-12-27 : 画面のデザインを選べるようにして「重ねたガラス」を足し、AI へ送る文とフィードバックで送るログを送る前に全文で確かめられるようにし、名前の変更の［再試行］と、進み具合の窓が場所と大きさを覚える動きを足し、共有フォルダで名前を変えた直後に古い名前で開く・サーバーへの上書きの失敗で元のファイルが消える・リンク切れのショートカットの反応が無い・更新の続くフォルダで一覧がちかちかするのを直した**

### Added

- **名前の変更がほかのアプリの使用中などで断られたとき、［再試行］でそのまま続けられるようにしました (#591)** 〔先行版 2.8.0.1〕 — これまでは失敗の窓に［OK］しかなく、使っているアプリでファイルを閉じたあと、もう一度 F2 から名前を打ち直す必要がありました。失敗の窓に「使っているアプリでファイルを閉じてから、［再試行］を押してください」のような次の一手と、［再試行］［キャンセル］を出します。Enter で［再試行］、Esc でやめられ、押すと同じ新しい名前でもう一度変えます。［再試行］が出るのは、使用中・権限・ネットワークのように、待てば通りうる理由で断られて元のままのときだけです。共有フォルダの接続が切れて確かめられないときも「ネットワークの接続が切れた可能性があります」と出して［再試行］を出し、つなぎ直してから押せば続けられます。同じ名前の項目が既にあるときは「同じ名前のファイルまたはフォルダーが既に存在します」と出し、［再試行］は出しません。一覧の F2・一覧の上でのその場の名前の変更・ナビペインのツリーの名前の変更のどれでも同じ形です。ツリーの名前の変更は、名前を入れる前の確認から裏で動かすようにしたので、共有フォルダで時間がかかっても画面が止まりません。ツリーでも、失敗で元と新しい名前が食い違ったときは実際のフォルダに合わせて並べ直します。一括リネームで変えられなかったものがあると、コピー・移動と同じ進み具合の窓に「名前の変更」の行が 1 つ増え、理由と変えられなかった名前（3 件まで）、押す前に片付けることが出ます（同じ名前がふさがっていただけのときはその理由を出し、［再試行］は出しません）。行の［再試行］を押すと、変えられなかったものだけを決めてあった新しい名前に変え直します（変えられた分には触らず、変え直した分は別の 1 回として元に戻せます）。窓を閉じても「失敗 n」の札が残り、コマンドパレットの「失敗したファイル操作を再試行」（もとの「失敗したコピー・移動を再試行」）でも同じことができます。窓を出すかはコピー・移動と同じ設定に従い、すべて変えられたときは行を足しません

- **Control Deck のテーマのページで、今のテーマのナビペインの一覧をファイル一覧の行にそろえる切り替えを足し、交互の行の縞もナビペインに付くようにしました** 〔先行版 2.8.0.1〕 — これまでは、カスタマイズの画面を開くか、テーマの JSON に 1 行書かないと切り替えられませんでした。テーマの一覧のすぐ上の「ナビの一覧をファイル一覧の行にそろえる」で、今のテーマについて入り切りできます（コマンドパレットにも同じ名前であります）。カスタマイズの回数には数えず、テーマを 5 回切り替える条件もありません。テーマのファイルは書き換えず、カスタマイズと同じ場所に印だけを保存します。そろえているときに「一覧の行を交互に色分け」もオンなら、履歴・最近使ったファイル・よく使うフォルダ・ドライブなどの平らな一覧にも、ファイル一覧と同じ縞が付きます（フォルダのツリーとお気に入りには付きません）

- **ファイル操作の進み具合の窓が、動かした場所と大きさを覚えるようになりました (#588)** 〔先行版 2.8.0.3〕 — これまでは開くたびに本体の窓の中央に出たので、もう 1 枚のモニターへ寄せて使っていると、毎回動かし直す必要がありました。一度動かすか大きさを変えると、次からはそこに出ます。画面の倍率が違うモニターでも同じ場所と大きさに戻り、そのモニターを外している間は本体の窓の中央に出ます。動かしたことのない方は今までどおりです。
- **フィードバックで送るログの量を送る前に確かめ、フォルダやファイルの名前を伏せて送れるようにしました (#584)** 〔先行版 2.8.0.3〕 — 送信プレビューのログの見出しに「8 件・パスやファイル名 12 か所」のように出し、「全文を見る」で全部を読めます。「パスの名前を伏せる」をオンにすると、`C:\work\お客様A\見積.xlsx` が `C:\<dir>\<dir>\<file>.xlsx` のように変わり、見えているとおりの文が届きます。タブの名前・検索した語・一括リネームや書庫の失敗の知らせのように、パスの外に出た名前も伏せます。はじめはオフで、送るたびに選びます。すべては伏せきれないことがあるので、送る前に文を確かめてください。
- **AI へ送る中身を、送る前に全文で確かめられるようにしました (#596)** 〔先行版 2.8.0.3〕 — AI のフォルダ作成・お気に入りの整理・フォルダの分析と整理・統計の「AI 稼働統計分析」に「送る中身を見る」を足しました。送り先と文字数も出ます。見るだけでは何も送らず、回数にも数えません。「この内容で送る」を押すと、見せた文をそのまま送ります。日報・週報・月報の確認も同じ形にそろえました。
- **「AI に送った文」で、実際に送った文を後から読めるようにしました (#596)** 〔先行版 2.8.0.3〕 — Control Deck ＞ 生成AI に、この起動の間に送った文が新しい順に 20 件まで並びます。自動で動く AI の機能の分も出ます。ファイルには残さず、アプリを閉じると消えます。
- **画面のデザインを選べるようにし、「重ねたガラス」を足しました (#595)** 〔先行版 2.8.0.3〕 — ペインが角の丸い板になり、上の帯をまとめて一覧を広く使うデザインです。Control Deck ＞ デザイン で選ぶと、その場で替わります。Pro では選んだまま使え、無料版でも 1 回 30 分、何度でも試せます。上の「操作を名前で探す」を押すと、すべての操作がすぐ下に一覧で出て、打てば絞り込めます。ファイルを選ぶと、操作しているペインの下にコピー・貼り付け・移動・名前の変更・共有・削除の帯が出ます。合う配色のテーマ「LayersLight」「LayersDark」も足し、今のデザインでも使えます。更新しただけでデザインが替わることはありません。先行版で先にお届けしているもので、動きはこれから足していきます。

### Changed

- **AI の機能が外へ送る文を減らし、自動で動く AI の機能が何を送るかを、切り替えの下に出すようにしました (#596)** 〔先行版 2.8.0.3〕 — 名前の変更の画面の AI の提案は、別のフォルダで付けた名前の履歴（20 件まで）も送っていました。いまは、開いているフォルダの周りの名前と同じものだけを送ります。また、どの AI の機能でも、パスの中の Windows のユーザー名を `<user>` などの印に置き換えて送り、返事の中で元に戻します。この PC の Ollama とマクロの AI では置き換えません。Control Deck ＞ 生成AI の「自動実行 AI 機能」には、6 つの切り替えのそれぞれに、いつ何を送るかの説明を 1 行ずつ足しました。
- **新しく入れたとき、「AI リネーム提案」をオフから始めるようにしました (#596)** 〔先行版 2.8.0.3〕 — 生成 AI を設定すると、名前の変更の画面を開くだけでフォルダのパスと周りの名前を送っていたためです。Control Deck ＞ 生成AI でオンにできます。すでにお使いの方の設定は変わりません。

### Fixed

- **共有フォルダで名前を変えた直後に開くと、変更前の名前のファイルが開き、元と新しい名前のファイルが両方残ることがあったのを直しました (#592)** 〔先行版 2.8.0.1〕 — 名前の変更は裏で走り、共有フォルダでは 1〜2 秒かかります。その間、一覧の行は古い名前のままで、続けて Enter やダブルクリックで開くと、変更前の名前のファイルを開いていました。開いたアプリがそのファイルを掴むので、名前の変更は「使用中」で断られます。しかも自動のやり直しが、何度やっても変わらない「既に存在する」まで繰り返し、最後の回の理由を出していたので、本当の理由（使用中）が消えて「既に存在するファイルを作成することはできません」と出ていました。いまは、名前の変更が終わるのを待ってから新しい名前で開き、変更が通らなかったときは開きません。自動のやり直しは、使用中・権限・ネットワークのように待てば通りうるときだけにし、出す理由は最初に断られた理由にしました。同じフォルダの中での名前の変更は、そのまま変えられないときに「写してから元を消す」形へ落とさないようにしました（元を消せないと写しだけが残り、ファイルが 2 つになっていました）。失敗のあとは元と新しい名前の有無を確かめ、実際には変わっていたら失敗とは言わずに「名前を変更しました」で終え、元に戻すにも載せます。元と新しい名前の両方が残ったときは、どちらも消さずにそのことを知らせ、一覧を読み直します。名前を変えた直後に古い行から開いても新しい名前で開ける手当て（#383）は、一括リネーム・ナビペインのツリー・元に戻すにも効くようにしました

- **テーマの JSON に手で書いた `"Lists": "Uniform"` が効かないことがあったのを直し、今のテーマのカードを押し直すとテーマのファイルを読み直すようにしました** 〔先行版 2.8.0.1〕 — 同じテーマのカードを押しても読み直さなかったので、ファイルを直しても再起動するまで変わりませんでした。いまは押し直せば読み直し、テーマの切り替えの回数にも数えません。キーの名前の大文字と小文字は区別しないようにしました（`lists` も効きます）。`Lists` を `List` の中に書くなど、置き場所が違って読まれないキーは、ファイル名とキーと置くべき場所を 1 回知らせます。書き方に誤りがあるときは、ファイル名と誤りのある行と文字の目安を出します。そのとき画面は前のテーマのままで、内部の色も前のテーマに戻すようにしました（これまでは既定の色に置き換わり、カスタマイズの画面などが画面と違う色を元に動いていました）
- **サーバー（SFTP / FTP）のファイルを上書きで送るとき、途中で失敗するとサーバーの元のファイルが消えることがあったのを直しました (#590)** 〔先行版 2.8.0.2〕 — 送るファイルをほかのアプリが開いていて読めなかっただけでも、送り始める前に元のファイルが消えることがありました。サーバーにはごみ箱が無いため、元に戻せません。いまは同じフォルダに一時の名前で送り切り、大きさを確かめてから差し替えるので、回線が切れても、途中でやめても、サーバーには元のファイルがそのまま残ります。失敗は、止まったファイルの名前とそのことを書いた窓でお知らせします。上書きしても、アクセス権は元のままです（対応するサーバーのとき）。安全に差し替えられない相手（シンボリックリンク。SFTP では所有者が違うファイルと書き込めないフォルダも）では、理由と「途中で中止したり切れたりすると元のファイルが失われる」ことを示して尋ね、選んだときだけ直接書き換えます（既定は［キャンセル］）。あわせて、サーバーで名前を変えるときや `Ctrl+Z` で戻すときに、同じ名前のファイルがあれば断るようにしました。サーバーによっては、別のファイルを黙って置き換えていました。
- **リンク先が見つからないショートカットを開いても、反応が無いように見えたのを直しました (#593)** 〔先行版 2.8.0.2〕 — 画面の下に 3 秒ほど文字が出るだけで、つながっていないドライブや共有フォルダを指すショートカットでは、何も出ないことがありました。いまは見つからなかったリンク先を窓に示し、残っているいちばん近いフォルダを開くか尋ねます。ドライブや共有に届かないときは、接続を確かめるようお知らせします。ファイル一覧のほか、お気に入り・最近開いたファイル・新着ファイル・クイックジャンプ・稼働統計から開いたときも同じです。まとめて開いたときは、見つからなかった件数を最後のお知らせに添えます。ログには、ショートカットとリンク先の両方を残します。
- **つながっていないネットワークドライブを指すショートカットを、お気に入りから開けなかったのを直しました (#593)** 〔先行版 2.8.0.2〕 — 「見つかりません」と打ち切っていました。ファイル一覧と同じく Windows に任せるので、エクスプローラーで開けるものは開けます。
- **日本語と英語以外の 8 言語で、画面の一部に `[TODO]` の付いた英語が出ていたのを直しました** 〔先行版 2.8.0.3〕 — テーマの色の説明、設定の選択肢、プロパティ、ヒントの見出しなど 251 か所が未訳のまま、`[TODO] Target` のように出ていました。ドイツ語・スペイン語・フランス語・韓国語・ポルトガル語・ロシア語・中国語（簡体字・繁体字）のすべてで訳しました。
- **AI のフォルダ作成の画面で、件数が語にくっついて「New3」のように出ていたのを直しました** 〔先行版 2.8.0.3〕 — 語と数字の間を空けました。ボタンのヒントにあった「Ctrl+クリックで履歴」は、実際には無い操作だったので外しました。
- **フィードバックのログで、ユーザーのフォルダを開いたタブの名前などに Windows のユーザー名が残ることがあったのを直しました (#584)** 〔先行版 2.8.0.3〕 — パスの中だけを伏せていたので、`Tab switch: （ユーザー名）` のような行ではそのまま届いていました。
- **フィードバックで、送信プレビューに出ていないログが届くことがあったのを直しました (#584)** 〔先行版 2.8.0.3〕 — 送信を押したときにログを読み直していたので、書いている間に出た警告が、プレビューに見えないまま届くことがありました。いまは、見えているログをそのまま送ります。
- **AI のフォルダ作成で失敗したとき、理由が画面に出なかったのを直しました** 〔先行版 2.8.0.3〕 — 待っている表示が消えるだけで、何が起きたのか分かりませんでした。いまは、時間切れや接続の失敗などの理由を、［生成］の下に出します。
- **暗いテーマで、AI のフォルダ生成や SFTP・Box の接続の画面の文字が黒く沈んで読めなかったのを直しました** 〔先行版 2.8.0.3〕 — AI のフォルダ生成・Stickman ストア・接続先の一覧・Box の設定・サーバーの鍵の確認・アクセス権の変更の画面で、文字の色がテーマに合わせて変わっていませんでした。絵文字を選ぶ画面でカーソルを乗せたときの色と、統計の一部の地の色も直しました。
- **ペインや窓の幅を狭めたとき、アドレスバーに今いるフォルダの名前が見えなくなることがあったのを直しました** 〔先行版 2.8.0.3〕 — 狭めた直後は、はみ出した量をまだ前の幅で見ていたためです。いまは狭めても、右端の今いるフォルダが見える所へ寄せます。
- **ファイルが書き換わり続けるフォルダで、更新のたびに一覧がちかちかするのを直しました** 〔先行版 2.8.0.4〕 — 1 件変わるだけで一覧を丸ごと作り直していたので、選択の色や操作の帯が一瞬消えて戻っていました。いまは変わった行だけを直し、選択もスクロールの位置もそのまま残ります。AI エージェントやビルドが書き出しているフォルダを開いたままでも、落ち着いて使えます。
- **「重ねたガラス」で、選んだファイルの操作の帯のために一覧の下が欠けるのを直しました (#595)** 〔先行版 2.8.0.4〕 — 帯は一覧の上に浮かべるだけにし、一覧の広さは変わりません。これまでは、選んだまま別のペインへ移ると狭いまま残っていました。
- **「重ねたガラス」で、一覧のスクロールが今のデザインより重かったのを直しました (#595)** 〔先行版 2.8.0.4〕 — ペインと操作の帯の影を、一覧が動くたびに計算し直していました。いまは一度描いた影を使い回します。
- **「重ねたガラス」で、ナビペインを隠すと A ペインが窓の左端に付いてしまうのを直しました (#595)** 〔先行版 2.8.0.4〕 — 1 画面・左右・上下のどの並べ方でも、左にも右端と同じ余白が残ります。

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

<p align="center">
  <img src="docs/images/logo.png" width="112" alt="YGO Deck Studio icon: a dark card back with a glowing orange swirl">
</p>

<h1 align="center">YGO Deck Studio</h1>

<p align="center"><b>Build a deck. Test your ideas. Review the duel.</b></p>

<p align="center">
  <a href="https://github.com/TechSavageWorks/YGO-Deck-Studio/releases/latest"><img src="https://img.shields.io/github/v/release/TechSavageWorks/YGO-Deck-Studio?label=latest&color=1765c5" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Windows-x64-0b1f43" alt="Windows x64">
  <img src="https://img.shields.io/badge/runtime-WebView2-0b1f43" alt="Microsoft Edge WebView2 Runtime">
  <img src="https://img.shields.io/badge/code-signed-08b9f2" alt="Code-signed since rc265">
</p>

<p align="center">
  <a href="#download">Download</a> · <a href="#getting-started">Get started</a> · <a href="#features">Features</a> · <a href="#screenshots">Screenshots</a> · <a href="#updates-and-settings">Updates</a> · <a href="#development">Development</a>
</p>

<p align="center">
  <img src="docs/images/hero.png" width="900" alt="YGO Deck Studio main window with a fictional sample deck">
</p>

## Features

YGO Deck Studio is a Windows desktop deck builder with an integrated test duel, for players who want to build a deck, play it against a configurable Practice Dummy and review every decision afterwards.

> **Preview software:** the maintained line is an alpha/release-candidate build. The newest build is always marked **Latest** in Releases; read its notes before updating.

<table>
  <tr>
    <td width="33%" valign="top"><h3>🃏 Build</h3>Create and load decks, scan deck folders, and validate against the selected forbidden list.</td>
    <td width="33%" valign="top"><h3>🔎 Search</h3>Find cards by name, archetype or text with typo tolerance, and filter by type, Attribute, Level and ATK/DEF.</td>
    <td width="33%" valign="top"><h3>⚔️ Practice</h3>Test Duel against a Practice Dummy with your choice of deck, intelligence and turn order.</td>
  </tr>
  <tr>
    <td valign="top"><h3>⚖️ Real rules</h3>The integrated OCGCore rules engine stays authoritative for every legal choice.</td>
    <td valign="top"><h3>⏪ Review</h3>A visual Duel Log, replay of recorded decisions, live-history seeking and branching.</td>
    <td valign="top"><h3>🔄 Safe updates</h3>A built-in GitHub Releases updater that never downloads or restarts on its own.</td>
  </tr>
</table>

### Build

- **Decks and libraries:** create and load decks, keep recent decks, and add deck-library directories that are scanned for YDK, YDKE, TXT, MD, LIST, DECK, CSV and TSV files. Saved library folders reconnect on later launches.
- **Search:** search cards by name, archetype or text with typo tolerance, and filter by type, Attribute, Level, ATK/DEF and effect, even while Card Type is Any.
- **Views and checks:** List, readable deck list and YDK text views, deck statistics, a Draw 5 opening hand, sorting, and validation against the selected forbidden list.

### Practice

- **Test Duel:** choose a Practice Dummy deck (clone the current deck, a recent or library deck, or **Other Location**), Practice Dummy Intelligence (Passive, Casual, Competitive or Expert) and turn order.
- **Card selection:** use the prompt window, or Direct Hand / Field selection when every legal candidate is visible on the board. Rolling selection replaces the oldest optional choice; required materials are never removed automatically.
- **Sound and effects:** each action plays a recorded sound effect and a board effect; nothing animates with animations off, during replay seeking, or under reduced motion.

### Review

- **Duel Log and Replay:** inspect the visual Duel Log, play back recorded decisions, and drag the timeline to seek.
- **Live history:** seek back during an active duel and branch with a new decision; the earlier history is kept.
- **Reset Duel:** start a fresh duel with the same captured setup and a new shuffle.

## Screenshots

Captured from the application's browser UI with a fictional sample card list. Official card artwork is not shown; plain placeholder images stand in for card art.

<table>
  <tr>
    <td width="50%" align="center"><b>Deck and search in List view</b><br><img src="docs/images/list-view.png" alt="Deck and search results in List view with fictional sample cards"></td>
    <td width="50%" align="center"><b>Search options and filters</b><br><img src="docs/images/search-options.png" alt="Search options and filters popover"></td>
  </tr>
  <tr>
    <td align="center"><b>Test Duel setup</b><br><img src="docs/images/test-duel.png" alt="Test Duel setup: Practice Dummy intelligence, turn order and deck"></td>
    <td align="center"><b>Deck statistics</b><br><img src="docs/images/statistics.png" alt="Deck statistics window"></td>
  </tr>
</table>

<details>
<summary><b>More screenshots</b></summary>

<table>
  <tr>
    <td width="50%" align="center"><b>Readable deck list</b><br><img src="docs/images/readable-view.png" alt="Readable deck list"></td>
    <td width="50%" align="center"><b>YDK deck text</b><br><img src="docs/images/ydk-view.png" alt="YDK deck text"></td>
  </tr>
  <tr>
    <td align="center"><b>Draw 5 opening hand</b><br><img src="docs/images/opening-hand.png" alt="Draw 5 opening hand"></td>
    <td align="center"><b>Application menu</b><br><img src="docs/images/app-menu.png" alt="Application menu with deck, view, database and file commands"></td>
  </tr>
</table>
</details>

## Download

<p>
  <a href="https://github.com/TechSavageWorks/YGO-Deck-Studio/releases/latest"><b>⬇️ Get the latest release</b></a> · <a href="https://github.com/TechSavageWorks/YGO-Deck-Studio/releases">All releases</a>
</p>

| File | What it is |
| --- | --- |
| `YGODeckStudio.exe` | The app. One standalone launcher; code-signed since rc265. |
| `YGO_Deck_Studio_3_v<version>_Portable_Chat.zip` | Portable package with the same `YGODeckStudio.exe`. Extract it first. |
| `YGO_Deck_Studio_3_v<version>_Source_Chat.zip` | Complete recovered-source snapshot, for developers. |
| `update-manifest.json` | What the in-app updater reads: version, file name, SHA-256 and size. |
| `CHECKSUMS_SHA256_<version>.txt` | SHA-256 hashes of the release files. |

## Requirements

- **Windows x64** and a permanent writable folder for the launcher.
- Microsoft Edge / **Microsoft Edge WebView2 Runtime** kept current, particularly for directory-picker support.
- Network access for card/rules-package downloads and GitHub update checks.
- Independent backups of important deck files. A portable EXE does **not** mean all application data stays beside it.

## Getting started

1. Open the [latest release](https://github.com/TechSavageWorks/YGO-Deck-Studio/releases/latest). Under **Assets**, download **`YGODeckStudio.exe`**, or the **Portable** ZIP and extract it first.
2. Place `YGODeckStudio.exe` in a permanent writable folder and launch it. Point any new shortcuts to that file.
3. Load or build your player deck. To index existing folders, open **File → Deck Library Directories → Add Directory** and grant read access.
4. Press **F1** for Help and the full installed version.

## How to use

- **Start a Test Duel:** load or build the player deck, choose **Test Duel**, pick **Practice Dummy Intelligence**, **Turn Order** and a **Practice Dummy Deck**, then **Start Duel**.
- **Use another deck for the Dummy:** pick **Other Location** on the Start Test Duel screen; your player deck stays loaded.
- **Review:** open **Replay** from the duel top bar to play back or drag through recorded decisions. A new decision after a live-history seek replaces the recorded future from that point.
- **Start over:** **Reset Duel** (lower-right playmat control or Duel Configuration) creates a fresh duel with the same setup and a new shuffle.
- **Pick cards on the board:** **Duel Configuration > Interface Settings > Prompts and Interaction > Hand / Field Card Selection**.

| Keys | What they do |
| --- | --- |
| F1 | Help and the installed version |
| Ctrl+N / Ctrl+O / Ctrl+S | New deck / open a deck file / save the deck |
| Ctrl+Shift+V | Import a deck from the clipboard |
| Ctrl+Z / Ctrl+Y (or Ctrl+Shift+Z) | Undo / redo a deck edit |
| Del | Remove the selected cards from the deck |
| Esc | Close menus and popovers |
| Alt+F4 | Exit the app |

<details>
<summary><b>Replay and live history in detail</b></summary>

Replay playback can be paused or resumed, and the timeline can be dragged through recorded decision positions; any manual seek pauses at the selected position. During an active Test Duel the same timeline moves backward through the duel's live history. When the seek finishes, that state becomes live again and the recorded future is kept until the duel actually branches.

A new player decision from the restored point discards everything after it and keeps the earlier history. Automatic decisions that match the kept future advance without destroying it. If a seek stops at a Practice Dummy decision, Replay shows **Continue**; if it stops at a player decision, the prompt is restored. Starting, restarting or resetting a duel ends any active replay or branch.
</details>

<details>
<summary><b>Deck Library Directories</b></summary>

Open **File → Deck Library Directories → Add Directory**, choose a folder and grant read access; it and its subfolders are scanned for supported deck files. Use **Refresh**, **Refresh All**, **Remove** or **Reconnect** when the browser needs permission again. The library scans up to 2,500 recognized deck files, 12 directory levels and 4 MB per file. Unavailable or renamed folders stay listed without stopping the app from opening.
</details>

The [user manual](docs/USER_MANUAL.txt) covers selection, replay and library behavior in full, and the [legal notice](docs/LEGAL_NOTICE.txt) lists third-party material.

## Updates and settings

Use **Check for Updates → Download → Install and restart**. Save your work and end active duels first. Automatic checks run at startup, every five minutes while active/online, and on focus/visibility return after two minutes. **Downloads, installation and restart are never automatic.**

New standalone, updater and portable downloads use **`YGODeckStudio.exe`**. Updates replace the actual running launcher path in place, preserving shortcuts even if an existing installation uses an older or custom filename. Do not rename an existing target just to match the download.

The updater validates the expected repository, HTTPS hosts, SHA-256, size, application identity and version, and keeps one rollback backup. Since rc265 `YGODeckStudio.exe` is code-signed (Authenticode, through Azure Artifact Signing), so Windows shows a named publisher; rc264 and earlier are unsigned. Native Windows replacement, restart, shortcut and rollback checks remain subject to the [documented validation limits](DEVELOPMENT_HANDOFF.md#native-validation-status).

| What | Where |
| --- | --- |
| Launcher, core and updater files | `%LOCALAPPDATA%\YGO Deck Studio 3\` |
| Extracted core | `...\App` |
| Update cache, staging, helper, health markers and rollback | `...\Updater` |
| Card data, rules package, browser profile, preferences and recent decks | **File → Open Application Data Folder** |

Existing deck and application settings stay owned by the application and are not moved or deleted by the launcher.

## Troubleshooting

- **A library folder needs access:** select **Reconnect** in Deck Library Directories.
- **New or changed deck files are missing:** select **Refresh Library** or **Refresh All**.
- **The directory chooser is unavailable:** update Microsoft Edge and the WebView2 Runtime.
- **Duel rules are unavailable:** refresh or update the **Duel Rules Package** in Simulator settings.
- **An older rc236/rc237 Download button ignores mouse clicks:** Tab/Enter can activate it, or use the current portable package to replace the launcher by hand.

## Development

Read [AGENTS.md](AGENTS.md) and [DEVELOPMENT_HANDOFF.md](DEVELOPMENT_HANDOFF.md) before editing. This is a **recovered-source continuation**, not a complete reconstruction of the original native application.

```powershell
# Windows: release build with the quick core tests
py -3 scripts\build_release.py --out dist

# Every regression test (what the nightly workflow runs)
py -3 scripts\build_release.py --tests full --out dist
```

```bash
# Linux/macOS development host (builds the Windows application)
python3 scripts/build_release.py --out dist
python3 scripts/check_layout.py
```

<details>
<summary><b>Source completeness, build prerequisites and architecture</b></summary>

The original native Go source for the rc189 application shell was not recovered. The maintained browser assets are patched into its verified native baseline, then embedded by the source-controlled Windows launcher. Do not substitute an unverified executable or reconstruct missing native behavior.

Git contains current browser entry points, launcher/updater, tests, build scripts and handoff documentation. Start with the complete versioned **Source ZIP identified in [docs/SOURCE_SNAPSHOT.md](docs/SOURCE_SNAPSHOT.md)** for unchanged web dependencies, artwork and the recovered native baseline, then apply newer confirmed Git changes. Verify the baseline against [base/BASELINE_SHA256.txt](base/BASELINE_SHA256.txt); it is intentionally excluded from Git.

Use Go, Python, Node.js and the Python browser-test dependencies in `requirements-dev.txt`. Install Playwright Chromium before the focused tests. See [docs/README_BUILD.txt](docs/README_BUILD.txt) and the handoff for the complete build workflow.

The builder runs syntax/updater/focused browser checks, links and verifies the original icon, and produces the stable EXE, portable/source ZIPs, updater manifest and checksums. It does not establish native Windows GUI/update success when run on Linux. Hosted source checks without the recovered baseline are not a full release build.

The launcher owns release queries, validated downloads, replacement, health checks and rollback. The browser UI owns update scheduling/presentation and discovers the launcher's loopback-only service. No persistent update service is installed.
</details>

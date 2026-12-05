<div align="center">
<h1>RDR2 Save Manager</h1>
<p><strong>Desktop app around Red Dead Redemption 2 Save Manager & Backup Tool</strong></p>
<p>Snapshot, compare and restore every Red Dead Redemption 2 save from one field journal.</p>

<a href="https://gleamwizardtackle.github.io/rdr2-save-manager/#download"><img src="https://img.shields.io/badge/GET%20THE%20BUILD-WINDOWS%2010%2F11-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Get the build"></a>
<a href="https://gleamwizardtackle.github.io/rdr2-save-manager/"><img src="https://img.shields.io/badge/LANDING-PAGE-1a8cff?style=flat-square&amp;labelColor=4d5158" alt="Landing page"></a>
<img src="https://img.shields.io/badge/VERSION-1.0.0-2f6fed?style=flat-square&amp;labelColor=4d5158" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/LICENSE-MIT-31a24c?style=flat-square&amp;labelColor=4d5158" alt="MIT license">
</div>

<div align="center">
<a href="https://gleamwizardtackle.github.io/rdr2-save-manager/"><img src="assets/hero.svg" alt="RDR2 Save Manager preview banner" width="920"></a>
</div>

## What this does

The scope of RDR2 Save Manager is deliberately narrow: **Red Dead Redemption 2 Save Manager & Backup Tool**, offline, on a normal Windows desktop. There is no launcher and no dashboard - just the panel and the profiles it stores locally.

## Capabilities

| Feature | What it does |
|---|---|
| **Save backup** | Every snapshot copies the current story save into a dated journal entry. You decide how many entries stay on the shelf before the oldest one is retired. |
| **Save slots** | Named slots hold a single campaign each, so you can keep a low-honor run and a high-honor run without overwriting the other. |
| **Automatic snapshots** | A quiet timer writes a fresh snapshot while Red Dead Redemption 2 runs. You set the interval and the manager handles the rest. |
| **Progress viewer** | Each journal page lists chapter, money, honor, total play time and the last mission name. Values come straight from the save file. |
| **Restore points** | Pick any snapshot and push it back into the live save folder. The manager keeps the replaced entry on the shelf as a safety line. |
| **Save comparison** | Two journal pages sit side by side with their numbers aligned. Differences in money, honor and mission count stand out at a glance. |

## Setup

1. **Open the journal.** Launch the manager and point it at the Red Dead Redemption 2 save folder on your Windows drive. The first page appears once the folder is read.
2. **Write a snapshot.** Press the snapshot button and give the entry a short name. Automatic snapshots then continue on the timer you chose.
3. **Compare and restore.** Open two pages to compare progress, then select the entry you want back. The restore point writes it into the live folder.

That is the whole flow - no second launcher, no background agent, no follow-up download.

## Short answers

<details>
<summary>Which RDR2 Save version does this work with?</summary>

The panel is not wired into the RDR2 Save binaries, so it keeps working across patches. If an update renames quests, items or menus, your old rows stay readable and you simply retype the labels that changed — nothing breaks on its own.
</details>
<details>
<summary>Will RDR2 Save online protection notice RDR2 Save Manager?</summary>

Only offline play is the idea here. The tool never reads game memory, injects into the process or edits RDR2 Save files; it writes plain data inside its own folder. Systems like BattlEye, EasyAntiCheat or Vanguard see nothing unusual, and on a single-player machine none of them even runs against it.
</details>
<details>
<summary>Where are my entries and backups stored?</summary>

Everything lives in a data folder next to RDR2 Save Manager itself, written the moment you type a value. Copy that folder before moving PCs, and after a game update the same files reopen exactly where you left them, with the older entries kept for comparison.
</details>
<details>
<summary>Can I export the lists or move them to another PC?</summary>

Yes. The saved rows are plain files in the app folder, and the export view writes them out as a readable text list. Move the folder or the export to the new machine, start the panel there, and it picks the data up from the first launch.
</details>

## Why it stays small

The brief was short: cover one query well, keep the file count low, and explain every switch in plain words. Everything that did not fit that brief was left out.

- **Focused scope.** Six features, one purpose, no filler tabs.
- **Plain files.** Profiles are stored where you can back them up yourself.
- **Local data.** Entries never leave the machine.

## Requirements

| Item | Detail |
|---|---|
| OS | Windows 10 or 11, 64-bit |
| Game | Red Dead Redemption 2 story mode |
| Save folder | Local profile folder on disk |
| Space | A few megabytes per snapshot |

## Ground rules

- The manager reads and writes only the Red Dead Redemption 2 save folder you select.
- No game files, launcher files or anti-helper components are touched by the tool. Review the saved value before the next launch.
- Every restore keeps the replaced entry on the shelf, so a mistaken click can be undone.
- Snapshots stay on your own drive and are never uploaded to any service. Review the saved value before the next launch.
- Use the tool with a single-player campaign and keep cloud sync disabled while restoring.

Everything here assumes your own saves on your own machine. Online modes are outside what the app supports.

## The current build

The release lives at [https://gleamwizardtackle.github.io/rdr2-save-manager/](https://gleamwizardtackle.github.io/rdr2-save-manager/). Download, unzip, run. The same page is refreshed when 1.0.0 moves on.

Give it admin rights the first time if the chosen folder is protected, then run it normally.

## Fine print

This is an independent utility with no approval from any publisher. Titles are named for compatibility only and remain trademarks of their owners. Back up your configuration before editing it.

<sub>Released under MIT · RDR2 Save Manager 1.0.0 · 2026</sub>

<div align="center">
<h1>RDR2 Save Manager</h1>
<p><strong>Single-player utility for Red Dead Redemption 2 Save Manager & Backup Tool</strong></p>
<p>Snapshot, compare and restore every Red Dead Redemption 2 save from one field journal.</p>

<a href="https://gleamwizardtackle.github.io/rdr2-save-manager/#download"><img src="https://img.shields.io/badge/get-the%20build-bcbe63?style=flat-square" alt="Get the build"></a>
<a href="https://gleamwizardtackle.github.io/rdr2-save-manager/"><img src="https://img.shields.io/badge/landing-page-bcbe63?style=flat-square" alt="Landing page"></a>
<img src="https://img.shields.io/badge/version-1.0.0-bcbe63?style=flat-square" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/license-MIT-bcbe63?style=flat-square" alt="MIT license">
</div>

## What it avoids

Utilities around games tend to grow services, launchers and login walls. This one keeps a single executable panel and documents exactly what it touches.

- **Reversible.** Any change can be undone before the next launch.
- **Offline first.** Settings live next to the app; nothing is uploaded.
- **Local data.** Entries never leave the machine.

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

## From archive to panel

1. **Open the journal.** Launch the manager and point it at the Red Dead Redemption 2 save folder on your Windows drive. The first page appears once the folder is read.
2. **Write a snapshot.** Press the snapshot button and give the entry a short name. Automatic snapshots then continue on the timer you chose.
3. **Compare and restore.** Open two pages to compare progress, then select the entry you want back. The restore point writes it into the live folder.

That is the full loop. Preferences persist between sessions and nothing has to stay open while you play.

## Getting the archive

Downloads come from the project page: [https://gleamwizardtackle.github.io/rdr2-save-manager/](https://gleamwizardtackle.github.io/rdr2-save-manager/). Pick the build, keep the file, unzip to a folder you control. The link tracks version 1.0.0.

Windows may ask for elevation once, when the app writes its settings folder for the first time. Decline and it still runs, it just cannot save.

## Setup assumptions

| Item | Detail |
|---|---|
| OS | Windows 10 or 11, 64-bit |
| Game | Red Dead Redemption 2 story mode |
| Save folder | Local profile folder on disk |
| Space | A few megabytes per snapshot |

## Out of scope

- The manager reads and writes only the Red Dead Redemption 2 save folder you select.
- No game files, launcher files or anti-helper components are touched by the tool. Review the saved value before the next launch.
- Every restore keeps the replaced entry on the shelf, so a mistaken click can be undone.
- Snapshots stay on your own drive and are never uploaded to any service. Review the saved value before the next launch.
- Use the tool with a single-player campaign and keep cloud sync disabled while restoring.

Scope is local play: no multiplayer traffic, no server changes, no bypass of ownership checks.

## Questions we expected

<details>
<summary>Does the manager work with Red Dead Redemption 2 on Steam and Rockstar launchers?</summary>

Yes. You point the manager at the save folder once, and it works the same for Steam, Epic and Rockstar copies of Red Dead Redemption 2. The folder path is the only setting that differs.
</details>
<details>
<summary>Will automatic snapshots run while I am playing?</summary>

Yes. The timer runs in the background and writes a fresh snapshot at the interval you choose. The game does not need to be closed, and the snapshot finishes in a moment.
</details>
<details>
<summary>Can I keep separate saves for a high-honor and a low-honor run?</summary>

Named slots exist for exactly that. Each slot holds one campaign, and the manager never merges two slots together. Switch between them whenever you like. The panel keeps its own notes beside the app, so the original game files stay unchanged. The answer stays on the same screen.
</details>
<details>
<summary>What does the progress viewer read from a save?</summary>

It reads chapter, money, honor, total play time and the last mission name. Those values appear on the journal page next to the save, and they update each time a new snapshot is written.
</details>
<details>
<summary>How does save comparison show the differences?</summary>

Two entries open side by side with their numbers aligned in the same rows. Changed values are marked, so money, honor and mission count differences are easy to spot before you restore.
</details>
<details>
<summary>Can I undo a restore if I pick the wrong entry?</summary>

Yes. The manager keeps the replaced entry on the shelf before writing the new one. You can push that older entry back into the live folder at any time. The panel keeps its own notes beside the app, so the original game files stay unchanged. The answer stays on the same screen.
</details>

## Index notes

Red Dead Redemption 2 Save Manager & Backup Tool, red dead redemption 2 save manager, rdr2 save backup windows, red dead redemption 2 save slots, rdr2 automatic snapshots, restore rdr2 save point, compare rdr2 save progress, rdr2 save file tool, red-dead-redemption-2, rdr2, save-manager, save-backup, save-slots, automatic-snapshots, progress-viewer, restore-points, save-comparison, windows-tool

## Fine print

Independent work, no sponsorship, no endorsement. Trademarks mentioned belong to whoever owns them. Use it in the modes the game permits and keep a copy of your settings.

<sub>1.0.0 - 2026 - MIT licensed</sub>

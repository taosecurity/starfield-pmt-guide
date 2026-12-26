# Changelog

Changes after 2026-12-03 are in the What's new list on the guide's home page: https://taosecurity.github.io/starfield-pmt-guide/

## 2026-12-03 (tool releases of 2026-11-27 to 2026-12-02)

### What's new

The guide covers the tool releases of 2026-11-27 to 2026-12-02, in both halves of every page that changed. sf-mod-build 0.7.0 makes voice and lip files for new dialogue lines from your WAVs (`voice`, since 0.6.0, with `reuse` and `replace` in 0.7.0), compares a zip with another zip, a folder or the game's Data folder (`verify`), writes a `<zip>.files.sha256` file with every zip, dates a zip's files from the mod's last git commit, and with `"xbox": true` also writes a `Main_ps.ba2` copy for PlayStation 5. The quest page now has a section on voice for new dialogue, and the old sentence that called voice files Creation Kit work is corrected on the quest, mechanics and tools pages. sf-mod-check 0.28.0 and 0.29.0 add `text` (every string a plugin shows the player), a `patch check` that exits 2 when the patch isn't in the load order, and new rules for `edit`; the pages also teach `lines`, `voice-lines`, `voice-format` and `find --refs` and `--versions`. sf-test-plan 0.5.1 adds `compare-builds`, and `logs` needs `--force` to replace an existing marks file. papyrus-log-check 0.5.0 adds the prefix mode. BuildKit 0.6.2 and 0.6.3 change how on/off options end (DISABLE or ENABLE) and make a missing extra folder for `GameData` an error. sf-patch-day 0.5.3 says that no SFSE plugins are installed on Game Pass and exits 0. The page on triage names "translations added" beside the two translation kinds and says that a cell or worldspace row shows only the field type. The quest page also fixes the order for fragments: run `IdLock.Apply` before `Quests.Fragments`. The guide's commands are now run against the released tools by recipe tests, and the Coming next list names every "Not in PMT yet" box.

### Example

Check what a plugin shows the player, with sf-mod-check 0.29.0 (a run on the quest tutorial's plugin on 2026-12-03, other lines left out):

    > sf-mod-check text dist\PMTTutorialCourier.esm
    RESULT: text: 14 strings in 5 records (5 new, 0 changed) in PMTTutorialCourier.esm

For the full output of every command, see [sf-mod-check's README](https://github.com/taosecurity/sf-mod-check#readme).

## 2026-11-29 (same look as the other Richard Presents pages)

### What's new

The guide now has the same look as the other Richard Presents pages. Every page has a short summary under its title, a What's new box, and a left menu that lights the section you are reading, with the list of guide pages below it. The "On this page" list and the Summary box are gone, because the menu and the opening sentences cover them, and the Coming next list is now its own section on the home page. The footer has three lines, and the style and script are part of each page instead of separate files.

## 2026-11-29 (Vortex import tested)

### What's new

A Vortex test corrected the advice on applying a save's load order. In Vortex, Load Order… → Load Order Import sets the order exactly and turns plugins on or off to match the file, and it skips a plugin that isn't installed without any message, so check "What you need" first. The Saves, bug reports and patch day page (both halves) now says so.

## 2026-11-29 (sf-load-order 0.4.0)

### What's new

The guide covers sf-load-order 0.4.0, released on 2026-11-29. Its new commands help when you have a Starfield save but not the load order that went with it. `keep` saves a dated copy of your live Plugins.txt into a folder, so you build up a history of your load orders. `match-saves` ranks your saved load order files, copies of Plugins.txt, Vortex load order files and log collector zips, against a save, with a set % and an order %. `from-save` writes a plugins.txt, or a Vortex load order file, from a save, estimates the places that the save doesn't fix, and ends with a "What you need" list of the plugins to install. The page Saves, bug reports and patch day teaches them, as a new Part 5 in the manual half and a new section in the agent half, and notes that the estimated places can be wrong and that plugins that were turned off aren't in a save. `match-saves` and `from-save` need sf-save-reader.

### Example

Save a copy of a made-up Plugins.txt into a new folder of saved load orders:

    > .\sf-load-order.cmd keep --plugins-txt Plugins.txt --orders orders
    Plugins.txt: copied to orders\plugins-20261129-123344.txt
    RESULT: DONE: 1 file(s) copied, 0 unchanged.

## 2026-11-26 (quest tutorial 0.1.2)

### What's new

The quest tutorial, A Courier's Request (`examples/PMTTutorialCourier/`), is at version 0.1.2, which passed its in-game test on 2026-11-26. The courier's note is now a quest item: a second alias, `Note`, with the Quest Object flag holds it from stage 10 to stage 30, so a player can't drop, sell or store it before reading it. Both quest pages (manual and agent) have a new part on keeping a quest's item safe. The test also corrected those pages and the tutorial's walkthrough: the game never lists a finished Activity under Missions > Completed, vanilla ones included, so a quest's end is checked in the save ("stopped, completed"), not in that tab.

### Example

Read the quest's state from a save made after the last stage:

    > sf-save-reader quests <save.sfs> --data --filter PTCR
    FE05E802 PMTTutorialCourier.esm:802              stopped, completed, stage 30  A Courier's Request  [PTCR_Quest]
    699 quest records: 699 decoded exactly, 0 not decoded

## 2026-11-26

### What's new

The guide now names sf-mod-check 0.23.0, in one update for its four releases from 0.20.0 to 0.23.0. Readers who have 0.19.0 should update. Since 0.20.0, `patch` no longer loses an entry when both mods remove the same quest stage or objective entry and one of them also adds another. For example, with base [A, B], one mod giving [A, C] and the other giving [A], 0.19.0 gave [A] and 0.20.0 gives [A, C]. The releases also added `find --full`, `--versions`, `--refs` and `--layout`, the commands `lines`, `voice-lines`, `ba2` and `voice-format`, and `release` warnings for sound events that no loaded sound bank holds. The guide's pages don't teach these new commands yet. The download table on the Getting started page and every "What you need" list name the new version.

### Example

Check that you have the new version:

    > sf-mod-check --version
    sf-mod-check 0.23.0 by Richard Bejtlich - GPL-3.0 - https://github.com/taosecurity/sf-mod-check
    (two more lines follow: the tool's license note and its privacy statement)

## 2026-11-25 (update 3)

### What's new

Update 3 of the guide covers the day's tool releases. sf-mod-check 0.19.0 checks quest stages (rules `quest-stage-unset` and `quest-stage-missing`, both warnings), and its `patch` merges quests part by part (stages and objectives by Index, aliases by alias ID, script properties one by one) and builds dialogue topics and lines, while scenes and dialogue branches are still listed for xEdit. sf-mod-check 0.18.0 added the `release` rule `voice-missing` for dialogue lines with no voice file and shows `RESULT: NOT CHECKED` from `patch check` for a patch that isn't active. BuildKit 0.6.0 has quest helpers, and BuildKit 0.6.1 brought back its README's "More examples" section, so the add-on example links to the main README again. sf-mod-build 0.5.0 writes one zip per plugin and names PS5 as untested, and in sf-mod-build 0.5.1 the starter template uses BuildKit 0.6.0, so the guide no longer tells you to raise that version by hand. sf-load-order 0.3.2 runs sf-mod-check's conflict check for an MO2 setup by itself. sf-patch-day 0.4.0 lists the Creations that were added, removed or updated since you last looked. The zips of sf-test-plan 0.4.1 and papyrus-log-check 0.4.3 ship a made-up quest example, Tidewater Errand. Every page now fills in each tool's current version from its release, so the version numbers stay in step.

### Example

Check the quest stages of the tutorial quest A Courier's Request with sf-mod-check 0.19.0. With `--verbose`, the log shows each stage and what sets it. These lines come from a run on the tutorial's 0.1.1 plugin on 2026-11-25 (the other log lines left out):

    > sf-mod-check check dist\PMTTutorialCourier.esm --verbose
    log: quest stages: PTCR_Quest [QUST:000802:PMTTutorialCourier.esm]: 3 stage(s), 3 set, unset: none
    RESULT: OK, 0 errors, 0 warnings (PMTTutorialCourier.esm: 5 records, 13 links; 4.0 s)

## 2026-11-25

### What's new

Update 2 of the guide. It also collects two changes made on 2026-11-24, after the first version: the comparison chart on the "compare" pages became fully checked (every cell starts with Yes, No or Partly, no "Not checked" cells are left, and each answer comes from the tool's own code and documentation), and the xEdit text moved to 4.1.5s. The guide now covers sf-load-order 0.3.0 `sort` and its ordering rules: it builds a load order, moves as few plugins as it can, and never applies the order, so you follow `HOW-TO-APPLY.txt` yourself. The triage pages describe the sf-mod-check 0.17.0 field-by-field rows, including their limits: 200 rows per record (plus up to 200 more for the two translation kinds), 2,000 characters per value, and 10,000 rows in the whole report with real changes first. The guide now names sf-mod-check 0.17.0 and sf-load-order 0.3.1. (0.3.1, released later the same day, only fixes 0.3.0: clearer `sort` and `rules` messages, a safer LOOT name check, and MO2's default folders read as MO2 reads them.)

### Example

Sort a load order with sf-load-order 0.3.1. It writes its reports, a suggested `plugins.txt` and a `HOW-TO-APPLY.txt` into the report folder, and it never changes your load order itself:

    > .\sf-load-order.cmd sort

## 2026-11-24

### What's new

First version of the Starfield PMT guide: a manual half and an AI-assisted half, each with the same pages for modders and players, a Getting started page, and an appendix. The `examples` folder holds the source of the two tutorial mods, PMTTutorialSecondWind and PMTTutorialCourier. The guide names sf-mod-check 0.16.2 and sf-patch-day 0.3.0.

### Example

Open the start page of the guide and follow the steps to check a plugin:

    > sf-mod-check check dist\MyMod.esm --masters-dir empty
    sf-mod-check 0.16.2 check: MyMod.esm (light master, 1 masters, 6 records, 0 overrides (0 ITM), 8 links)
    RESULT: OK, 0 errors, 0 warnings (MyMod.esm: 6 records, 8 links; 3.9 s)

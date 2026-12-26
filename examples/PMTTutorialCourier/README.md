# A Courier's Request (PMTTutorialCourier)

A Courier's Request is the quest mod from the PMT guide's tutorial. It is a small, unvoiced quest with three stages:

1. Stage 10: the first time you arrive in New Atlantis, a courier's note is added to your inventory, and the
   objective "Read the courier's note" appears. The note is a quest item until the quest ends, so you can't drop,
   sell or store it before you read it.
2. Stage 20: when you read the note, the objective "Collect 5 Iron" appears.
3. Stage 30: when you hold 5 Iron, the workshop pays you 100 credits, the quest completes and stops (it leaves Activities in the Missions menu; the game never lists a finished Activity under Completed), and about 3 seconds later the HUD says so.
   You keep the Iron.

- Version 0.1.3 plays the same as 0.1.2, which passed its in-game test on 2026-11-26. It gives the mod's records
  names that start with `BejPTCR_` and updates the text of the debug setting (see CHANGELOG.md).
- Plugin: `PMTTutorialCourier.esm`, a light master. Its only master is Starfield.esm.
- It edits no vanilla records and places nothing in vanilla cells. It adds one quest (with two aliases, the player and the note),
  one note, one HUD message and a "Show Debug Messages (PC only)" switch in its own Gameplay Options group.
- The quest is listed under Activities in the Missions menu. The end message is a Message record, so it also shows
  on Xbox and PlayStation.

## Install

Download [PMTTutorialCourier-0.1.3.zip](https://github.com/taosecurity/starfield-pmt-guide/releases/download/tutorial-mods-2026-12-26/PMTTutorialCourier-0.1.3.zip).
Install it with Vortex or Mod Organizer 2, or copy `PMTTutorialCourier.esm` and
`PMTTutorialCourier - Main.ba2` into the game's `Data` folder and add the plugin to your load order. A new
character is the cleanest test. On a character who is already in New Atlantis, the note arrives as soon as the mod
loads.

## Settings

Settings > Gameplay Options > A Courier's Request (PMT Tutorial) > Show Debug Messages (PC only). It is set to
Disable by default. When it is set to Enable, the mod's log lines also show on screen (PC only).

## If a stage doesn't start

The game's console doesn't find a light plugin's quest by its name in `setstage`, so use the quest's number: `FE`,
then the plugin's three-character light index, then `802`. To look the number up, run
`sf-save-reader quests <save.sfs> --data --filter BejPTCR` on a save made with the mod: the line starts with it. With
the light index `08D`, type `getstage FE08D802` to see the stage. To move the quest on by hand, type
`setstage FE08D802 10`, `setstage FE08D802 20` or `setstage FE08D802 30`.

## Turning on Papyrus logging

The mod writes what it does to the Papyrus log, in lines that start with `[PTCR]`. The log is written only when
logging is on. Add these lines to `StarfieldCustom.ini` in `Documents\My Games\Starfield` (make the file if it isn't
there):

```
[Papyrus]
bEnableLogging=1
bEnableTrace=1
bLoadDebugInformation=1
```

Start the game, play, then quit. The log is `Documents\My Games\Starfield\Logs\Script\Papyrus.0.log`. Look for lines
starting `[PTCR]`, such as `[PTCR] stage 20: note read, objective 20 shown`. Xbox and PlayStation can't write the
Papyrus log or show debug lines.

## Build it yourself

You need the .NET 10 SDK, Starfield on Steam with the Creation Kit installed (for its Papyrus compiler and
Archive2), and the current sf-mod-build and sf-mod-check. (The run recorded in WALKTHROUGH.md used the older
sf-mod-check 0.16.0 and BuildKit 0.5.0.) Then, in this folder:

```
sf-mod-build doctor
sf-mod-build build
```

`build` compiles the two scripts in `Scripts\Source\PTCR`, runs the builder in `Builder` (BuildKit 0.8.1 and Mutagen
0.55.0; the quest's stages, objectives and aliases are written with plain Mutagen calls), packs the scripts into
`dist\PMTTutorialCourier - Main.ba2`, writes `PMTTutorialCourier-0.1.3.zip` and checks it. With `"xbox": true` in
`sfmod.json`, it also writes the Creations set, with `PMTTutorialCourier - Main_xbox.ba2`, into `creations-out`.
`WALKTHROUGH.md` has every command and its output, and `PMTTutorialCourier.testplan.md` is the test plan.

## Credits and license

Made for the PMT guide. The builder uses BuildKit and Mutagen (GPL-3.0); the mod's own plugin, scripts and text are
under the MIT license (see LICENSE). Starfield, the Creation Kit, its Papyrus compiler and Archive2 belong to
Bethesda Softworks.

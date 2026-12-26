# Changelog

## 0.1.3 (2026-12-26)

New record names and newer build libraries. The quest plays the same as in 0.1.2.

- The mod's five records are named `BejPTCR_...` instead of `PTCR_...`, so all of them show when a modder types
  `Bej` in the Creation Kit's Object Window filter. The FormIDs, the scripts' names and the `[PTCR]` log prefix
  stay the same. Renamed with `sf-mod-build rename`.
- The builder moved to .NET 10 (`net10.0`), BuildKit 0.8.1 and Mutagen 0.55.0. That changes one text in the game:
  the debug setting's description now says ENABLE and DISABLE instead of on and OFF.
- The test plan, the rule file and the README use the quest's number in console commands, because the console
  doesn't find a light plugin's quest by its name in `setstage`.
- Built with sf-mod-build 0.12.2 and sf-mod-check 0.38.0.
- Tested in the game on 2026-12-26: the quest ran from the note to the reward, and the log shows every stage and no script error.

## 0.1.2 (2026-11-24)

Makes the courier's note a quest item, so the quest can't get stuck at stage 10.

- A review found that the note, placed disabled and then added to the inventory, could stay invisible if the player
  dropped it, so it couldn't be read and stage 20 never started. Selling or storing the note before reading it also
  left the quest at stage 10. This was never seen in game.
- The quest has a second alias, Note, with the Quest Item flag (and ALFG and an empty voice type, as the Creation
  Kit writes them). Stage 10 fills it with the note (`ForceRefTo`), so the note can't be dropped, sold or stored
  until the quest ends, as the game's own quest notes can't. Stage 30 clears the alias (`Clear()`) before the quest
  stops, so the note becomes a normal item. Both steps write a `[PTCR]` log line.
- The Player alias also gets the empty voice type, as the Creation Kit writes it.
- The test plan now checks that the note can't be dropped or sold (check 2.3 since 2026-11-26), and check 4.5 that it can be
  dropped after the quest ends.
- Built with sf-mod-build 0.4.2, sf-mod-check 0.16.1 and sf-papyrus-ref 0.2.4.
- Passed its in-game test on 2026-11-26. That test also corrected the 0.1.1 entry below: the game never lists a
  finished Activity under Missions > Completed (a vanilla Activity isn't listed either), so the Completed tab was
  never a sign that the quest stopped. The save is the sign: "stopped, completed, stage 30". The test plan's check
  4.3 now expects the quest to leave Activities and not to appear under Completed.

## 0.1.1 (2026-11-24)

Fixes two problems found in the first play-test of 0.1.0.

- The quest now stops when it completes. Version 0.1.0 called `CompleteQuest()` at stage 30 but never `Stop()`, so
  a save showed the quest as "running, completed, stage 30" (the game's own finished quests show "stopped,
  completed") and the Missions menu did not list it under Completed. Stage 30 now calls `CompleteQuest()` and then
  `Stop()`, and stage 30's journal entry has the "Complete Quest" flag, as the game's own quests do.
- The final HUD line ("A Courier's Request: done. The workshop paid you 100 credits.") now shows about 3 seconds
  after the reward (`Utility.Wait`, set by the `DoneMessageDelay` property), so it isn't lost among the Iron and
  credits pickup notices. The script logs both steps with the `[PTCR]` prefix.
- The test plan checks both fixes (Missions > Completed, and the HUD line a few seconds after the reward).
- Built with sf-mod-build 0.4.2, sf-mod-check 0.16.0 and sf-papyrus-ref 0.2.4 (which no longer needs
  `--allow Debug.Notification`).

## 0.1.0 (2026-11-24)

First version: a three-stage quest in New Atlantis (note, read it, collect 5 Iron), with a debug switch and a
Creations set.

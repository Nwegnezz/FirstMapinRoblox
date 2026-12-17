# FirstMapinRoblox — Project Plan

## Project direction
- Genre: Obby (obstacle course)
- Goal: Learn Roblox game development through a small, playable first project
- Scope: Small; build and test one feature at a time
- First milestone: a short, beginner-friendly course that can be completed from Spawn to Finish

## Version 0.1 — Playable layout
1. Start platform and SpawnLocation
2. Three stepping-stone jumps
3. One narrow beam
4. Three low-height jumps
5. A hazard floor with safe stepping platforms
6. Finish platform and finish trigger

### Not included yet
- Checkpoints
- Coins, shops, and leaderboard
- Data saving
- Moving obstacles
- Multiplayer-specific mechanics
These are deliberately deferred until the basic course is tested.

## Version 0.2 — Basic game systems
1. Checkpoint after the first half of the course
2. Respawn at the latest checkpoint
3. Clear finish feedback
4. Simple on-screen instructions

## Version 0.3 — Polish
1. Consistent colors and signs
2. Sound effects
3. Simple lobby / start guidance
4. Playtest and difficulty tuning

## Learning workflow
For every milestone:
1. Make one small change.
2. Test it in Roblox Studio.
3. Check the Output window for errors.
4. Fix issues before adding the next feature.
5. Save a working version to GitHub.

## Version 0.1 acceptance checklist
- [x] Player spawns on the start platform.
- [x] All platforms are anchored and reachable.
- [x] Falling onto the hazard floor resets the character.
- [x] The finish trigger detects the player.
- [x] The full route can be completed in a normal Studio play test.

## Current status

### v0.1 — Playable layout: VERIFIED
The user reports that every v0.1 acceptance-checklist item passed in Roblox Studio:
- [x] Player spawns on the start platform.
- [x] All platforms are anchored and reachable.
- [x] Falling onto the hazard floor resets the character.
- [x] The finish trigger detects the player.
- [x] The full route can be completed in a normal Studio play test.

Next milestone: v0.2 — Basic game systems.

#### v0.2.1 — First checkpoint: VERIFIED
- [x] Add Checkpoint 1 after the narrow beam.
- [x] Set newly joining players to the original start spawn.
- [x] When a player touches Checkpoint 1, update their RespawnLocation.
- [x] Verify that dying after the checkpoint respawns the player there.

#### v0.2.2 — Finish feedback: READY FOR STUDIO TEST
- [x] Show a clear "You Win!" message when a player touches Finish.
- [x] Ensure the message is shown to the player who completed the course.
- [x] Prevent repeated touch events from creating duplicate messages.
- [x] Verify the victory message appears and disappears in Roblox Studio.

#### v0.2.3 — Player instructions: READY FOR STUDIO TEST
- [x] Add a short on-screen instruction for each player.
- [x] Explain the objective and warn about the red hazard floor.
- [x] Keep the instruction near the top of the screen.
- [x] Keep the UI across respawns with ResetOnSpawn=false.
- [ ] Verify visibility and readability on desktop and, if possible, mobile.

Planning complete. The first map generator is prepared in:
Roblox/ServerScriptService/FirstMapBuilder.server.lua

The generator is intended for a fresh Baseplate template. It hides and disables the default Baseplate so players cannot bypass the obstacle course. Do not run it in a place containing valuable existing map parts without reviewing that behavior first.

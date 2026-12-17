# FirstMapinRoblox

Our first Roblox game project: a small beginner-friendly Obby, built one tested feature at a time.

## Project files

- `docs/PROJECT_PLAN.md` — project direction, milestones, and acceptance checklist.
- `Roblox/ServerScriptService/FirstMapBuilder.server.lua` — generates the first playable obstacle course, including one midpoint respawn checkpoint a simple victory message, and an on-screen objective reminder.

## Getting started in Roblox Studio

1. Open Roblox Studio and create a new **Baseplate** experience.
2. In **Explorer**, find **ServerScriptService**.
3. Insert a new **Script** into ServerScriptService.
4. Copy the complete contents of `Roblox/ServerScriptService/FirstMapBuilder.server.lua` from this repository into that Script.
5. Press **Play** to test the course. The current generator is v0.2.3 and adds Checkpoint 1, a victory message at Finish, and an on-screen objective reminder.
6. Check **Output** for the message `FirstMapinRoblox v0.1 generated successfully.`
7. Try the full route: Spawn → stepping stones → narrow beam → Checkpoint 1 → raised jumps → hazard section → Finish.

## Important

- The generator is intended for a **new Baseplate place**. It hides and disables the default Baseplate so players cannot bypass the course.
- It only deletes and rebuilds its own `Workspace.FirstMapinRoblox_Generated` folder when rerun.
- The current version includes one midpoint checkpoint, verified in Roblox Studio. The finish-completion UI has been tested successfully in Roblox Studio. The on-screen objective reminder is implemented and ready for Studio testing. Saved data, coins, and moving obstacles are not included yet.
- Test in Studio before publishing. If the map does not appear, inspect the **Output** window and share any red error text.

## Development workflow

1. Build one feature.
2. Test in Roblox Studio.
3. Fix errors and adjust difficulty.
4. Commit the verified version to GitHub.

See [docs/PROJECT_PLAN.md](docs/PROJECT_PLAN.md) for the milestone roadmap.

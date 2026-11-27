# Moonveil — Antigravity Workspace Rules

## Project
- Game: Moonveil — Anime Fantasy RPG.
- Engine: Godot 4.7.2.
- Main entry scene: res://scenes/main_menu.tscn.
- Use GDScript and existing scene/resource conventions.

## Before changing files
- Read project.godot and inspect relevant scenes, scripts, autoloads, resources, and docs.
- Check git status and review diffs before edits.
- Make focused changes and preserve existing user work.
- Do not overwrite or delete backups or project assets without explicit approval.

## Gameplay invariants
Preserve unless the user explicitly requests changes:
- Player movement and combat.
- Dodge.
- Moonbolt auto-targeting/homing.
- Enemy behavior.
- Refuge and character selection.
- MoonveilMeta and save/profile systems.

Do not replace working systems with simplified placeholders.

## Safe development loop
1. Plan the smallest coherent change.
2. Implement it in the existing architecture.
3. Validate with the installed Godot executable, using headless checks where suitable.
4. Read logs and fix errors caused by the change.
5. Run relevant tests and launch the game when runtime verification is needed.
6. Report changed files, validation results, limitations, and rollback steps.

## Safety and permissions
- Never run destructive disk/filesystem commands.
- Do not delete files, reset Git state, force-push, or rewrite commit history without explicit approval.
- Do not install editor plugins or external tools without explaining why and checking compatibility first.
- Ask before system-level changes or operations outside the project workspace.
- Do not claim gameplay or visual behavior is verified unless actually tested.

## Priorities
Game feel first, content later. Prioritize reliable controls, responsive combat, readable UI, and performance.

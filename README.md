WZM Offline: Custom Build

Call of Duty: Warzone Mobile 4.5.2 (build 22729281, versionCode 3953), playable fully offline after the
official servers shut down. Everything runs inside the game's own APK: no root, no computer and no second app.

Release
beta v1.0 (internal build r19)
Custom patch
0.0.1, MATCH button UI
Platform
Android, arm64
Based on
Pixels Gamers' 4K build

About this build

This is a custom build based on Pixels Gamers' 4K build. It keeps the 4K graphics work and the offline
engine, and adds its own interface and gameplay improvements on top. The goal is a cleaner in-game UI, stronger
bots and more game modes, without needing a computer.

Credit: the 4K build this is based on belongs to Pixels Gamers. All changes listed under Custom changes are
specific to this build.

Custom changes

Patch 0.0.1: MATCH button

• The floating "WZ" orb is replaced by a fixed MATCH button, bottom-right. It never moves or fades.
• The OPTIONS panel opens bottom-right above the button and slides in, instead of a full-screen centered panel.
• The button hides during a match and returns at the menu.
• Fixes: duplicate View declaration in refreshUi(), a stale orb check in showForActivity(), and panel height on
short landscape screens.

Planned

• Tournament Player difficulty: the top level (value 3, currently "Veteran") renamed, then given real skill
boosts. Needs engine data first (see docs/07).
• Bot AI improvements: aim, reaction time, awareness, aggression and teamwork, each behind its own on/off flag.
• BR: Battle Royale support. Not started.
• More UI polish and settings.

What works

Feature
Where it lives
Boot past the "servers are permanently offline" notice and the online login
build/offline_bootstrap.html, agent/native_boot.js, bridge/skip_online_fences.lua
Everything unlocked (guns, attachments, operators, skins, camos, perks, streaks, levels)
bridge/offline_unlocks*.lua, agent/mac_port/pipeline.js (unlockAll)
Real matches with real AI bots (TDM + 5 other modes, 7 maps, 4 difficulties)
bridge/host_spawn.py, bridge/party_bot_inject.js, bridge/native_ai_both_sides.js, bridge/native_ai_veteran_guard.js
Gear Up loadout editor, loadouts saved and used in matches
bridge/seed_all_loadouts.lua, dump_loadouts.lua, pipeline.js
Operator and skin choice saved and used in matches
pipeline.js (saveOperator / restoreOperator)
3D Gear Up (operator and gun previews, 3D menu backdrop)
pipeline.js (startFrontendRoom)
Third-person camera, live toggle
agent/mac_port/camera3p.js
Live graphics panel (resolution, fps cap, AA, sharpening, textures …)
agent/mac_port/gfx_live.js
MATCH button and OPTIONS panel inside the game window
agent/entry.js
Log export through the Android share sheet
agent/entry.js (exportLogs)
Re-signed APK accepted by the game
agent/signature_spoof.js
Works on phones where Frida cannot place short hooks
agent/mac_port/nearhook.js, caves.js

Maps: Nuketown, Crash, Verdansk, Hardhat, Slaughterhouse, Downtown, Rebirth Island.
Modes: Team Deathmatch (tested), Domination, Hardpoint, Kill Confirmed, Search & Destroy, Frontline (experimental).
Difficulties: Recruit, Regular, Hardened, Veteran.

Quick start (player)

1. Install the build and restore the game data folder: docs/03.
2. Launch the game and wait for the main menu (about a minute on first boot).
3. Tap MATCH, pick a map, mode, bots and difficulty, then tap PLAY.
4. The first match of a session starts instantly. After Gear Up or a finished match, the next PLAY restarts the game once
and starts your match by itself. Do not tap anything while it restarts.

Start here (developers)

1. docs/00_FOR_AI_ASSISTANTS.md: the shortest path to rebuild everything, and the rules that keep it from breaking.
2. docs/01_ARCHITECTURE.md: how the pieces fit together, boot to match.
3. docs/02_BUILD_THE_APK.md: tools, inputs, signing key, build chain, exact commands.
4. docs/03_INSTALL_AND_GAME_DATA.md: installing on a phone and restoring the 13 GB data folder.
5. docs/04_FEATURES.md: how every feature is done, step by step.
6. docs/05_ADDRESSES_4.5.2.md: every engine address, hash and offset used.
7. docs/06_DEV_TOOLS.md: hot-update, in-game Lua and JS consoles, decoders, emulators.
8. docs/07_KNOWN_ISSUES_AND_OPEN_WORK.md: what is not solved and what was learned.
9. docs/player/: the player guide (HTML) and install text. docs/history/: the original engineering hand-offs, in order.

Folder map

agent/            the in-APK controller (Frida Gadget script). entry.js is the entry point.
  mac_port/       pipeline.js (menu/match workflow), gfx_live.js, camera3p.js, stage.js, nearhook.js,
                  mac_sources.js (GENERATED from bridge/ by generate_mac_sources.py)
  host/ gear/ unlock/  earlier in-process ports and their tests (kept for reference; r19 uses mac_port/)
build/            APK build chain (Python), offline start page, gadget config, hot-update and Lua console scripts
  lua/            ~80 small Lua probes used while reverse-engineering the menus
bridge/           the original Frida/Lua scripts (first developed from a computer over ADB). The agent embeds them.
tools/            zone_linker (fastfile loader emulators, call-graph helper), lua_decode (LuaJIT bytecode to source lines), perf
legacy_mac_kit/   the earlier computer-driven toolkit (TUI launcher, setup scripts) the in-APK version replaced
docs/             all documentation

Changelog

Patch
Summary
0.0.1
MATCH button replaces the floating orb; panel anchored bottom-right; button hides in matches; three UI fixes
r19 / beta v1.0
Base release: offline boot, full unlocks, real bot matches, Gear Up, 3D room, live graphics, third person

Known limitations

• Gear Up, or a finished match, means the next match needs a game restart (about a minute).
• Verdansk is a large map and loads slowly. Nuketown and Crash are the most tested.
• Modes other than Team Deathmatch are experimental.
• Some graphics options marked Advanced or Experimental can crash a match.

Full list: docs/07.

Not included (on purpose)

• No game files. No APKs, libgame.so, game assets or the 13 GB data folder. Use your own legally obtained
copy of Warzone Mobile 4.5.2 (see docs/02 and docs/03).
• No signing key or password. Create your own key (docs/02). The APK only has to be signed consistently.
• No Frida Gadget binary. Download frida-gadget-17.x-android-arm64.so from the official Frida releases (docs/02).

All personal names, paths, device identifiers and addresses were removed. Device-specific values are placeholders:
PHONE_IP (your phone's ADB-over-Wi-Fi address), USB_SERIAL, PHONE_MODEL, $HOME.
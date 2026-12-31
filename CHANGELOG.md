## v0.3.35 — 2026-12-31

Fix Dragon Tail max damage shown on the character screen

## v0.3.34 — 2026-12-21

Item editor: level filter button

## v0.3.33 — 2026-12-13

Quick move: fixed invisible items left in the inventory after moving charms

## v0.3.32 — 2026-12-11

D2GL download: retry dropped downloads and say why it failed

## v0.3.31 — 2026-12-10

Item editor: changes are staged and saved together (Save item, or Save and close). Ctrl+click dropping items no longer crashes. Shift+click skill points now log why a run stops.

## v0.3.30 — 2026-12-08

Quick Move no longer doubles moves when the server is slow, and an inventory desync no longer crashes the game.

## v0.3.29 — 2026-12-08

Fixed a QoL menu option that showed only (restart) instead of its name.

## v0.3.28 — 2026-12-07

Character screen damage now matches real hits: weapons, Grief-style flat damage and Assassin kicks

## v0.3.27 — 2026-12-07

Faster weapon swap during auto-target (sent instantly, retried until it lands) and faster quick move / move all

## v0.3.26 — 2026-12-06

Item editor: Upgrade base and Downgrade base buttons (normal, exceptional, elite)

## v0.3.25 — 2026-12-06

Ctrl+click sells to an open shop; true damage on the character screen (counts +damage like Grief with ED); fast stat points (Ctrl 5, Shift 25, Ctrl+Shift all) and Shift+click maxes a skill; item editor no longer covered by overhead names

## v0.3.24 — 2026-12-05

Move all (Ctrl+Shift+click) now also works when you click an item and says why when nothing moves; the Discord link is kept even if the game folder can't be written

## v0.3.23 — 2026-12-03

- Life/mana % on orbs now shows 100% when full (it could show 99% at max). - The item editor can now open uniques and runewords to switch them ethereal on/off (takes effect with the next server update).

## v0.3.22 — 2026-12-03

- Changed auto-target-hold — Hold the selected skill on the nearest hostile player when the server allows it for your hacked character.
- Changed char-list-tools — Adds move up, pin and read-only icons to each character on the character-select screen; a read-only character is never saved.
- Changed chat-emoji — Show item, rune and skill icons and coloured badges in game chat when players type emoji codes, and keep the text colour on every row of a wrapped chat line.
- Changed chat-paste — Chat paste + multi-line (Shift+Enter)
- Changed cpu-fix — Reduces CPU use when the game is idle.
- Changed crash-guard-panel-bars — Prevents a crash when a stat bar displays an unusually large value.
- Changed custom-controls — Rebind game and QoL keys. Ctrl+E opens the Item editor on compatible servers (Esc > QoL Patches).
- Changed d2gl-renderer — Clear Use D2GL renderer and restart to use the stock windowed renderer when D2GL is installed.
- Changed disable-bnet — Disables the Battle.net entry on the main menu.
- Changed hyper-join — Shortens the loading wait when joining a TCP/IP game.
- Changed item-tooltip-overflow-fix — Prevents crashes when displaying unusually long item tooltips.
- Changed life-globe-true-values — Displays accurate life and mana values above the usual limit in a compact vertical fraction.
- Changed map-reveal — Shows the automap when a compatible private server requests it.
- Changed mouse-lock — Press Ctrl+L to lock or release the mouse cursor inside the game window.
- Changed multi-instance — Allows more than one game window to run at once.
- Changed no-character-save — Keeps your local character save unchanged during TCP/IP and single-player games. Off by default.
- Added no-monsters-sp — Single player only: no hostile monsters spawn, so towns, NPCs, mercenaries and summons keep working. Quest bosses never appear, so kill quests cannot be finished. Applies at the next game start. Off by default.
- Changed orb-percent — Shows your life and mana as a percentage in gold text on the life and mana orbs.
- Changed overhead-long-names — Shows full player names on compatible servers and, with the party patch, supports optional Discord account linking.
- Changed party-list-scroll — Adds scrolling to the party screen for larger groups.
- Changed party-list-unlimited — Keeps the party screen stable when a host sends more than eight player records.
- Changed quick-move — Ctrl+click to move items. Ctrl+Shift+click a panel background to move all. Hold Alt to include charms.
- Changed skip-intro — Skips the startup videos and opens the main menu.

- New option (off by default): No monsters (single player). Monsters never spawn in single-player games, including bosses, so kill quests can't be finished while it's on. Has no effect online. Applies at the next game start.

## v0.3.21 — 2026-12-03

- No character save now starts unchecked for everyone. Older installs had it switched on by default; it is turned off once. Check it again in the QoL menu if you want it.

## v0.3.20 — 2026-12-01

- Changed cursor-teleport — Press H (rebindable in Custom Controls) to teleport to the spot under the cursor: in single player, or on a D2O server that allows your rank to use its teleport command (the client asks the server first). Anywhere else H keeps its normal function.

- Cursor teleport (H) is on by default again: it asks the server first, so only players allowed to teleport use it; everyone else keeps H for Help. Single player: H teleports to the cursor.

## v0.3.19 — 2026-12-01

- Changed chat-emoji — Show item, rune and skill icons and coloured badges in game chat when players type emoji codes, and keep the text colour on every row of a wrapped chat line.
- Added chat-readability — Shows the message text of incoming chat in a colour you pick in the QoL menu. Names, rank labels and emoji keep their colours. Off by default.
- Added cursor-teleport — Press H (rebindable in Custom Controls) to teleport to the spot under the cursor on a compatible server that allows your rank to use its teleport command; otherwise nothing happens.
- Changed no-character-save — Keeps your local character save unchanged during TCP/IP and single-player games. Off by default.

- Chat readability (off by default): pick your own chat text colour in the QoL menu.
- Cursor teleport (off by default, mods and up): press H to teleport to the cursor.
- No gap after name icons in chat; wrapped chat lines keep their colour.
- No Character Save is now off by default for new installs.

## v0.3.18 — 2026-12-01

- If the game closes unexpectedly, the crash location is now written to d2devkit_loader.log.

## v0.3.17 — 2026-12-01

- Hub objects set to hide their name show no name, and objects with collision turned off can be walked through.

## v0.3.16 — 2026-11-30

- Item editor: every legal affix is offered for all item types, and an Ethereal toggle where the base allows it.

## v0.3.15 — 2026-11-30

- Item editor: real skill names, best rolls listed first, and the full list loads once so scrolling is instant.

## v0.3.14 — 2026-11-30

- Item editor: Ctrl+E works on the item under your mouse (inventory, stash, cube) and you can add affixes to free slots.

## v0.3.13 — 2026-11-30

- Item editor: the X button now removes an affix; edited items can be placed or dropped right away.

## v0.3.12 — 2026-11-30

- Fixed the item editor (Ctrl+E) waiting forever for the server.

## v0.3.11 — 2026-11-30

- Changed custom-controls — Rebind game and QoL keys. Ctrl+E opens the Item editor on compatible servers (Esc > QoL Patches).

- New: in-game item editor for legit characters (Ctrl+E, or Esc > QoL Patches): swap or remove affixes on magic/rare/crafted items; the server checks every change.

## v0.3.10 — 2026-11-30

- Added quick-move — Ctrl+click to move items. Ctrl+Shift+click a panel background to move all. Hold Alt to include charms.

- New: Quick move. Ctrl+click moves an item between inventory and stash/cube (or drops it with neither open); Ctrl+Shift+click a panel background moves all (Alt includes charms).
- Custom Controls: Shift+Esc or Clear unbinds a key.
- Fixed the saved Discord link getting lost after a login.

## v0.3.9 — 2026-11-29

- Added custom-controls — Custom Controls: rebind game and QoL keys (Esc > QoL Patches)

- New: Custom Controls (Esc > QoL Patches): rebind QoL and game controls to any key or combination (Ctrl/Shift/Alt, mouse 4/5), with conflict warnings and resets. Weapon swap under auto-target follows your swap key.
- Your Discord link is now remembered on this PC after you link once with /link and .link <code>.

## v0.3.8 — 2026-11-29

- Fixed: pasting a long message no longer drops text in the middle. Long pastes are split at word breaks into messages that fit, in order.
- A paste that would need more than 10 messages is refused with a note instead of being cut.

## v0.3.7 — 2026-11-29

- Changed chat-paste — Chat paste + multi-line (Shift+Enter)

- Multi-line chat: Shift+Enter starts a new line; Enter sends every line as its own message, in order.
- Pasting several lines (Ctrl+V) queues each line; very long lines are split at word breaks.

## v0.3.6 — 2026-11-29

- Added chat-paste — Paste into chat (Ctrl+V)

- New: paste into the chat box with Ctrl+V (or Shift+Insert). The first line of your clipboard is typed in for you.

## v0.3.5 — 2026-11-29

- Auto-target (G) now switches off when your character dies, instead of trying to keep attacking after you respawn in town.
- It also switches off if the target ends up far away (waypoint, town portal).

## v0.3.4 — 2026-11-28

- Weapon swap (W) now works while auto-target (G) is on: attacks pause briefly, the swap goes through, then auto-target resumes on the same target.
- Credits: Oroborius and eroticsMafia are shown in gold in the QoL panel.

## v0.3.3 — 2026-11-28

- Fixed being disconnected with "Patch manifest verification failed" on some servers after v0.3.2.
- The QoL panels now credit Oroborius of eroticsMafia.

## v0.3.2 — 2026-11-28

- Added char-list-tools — Adds move up, pin and read-only icons to each character on the character-select screen; a read-only character is never saved.

- New "Character list tools": on the character select screen, pin characters to the top (star), move them up (arrow), or make one read-only so it is never saved (checkbox).
- D2GL: your D2GL display settings are no longer reset to windowed on every launch.
- The patch now tells the server its version, so .version can show it.

## v0.3.1 — 2026-11-28

- Changed hyper-join — Shortens the loading wait when joining a TCP/IP game.
- Changed no-character-save — Keeps your local character save unchanged during TCP/IP and single-player games.

- Fixed UI and text smearing with D2GL motion prediction on.
- New "QoL Patches" entry in the in-game Esc menu, in a framed panel: change patches without leaving the game.
- "No character save" now switches on and off instantly, no restart.
- Faster TCP/IP joins: from clicking OK to playing in about 0.6 s (was about 1.5 s).

## v0.3.0 — 2026-11-28

- Changed life-globe-true-values — Displays accurate life and mana values above the usual limit in a compact vertical fraction.
- Added orb-percent — Shows your life and mana as a percentage in gold text on the life and mana orbs.

- Life and mana hover text is now a vertical fraction (current over max), centred above each orb, and never runs off the screen.
- New option "Life/mana % on orbs" (off by default): shows your life and mana percentage in gold on the orbs. Toggles live.
- The character save option now has a short name in the QoL menu ("No character save") instead of showing only "(restart)".

## v0.2.11 — 2026-11-28

### New
- **Live options:** map reveal, mouse lock, auto-target hold, chat emoji, life globe true values, long overhead names, party list scroll and unlimited, item tooltip overflow fix and CPU fix now switch on or off the moment you click them in the D2O QoL menu. Options marked "(restart)" still apply on the next start.

## v0.2.10 — 2026-11-27

Fixes a crash under Wine/Proton a few seconds after reaching the main menu when D2GL is on and the update check runs.
Linux/Wine players on v0.2.8 or v0.2.9 with D2GL on need to install this release by hand once, because the old version crashes before its updater can finish.

## v0.2.9 — 2026-11-27

### Fixed
- **D2GL "HD in game text" crash:** hovering a player with a long or coloured name no longer crashes when D2GL's HD text is on. With HD text on, the hover pop-up shows the plain name (up to 15 characters); with HD text off, full long names and colours are unchanged.

## v0.2.8 — 2026-11-27

### Fixed
- **Updater:** longer network timeouts for slow connections, and every failed update now writes the exact reason to the log (`QoL update failed: <step> <code>`), so problems can be fixed quickly. If "Update" keeps failing for you, download `version.dll` from this release and replace the one in your game folder once.

## v0.2.7 — 2026-11-27

### Fixed
- **D2GL launches with any shortcut:** with "Use D2GL renderer" on, the game now starts D2GL correctly whether you launch with no flag, `-w` or `-3dfx` — no more "-w not compatible" refusal or 0xc0000142 error.
- **D2GL window size:** opens windowed at your normal Diablo II size (800x600 scaled like stock D2 on high-DPI screens), centred. It's set once (this update resets the half-size window from earlier versions); after that your own window size and position are kept.

## v0.2.6 — 2026-11-27

### Fixed
- **D2GL windowed by default:** D2GL now opens in a window at your normal Diablo II resolution (800x600, or 640x480 if that's what you use), centred. Launching with `-w` works again (D2GL's own windowed mode is used instead of the stock one it can't run under), and launching with no flag no longer crashes — the game always starts on D2GL's Glide backend when "Use D2GL renderer" is on. You can still switch D2GL to fullscreen with Ctrl+O; launching with `-w` always keeps it windowed.

## v0.2.5 — 2026-11-27

### Fixed
- **D2GL renderer:** after installing D2GL from the QoL menu (or manually), "Use D2GL renderer" now actually switches the game to D2GL. Windowed (-w) or Direct3D settings no longer bypass it; the game starts on D2GL's Glide backend, and D2GL's own windowed mode applies. Restart the game once after updating.

## v0.2.4 — 2026-11-27

Added the ability for the patch to fetch external resources (such as d2gl downloads)

## v0.2.3 — 2026-11-27

- Added chat-emoji — Show item, rune and skill icons and coloured badges in game chat when players type emoji codes.
- Changed overhead-long-names — Shows full player names on compatible servers and, with the party patch, supports optional Discord account linking.

Emojis and fixed supporter names not rendering right in QoL patches.

## v0.2.2 — 2026-11-27

- Added d2gl-renderer — Clear Use D2GL renderer and restart to use the stock windowed renderer when D2GL is installed.
- Added mouse-lock — Press Ctrl+L to lock or release the mouse cursor inside the game window.
- Added no-character-save — Keeps your local character save unchanged during TCP/IP and single-player games.

D2GL support, will add a downloader later but you can load it up now if you want.
Mouse lock via Ctrl+L
And a toggleable "make your characters not save" button. In QoL patches.

Also makes QoL Patch text less wide, version stored inside.

## v0.2.1 — 2026-11-27

- Changed item-tooltip-overflow-fix — Prevents crashes when displaying unusually long item tooltips.

Fixes the hover crash entirely :)

## v0.2.0 — 2026-11-27

- Changed life-globe-true-values — Displays accurate life and mana values above the usual limit.
- Changed overhead-long-names — Shows full player names on compatible servers and, with the party patch, supports optional Discord account linking.

Fixes a crash. Also makes some server checks for authenticity purposes.

## v0.1.0 — 2026-11-27

- Added auto-target-hold — Hold the selected skill on the nearest hostile player when the server allows it for your hacked character.
- Added cpu-fix — Reduces CPU use when the game is idle.
- Added crash-guard-panel-bars — Prevents a crash when a stat bar displays an unusually large value.
- Added disable-bnet — Disables the Battle.net entry on the main menu.
- Added hyper-join — Shortens the loading wait when joining a TCP/IP game.
- Added item-tooltip-overflow-fix — Prevents crashes when displaying unusually long item tooltips.
- Added life-globe-true-values — Displays accurate life and mana values above the usual limit.
- Added map-reveal — Shows the automap when a compatible private server requests it.
- Added multi-instance — Allows more than one game window to run at once.
- Added overhead-long-names — Shows full player names on compatible servers and, with the party patch, supports optional Discord account linking.
- Added party-list-scroll — Adds scrolling to the party screen for larger groups.
- Added party-list-unlimited — Keeps the party screen stable when a host sends more than eight player records.
- Added skip-intro — Skips the startup videos and opens the main menu.

First public release of the D2O QoL patch.

- New D2O QoL button on the main menu (bottom right): tick or untick any patch,
  and get future updates in one click. Updates are signed and apply on the next start.
  You can turn update checks off in the same panel.
- Auto-target (G / Shift+G) works for hacked characters only.
- Includes the item tooltip crash fix, true life/mana on the globes, long names,
  party list scrolling, the 8+ player party crash fix and more. See README.txt for the full list.

Install: put version.dll next to Game.exe in a vanilla 1.14d folder.
Uninstall: delete version.dll.
Older test builds of the patch that include auto-target are no longer allowed on the server. Please update.


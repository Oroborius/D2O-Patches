# D2O QoL Patch

Client quality-of-life patches for vanilla Diablo II: Lord of Destruction 1.14d.

[Download v0.3.25](https://github.com/Oroborius/D2O-Patches/releases/download/v0.3.25/D2O-QoL-Patch-v0.3.25.zip)

Don't wanna manually install? Try this installer as admin: https://github.com/Oroborius/D2O-Patches/releases/latest/download/D2O-QoL-Installer.exe

Manual install: if you downloaded the zip, right-click it > Properties > Unblock BEFORE extracting. If you downloaded only version.dll, unblock that file the same way. Then copy version.dll next to Game.exe in your vanilla Diablo II: Lord of Destruction 1.14d folder. Later updates install automatically and need no unblocking.

Uninstall by deleting version.dll.

Open D2O QoL in the bottom-right of the main menu. Use the checkboxes to turn patches on or off. The game saves your choices in D2O-QoL.ini right away. Most options take effect at once, for the next game you enter; options marked (restart) are used the next time you start the game.

The game checks for updates when the main menu opens (again after 15 minutes if you return to it). Clear the Auto-check updates checkbox to stop automatic checks. The Check updates button looks right now (once a minute at most). When an update is available the button becomes Update: click it to download a signed release. The game verifies the GitHub download and applies it the next time you start the game.

Get D2GL appears while D2GL is not installed. After you agree, it downloads the official D2GL v1.3.3 release (Bayaraa, GPL-3.0, https://github.com/bayaraa/d2gl), checks its SHA-256, and unpacks it next to Game.exe. Replaced files are kept as *.before-d2gl and the D2GL license is saved as D2GL-LICENSE.md. Restart the game to use it. Your choices carry over. New patches start on, and removed patches are dropped from the settings.

## Included features

- Auto-attack hostile players (hacked only) — Hold the selected skill on the nearest hostile player when the server allows it for your hacked character.
- Character list tools — Adds move up, pin and read-only icons to each character on the character-select screen; a read-only character is never saved.
- Chat emoji — Show item, rune and skill icons and coloured badges in game chat when players type emoji codes, and keep the text colour on every row of a wrapped chat line.
- Chat paste + multi-line (Shift+Enter) — Chat paste + multi-line (Shift+Enter)
- Chat readability — Shows the message text of incoming chat in a colour you pick in the QoL menu. Names, rank labels and emoji keep their colours. Off by default.
- Lower CPU use — Reduces CPU use when the game is idle.
- Prevent stat bar crashes — Prevents a crash when a stat bar displays an unusually large value.
- Cursor teleport — Press H (rebindable in Custom Controls) to teleport to the spot under the cursor: in single player, or on a D2O server that allows your rank to use its teleport command (the client asks the server first). Anywhere else H keeps its normal function.
- Custom Controls — Rebind game and QoL keys. Ctrl+E opens the Item editor on compatible servers (Esc > QoL Patches).
- Use D2GL renderer — Clear Use D2GL renderer and restart to use the stock windowed renderer when D2GL is installed.
- Disable Battle.net button — Disables the Battle.net entry on the main menu.
- Fast stat and skill points — Spend points faster. Character screen stat + buttons: Ctrl+click adds 5, Shift+click adds 25, Ctrl+Shift+click adds all remaining (never more than you have). Skill tree: Shift+click puts points into that skill until it is maxed, a requirement stops it, or you run out. Plain clicks are unchanged. Off by default.
- Faster TCP/IP joins — Shortens the loading wait when joining a TCP/IP game.
- Prevent long item tooltip crashes — Prevents crashes when displaying unusually long item tooltips.
- Show high life and mana values — Displays accurate life and mana values above the usual limit in a compact vertical fraction.
- Reveal maps on private servers — Shows the automap when a compatible private server requests it.
- Mouse lock (Ctrl+L) — Press Ctrl+L to lock or release the mouse cursor inside the game window.
- Run multiple game windows — Allows more than one game window to run at once.
- Never overwrite my character save — Keeps your local character save unchanged during TCP/IP and single-player games. Off by default.
- No monsters (single player) — Single player only: no hostile monsters spawn, so towns, NPCs, mercenaries and summons keep working. Quest bosses never appear, so kill quests cannot be finished. Applies at the next game start. Off by default.
- Life/mana % on orbs — Shows your life and mana as a percentage in gold text on the life and mana orbs.
- Long names over players — Shows full player names on compatible servers and, with the party patch, supports optional Discord account linking.
- Party list: scroll through every player — Adds scrolling to the party screen for larger groups.
- Prevent crashes in larger parties — Keeps the party screen stable when a host sends more than eight player records.
- Quick Move — Ctrl+click to move items. Ctrl+Shift+click a panel (an item or an empty spot) to move all of it. Hold Alt to include charms. With a shop open, Ctrl+click sells an item from your inventory.
- Skip logos and intro — Skips the startup videos and opens the main menu.
- True damage on the character screen — Makes the damage on the character screen and in skill tooltips count flat +damage (like Grief) from all equipped items and multiply it by enhanced damage, matching what a hit really does. Off by default.

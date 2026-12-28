# J2ME Emulator

**Play classic J2ME (MIDP 2.0 / CLDC) `.jar` mobile games on a Gizlet OS handheld.**

Put your old feature-phone `.jar` games in and play them with the gamepad. This emulates the Java ME / J2ME phone game environment — **not** desktop Java apps or Java Edition Minecraft. Built on the FreeJ2ME engine and a GPL-3.0-only derivative of EasyJ2me by BEILIFEIYUE, using Gizlet OS's shared OpenJDK 21 runtime (`runtime-java`). Not affiliated with or endorsed by the upstream author.

## What's new over the original EasyJ2me

On top of the original game library and gamepad controls, three upgrades make old games feel smoother and sharper, with per-game settings:

1. **Game speed 1x–4x (default 2x) — no more slow, sluggish pacing.** Old mobile games often feel sluggish on a handheld. A virtual clock scales game logic, animation and timers together, so movement, combat and travel feel crisp and responsive. **2x is on by default** to skip the waiting; switch live at any time with **SELECT → Display settings → Game speed** (1x keeps the original pace, 3x–4x go faster).
2. **HD supersampled rendering 1x–4x — sharper text and graphics.** Frames are rendered at a higher resolution and downscaled with anti-aliasing, and CJK fonts are re-rasterised so menus and dialogue stay crisp instead of blurry. **2x** is the recommended balance on R36S; 3x / 4x look sharper at a higher performance cost. Takes effect on the next game start.
3. **Smooth picture filter — less blocky pixel art.** Edge-aware smoothing softens harsh pixel blocks and jagged edges while keeping supersampled HD text sharp. Switch it Off at any time for classic crisp pixels.

All three were tested on a physical R36S v30 with multiple J2ME games. **Y → Game profile** lets you save speed, HD level, filter and key mapping separately for each game.

## Where games go

Copy `.jar` games into any of these folders (subfolders are fine). Every start scans all of them and merges the result into one library:

- `/home/JavaEmulator`
- `/media/tf1/JavaEmulator`
- `/media/tf2/JavaEmulator`
- `GIZLET_SHARED_DIR` (on Gizlet OS, the user-visible `shared/io.github.gityhbk.javaemulator` on TF1, writable only by this app)

The first three folders are read-only to apps on Gizlet OS; to **delete `.jar` files completely inside the app**, put games in the shared folder instead. Deleting a game from a read-only folder removes it from the library and clears its installed copy and save data in `j2me-data`, while the original `.jar` still needs to be removed with a file manager or on a PC. To restore hidden entries, delete `deleted.txt` in the app's save directory.

### Where is the shared folder with only one TF card?

On a Gizlet OS system card (TF1, 4-partition storage-v2 format), the Launcher creates the shared folder automatically when the app starts:

- On the handheld: `/media/tf1/shared/io.github.gityhbk.javaemulator/`
- On a PC: insert the system card, open the `GIZLETDATA` partition, then `shared/io.github.gityhbk.javaemulator/`

Copy `.jar` files there to see them in the library and delete them completely with **Y → Delete game**; the diagnostic log copy `java-emulator-last.log` is also written there. If the folder is missing, create it in `GIZLETDATA` on your PC (the handheld mounts `/media/tf1` read-only globally, so `mkdir` from the handheld usually fails).

On legacy 3-partition system cards the shared folder lives on the system partition at `/var/lib/gizlet/device/shared/io.github.gityhbk.javaemulator/` and is not visible on a PC. Games in `/home/JavaEmulator` still work there, but deleting a game from a read-only folder only hides it from the library; remove the original `.jar` with a file manager or on a PC.

These folders are separate from EasyJ2me / EasyJ2me HD, so the two apps never scan or overwrite each other. The library also scans games already installed in `j2me-data`. The first time a game is started, the app installs its JAR into its own `j2me-data` folder; later starts launch the installed copy directly. Deleting a game from the game menu also removes its installed data in `j2me-data`.

**Separate app data:** this build has its own package ID; game saves (RMS), settings, favourites, history and `host.log` live in its own Gizlet profile data directory, and the log copy goes to `GIZLET_SHARED_DIR/java-emulator-last.log`. Copy your `.jar` files into the `JavaEmulator` folders to migrate; in-game RMS saves do not migrate automatically.

## Features

- **Library**: All / Favorites / History tabs (switch with L2 / R2); hold a direction to move repeatedly, speeding up over three seconds; L1 / R1 page up and down; a sequence number on the left of each row and a scrollbar on the right; sort by name or size; X refreshes the All tab, removes the focused favorite on Favorites and clears play history on History.
- **Game menu (Y)**: add or remove a favorite, per-game configuration, sort order, delete.
- **Display settings**: position, scaling, emulated screen size, rotation, frame-rate cap, game speed (1x-4x), HD rendering (1x-4x supersampling, 2x recommended) and picture filter (Smooth / Off).
- **Key mapping**: every pad input can be mapped to any J2ME key.
- **Phone & sound**: emulated phone key layout (General, Nokia, Standard, Siemens, Motorola) and volume.

## Controls

| Button | Library / menus | In a game (defaults) |
| --- | --- | --- |
| D-pad | Move focus (hold to repeat, gets faster) | Arrow keys |
| A | Confirm / run | Right softkey |
| B | Back / cancel | OK key |
| X | Refresh (All) / unfavorite (Favorites) / clear history (History) | Key 0 |
| Y | Game menu | Left softkey |
| L2 / R2 | Switch tab | 7 / 9 |
| L1 / R1 | Previous / next page | 1 / 3 |
| L3 | — | 5 |
| Left stick | — | 2 / 4 / 6 / 8 |
| Right stick | — | `*` / `#` |
| SELECT | Program menu | Program menu |
| START | — | Ask to return home (A exits, B keeps playing) |

## Tips

- Press SELECT at any time to open the program menu, even while a game is running. Changing **Game speed** or **Picture filter** there takes effect immediately; **HD render** changes apply the next time the game starts.
- 2x HD rendering is the recommended balance; 4x looks sharpest but is slower on the R36S.
- Use the Y game menu's per-game configuration to give a single game its own display settings (including speed and HD level) and key mapping.
- The Smooth picture filter softens the pixel grid without changing the game; turn it Off for the classic sharp-pixel look.
- If a game does not start, send the text shown in the error message and `<save_dir>/host.log` when reporting it.

## Credits

Derived from EasyJ2me by BEILIFEIYUE (https://github.com/BEILIFEIYUE/EasyJ2me) and built on FreeJ2ME (GPL-3.0-only) by David Richardson (Recompile), Saket Dandawate (Hex) and contributors. Shared Java runtime: Gizlet's `github.com/gizlet/runtime-java` (OpenJDK 21 LTS). UI font: GizletSans subset. See `THIRD_PARTY_NOTICES.md` and `NOTICE.md` for details.

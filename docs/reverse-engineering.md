# Reverse-engineering Moon Sweepers (for the mahjong mod)

Game: `C:\Program Files (x86)\Steam\steamapps\common\Moon Sweepers` (Steam app 5335510), Unity 6000.6.0f1, IL2CPP,
metadata v108, **version 1.1.1, build GUID `4e1af3e9ef0e4f1396911bba8b69a361` (built 2026-12-19, installed
2026-12-21)**. Everything under `extracted/` is derived from the game and git-ignored; regenerate it with the
commands below. (Unity and the metadata version did not change from 1.0.5, so BepInEx regenerates the interop
assemblies on the first launch by itself; see docs/loader.md.)

## Type signatures (no method bodies)

```bash
B=tools/Cpp2IL/Cpp2IL/bin/Release/net10.0
$B/Cpp2IL.exe --game-path "<game dir>" --output-as diffable-cs --output-to extracted/cs        # readable C#
$B/Cpp2IL.exe --game-path "<game dir>" --use-processor attributeinjector --output-as dll_default \
    --output-to extracted/cpp2il-dll                                                            # DLLs with RVAs
```

Game code is `extracted/cs/DiffableCs/Assembly-CSharp/MoonCleaners/` (546 types in 1.1.1, 359 in 1.0.5; namespace
`MoonCleaners`).
BepInEx's interop assemblies keep that namespace and expose private members publicly
(e.g. `MoonGameLounge._Chess_k__BackingField`).

## Method bodies (Ghidra)

1. Names: `dotnet run --project scripts/RvaDump -c Release -- <GameAssembly.dll> <global-metadata.dat> 6000.6.0f1 extracted/rva/names.tsv`
   (55,190 code addresses, 70,706 methods; identical-code-folded aliases are joined with ` | `).
2. One-time analysis (≈20 min): copy `GameAssembly.dll` to `extracted/ghidra/input/` and run
   `analyzeHeadless extracted/ghidra/project GameAssembly -import extracted/ghidra/input/GameAssembly.dll -max-cpu 20`
   (Ghidra 12.1.4 + Temurin 25, from the LordAndMaidenWork toolset).
3. `python -m scripts.decompile "MoonCleaners.MoonLoungePlayer$$LateUpdate"` or `--type MoonCleaners.MoonChessTable`
   writes `extracted/decompiled/<Type$$Method>.c`. The project is opened read-only.

Ghidra function names come from `names.tsv`; when several methods share code, the first name wins, so a call to
`Foo$$Bar` may really be any method listed on that line.

4. `dotnet run --project scripts/RvaDump -c Release -- annotate <GameAssembly.dll> <global-metadata.dat> 6000.6.0f1 extracted/decompiled`
   decodes every `DAT_` metadata-usage slot (v27+ slots hold `type << 29 | index << 1 | 1` until first use) and
   appends string literals, types, fields and methods as a comment block to each `.c` file.

For a quick look without the 22-minute analysis, import with `-noanalysis` into `extracted/ghidra/quick` (40 s) and
pass `--project extracted/ghidra/quick`; call names still resolve through `names.tsv`.

Float constants live in `.rdata`: map `DAT_181e...` to a file offset through the PE section table (see the snippet
history in this doc's git log) and read 4 bytes.

## Seating, camera and chess (decompiled 2026-10-25)

- `MoonGameLounge.Awake`: `Spots = GetComponentsInChildren<MoonLoungeSpot>(true)`; each gets `Lounge = this` and
  `Index = i`; `occupants = new ulong[Spots.Length]`; `Chess`/`Hockey` via `GetComponentInChildren`; every child
  renderer gets `renderingLayerMask = 2`.
- `MoonLoungePlayer.Chess` = spot kind `ChessWhite`(1) or `ChessBlack`(2); `Busy` = kind ≠ `Seat`(0).
- `MoonLoungePlayer.Enter(spot)`: `lounge.Take(index)` (broadcasts `MoonCrewSession.LoungeSpot`), `walker.Rest(...)`,
  and if `Busy`: `walker.uiBlocked = true`, `Cursor.lockState = Chess ? None : Locked`, `Cursor.visible = Chess`;
  then `MoonChessTable.LocalSat(...)` or `MoonAirHockey.LocalJoined(...)`.
- `MoonLoungePlayer.Update`: while seated, the `Interact` binding (`MoonInput` static field 0) stands up
  (`Leave` → `walker.GetUp` → `Release` → `lounge.Leave(index)`, cursor locked again).
- `MoonLoungePlayer.LateUpdate`: for chess seats, `chess.ViewFrom(kind == ChessWhite ? 1 : -1, out pos, out rot)`;
  camera = lerp/slerp from the pose at sit time by `SmoothStep(0, 1, (unscaledTime − enteredAt) / 0.45)`;
  near clip 0.03; cursor unlocked.
- `MoonChessTable.ViewFrom(colour)`: eye = `TransformPoint(0, 1.321, colour × 0.6)`, target =
  `TransformPoint(0, 0.761, colour × 0.05)`, `LookRotation(target − eye, transform.up)`. `Top` = 0.761.
- `MoonChessTable.Update` runs everything chess: `AdvanceSlides`, `ShowHud`, `Input`, `Computer`, `ShowMarks`.
  `Awake` builds piece templates and `Rebuild`s the pieces under the table.
- `MoonGameLounge.Take/Leave/CrewSpot` → `Changed(spot)` → `MoonChessTable.SeatsChanged` / `MoonAirHockey.SidesChanged`.
  `CrewSpot` ignores indices ≥ its `occupants.Length`, so crewmates without the mod ignore spots 7 and 8.
- `MoonSession.StartShift()` continues the current save (used by the game's `-moonbench` mode and our dev loop).
- Class static fields are at `Il2CppClass + 0x98` in 6000.6 (was `0xB8`), consistent with the new struct layout.

## What matters for the mod

| Thing | Where | Notes |
|---|---|---|
| Lounge prefab | Resources `Moon/GameLounge/GameLounge`, installed by `MoonGameLounge.Install(MoonCollector)` | lives in the moon base, not the main menu |
| Chess table | GameObject `Chess table` (local pos −13.55, 0.5, 5.15; scale 1.1) with `BoxCollider` + `MoonChessTable` | `pieceTemplates` child holds 12 piece meshes |
| Chess chairs | `Chair \| chess white` (z +0.88 from table, facing −z) and `Chair \| chess black` (z −0.88) | `MoonLoungeSpot` kind `ChessWhite`/`ChessBlack`; mesh `Lounge Chair` |
| Seating | `MoonLoungePlayer` (exec order 210): `Aimed`, `Enter(spot)`, `Leave`, `LateUpdate` (camera blend, 0.45 s) | occupants are Steam IDs in `MoonGameLounge.occupants` |
| Crew sync | `MoonCrewSession`: Steam Networking Messages, byte `Kind` (LoungeSpot=39, Chess=40, ChessAsk=41), `Protocol = 38` | crew max 16 (`MoonSteamLobby.MaxCrew`) |

Seat layout from the prefab (`extracted/` UnityPy dump): the two new chairs go on the table's ±X sides at the same
0.88 × 1.1 offset, facing the table.

**There are four lounges** (observed 2026-10-25, one save): the base sits on a ~2,000 m sphere and each station has
its own `Game lounge`, rotated to its local up (e.g. world (0, 1992, −11), (0, −2001, −11), (2014, −11, 0),
(−1974, 11, 0)) with slightly different scales (chess table lossy scale 1.09–1.11). Everything the mod places must
be parented to and positioned in the lounge's (or table's) local space. `MoonChessTable.Awake` runs once per lounge.
Lounge spot order (index = sync index): 0 HockeyLeft, 1 HockeyRight, 2 ChessWhite, 3 ChessBlack, 4–6 cafe Seats.

## Version 1.1.1 (built 2026-12-19, the "Readiness" update) and the mod

Re-checked 2026-12-21 against 1.1.1. Unity is still 6000.6.0f1 and `global-metadata.dat` is still v108 (500 script
structs), so the loader and the interop generation need nothing; the plugins load and the table works.

What the mod hooks, unchanged in 1.1.1:

- The lounge prefab (`Moon/GameLounge/GameLounge`): same children, same positions and scales (`Chess table` at
  (−13.55, 0.5, 5.15), scale 1.1; the two chess chairs at z ±0.88), same spot kinds and order.
- `MoonGameLounge.Awake/Changed/CrewSpot/Take/Leave/Occupant/Key/LocalId` (Awake still collects spots in hierarchy
  order and sizes `occupants` from them, so the two extra chairs are still spots 7 and 8). New `Update/OnEnable/
  OnDisable/RemoveKiosk/TapeFloor` do not touch the table.
- `MoonChessTable.Awake/Update/SeatsChanged/LocalSat/ViewFrom/CrewState/CrewAsked` (the same signatures; `Update`
  gained gamepad stepping, `StepPadSquare`).
- `MoonLoungePlayer.Enter/Leave/Update/LateUpdate/Show`; the chess prompt is still the literal "Play chess" passed
  through `MoonLoc.T` to `Show(key, title, place)`.
- `MoonOneShot.Configure/Hears` (the pool grew to 16 sources and merges repeats; the table's own sources are
  unaffected), `MoonWorkshopKit.Text/Plate/Button/Stage/SetButton`, `MoonInput.PlayMouse`, `MoonUserSettings`'s
  `masterVolume`/`effectsVolume`, `MoonSteamLobby.members`/`Local` with the same `Member` fields.
- `MoonCrewSession.Receive` still reads Steam Networking Messages channels 0-2 only (`SendBytes` takes the channel
  from its callers), so channel 3 is still free for `SteamCrewLink`.

New in 1.1.1 that the mod has to live with:

- **`MoonNewHire`**: a first-run employment-contract flow (`Show(slot, begin, cancel)`, `MoonContractPages`,
  `MoonContractClipboard`) that runs before the main menu is reachable; `MoonSession.InMenu` is false while it is up,
  so the dev loop (`DevAutoPlay`) waits until the contract is signed or declined (click *Decline & begin shift*).
  It only appears until the save has been through it once.
- **`MoonLegible`**: `MoonWorkshopKit.Text` now registers every text it makes with a runtime legibility pass
  (`MoonLegible.Page` → `Apply`) that rescales font sizes by screen size and canvas scale. It never touches a text's
  rect, but it runs as soon as the text is created, so anything measured afterwards (KitText.Fit) is measured on the
  scaled text.
- `MoonSettingsScreen` (now an `IHost`) gained a **Chat voice** slider and a *Restore defaults* button at the end of
  BuildAudio; the mod's Mahjong row is appended after `Build` and still shows.
- `MoonInput` was turned into a rebinding system (named bindings, sections, gamepad defaults) and the game now has
  gamepad navigation (`MoonInput.UsingGamepad`): `MoonLoungePlayer.LateUpdate` shows the cursor only when nobody is
  using a pad.
- Steam offers two launch options, *Play Moon Sweepers* (`-force-d3d11`) and *Play Moon Sweepers (DirectX 12)*; the
  game re-executes itself with the chosen one, so launching the .exe by hand only works while Steam has no launch
  dialog pending.
- The game ships its own diagnostics (`FlightRecorder`, `Diagnostic*`, crash reports under
  `%USERPROFILE%\AppData\LocalLow\DragDropGames\MoonSweepers\Crash reports`) and writes its log to `Player.log`;
  `BepInEx\LogOutput.log` is rotated to `LogOutput.1.log` on each launch.

### Faster decompiling on the next patch

The fully analysed Ghidra project takes ~20 min per game build; a `-noanalysis` import (40 s, `extracted/ghidra/
quick2`) plus `scripts/RvaDump` is enough to read any method by name, because `MsDecompile.java` creates the labels
itself. `dotnet run --project scripts/RvaDump -c Release -- annotate` now also decodes the `uRam`/`0x` spellings the
unanalysed decompiler prints, so its output annotates those files too.

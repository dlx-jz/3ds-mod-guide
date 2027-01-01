# Post-install checklist (printable)

## Before touching the console
- [ ] Full SD card backup/image exists and verified.
- [ ] Mod files are on SD root (`boot.firm`, `boot.3dsx`, `boot9strap/`, `mset9.py`, `luma/payloads/GodMode9.firm`, `finalize.romfs`).
- [ ] Console version noted (System Settings): `Ver. ____________`

## MSET9 install
- [ ] (Console) Hold Select+Power — confirms NOT already modded (no Luma menu).
- [ ] (PC) `python3 mset9.py` → select model/version → option 1 (setup ID1).
- [ ] (Console) Open Mii Maker once, exit.
- [ ] (Console) System Settings → Data Management → Nintendo 3DS → Software → **Reset**. Power off.
- [ ] (PC) `mset9.py` → same model → option 2 (verify) = **Ready**.
- [ ] (Console) Open Extra Data screen, then REMOVE SD card (no buttons/touch).
- [ ] (PC) `mset9.py` → same model → option 3 (inject).
- [ ] (Console) Reinsert SD card (no buttons/touch) → SafeB9SInstaller loads.
- [ ] (Console) Enter key combo shown → boot9strap installs → reboots to Luma config.
- [ ] (Console) Press Start to save Luma config.

## Mandatory cleanup (restores Mii/profile data)
- [ ] (PC) `mset9.py` → option 4 (remove trigger).
- [ ] (PC) `mset9.py` → option 5 (remove MSET9).

## Verify
- [ ] Hold Select+Power → Luma3DS menu shows.
- [ ] Hold Start+Power → GodMode9 loads.

## Finalize
- [ ] Hold X+Power (or run GodMode9 → HOME → Scripts → finalize).
- [ ] Finalizing Setup completes and reboots.

## Backups (do not skip)
- [ ] Copy `/gm9/backups/` (esp. `essential.exefs`) to safe storage.
- [ ] Verify the backup copy.
- [ ] (Optional) Delete large `SysNAND*.bin` from SD after verified.

## Save backups
- [ ] Open Checkpoint → back up each game save.
- [ ] Copy `/3ds/Checkpoint/saves/` off the SD to safe storage.

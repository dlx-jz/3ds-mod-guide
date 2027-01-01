# Nintendo 3DS mod guide (New 3DS XL)

A practical, step-by-step guide for what to do **after the mod files are already copied to the SD card** (Luma3DS / boot9strap / homebrew / save backups). Written from a real New Nintendo 3DS XL setup.

> **Use at your own risk.** Modding can go wrong if steps are skipped. Follow the official guide at https://3ds.hacks.guide/ for the full, canonical instructions. This repo is a clean checklist/notes companion, not a replacement.

## Downloads

Download the required software files from official sources (do not host on GitHub per policy):

| Software | Version | Download |
|---|---|---|
| Luma3DS | v13.5 | https://github.com/LumaTeam/Luma3DS/releases |
| boot9strap | 1.4 | https://github.com/SciresM/boot9strap/releases |
| MSET9 | v2.2 | https://github.com/hacks-guide/MSET9/releases |
| Finalizing Setup | v1.10.4-hotfix7 | https://github.com/hacks-guide/Finalizing-Setup/releases |
| GodMode9 | v2.2.3 | https://github.com/d0k3/GodMode9/releases |
| Checkpoint | v5.3.0 | https://github.com/FlagBrew/Checkpoint/releases |
| FBI | v2.6.1 | https://github.com/Steveice10/FBI/releases |
| SSL cert | - | https://curl.se/docs/caextract.html (cacert.pem) |

**Note:** GitHub policy restricts hosting some mod files. Use the official links above.

## What "modded" means here

- **boot9strap (B9S)** — custom firmware bootloader (the actual exploit/install target).
- **Luma3DS** — the custom firmware that runs on boot (gives the config menu, patches, GodMode9 payload, etc.).
- **Homebrew** — unofficial apps (`.3dsx`) like Checkpoint, FBI, Homebrew Launcher.

## What's already on the SD card (pre-staged)

Download and copy these files to the SD card root before starting the console steps:

| Item | Version | Purpose | Source |
|---|---|---|---|
| Luma3DS | v13.5 (`boot.firm`/`boot.3dsx`) | Custom firmware | LumaTeam/Luma3DS |
| boot9strap | 1.4 | B9S installer payload (`boot9strap/boot9strap.firm` + `.sha`, `SafeB9S.bin`, `b9`) | SciresM/boot9strap |
| MSET9 | v2.2 | Primary exploit entrypoint (11.4–11.17, all regions) | hacks-guide/MSET9 |
| SafeB9SInstaller | (bundled via MSET9) | Installs boot9strap | hacks-guide/SafeB9SInstaller |
| GodMode9 | v2.2.3 | NAND/save/payload tool (`luma/payloads/GodMode9.firm`) | d0k3/GodMode9 |
| Finalizing Setup | v1.10.4-hotfix7 | `finalize.romfs` + `luma/payloads/x_finalize_helper.firm` | hacks-guide/Finalizing-Setup |
| Checkpoint | v5.3.0 (3dsx) | Save manager (backup/restore decrypted saves) | FlagBrew/Checkpoint |
| FBI | v2.6.1 (3dsx) | CIA installer / file manager | Steveice10/FBI |
| SSL cert bundle | `config/ssl/cacert.pem` | Fixes TLS for homebrew | curl.se/caextract.html |

> All software is open-source. See the Downloads table above for official links.

## Before you touch anything

- [ ] **Full SD card backup exists** (sector image or at minimum a full file copy). Do not skip this.
- [ ] SD card is back in the computer/host that will run MSET9 (the card must be mounted as a normal drive).
- [ ] You know the console model/region/version: **System Settings → top screen** (e.g. `Ver. 11.17.0-50U` = New 3DS, USA, 11.17.0-50).
- [ ] Console is charged.

## Step-by-step (post SD-software install)

### 0) Check if it's already modded (30 seconds)
1. Power the console **off**.
2. Hold **Select** and press **Power**.
3. If the **Luma3DS configuration** menu appears → CFW is already installed. Press **Start** to save/boot, then skip to [Step 6: Finalizing Setup](#6-finalizing-setup) / [Step 8: Save backups](#8-back-up-saves-decrypted).
4. If it boots normally → continue to Step 1.

### 1) Confirm version and pick the exploit
- **New 3DS / New 3DS XL / New 2DS XL, 11.8.0–11.17.0 (any region):** use **MSET9** (recommended, most consistent).
- **11.4.0–11.7.0:** MSET9.
- **11.15.0–11.17.0 (USA) alternative:** super-skaterhax (works, but MSET9 is preferred when you have a computer).

This guide assumes **MSET9**. Official page: https://3ds.hacks.guide/installing-boot9strap-(mset9).html (pick your model).

### 2) Run MSET9 (computer + console, back and forth)

MSET9 uses the console's Mii data to trigger the exploit. **Your Mii/profile data will temporarily disappear** during this — that is expected and is restored in the cleanup step. Do not panic.

On the computer (with the SD card mounted), from the SD card root run:

```bash
python3 mset9.py
```

Follow the script prompts. The flow is:

1. **Select console model/version** in the script (e.g. option for New 3DS 11.8–11.17).
2. **Choose the Mii profile / ID1** to use (option `1` to set up). The script creates the hacked ID1.
3. **On the console:** open **Mii Maker** once, then exit.
4. **On the console:** System Settings → Data Management → Nintendo 3DS → Software → **Reset** (this is the Mii/reset step MSET9 requires) → power off.
5. **On the computer:** run `mset9.py` again, pick the same model option, then **verify** (option `2`) — it should report **Ready**.
6. **On the console:** power on, go to **System Settings → Data Management → Nintendo 3DS → Extra Data**. When the Extra Data screen is open, **remove the SD card WITHOUT pressing any buttons or touching the screen**. (Leave the console on that screen.)
7. **On the computer:** run `mset9.py` again, pick the same model option, then **inject** (option `3`).
8. **On the console:** reinsert the SD card (still no buttons/touch). The screen should change / SafeB9SInstaller should load. If it freezes, hold Power to force off and retry from the verify step.
9. **In SafeB9SInstaller:** when prompted, enter the key combo shown on the top screen to install boot9strap. When complete it reboots.
10. **Luma3DS config menu** should appear. Leave defaults (or enable what you want) and press **Start** to save and boot.

> If you see "Error #01: Could not find console" or ID1 issues, re-run the MSET9 ID1 setup step for the correct model/version and repeat.

### 3) MANDATORY cleanup (restores your Mii/profile data)

Do this right after boot9strap is installed (before normal use):

1. Power off, put SD card back in the computer.
2. Run `python3 mset9.py` again.
3. Pick the same model option, then choose **Remove trigger** (option `4`).
4. Then choose **Remove MSET9** (option `5`).

This restores the user data that disappeared during setup. **Do not skip cleanup.**

### 4) Verify the install
1. Power off. Hold **Select** + Power → Luma3DS config menu appears = good.
2. Power off. Hold **Start** + Power → GodMode9 loads = good.

### 5) (Optional) Section II checks
- In Luma config, "Show NAND or user string in System Settings" is handy (shows "Luma3DS" in settings).
- Make sure the SD still has `boot.firm` at root and `luma/payloads/GodMode9.firm`.

### 6) Finalizing Setup

Finalizing Setup installs the standard homebrew apps and cleans up. Official: https://3ds.hacks.guide/finalizing-setup.html

With the SD card in the computer, confirm these are present (they should be if pre-staged):
- `finalize.romfs` on SD root
- `luma/payloads/x_finalize_helper.firm`
- `luma/payloads/GodMode9.firm`

Then on the console:
1. Power off.
2. Hold **X** and press **Power** to boot into the Finalizing Setup helper (via GodMode9 script runner as directed on screen).
3. If prompted in GodMode9: **HOME** button → **Scripts...** → **finalize** (or `finalize.gm9`).
4. Follow on-screen prompts. It installs: FBI, Homebrew Launcher Loader, Universal-Updater, Anemone3DS, Checkpoint, ftpd, GodMode9 (updated), and cleans up.
5. When it finishes, reboot.

### 7) CRITICAL — back up NAND / essential.exefs

After finalizing, GodMode9 creates backups in `/gm9/backups/` on the SD card:

- `essential.exefs` (small, **keep forever**) — contains the console-unique `movable.sed` key. Needed to decrypt this console's SD data on a computer.
- `SysNAND_...bin` and `SysNAND_...bin.sha` (large, ~1–2 GB) — full NAND backup.

**Do this now:**
1. Copy the entire `/gm9/backups/` folder to safe storage (computer + another copy).
2. Verify the copy.
3. After confirming the backup is safe, you may delete the large `SysNAND*.bin` files from the SD card to free space (keep `essential.exefs` somewhere safe).

### 8) Back up saves (decrypted)

The raw `.sav` files on the SD card are encrypted to this console. To get usable backups:

1. Launch **Checkpoint** (from the Homebrew Launcher / home menu after finalizing).
2. Select a game.
3. Press the backup button (shown on screen; usually **A** or **L** for backup) to dump the save.
4. Decrypted backups land in `/3ds/Checkpoint/saves/<game>/<folder>/`.
5. Copy `/3ds/Checkpoint/saves/` off the SD card to safe storage.

Repeat for each game you care about.

## Key combos (Luma3DS)

| Combo (hold while powering on) | Result |
|---|---|
| **Select** | Luma3DS configuration menu |
| **Start** | GodMode9 / chainloader payloads |
| **L + Down + Select** | Rosalina menu (in-game/while running) |

## Save files on this card (inventory)

Encrypted title saves found under `Nintendo 3DS/<id>/<id>/title/00040000/*/data/00000001.sav`:

| Title ID | Likely game | Size |
|---|---|---:|
| `00055e00` | Pokémon Y | 1 MB |
| `0011c500` | Pokémon Alpha Sapphire | 1 MB |
| `001b5100` | Pokémon Ultra Moon | ~1 MB |
| `000c9b00` | Pokémon Bank | 128 KB |
| `0006e800` | (unknown title) | 1 MB |
| `00172600` | (unknown title) | 128 KB |

Also present: `Nintendo/save/8000000000000000` and `8000000000000124` (system/app save data).

**Note:** 3DS games/saves cannot be moved to a Nintendo Switch (or Switch SD card) to play. Pokémon can only be moved forward via **Pokémon Bank → Pokémon HOME** (official transfer, requires the 3DS to run the software).

## Troubleshooting

- **MSET9 "Error #01: Could not find console":** wrong model/version selected, or ID1 not set up. Re-run model selection + ID1 setup.
- **MSET9 says not ready:** repeat the Mii Maker + Data Management Reset step, then verify again.
- **Extra Data exploit doesn't trigger:** make sure you removed the SD card with no buttons/touch while on the Extra Data screen; re-inject.
- **Black screen after install:** hold Power off, confirm `boot.firm` is on SD root, retry.
- **Need to start over:** restore the SD card from the full sector image backup.

## Credits / official sources

- https://3ds.hacks.guide/
- https://github.com/LumaTeam/Luma3DS
- https://github.com/SciresM/boot9strap
- https://github.com/hacks-guide/MSET9
- https://github.com/d0k3/GodMode9
- https://github.com/FlagBrew/Checkpoint
- https://github.com/Steveice10/FBI

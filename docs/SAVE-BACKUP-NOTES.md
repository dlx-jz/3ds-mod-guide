# Save backup notes

## What was backed up (encrypted, pre-CFW)

The 6 title saves below were copied off the SD card as encrypted `.sav` files (plus checksums). They are **encrypted with this console's unique key** (`movable.sed`), so they are only decryptable for this console (or with its `essential.exefs`).

| Title ID | Likely game | File |
|---|---|---|
| 00055e00 | Pokémon Y | `00055e00-Pokemon_Y.sav` |
| 0011c500 | Pokémon Alpha Sapphire | `0011c500-Pokemon_Alpha_Sapphire.sav` |
| 001b5100 | Pokémon Ultra Moon | `001b5100-Pokemon_Ultra_Moon.sav` |
| 000c9b00 | Pokémon Bank | `000c9b00-Pokemon_Bank.sav` |
| 0006e800 | unknown | `0006e800-unknown.sav` |
| 00172600 | unknown | `00172600-unknown.sav` |

Also backed up: `Nintendo/save/8000000000000000` and `8000000000000124`.

## Why encrypted copies still matter
- They are an exact copy of the original save data as it existed on the card.
- Once you have `essential.exefs` (from GodMode9 after modding), these can be decrypted offline with tools like `Decrypt9`/Disarm9 or `faketik`/save-tooling that supports movable.sed.

## Getting decrypted (usable) copies
After CFW is installed and Finalizing Setup is done:
1. Open **Checkpoint**.
2. For each game: highlight it → press **Backup** (button shown on screen; name the backup).
3. Copies are written to `SD:/3ds/Checkpoint/saves/<title>/<backup-name>/`.
4. Copy that folder off the SD card.

## Moving to a Switch (important)
- **You cannot move 3DS game saves or 3DS games to a Nintendo Switch / Switch SD card.** Different system, different format, different encryption.
- **Pokémon only:** can be transferred forward via Pokémon Bank (3DS) → Pokémon HOME (Switch/mobile), one-way for the Pokémon themselves (not the save file). This requires the console to run the apps and (for HOME) a Nintendo account/link.

## Offline decryption (advanced, after you have essential.exefs)
- Keep `gm9/backups/essential.exefs` safe — it contains `movable.sed` (the key for this console's SD encryption).
- With `movable.sed`, tools on a PC can decrypt/encrypt SD title saves for this console. Only do this on copies, never on the only backup.

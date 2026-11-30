# GB flash cartridge programming

Experimental. CartTools writes a 32 or 64 KiB ROM image to a Ferrante Crafts
Game Boy flash cartridge, labelled 64 KB. Verified writes, each read back equal
and booted:

| Image | Bytes | CRC32 | Build |
|---|---:|---|---|
| Tetris (World) (Rev 1) | 32,768 | `46DF91AD` | 5D6E |
| Homebrew, ROM only, title `WICK` | 32,768 | `37758195` | 5D6E |
| The same, a later build | 32,768 | `FEEC30C4` | 5D6E |
| Homebrew bank probe, MBC5 header, title `CART PROBE` | 65,536 | `BE412A61` | 01E3 |

The three 32 KiB writes were to one cartridge, each over the last. The probe
read its own tag from each of the four 16 KiB banks.

| | |
|---|---|
| Flash | SST39SF010A, ID `BF B5` |
| Write enable | Connector pin 31, not /WR |
| Image | Exactly 32,768 or 65,536 bytes |
| Banking | Register at `2000`, two bits, selects the 16 KiB bank at `4000`. 0 selects bank 1 |
| Other flash IDs | Refused |

**Pin 31.** On a Game Boy this pin is the cartridge audio input, and the Pocket
samples it with an audio ADC. CartTools drives it as a 5 V digital output for
the pin 31 ID probe and for the whole write. The risk to the Pocket is yours.

## Controls

Every action is a three-second hold on an identified GB cartridge.

| Hold | Action |
|---|---|
| Start | ID probe with write enable on /WR |
| Start + L | ID probe with write enable on pin 31 |
| Start + R | Load the image; held again, erase, write and verify |

## Write

1. Copy the image to `Assets/carttools/common/RESTORE.sav`.
2. Launch CartTools with the cartridge inserted.
3. Hold Start + R. Check the CRC32 on `FLASH FILE CRC`.
4. Release, then hold Start + R again. Do not remove the cartridge.
5. Wait for `FLASH VERIFIED` and `32768 BYTES READ BACK EQUAL`, or `65536` for a
   64 KiB image.
6. Press A to rescan.

A 32 KiB write takes about four seconds. It erases the whole chip, checks that
the image's length reads `FF`, programs, then reads every byte back.

## Errors

| `ERR` | Meaning | Cartridge |
|---|---|---|
| 1 | Image did not load, or is not 32,768 or 65,536 bytes | Unchanged |
| 2 | Flash ID is not `BF B5` | Unchanged |
| 3 | Not blank after erase | Erased or partly erased |
| 4 | Slot power or bus mode lost | Unknown |
| 5 | Read-back differs from the image | Written, wrong |

Repeat both holds to retry.

## ID probe

`FLASH ID BF B5  ANSWERED P31` identifies a supported cartridge. `NO ANSWER`
means the flash did not enter ID mode on that write enable. The probe sends no
erase or program command.

## Reference

Command sequences are from the SST39SF010A / 020A / 040 datasheet. Cartridge
wiring follows the FlashGBX profiles `fc_DMG_FerranteCrafts_32KB.txt`,
`fc_DMG_FerranteCrafts_32KB_2.txt` and `fc_DMG_FerranteCrafts_64KB.txt`. No
FlashGBX code is used.

# SegaSonic the Hedgehog: new game fix for converted System 32 boards

On a SegaSonic board running the public decrypted ROMs, finishing a game can break the next one. It
starts on the wrong level, or it freezes. This patch fixes that by changing 20 bytes in one chip, IC17.

There are no ROMs here. You patch a dump of your own IC17.

## Check that it fits your board

It's for boards where the FD1149 protection chip has been removed and IC8 and IC17 hold the converted
program ROMs. Dump both chips and compare:

| Chip | CRC32 | SHA-256 |
|---|---|---|
| IC17 (787C), before | `CA8A12CF` | `7c6eb3acd5f821829877ae5ad229f9469c00e125a95179296d801f01dd2a190b` |
| IC8 (786C), not changed | `FC4B7A25` | `a2933f98d4869b349ec813af9c07646c614bb5ab429bf81f80aa5c40476e09ea` |
| IC17 (787C), after | `82B00210` | `2850d4f23d0ade3104a7a82e3b412752f7d542f190e52816b4d42a54818c1a2b` |

Each file is 131072 bytes.

- **IC17 is `25E3C27E`:** that's Sega's original ROM, and this patch isn't for it.
- **IC17 is `E351F984`:** that's the right ROM with every pair of bytes swapped. Swap them before you
  patch, then swap the result back so you burn it in the order your programmer read it.
- **IC17 is anything else:** don't patch it. Reseat the chip and read it again.
- **IC8 doesn't match:** stop there too. IC8 holds the checksum the game's ROM test expects from IC17.

## Patch and burn

| Patch | What you get | IC17 after | Status |
|---|---|---|---|
| `segasonic-ic17-fixup-a-v1.bps` | The fix | `82B00210` | Tested on our board |
| `segasonic-ic17-stage-select-v2.bps` | The fix and Sega's level select | `115BB017` | MAME only, not stable yet |

Both go on the original IC17 dump. Use one or the other. The steps below are for the fix. For level select,
use the other file and the other CRC32, and read the
[release notes](https://github.com/digitalunconciousness/segasonic-ic17-fix/releases/tag/level-select-v2) first.

1. Turn the cabinet off and unplug it before you touch the chips.
2. Read IC17 twice. Both reads should match the table.
3. Apply `segasonic-ic17-fixup-a-v1.bps` with a BPS patcher, such as
   [Flips](https://github.com/Sir-Walrus/Flips) or
   [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/), which runs in a browser.
4. Check the patched file against the "after" row.
5. Burn it to a blank 27C1024 (40 pins, 16 bits wide), verify it, and read it back. Keep your original
   chip and don't erase it.
6. Fit the new chip in IC17 with its notch the same way as the old one. IC8 takes the same size of
   chip, and the two are easy to swap by mistake.

We burned ours to an AMD AM27C1024-150DC on an XGecu T48.

## What was wrong

The game counts the levels you've cleared, and a new game sets that count back to zero. The conversion
replaced that instruction with a call to a new routine at 1F600, and the new routine never clears the
count. After a full clear the count is still 14, so the next game picks the ending's level instead of the
first stage.

The patch puts the missing instruction back at the start of the routine:

```
1F600: mov.h R0,65C4[R25]            ; cleared levels = 0 (restored)
1F605: mov.h 7500[R25],706E[R25]     ; current level, from the table
1F60D: mov.b #6,65D3[R25]
1F613: rsr
```

Two more bytes at the end of the chip keep its checksum at CC74, so the game's own ROM test still
passes and IC8 doesn't need to change.

| Offset | Before | After |
|---|---|---|
| `1F600` | `1B 80 39 00 75 39 6E 70 09 80 E6 39 D3 65 CA FF FF FF FF FF` | `1B 00 39 C4 65 1B 80 39 00 75 39 6E 70 09 80 E6 39 D3 65 CA` |
| `1FFFE` | `FF FF` | `0A 49` |

## What's been tested

**On a real board (one, Japan Rev.C), December 2026.** We started a new game after each of these:

| What we played | Times |
|---|---|
| Full clear, good ending | 1 |
| Full clear, bad ending | 3 |
| Game over, no continue | a couple |

Every new game started on level 1, and nothing froze. The board has also had plenty of cold starts.
Still to check: continues, several endings in a row without turning it off, and the game's ROM test on
the board.

**In MAME 0.289, with its simulated protection turned off.** The unpatched ROMs failed on the new game
after a full clear. With the patch, a win, a failed escape and a game over were each followed by a
normal new game, all in one session. The game's ROM test passes the patched chip.

**The patch file.** We patched our own IC17 dump with it in Rom Patcher JS, and the result is byte for
byte what's on our chip.

If you try it, please open an issue with the CRC32s of your IC8 and IC17 and what happened, good or
bad. Don't attach ROMs.

## The long version

- [Part 1: the diagnosis](https://gdd.greybardserver.com/repairs/segasonic-ic17-part-1-the-diagnosis/)
- [Part 2: the burn](https://gdd.greybardserver.com/repairs/segasonic-ic17-part-2-the-burn/)

## Credits

- Apocalypse made the conversion this patch builds on.
- DogP's analysis on the Arcade-Museum forums tied the bug to the cleared-levels count.
- The MAME developers wrote the driver and debugger we used to find it.
- Claude, Anthropic's coding agent, worked through the disassembly and built the patch and the emulator
  tests with us. We did the bench work.

## License

Our own work in this repo is under the MIT License (see [LICENSE](LICENSE)). That covers the patch
files, these docs, and any new code the patches add.

Sega's original program code and data are not ours, and the license doesn't cover them. That includes
the instruction the fix puts back, which is Sega's own. There are no ROMs or dumps here.

Greybard Diagnostic and Design

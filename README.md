# Minimig config editor

A web based editor for the `Minimig.cfg` files of the Amiga core on MiSTer FPGA and MiSTer Pi, and for the `BigMig.cfg` files of BigMig. No hex editor needed.

**[Use it now, in your browser](https://copperline.retro32.com/Minimig-Config-Editor/)**

![The editor, with the RetroBench32 preset](pictures/editor.png)

## Why it exists

Officially: because `Minimig.cfg` is a binary file, and we could not find an editor for it.

Really: **to beat Mic to the trophy for the fastest Minimig score in [RetroBench32](https://github.com/Retro32UK/RetroBench32).** That is the whole reason. Everything else in here is a side effect.

It started with one hand-made config file for a MiSTer Pi. That scored **245** and went to first place in the [FPGA ranking](https://bench32.retro32.com/?type=fpga) on 31 December 2026. The preset is called "RetroBench32 fastest", so now Mic can use it too. Your move, Mic.

## Using it

1. Open the [live version](https://copperline.retro32.com/Minimig-Config-Editor/). Or download [index.html](index.html) and open that in a browser: it is one file, and needs no installing.
2. Open the `Minimig.cfg` from the `config` folder of your card, or start from a preset.
3. Change what you like. The menu on the left is laid out like the one on the MiSTer: click a line, or use the arrow keys.
4. Save, and copy the file into the `config` folder. Keep a copy of any file it replaces.
5. `Minimig.cfg` loads by itself when the core starts. `Minimig1.cfg` to `Minimig9.cfg` are under F12, Load configuration.

The config files you open are not uploaded: it all happens in your browser. The editor loads its fonts from Google, and nothing else from elsewhere. On the live version, Cloudflare adds a visitor counter.

## BigMig

![The editor with a BigMig setup](pictures/bigmig.png)

[BigMig](https://github.com/raparici/BigMig-Emu68A9) by Ruben Aparicio is a separate and much faster Amiga core for the same board: the Amiga's chips are in the FPGA, and the processor runs on one of the ARM cores. Choose **BigMig** at the top of the editor, or open a `BigMig.cfg`.

- It does not come with MiSTer. Install it first, with its own installer.
- Its author says to use active cooling, always. 1000 and 1200 MHz are overclocks, at your own risk. The presets use the normal 800 MHz.
- All its settings are here: processor, FPU, MMU, host speed, JIT, chipset, graphics card, network, sound card, disks, video and sound. They are those of version 20261226. What a newer version adds to the file is left as it was.
- The file can name the disks in the floppy drives. The preset "RetroBench32 fastest" puts `games/Amiga/RetroBench32-1.23.adf` in df0.
- Presets: RetroBench32 fastest, Workbench, AGA games, and old games and demos.
- The files are tested with BigMig's own source code, not yet on a real board.

## What it does

- **Presets** for Minimig: RetroBench32 fastest, Workbench, A500, A500 with trapdoor, A600, A1200, A1200 for games, CD32 and CDTV
- **Settings:** processor, chipset, memory, Kickstart and extended ROM, cartridge, floppy, hard and CD drives, video, sound, user port, SNAC, Ethernet, and the name in the MiSTer's list
- **Checks:** says when settings do not go together, such as AGA with an old Kickstart, and usually fixes it with one click
- **The card:** lists which files belong in which folder
- **Undo and redo,** and it remembers your last setup
- Anything in the file that it does not know is left as it was

## Good to know

- For MiSTer and MiSTer Pi with up to date software. MiST and SiDi use another kind of file, which it does not open.
- You need your own Kickstart ROM. They are copyrighted, and none is included.
- With Minimig, which disk is in a floppy drive is not kept in the config file: choose it on the MiSTer.
- The file layouts come from the source code of [MiSTer](https://github.com/MiSTer-devel/Main_MiSTer) and [BigMig](https://github.com/raparici/Main_MiSTer). This is not an official tool of either.

## Licence

[GPL-3.0-or-later](LICENSE), the same as RetroBench32. Use it, change it and pass it on, under the same licence.

## Thanks

Made with [Claude Code](https://claude.com/claude-code) for Karl @ [Retro32](https://www.retro32.com).

To everybody who works on MiSTer and its Minimig core, and to Ruben Aparicio for BigMig. And to Mic, for the motivation.

**Call the Retro32 BBS:** `bbs.retro32.com`, port `1337`, with any telnet program.

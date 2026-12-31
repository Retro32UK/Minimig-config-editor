# Minimig config editor

A web based editor for the `Minimig.cfg` files of the Amiga core on MiSTer FPGA and MiSTer Pi. No hex editor needed.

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

## What it does

- **Presets:** RetroBench32 fastest, Workbench, A500, A500 with trapdoor, A600, A1200, A1200 for games, CD32 and CDTV
- **Settings:** processor, chipset, memory, Kickstart and extended ROM, cartridge, floppy, hard and CD drives, video, sound, user port, SNAC, Ethernet, and the name in the MiSTer's list
- **Checks:** says when settings do not go together, such as AGA with an old Kickstart, and usually fixes it with one click
- **The card:** lists which files belong in which folder
- **Undo and redo,** and it remembers your last setup
- Anything in the file that it does not know is left as it was

## Good to know

- For MiSTer and MiSTer Pi with up to date software. MiST and SiDi use another kind of file, which it does not open.
- You need your own Kickstart ROM. They are copyrighted, and none is included.
- Which disk is in a floppy drive is not kept in the config file: choose it on the MiSTer.
- The file layout comes from the [MiSTer source code](https://github.com/MiSTer-devel/Main_MiSTer). This is not an official MiSTer tool.

## Licence

[GPL-3.0-or-later](LICENSE), the same as RetroBench32. Use it, change it and pass it on, under the same licence.

## Thanks

Made with [Claude Code](https://claude.com/claude-code) for Karl @ [Retro32](https://www.retro32.com).

To everybody who works on MiSTer and its Minimig core. And to Mic, for the motivation.

**Call the Retro32 BBS:** `bbs.retro32.com`, port `1337`, with any telnet program.

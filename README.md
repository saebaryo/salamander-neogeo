# Salamander for Neo Geo

An unofficial fan port of Konami's 1986 arcade shooter *Salamander* to the
SNK Neo Geo (MVS and AES). Not affiliated with or endorsed by Konami or SNK.

**→ https://saebaryo.github.io/salamander-neogeo/**

This repository holds the distribution page and nothing else.

## What the page does

Add the 7 ROM files you already have (from MAME's `salamandj` set and its
parent `salamand` — the two program ROMs must be from the Japanese version).
The page converts them in your browser and gives you a single zip containing:

- `Salamander.neo` — the whole cartridge in one file, for flash cartridges
  such as NeoSD and for the MiSTer FPGA Neo Geo core
- a folder for the Darksoft multi cartridge, which the MiSTer FPGA Neo Geo core
  can run too
- the cartridge for MAME with its software list, plus a batch file that starts
  the game

Your ROMs are never uploaded — the conversion runs entirely on your own
machine. You can even save the page and open it offline; it works the same.

**No game data is published here.** Neither this repository nor the page
contains any data from the original game. The program, graphics and sound in
your cartridge are converted from the ROM files you supply. No Neo Geo BIOS or
other SNK software is included either.

The port has been tested on a real Neo Geo AES with NeoSD, on the MiSTer FPGA
Neo Geo core and with MAME 0.289. The Darksoft folder has not been tested on a
real Darksoft cartridge.

## Third-party code and fonts

The page includes JavaScript ports of [ymfm](https://github.com/aaronsgiles/ymfm)
by Aaron Giles (the Yamaha YM2151 FM sound emulator) and of the K007232 and
VLM5030 sound chip emulators from [MAME](https://www.mamedev.org/), used to
convert the original music, sound effects and voices. Both are distributed
under the BSD 3-Clause License, and their full license texts are shown on the
page. The title lettering at the top of the page uses the letter shapes of the
Zen Antique and Rubik Mono One fonts (SIL Open Font License 1.1).

## Terms

Free of charge, non-commercial, not for sale. If you paid for this, you paid
someone who had no right to charge you.

*Salamander* and everything in it belong to Konami. Neo Geo is a trademark
of SNK.

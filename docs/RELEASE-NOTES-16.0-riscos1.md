OpenTTD 16.0 for RISC OS, first release.

This moves the RISC OS port from OpenTTD 15.3 to 16.0, released by the
OpenTTD team on 19 December 2026. Everything from the 15.3 release carries
over: windowed and full screen play, sound and music, HTTPS downloads of
online content, the optional NEON sprite drawer, the "Loading" box at
start-up, and the memory and crash-report fixes.

**What's new since 15.3-riscos1**

- **OpenTTD 16.0.** Among what the OpenTTD team added: trains can drive
  backwards; multiplayer companies can let anyone join without an invite;
  better map generation (desert rocks, coastlines near the map edges,
  control of the average land height); subsidies for cargo that uses
  cargo distribution; your own collections in the object, station and
  house pickers; a setting to scale how fast cargo payments age, so slow
  vehicles can pay on large maps; text filters in drop-down lists; and one
  window for all new-vehicle preview offers. OpenTTD's own changelog at
  https://www.openttd.org/ has the full list.
- **Other cores (MWC).** On a Raspberry Pi 4 with MWC (MultiWorkerCores,
  from !Cores) loaded, the game loop runs on another core beside the
  drawing, and so do cargo distribution and saving the game (autosaves
  too). Nothing needs setting up. Without MWC the game runs on one core as
  before. To keep it on one core even with MWC loaded, remove the `|` from
  the `Set OpenTTD$MWC 0` line in `!Run`.
- **Fixed: "Unexpected sprite".** Some NewGRFs stopped with a fatal
  "Unexpected sprite" error when loaded, for example OpenGFX+ Airports,
  which the "Yet Another UK Map 4096x4096" scenario needs. The faster file
  reading added in 15.3-riscos1 could read old data after jumping back in
  a file. 15.3-riscos1 has this bug; this release fixes it.
- **Built with** riscos-crossdev 1.16: GCC 16.2, UnixLib 5.0.3.14 and
  PThreadTicker 0.04.

Tested on a Raspberry Pi 4: a new game and the 4096x4096 UK scenario
(downloaded through Online Content) at full speed, saving, with MWC 1.07
and 1.09 loaded and with MWC removed.

**Saved games and settings**

Your settings, saved games and downloaded content stay in
`<Choices$Write>.OpenTTD` and are used by 16.0 as they are. 16.0 loads
games saved by 14.1 and 15.3, but **the older versions can't load games
saved by 16.0**, so keep a copy of any save you might want to take back.
For network games everyone needs the same version.

**Downloads**

- `OpenTTD-16.0-riscos.zip`: the game (`!OpenTTD`) with the OpenGFX
  graphics.
- `OpenTTD-16.0-riscos-OpenSFX.zip`: sound effects. Unzip it over
  `!OpenTTD`. (The same files as before.)
- `OpenTTD-16.0-riscos-Music.zip`: the OpenMSX music and the TimGM6mb
  SoundFont. Unzip it over `!OpenTTD`. (The same files as before.)
- Source archives for OpenTTD 16.0, SDL 2.32.10, LZO, xz, libpng and
  SoftMIDI 0.5.0, which the GPL requires to be available alongside the
  binary.
- `openttd-16.0-riscos.patch`: all the OpenTTD changes in one file.

Unzip on RISC OS (SparkFS, !InfoZip or similar) so the filetypes are kept.
To upgrade, replace your old `!OpenTTD` and unzip the OpenSFX and Music
zips over the new one.

**You need**

- RISC OS 5 on a Raspberry Pi 2, 3, 4 or 400 (or another ARMv7 machine with
  VFP).
- ARMEABISupport and SharedUnixLibrary 1.16 or later, both from !PackMan.
- Optional, on a Raspberry Pi 4: MWC (MultiWorkerCores) to use the other
  cores.
- For sound (and music): SharedSound (part of RISC OS 5), plus
  StreamManager and SharedSoundBuffer. StreamManager and SharedSoundBuffer
  are freeware by John Duffell and can't be included here. If you don't
  have them, download `ssb.zip` from Andrew Sellors' !RDPClient page and
  merge its `!System` into yours:
  https://orac.co.uk/software/rdpclient/rdpclient.html
  John Duffell's own site (now on the Internet Archive) has more details:
  https://web.archive.org/web/20110920080106/http://www.duffell.riscos.me.uk/
  Without them the game uses DigitalRenderer if you have it, or runs
  silently.
- For downloading online content: AcornSSL (part of RISC OS 5).
- About 128MB of free memory; very large maps need much more (a 4096x4096
  map about 200MB more).

The full list of changes is in CHANGELOG.md. Please report problems on the
Issues page, and include `<Wimp$ScrapDir>.OpenTTDlog` if you can.

![MGA Bonus Missions](MGABM%20Logo.png)

# Metal Gear AC!D: Bonus Missions

Fan-made ROM hack patches for **Metal Gear Acid** (PSP) that replace the randomly selected side missions for each of the 14 repeatable stages with fixed mission sets: **Elimination, Sneaking, Lockdown & Trackdown**. 

Additionally, stages that previously didn't feature a certain objective type get a handmade mission of said type added to it. There are **15 custom missions** in total and some of them even reward you with an MGS3 Pack! 

No game ISO is included. These are delta patches (.bps): you apply them to your own
dump of the game via a ROM patcher such as [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/). 

[Watch the trailer on YouTube!](https://youtu.be/K3HnY8GnHEU) — [Submit your fastest (native) times here!](https://www.speedrun.com/mgacid/levels)

## Mission table

![Metal Gear Acid bonus missions and objectives](Mission%20Table.png)

Native objectives are available in all regions. Custom missions (Custom Sneaking and Trackdown) are PAL/NTSC-U only. 

## Compatibility

| Region | Disc ID | ISO (example name) | Source SHA-256 |
|---|---|---|---|
| PAL | `ULES-00008` | `Metal Gear Acid (EU).iso` | `cbeb13506e67572df775b49039ccaff7ef887911a1313aaa8a718ea956339123` |
| NTSC-U | `ULUS-10006` | `Metal Gear Acid (US).iso` | `7c536b7793d8eb04180be325ba968b9956d8a9f2cde59c4f3b539accefa9f4fe` |
| NTSC-J | `ULJM-05001` | `Metal Gear Acid (JP).iso` | `4c2a8cc2a947a5f4759f598bb860829382da41f34aa85ec54049dbe49603d9c0` |

## How to apply

Use [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/), [PatchMyROM's BPS Patcher](https://patchmyrom.com/bps-patcher/) or
another BPS-capable ROM patcher in your browser, or download [Floating IPS](https://www.romhacking.net/utilities/1040/):

1. Open the BPS patcher of your choice
2. Select your own unmodified ISO for the matching region as the **ROM file**.
3. Select the matching `.bps` from `patches/<region>/` as the **Patch file**.
4. Apply the patch, then download/save the patched ISO under a new name.

ROM patchers check the BPS source checksum and will refuse a wrong-region,
wrong-version or already-patched ISO. The source ISO is never modified. 

## Recommended: use an endgame save

Playing with an endgame save is recommended, since repeatable extra missions 
only unlock after you have completed the story mission(s) for that area. 
There don't seem to be any compatibility concerns when it comes to saving your 
progress while playing on a patched ISO active and switching back to your 
unmodified game later, but creating backups of your saves is never a bad idea! 

If you don't have your own save, you can get one from sites like [GameFAQs](https://gamefaqs.gamespot.com/psp/920776-metal-gear-acid/saves) or download my PAL save pack from [speedrun.com](https://www.speedrun.com/mgacid/resources/aid3k).

## What the patches add

* **Trackdown** (PAL/NTSC-U): a random guard carries a note with the location
  of an MGS3 pack; eliminate the guard and pick up the pack at the now
  revealed location to finish the mission.
* **Custom Sneaking** (PAL/NTSC-U): make it to the ration goal without
  getting spotted to finish the mission.
* **Mission-list tags**, e.g. `Armory [Trackdown]*`. A trailing `*` marks an
  objective that is not native to the stage.
* **Result text** (PAL/NTSC-U custom stages): `Custom Mission accomplished.` /
  `You're pretty good!`
* **Map Select theme** and a matching (game) `ICON0.PNG` for each preset:
  orange `ELIMINATION PACK`, dark cyan `SNEAKING PACK`, purple `LD/TD PACK`
  (NTSC-J native Lockdown uses `LOCKDOWN PACK`).
* **NTSC-J** only switches between the native objective types and tags the
  mission names; briefing/result text stays in the original Japanese.

## Notes

* These are fixed presets built with my Bonus Missions Patcher GUI; per-mission
  choices are baked into each patch. 
* Every patch changes the intermission and/or stage scripts plus the Map
  Select colours and game icon; the original disc is not touched.

## Download info

### PAL — `ULES-00008` (`patches/pal/`)

| Patch | Size | SHA-256 |
|---|---|---|
| `MGA_All_Elimination.bps` | 1.76 MiB | `f3330f7e71781f2528b1c00e3c3ec857b60a97c0550826d76e4250bb5f1b1a1e` |
| `MGA_All_Sneaking.bps` | 9.82 MiB | `fc572ec930005cff667b5dd2dac91d25e043170368d505b01089e06ed77002b3` |
| `MGA_All_LD+TD.bps` | 18.70 MiB | `51a9c6a0823afd65dc705e5d0756b223d8826d95da7b82d6e404c20ae69db888` |

### NTSC-U — `ULUS-10006` (`patches/ntsc-u/`)

| Patch | Size | SHA-256 |
|---|---|---|
| `MGA_All_Elimination.bps` | 0.70 MiB | `9671d76376d7b353930b8e5ad6010ca60edec75cf4c6773aed18c64eb018af10` |
| `MGA_All_Sneaking.bps` | 6.63 MiB | `971c8a031602fb6a5ee94835f98bd19102d00355339df3411a12a9e119fed0ac` |
| `MGA_All_LD+TD.bps` | 13.26 MiB | `b7f68e326e0462938c3c358c461c9002506d06e37bd0ce967241673d13e7d559` |

### NTSC-J — `ULJM-05001` (`patches/ntsc-j/`)

The Japanese release is an earlier revision where the custom goal
patches are not reliable. **NTSC-J supports forcing native objectives only** — 
Trackdown and Custom Sneaking Missions are not supported. 

| Patch | Size | SHA-256 |
|---|---|---|
| `MGA_Native_Elimination.bps` | 0.70 MiB | `40e10576a38c9a2b219cc90f5c0759e5e85aa364b4e60a7dec3a3877b21b5aaf` |
| `MGA_Native_Sneaking.bps` | 0.70 MiB | `f24c82a80d179f0f22ef2164af1780e95647bf3157c11c653e059f5837478241` |
| `MGA_Native_Lockdown.bps` | 0.70 MiB | `3f47a0bd456b0a4d23967f8c6e6175ea299ff2403172e38a3376fdff31753320` |

## Verification

Each patch's SHA-256 is listed in the Download info tables above. All nine
patches were applied against their matching source dump and verified (source,
target and patch checksums).

## Credits / license

Patches and documentation by **MarlonH8**: 
https://www.youtube.com/@MARL0NH8 — https://x.com/MarlonH8

Released under the MIT License (see `LICENSE`). Metal Gear Acid and all related
names and assets are the property of Konami Digital Entertainment. This is an
unofficial fan project, not affiliated with or endorsed by Konami. No game ISO
or original game asset is included; you must supply your own dump.

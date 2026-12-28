# Switch 2 kits

[Browse 93 PNK builds for 87 titles](kits/) for switch2-core. Match the first 16 characters of the filename to your title ID. Each file is a game profile. You need your own game dump.

## Updated kits

Use the 0.1.1 kit that matches your game build. The 0.1.0 kits remain available in [kits/](kits/).

| Game | Game build | Kit download |
| --- | --- | --- |
| Hyrule Warriors: Age of Imprisonment | v196608 | [04003F40232DE000-0.1.1.pnk](kits/04003F40232DE000-0.1.1.pnk?raw=true) |
| Fire Emblem Fortune's Weave | v131072 | [04007EF01F8AE000-0.1.1.pnk](kits/04007EF01F8AE000-0.1.1.pnk?raw=true) |
| Persona 3 Reload (Nintendo Switch 2) | v262144 | [040091C0232EE000-0.1.1.pnk](kits/040091C0232EE000-0.1.1.pnk?raw=true) |
| Pokemon Pokopia | 3.0.0 | [0400A3A01EE4C000-0.1.1.pnk](kits/0400A3A01EE4C000-0.1.1.pnk?raw=true) |
| The Adventures of Elliot: The Millennium Tales | v196608 | [0400B6302227E000-0.1.1.pnk](kits/0400B6302227E000-0.1.1.pnk?raw=true) |
| Mario Kart World | 1.9.0 | [0400C3F00006E000-0.1.1.pnk](kits/0400C3F00006E000-0.1.1.pnk?raw=true) |

These six kits are unsigned. Confirm the import in switch2-core and rebuild any pack made with an older kit. Persona 3 Reload uses the donor shader map. Full shader extraction for that title remains unverified.

## Original builds

The [build report](report.tsv) records donor repositories, versions and omitted settings for 85 generated kits. Two hand-built kits are marked as kept in the report.

| Title ID | Game | Kit version |
| --- | --- | --- |
| 040041E0212AE000 | Fast Fusion | 0.1.0 |
| 0400486024DEC000 | The Legend of Zelda: Ocarina of Time | 0.1.1 |

The profiles draw on [BananaNative](https://git.eden-emu.dev/Wick3dPhant0m/BananaNative), [nxnative](https://github.com/seedds/nxnative) and [asterwake](https://github.com/Link-248/asterwake). See each kit manifest for credits.

## Verification

All 93 kit manifests match a title ID in the report. Gameplay compatibility has not been verified. To verify downloaded files, run `sha256sum -c SHA256SUMS` from the repository root.

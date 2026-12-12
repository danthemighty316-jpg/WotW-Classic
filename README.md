# WotW Classic Restoration

**Release qualification is in progress. No compiled release has been published yet.** This repository is reserved for distribution documentation and audited compiled release assets.

A Windows restoration of Jeff Wayne's *The War of the Worlds* (1998), preserving its original single-player rules, campaigns, interface, artwork and faction-specific sound through resources imported from your own retail copy.

Classic follows the original game. Enhanced changes and multiplayer are not included. The implementation and research remain private; this is a compiled distribution, not an open-source engine release. This project is unofficial and is not endorsed by the original rights holders.

## Download and requirements

Get the complete Windows ZIP from [Releases](https://github.com/danthemighty316-jpg/WotW-Classic/releases). Check its SHA-256 against the accompanying `SHA256SUMS.txt`, then extract the entire ZIP to a writable folder. Keep `WotWClassic.exe`, `Game` and `_internal` together.

- **Windows:** 64-bit Windows 10 or11 on an Intel/AMD x64 PC. The game Player is 32-bit; the importer/launcher is 64-bit. Qualification was performed on Windows 11; a separate clean-Windows 10 certification has not been performed.
- **Graphics/audio:** Direct3D 11-capable graphics and a working Windows audio device. Minimum hardware specifications have not been independently established.
- **Storage:** Allow about 6 GiB per installed edition, in addition to your original sources. The current importer requires at least 57.5 GiB free on the destination volume before starting: its bounded 7.5 GiB installation reserve retains a 50 GiB free-space safeguard. That safeguard does not occupy space or run a full verification on every game launch.
- **Original content:** Compatible Human and Martian retail resources from the same supported edition, including the original CD-audio tracks.

No Python installation, Unity Editor or permanently mounted disc is required after import. Keep your original media and backup copies safe.

## Supported editions and sources

Supported original editions are **English, Italian, Spanish, German and French**. Identification uses resource contents, not a required download archive name or folder layout. Unknown executable revisions and incompatible or mixed editions are rejected.

You may combine compatible original sources:

| Source | What to provide |
|---|---|
| Physical CDs or readable mounted discs | Both faction discs; choose their drive roots. Audio requires a supported CD-audio read path. Virtual optical-drive input has been qualified; separate physical-drive hardware certification has not been performed. |
| BIN/CUE images | Select the CUE files, keeping every referenced BIN beside its CUE. Mixed-mode CD-audio tracks are read from their original track layout. |
| ISO images | Both factions' original data. A data-only ISO generally needs supplementary original audio. |
| Extracted folders or individual original files | Complete compatible resources for both factions. Folder names and the original installation directory layout are not mandatory. |
| Supplementary audio | Compatible original audio-bearing CDs/images or lossless original WAVE tracks matching the supported edition's original soundtrack. |

The original executable may be needed as an import source for authenticated game data; it is not supplied with this restoration. The importer copies and verifies resources into a complete local installation. It does not edit your original sources.

A folder or data-only ISO may omit CD audio. Add the compatible original audio-bearing disc/image or the original lossless WAVE tracks requested by the importer. It will report missing or unsupported content; substituted music, invented tracks and silent replacements are not accepted. Do not rename unrelated files to bypass an error.

## Install and play

1. Open the top-level **WotWClassic.exe**.
2. Choose **Import original game**. Use **Add folder / CD** for folders/drives and **Add files / images** for images or individual original files. Add both factions and any required authentic audio supplements.
3. Select a fresh destination outside the source folders, then choose **Identify and install**. Let resource and soundtrack verification finish.
4. On **Play**, select the completed installation and choose **Play Human** or **Play Martian**.
5. Use the game's original New Game/Load menus. Save and quit through the game normally.

After installation you can unmount the discs and move the selected import staging sources out of the way. Keep the completed installation intact: the game reads its sealed resource catalogue and local soundtrack. **Find installation** registers an existing completed installation; **Verify files** performs an explicit full check. Normal launches use a quick preflight and validate resources as they are read.

Installation is a one-time operation for each edition. The two factions share that edition's completed installation. There is no need to import again before every session.

## Saves and settings

User files are separate from installed game resources:

- Settings and installation registrations:`%LOCALAPPDATA%\WotWClassic`
- Campaign saves:`%LOCALAPPDATA%\WotWClassic\Campaign\SaveGame`

Original-format saving is preserved. Back up saves before copying or moving them. Original English x86 Human and Martian saves have been qualified through ordinary Load, continued gameplay, saving and fresh-process reload. This is not certification of every patched, modified or international save revision.

To copy a compatible original save, first launch the desired faction, reach its main menu and quit normally. This initializes the campaign storage. Then copy the backed-up save into `Campaign\SaveGame`, creating only the `SaveGame` subfolder if necessary. Do not populate a new, uninitialized `Campaign` directory: existing unmarked directories are preserved and require migration. Use the original faction/slot filenames.

Do not modify the sealed installation's resources or catalogue. Keep saves/settings backups separate from it.

## Troubleshooting and limitations

- **Missing edition/resource/audio:**Check that both faction sources are compatible. Add the missing authentic original source and select a fresh destination for a retry. Preserve successful installations and existing saves.
- **Insufficient space:**The current importer retains the 50 GiB free-space safeguard described above. Clear unrelated space or choose another volume; do not delete your only original sources.
- **Unrecognized save:**Keep its original untouched. Unsupported/corrupt versions must not be forced through the reader.
- **Startup or interaction failure:**Record the exact message and reproduction steps. Windows Player logs are normally in `%USERPROFILE%\AppData\LocalLow\WotW Classic\War of the Worlds Classic\Player.log`.
- This initial release supports single-player Windows play. Classic multiplayer, Linux/macOS/ARM-native builds and Enhanced features are not included. The binaries are unsigned; code-signing certification is not claimed.
- A historical native crash during an Information-panel test had no isolated proven cause. Subsequent repairs and owner interaction tests passed; universal crash-free operation is not claimed. Report reproducible failures with edition, faction and steps.

## Credits, rights and licences

Credit belongs to the original game's creators and rights holders; original credits remain accessible in game. Thanks to the restoration community, original-save contributors and owner testers for their research and reports.

Original game names, music, voices, films, artwork and retail resources belong to their respective rights holders. **No original retail game files or soundtrack are supplied.** Provide your own compatible original sources; this distribution does not grant rights to redistribute them. Private implementation source and research are not included or licensed as open source.

Bundled software retains its own terms. See [Third-party notices](THIRD_PARTY_NOTICES.md) and the included `licenses` directory. In particular, use and further distribution of the Microsoft component are subject to the included CPython Windows Additional Conditions. Preserve all applicable notices and restrictions.

## Bugs and community

Report reproducible bugs through [GitHub issues](https://github.com/danthemighty316-jpg/WotW-Classic/issues), or join the owner's [WotW Restoration Discord](https://discord.gg/8S8C3NhnGr).

Include edition, faction, build version, exact steps and the error text. Review logs for personal details before sharing. Do not upload original discs, extracted retail content, soundtrack files or private saves publicly. For updates, use [Releases](https://github.com/danthemighty316-jpg/WotW-Classic/releases) and [Release notes](RELEASE_NOTES.md).

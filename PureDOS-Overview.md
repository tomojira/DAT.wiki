## Basic concepts

- A DOSZ is a renamed ZIP file that contains all of the game's static files. Variable files such as configuration are usually left out, but they can be included as well if they're needed for the game to run, since a DOSZ should be playable on its own. The point is to essentially have single "rom" files that can easily be loaded by the emulator, which will be DOSBox Pure for our purposes.
- A DOSC is also a renamed ZIP file, and it contains variable files installed by the game (often sound card configuration). When a DOSC is in the same folder as a DOSZ with the same filename, they will be loaded together. Both will determine the RA hash.
- A DOS.YML is a text file included in the DOSC that configures various emulator options. Refer to this page for all the options available: https://github.com/PureDOS/Specs/blob/main/DOS.YML.md
- The DOSC can also include copy protection removal (aka cracks) in IPS or BPS patch format. A patch named `GAME.EXE.IPS` will automatically be applied to `GAME.EXE` on the fly as you load the game, without permanently patching it. This allows the authentic files to be preserved in the DOSZ while still removing copy protection checks (e.g. a prompt asking you for an answer from the manual).
- A DOSC can create a menu with multiple options when launching a game. If you create a folder in the DOSC with square brackets around the name, like `[MT-32 Sound]`, and include different configuration in that folder, the player can then choose that option to launch the game with the given setup. The configuration at the root of the DOSC will be given an option called "Default".
- The filename of the DOSZ/DOSC should be `Game Title (Year of Release) (Developer or Publisher)`, plus an optional `(Variant Type)` at the end.
- Refer to this page for more details: https://github.com/PureDOS/Specs/blob/main/DOSZ-and-DOSC.md

## Installation media

- Floppy disks are generally referenced using The Good Old Days (TGOD), Total DOS Collection (TDC), or Digitoxin. TGOD has been used most often, but is no longer active, so the latter two may be preferred. DAT files for all of them are viewable and linkable here: https://puredos.github.io/dat-browser/
- Pay attention to disks that TGOD has marked as "Verified", e.g. https://www.goodolddays.net/en/diskimages/?id=821. The equivalent for TDC and Digitoxin have `[!]` in the title, e.g. https://puredos.github.io/dat-browser/?/Incredible+Machine,+The+(1993)(Sierra+On-Line,+Inc.)+%5BIMA%5D%5B1440k%5D%5B!%5D. But unverified disks can still be referenced if necessary.
- CDs are generally referenced using Redump or TDC, e.g. https://redump.info/disc/10234 or https://puredos.github.io/dat-browser/?/Bud+Tucker+in+Double+Trouble+(1996)(TopWare+CD-Service+AG)+%5BISO%5D
- When using TDC, this site is very helpful: http://www.totaldoscollection.org/nugnugnug/. The master lists ZIP includes text files to quickly search through and see what exists. The Wiki Notes text files can have useful information on each entry. Sometimes they tell you if TDC's media is the same as TGOD or Redump.
- TDC#23 (the revision from 2025) has often been specifically referenced in the DATs, in case a future revision changes a filename. But in many cases it will probably be the same in TDC#24 onwards. The general DAT browser includes all TDC revisions and shows the differences between them, e.g. https://puredos.github.io/dat-browser/?/Pool+of+Radiance+v1.3+(1992)(Strategic+Simulations,+Inc.)+%5BRole-Playing+(RPG)%5D

## Installing a game

- Any fork of DOSBox can be used to install a game, but this will cover DOSBox Pure in RALibretro.
- You can place your installation media in a DOSZ (add it to a ZIP archive and rename the extension) to open it in DOSBox Pure.
- In the file list, choose `A:\INSTALL.EXE` or `D:\INSTALL.EXE` or whatever the installer may be and follow the instructions to install the game.
- Installed files will appear in your `RALibretro\Saves` folder, in a file with a `.pure.zip` extension, such as `Terminator, The - SkyNET (USA).pure.zip`

## Extracting files from disc images

- If installing doesn't work, or manually extracting files is desired, you can use 7-Zip with the Iso7z plugin to extract from ISO and CUE/BIN files: http://www.tc4shell.com/en/7zip/iso7z/
- 7-Zip can also extract many floppy disk IMG files without a plugin.
- Another option is using `xcopy` in DOS. Go to the command line and enter (for example) `xcopy d:\ c:\xcopy /s /e`. The first parameter is the source path (`D:\` if's a CD, `A:\` if it's a floppy disk), the second is the destination (can be any folder name in `C:\`), and `/s /e` includes all subdirectories. You can then find the files in the `.pure.zip` file in your Saves folder.

## Official patches

- Floppy disks and CDs might not always have the final version of the game. PCGamingWiki can sometimes tell you the latest version and link to patches: https://www.pcgamingwiki.com/wiki/Home
- A good general source of patches is here: https://www.patches-scrolls.de/

## Creating a DAT file

- To create an XML format DAT file from a DOSZ, use MakePureDOSDAT: https://github.com/PureDOS/MakePureDOSDAT
- The program is used from the command line. An example of how it might be used to write to an XML file: `.\MakePureDOSDAT.exe '.\SimCity (1989) (Maxis).dosz' > simcity.xml`
- MakePureDOSDAT will automatically interpret the DOSZ's filename structure `Game Title (Year of Release) (Developer or Publisher) (Variant Type)` and write them to `<description>`, `<year>`, `<developer>`, and `<variant>` elements. It will also create a `<parent>` element if the game uses the parent/child DOSZ feature.

## Browsing the DAT files

- The DAT files can be browsed directly on the GitHub page: https://github.com/PureDOS/DAT. Click one, then click Raw and save the page to download them.
- The main DAT file is `PureDOSDAT.xml`, but some games can be categorized as Freeware, Mods, or Adult and split into those files instead. The Variants files include Digital variants (e.g. GOG and Steam versions that aren't quite the same as the main version), Install media, Language variants, and other alternate versions in Misc. `PureDOSDAT_Extra.xml` contains DOSX files (another kind of renamed ZIP file) used for MT-32 and General MIDI support.
- Many games are split into the "unverified" folder as well, until they're eventually verified and moved into the main section.
- DOSCs can be downloaded from the "dosc" folder.
- Instead of browsing GitHub and dealing with large XML files, a more convenient option is using the PureDOS DAT Viewer: https://puredos.github.io/dat/. You can search for individual games and see all their data in a friendlier interface than the raw XML data, plus direct download links for their DOSCs. You can copy all search results as a DAT, or copy an individual game using the copy button in the top right of its page, then paste it in a text editor and save it as XML.
- Note that there is a difference between the general DAT browser (https://puredos.github.io/dat-browser/) and the PureDOS DAT Viewer (https://puredos.github.io/dat/). The former includes DAT files for TGOD, TDC, and Digitoxin, and is mainly used just to reference file lists from these sources. But the latter is only for the PureDOS project, and is better for browsing it since it includes a game's associated comments, links, embedded data, and DOSC downloads.

## Building a DOSZ using DoDAT

- A program called DoDAT has been created especially for this project: https://github.com/schellingb/DoDAT
- Load a DAT file in DoDAT and place the matching files in the input folder, then build the games you want.
- DoDAT is capable of looking for matching files within ZIP, IMG, ISO, and CUE/BIN files.
- Other programs like RomVault can also be used to build DOSZs, but they lack some of the features of DoDAT. More information on RomVault is in the project readme: https://puredos.github.io/

## Embedded data in DAT files

- One of the special features of DoDAT is the ability to generate entire files using embedded data in the DAT file. The contents of a file can be included in a `data=""` attribute in Base64 format, like this:
`<rom name="DOS.YML" size="17" crc="96974fc7" md5="3bd57cdc515bb52b9d71eaadc7ad6f31" sha1="a596efb9fdc80c46388b5b942bb709257dcb9f1b" data="bWVtX3NpemU6IDMyNzY4DQo="/>`
- This can only be done with small files, but it's often essential for variable files or DOS.YML files that are included in the DOSZ to ensure the game is playable. It allows DoDAT to conveniently generate them without following the exact installation instructions to manually create the matching versions.
- This tool can be used to convert a file to Base64: https://emn178.github.io/online-tools/base64_encode_file.html
- The PureDOS DAT Viewer provides buttons to view the contents or download files with embedded data in the DOSZ File List for a game. For example: https://puredos.github.io/dat/?/King%27s+Quest+V+-+Absence+Makes+the+Heart+Go+Yonder!+(1990)+(Sierra+On-Line). This can be useful to get the matching files for programs like RomVault that don't support generating embedded data.
- A program called ExtractDATEmbeds can be used to generate all embedded files from a DAT ahead of time: https://github.com/PureDOS/ExtractDATEmbeds. This may also be useful for RomVault.

## Embedded patches in DAT files

- A patch in IPS or BPS format can be embedded in a DAT in Base64 to transform one file into another. For example:
```
<rom name="GAME.OVR" size="206105" crc="7e3735da" md5="cfb8387704f6bb517935da09cb11dd66" sha1="31c12ed05c5745459df5e6cbd0369dbcbcf302c5" date="1992-09-04 04:17:14">
	<patch data="UEFUQ0gADNgAAnUCRU9G" size="206105" crc="e998163c" md5="2ac38b4b35a33dafd375b76957463804" sha1="1f59247a85014a49db3263048a5a61c5646dbad4"/>
</rom>
```
- In this example, the file with `crc="e998163c"` etc. is identified and the IPS patch `UEFUQ0gADNgAAnUCRU9G` is applied to change it into `GAME.OVR` with `crc="7e3735da"` etc.
- The purpose of this is to force multiple versions to match when the difference between them is very small. For example, a GOG variant might only have a few bytes different, so instead of maintaining 2 versions, it could have a small patch embedded in the main version, making the DATs simpler.
- This could also be done when a game's installation process slightly modifies files from the disc. Normally this would prevent DoDAT from building a DOSZ from the disc image, and force a manual installation in DOS to get the right files. But if the difference is small enough, an embedded patch could allow DoDAT to conveniently build it and avoid the annoying installation process.
- When the difference is small, IPS patches are preferred because they have a smaller file size. But as the differences grow more complex, BPS patches may end up being smaller, so both can be acceptable depending on the situation.
- Use Floating IPS to create both IPS and BPS patches: https://www.romhacking.net/utilities/1040/

## DAT comments and links

- Underneath the `<description>`, `<year>`, `<developer>`, and optional `<variant>` elements in a DAT, the `<comment>` element is added. The comment usually references the installation media used (Redump, TDC, etc.) and can provide precise installation instructions if there's a config file in the DOSZ that needs to be reproduced. (Generating them from embedded data or downloading them from PureDOS DAT Viewer is preferred, but it's still good to have this information)
- The comments often say "DoDAT can/cannot build this directly from the disc image" to let you know how to handle it beforehand. When it says it can't, manually installing the game in DOS is required to get the correct files. But if it can, you can conveniently skip all of that and build the DOSZ directly from the IMG, ISO, or CUE/BIN.
- Another element, `<comment_dosc>`, explains what the DOSC does for the game, e.g. reducing game speed, or containing copy protection removal, config files, MT-32 music option, etc.
- Finally `<link>` elements link to databases like Redump or the general DAT browser, or to store pages on GOG or Steam, or to patches or freeware, etc. Attributes like "media", "store", "patch", "freeware", or "driver" are used to label them.
- PureDOS DAT Viewer is highly recommended for viewing the comments and links instead of looking through the raw XML files: https://puredos.github.io/dat/

## Comparing file lists

- A program called HashMyFiles is very useful: https://www.nirsoft.net/utils/hash_my_files.html. Drag folders into the program to quickly compare different versions of a game and see what files don't match.
- The DAT browser has a feature for comparing appropriate GOG and Steam store lists with your DAT files: https://puredos.github.io/dat-browser/. Click the button with 3 dots at the bottom and paste your own XML data to add it, then paste a GOG/Steam store list and add that. You can then click the compare button next to one of them. This can be helpful for a quick look if you don't actually own the game on GOG or Steam.
- To get an appropriate GOG store list with file hashes, go to https://www.gogdb.org/, find a game, then go to the Builds tab -> select a Build ID -> select a Manifest ID -> edit "manifest" in the URL to "meta". For example, Police Quest 1: https://www.gogdb.org/meta/3317b580d2caca03f2105299715ad2a6. Copy the entire JSON file.
- To get an appropriate Steam store list with file hashes, go to https://steamdb.info/, find a game, then go to the Depots tab -> select the Depot ID -> View file hashes. You must log in with your Steam account to do this. For example, Police Quest Collection: https://steamdb.info/depot/494741/?show_hashes. Highlight and copy the 3 columns of the table.

## Game data at the root of a DOSZ

- Keeping the game data at the root of a DOSZ will cause it to be directly in `C:\` in the emulated hard drive in DOSBox Pure. This is generally preferred for simplicity, reducing the size of the DATs and the complexity of the DOSC folder structure.
- However, some games will refuse to work properly in `C:\`. If the game won't start, or if it crashes or has some other mysterious issue, moving the files to `C:\GAME` (or whatever folder name) is one thing to test.
- Keeping the game data in folders can also be done when dealing with parent/child DOSZs, or with shared .savename DOSZs.

## CD images in DOSZs

- Sometimes entire CD images need to be included in a DOSZ if there's a CD check. When this happens, the ISO or CUE/BIN should be converted to CHD format with no compression. chdman can be used for this: https://wiki.recalbox.com/en/tutorials/utilities/rom-conversion/chdman
- You can create a BAT file with this line: `for /r %%i in (*.cue, *.gdi, *.iso) do chdman createcd -i "%%i" -o "%%~ni.chd" -c none`. When running this in the same folder as `chdman.exe`, it will convert all CD images in the folder to uncompressed CHD.
- To keep things organized, the image can be placed in `C:\CD` instead of at the root with the normal game files.
- Games like this may give multiple options for the installation size on the hard drive, e.g. a Small size that might only be a few MB with most files loaded from the CD, and a Large size that might be dozens of MB with fewer files loaded from the CD. The latter might be faster on a real machine, but DOSBox reads from the CD so quickly that it might not matter. If no difference is noticeable, use the smallest size to keep the DOSZ file size lower and avoid redundantly repeating too many files from the CD to the hard drive.

## Converting CD audio tracks with CHDtoOGG

- If a CD image includes audio tracks (not just one data BIN), using CHDtoOGG is recommended to convert them to OGG files, greatly reducing the file size: https://github.com/PureDOS/CHDtoOGG
- The image must be converted to CHD first, even though it will return to a CUE with many OGG files after.
- To get the XML data of the new files and write it to a file: `.\CHDtoOGG.exe -i '.\Game (USA).chd' -o '.\Game (USA).cue' -x > game.xml`. Paste this data over the normal CD image data in your DAT.
- The `-n` option is used when the data track BIN is not actually needed (i.e. there is no CD check), but the game still plays music from the audio tracks. This gives you an empty dummy data track along with the OGG files to reduce the file size even further.
- Refer to the GitHub page for more details.

## No-CD setups

- Sometimes games that seem to require a CD inserted can actually be set up to run without one. This is preferable to potentially allow more people to match with the file list if they don't own the exact CD that was used for the included CD image. But it's difficult to determine. Sometimes PCGamingWiki explains how to do it, or blogs or forums or other sources can be found in a search engine.
- Editing paths from `D:\` to `C:\` in config files sometimes works, but not if there's still a hard CD check.
- Note that no-CD cracks aren't used for the purposes of this project, since the original EXE should generally be preserved in the DOSZ, and the DOSZ should be playable on its own (so the crack can't just be in the DOSC as a patch either, since it would leave the DOSZ unplayable without the DOSC or a CD image).

## DOS.YML in the DOSZ

- A DOS.YML is usually only found in the DOSC, but it can be in the DOSZ if necessary for the game to run.
- A common cause is some late 90s games requiring more than the default 16 MB of RAM in DOSBox. `mem_size: 32768` can be set for 32 MB, or `mem_size: 65536` for 64 MB.
- CPU settings are an exception here, since it's something that's more commonly tweaked in DOSBox. Even if a game can't run without changing the speed, the DOS.YML shouldn't be added to the DOSZ.
- When a DOS.YML is in a DOSZ, it should have embedded data. It can also be added to the "yml" folder on the GitHub page: https://github.com/PureDOS/DAT/tree/main/yml

## Removing Windows-only files

- Sometimes later DOS games install Windows-only files as well. These can be removed to keep the DAT sizes smaller.
- PIF files (Windows shortcut files) and ICO files (icons that only appear in Windows) are commonly removed.
- EXE files that only run in Windows can also be removed. DOSBox will give an error when an EXE file can't run in DOS.

## File timestamps

- Preserving the original file timestamps is preferred in the DATs, like so:
`<rom name="DOOM.EXE" size="709905" crc="be91c727" md5="e2382b7dc47ae2433d26b6e6bc312999" sha1="aa0668fae2f743ee5e3e5634ee42d3c8ace7d907" date="1995-02-01 01:09:04"/>`
- However, the installation process doesn't always preserve these dates - it might show the current date and time instead. These are cases where you may need to extract the original files from the CD or floppy disk.
- MakePureDOSDAT will automatically include the file timestamps, except when they're the current year, in which case they'll be excluded.

## Large .pure.zip file sizes

- Some games from the late 90s can create large swap files (even up to 40 MB) in their `.pure.zip` file. This can sometimes be prevented by setting `mem_size: 32768` (32 MB) or `mem_size: 65536` (64 MB), but it may be unavoidable.
- Games can sometimes also generate many new files in the `.pure.zip` after playing them. If the files are static and predictable and the overall file size is large, you can consider including them in the DOSZ, as if they had been installed from the beginning.

## Copy protection removal

- Older games (especially from floppy disks) sometimes prompt for answers from a manual, as a form of copy protection. If available, cracks in the form of IPS or BPS patches can be included in the DOSC to skip the prompt or make it always succeed. A patch called `GAME.EXE.IPS` in a DOSC will automatically apply to `GAME.EXE` without permanently patching it.
- Some games heavily rely on referencing the manual as an integrated game mechanic. This kind of "copy protection" can't and shouldn't be removed.
- TDC often includes both a cracked file and the original file backed up with an underscore in the extension (e.g. `GAME.EXE` and `GAME.EX_`). Their Wiki Notes text files are very useful for providing these cracks (in the form of hex editing instructions): http://www.totaldoscollection.org/nugnugnug/
- When the difference between the original file and cracked file is small, IPS patches are preferred because they have a smaller file size. But as the differences grow more complex, BPS patches may end up being smaller, so both can be acceptable depending on the situation.
- Use Floating IPS to create both IPS and BPS patches: https://www.romhacking.net/utilities/1040/

## XOR patches

- A program called MakeXORPatch can create a special type of patch: https://github.com/PureDOS/MakeXORPatch. This patch will use an XOR comparison with an existing file to generate a new file.
- The purpose of this is to have a way to generate necessary files that might not be safe to distribute directly in the DOSC (i.e. copyright issues). For example, a game's sound configuration might not always create a simple little config file with variable options - it can copy or move entire drivers around, and the presence of the driver in the game folder determines how the sound works. An XOR patch allows the driver to be generated in the right place without actually including any of its content.
- This can be used to essentially "copy" and/or "rename" a file. For example, Lode Runner: The Legend Returns has a file `AUDIO\SBP2FM.ADV` which gets copied up a directory and renamed to `MIDPAK.ADV` when set as the active driver. Recreate this setup in MakeXORPatch's folder with `AUDIO\SBP2FM.ADV` and `MIDPAK.ADV` (both files are identical, just renamed and in different positions - MakeXORPatch relies on the subfolder positions within its own folder when producing a patch). Then run `.\MakeXORPatch.exe .\AUDIO\SBP2FM.ADV .\MIDPAK.ADV MIDPACK.ADV.XOR` to create the patch, `MIDPACK.ADV.XOR`, which will essentially just copy and rename the file for this audio setup. Because the file is identical, it's a tiny "patch" with no differences to describe.

## CPU speed

- Games up to around 1993 can often run too fast depending on the number of CPU cycles used by DOSBox. CPU settings in the DOS.YML allow this to be corrected. For example, `cpu_year: 1985` reduces the speed to roughly correspond with a CPU from that year - specifically, it restricts the speed to 2750 cycles in DOSBox. When this option isn't explicitly set on a game that uses a static number of cycles, DOSBox Pure may use the year in the filename to determine it, or it may just use 3000 cycles if that isn't present.
- After around 1993, games often have a dynamic speed. With these games, `cpu_max_year` is preferred over `cpu_year`. Instead of restricting to a specific number of cycles, it limits the maximum number of cycles, allowing it to dynamically fall below that number. When this option isn't explicitly set on a game with dynamic speed, DOSBox Pure may use unlimited cycles (potentially hundreds of thousands), so this setting allows you to avoid being too wasteful and demanding on the player's computer if higher speeds aren't needed.
- To see whether a game has static or dynamic cycles, RetroArch can be used. Go to DOSBox Pure core settings -> Performance -> Show Performance Statistics -> Detailed information. This will show an overlay at the top of the screen with the game's current number of cycles (among other things, like the current resolution and current FPS).
- When using `cpu_max_year` with later games, keep an eye on the Drawn FPS in RetroArch's overlay. You may be able to reach 60 FPS if you don't lower it too much. But note that a game's framerate is not always affected by CPU speed.
- To see what year corresponds to what number of cycles, refer to this: https://github.com/PureDOS/Specs/blob/main/DOS.YML.md#cpu-speeds. It also shows a comparable real CPU, but this is a very rough approximation, since DOSBox doesn't emulate things that accurately.
- `cpu_cycles` can also be used if fine-tuning between the years is necessary, though using years is often preferred for simplicity and abstraction from the DOSBox concept of cycles.
- When deciding what speed is best for a game, you can look up its minimum or recommended CPU, if it was ever given. MobyGames might have this information in their Specs tab, e.g. https://www.mobygames.com/game/681/system-shock/specs/. The cover scans might also mention it, e.g. https://www.mobygames.com/game/681/system-shock/cover/group-5117/cover-612991/. You can then compare the CPU model with the corresponding year in the chart above.
- Even if a game has no speed issues, a CPU setting is almost always set as a matter of course. It can be the year of release of the game if there's no reason to lower it. An exception is if `cpu_max_year` goes beyond 1998 - in that case, it should be left unlimited unless there's a specific reason to use 1999 or 2000 (i.e. Build Engine games use `cpu_max_year: 2000` because they may have issues when unlimited, but the max setting of 2000 still helps them reach 60 FPS).
- If a game fails to start or crashes, changing the CPU speed is one of the first things to test. Sometimes old games simply don't work at all when the CPU is too fast.

## Auto-running the game and skipping obstructions

- After opening a DOSZ, DOSBox Pure will normally show the file list - unless only one executable file exists, in which case it will automatically run it. But the `run_path` option can be used to always automatically start the game, e.g. `run_path: C:\GAME.EXE`. This is a standard that is always done.
- The `run_input` option can skip past obstructions to get straight to the game. For example, if a text menu appears with graphics and sound options, keys can be entered like `run_input: 22(ENTER)`. 
- `(WAIT:1000)` can be included in the `run_input` to fast-forward, with the number being the number of milliseconds. Note that this is affected by the CPU speed, so wait until that is solidified before fine-tuning a number.
- `(WAITMODECHANGE)` will automatically fast-forward ahead until the resolution changes, or until text mode changes to graphics mode. `run_input: (WAITMODECHANGE)` is very commonly used as games often start in a 640x400 text mode before changing to 320x200. It's recommended to do this so emulators like RetroArch start with their window size matching the game's main resolution, instead of basing it on a brief 640x400 view.
- In RetroArch, if you go to DOSBox Pure core settings -> Performance -> Show Performance Statistics -> Detailed information, a pop-up will show the startup resolution for a game, and an overlay at the top will show the current resolution. The 640x400 view can be very brief, so this can help confirm whether to use `(WAITMODECHANGE)`.
- Refer to this for more details: https://github.com/PureDOS/Specs/blob/main/DOS.YML.md#run-input-sequence

## AdLib and Sound Blaster

- AdLib and Sound Blaster were standard sound cards for IBM PC-compatibles that are automatically supported in DOSBox. These are the default options that should be chosen when configuring a game's sound.
- AdLib -> Sound Blaster -> Sound Blaster Pro -> Sound Blaster 16 is the order of release from the late 80s into the 90s. Choose the most recent option when it's available.
- The default settings chosen for Sound Blaster are Port 220, IRQ 7, DMA 1, High DMA 5 - matching the defaults in DOSBox Pure. Games may detect this automatically, but sometimes they might try to set something else. The High DMA setting only appears for Sound Blaster 16.
- Older pre-AdLib games may use PC speaker sound as the default, or sometimes three-voice Tandy/PCjr sound if they support it.

## MT-32 support

- The Roland MT-32 was a MIDI synthesizer module: https://en.wikipedia.org/wiki/Roland_MT-32. Many DOS games support it and benefit from greatly improved music over the standard AdLib/Sound Blaster music.
- If you own the rom files from an MT-32, you can build them into DOSX files, `MT-32 ROM v1.07 (1987) (Roland).dosx` or `CM-32L ROM v1.02 (1989) (Roland).dosx`. The DATs for these are found in `PureDOSDAT_Extra.xml` on the GitHub page.
- In a game's DOSC, you can create a menu option for MT-32 by creating a folder called `[MT-32 Sound]` (if all sound is affected) or `[MT-32 Music]` (if music changes, but sound effects are handled by Sound Blaster). Place a DOS.YML with `sound_mt32: MT-32 ROM v1.07 (1987) (Roland).dosx` or `sound_mt32: CM-32L ROM v1.02 (1989) (Roland).dosx` in this folder, along with whatever configuration the game uses to determine the sound. The game will then show a menu with Default (generally for AdLib/Sound Blaster) and MT-32 options. Choosing MT-32 will load the appropriate roms from the DOSX if it's in the same folder as the game.
- Vogons Wiki is essential for learning if a game properly supports MT-32: https://www.vogonswiki.com/index.php/List_of_MT-32-compatible_computer_games. It also tells you which of the two DOSXs to use. If the MT-32 'Old' column says "Yes", use MT-32 ROM v1.07; if the CM-Series column or MT-32 'New' column says "Yes", use CM-32L ROM v1.02. If none of these three columns say "Yes", you can just use MT-32 ROM v1.07.

## General MIDI support

- General MIDI (GM) was a standardized MIDI specification that was established later than the MT-32: https://en.wikipedia.org/wiki/General_MIDI. The Roland SC-55 (Sound Canvas) is a famous example of a module that used the specification. Many DOS games support GM output for greatly improved music over the standard AdLib/Sound Blaster music.
- A `.sf2` SoundFont file is used by DOSBox to play GM music. Countless SoundFonts exist, but the one commonly used by the DATs is `SoundFont Roland SC-55 Presets (2015) (Deemster).dosx`. Its XML data can be found in `PureDOSDAT_Extra.xml` on the GitHub page. The source of the file is here: https://www.vogons.org/viewtopic.php?p=599227#p599227
- In a game's DOSC, you can create a menu option for GM by creating a folder called `[General MIDI Music]`. Place a DOS.YML with `sound_midi: SoundFont Roland SC-55 Presets (2015) (Deemster).dosx` in this folder, along with whatever configuration the game uses to determine the sound. The game will then show a menu with Default (generally for AdLib/Sound Blaster) and General MIDI options. Choosing General MIDI will load the appropriate SoundFont from the DOSX if it's in the same folder as the game.

## Graphics options

- Later 3D games may include more graphics options, such as increased detail or higher resolutions. The best quality config can be included in the DOSC if possible. 640x480 is a good standard resolution to go with if the option is there.
- Older VGA games don't need to include EGA or CGA options, and EGA games don't need to include CGA options. The possibility is there, but generally only the best one is used.

## PCjr and Tandy mode

- Some old games are enhanced when played on an IBM PCjr or Tandy 1000 (two kinds of IBM PC-compatible computers from the 80s). They can have three-voice sound instead of basic PC speaker sound, or sometimes improved graphics and colors.
- Setting `video_card: pcjr` or `video_card: tandy` will enable these modes, along with any additional configuration needed by the game to set it. Even though it only says `video_card`, sound will be enabled as well.
- This blog has more information: https://nerdlypleasures.blogspot.com/2022/04/list-of-pcjr-and-tandy-exclusive.html. The linked spreadsheet is essential for learning what games support this: https://docs.google.com/spreadsheets/d/17LFchbehz7WQw1pcl0ae3D9ZRx8xahuH/edit?usp=share_link&ouid=116635036001494618624&rtpof=true&sd=true

## CGA composite mode

- Old CGA games can sometimes benefit from composite mode, going from the limited 4-color CGA palette to possibly more appropriate colors. Ultima II is an example of a game that has better-looking colors this way. A blog that touches on this: https://www.pixsoriginadventures.co.uk/cga-composite-graphics-and-my-attempts-to-use-them/
- `video_card: generic_cga` and `video_cga_composite: true` are set to enable this.

## Direct mouse input

- You may notice a game's cursor moves too slowly or doesn't correspond with your real mouse cursor. The option `input_directmouse: true` can sometimes fix this, causing the game's cursor to mirror your actual cursor.
- This doesn't work with all games. Games from the mid to late 90s or SVGA games with 640x480 resolution might be less likely to work with it, but this is unclear.
- This DOS.YML option was added later than others, so many games in the DAT may be missing it.

## Gamepad mapping

- Many options exist for customizing gamepad input, and even implementing an action wheel. Refer to this for more information: https://github.com/PureDOS/Specs/blob/main/DOS.YML.md#gamepad-mapping
- Including these options in a DOSC is not necessary, but you can if you want. Quake II is an example of a game that has been set up this way in its DOSC.

## Customizing the DOSC launch config menu

- If you make folders in a DOSC with their names enclosed in square brackets, like `[MT-32 Music]` and `[General MIDI Music]`, the DOSZ will show a menu with these options when it launches. The contents of each folder will be appended or override the contents at the root of the DOSC (which will appear as the "Default" option).
- DOS.YML options are inherited from the root, so they don't need to be repeated in the subfolders, but overriding them might be needed to prevent unwanted functionality, e.g. replacing `run_input: (WAITMODECHANGE)` with `run_input: (WAIT:0)` if the DOSC launch config is running a different program that doesn't benefit from that.
- The DOSC launch configs are ordered alphabetically, but can be reordered arbitrarily by putting a number and # sign in the name, like `[1#MT-32 Music]`, `[2#General MIDI Music]`, `[3#Character Transfer Utility]`.
- To avoid having the "Default" option and have a name for all of them instead, don't include a `run_path` at the root of the DOSC, and instead add it to the DOS.YML in each DOSC launch config (even if it's the same path). This allows you to have (for example) `[Sound Blaster Music]` and `[MT-32 Music]` options without a "Default" option (though it isn't necessary to do this for AdLib/Sound Blaster; it's standard to leave them as the "Default" at the root of the DOSC).
- If the modifications can be organized by category like music or language, you can put a + sign between them like this: `[Sound Blaster + French]`, `[Sound Blaster + German]`, `[MT-32 Music + English]`, `[MT-32 Music + French]`, `[MT-32 Music + German]`. DOSBox Pure will then present a different kind of menu with checkboxes for Sound Blaster vs. MT-32 in the first category, and checkboxes for English vs. French vs. German in the second category. In this example the missing "Sound Blaster + English" option will automatically be interpreted as the root "Default" config.
- Including an option for the Setup Program (i.e. `INSTALL.EXE` or `SETUP.EXE`) is generally not done, since it interrupts the auto-start for too many games, and it usually isn't that important (often just sound card configuration). But if there's already other options interrupting the flow, it doesn't hurt to include it. It can also be helpful to include if it goes beyond sound card config and has game options like difficulty or input.
- DOSBox Pure will remember the last option selected and always launch with it, so it auto-starts after the first time. But this may not be desirable with a Setup Program or other utilities that aren't the game itself. Using `run_utility: true` in the DOS.YML for the DOSC launch config will prevent this option from auto-starting.

## Parent and child DOSZs

- If you create an empty file with a `.dosz.parent` extension and place it in a DOSZ, its files will overlay the DOSZ with the given filename if it's in the same folder. For example, `Quake - Mission Pack No. 1 - Scourge of Armagon (1997) (Hipnotic Interactive).dosz` contains `Quake (1996) (id Software).dosz.parent` to set Quake as its parent.
- This allows mods, expansions, mission packs and the like to inherit their required base game files without actually repeating them in every DOSZ.
- Files in the parent and child may need to be in folders instead of at the root of the DOSZ to prevent conflicts, depending on how it's being used.
- Since it's an empty 0 byte file, the `.dosz.parent` file will automatically be generated by DoDAT and RomVault.

## Shared .savename DOSZs

- If you create an empty file with a `.savename` extension and place it in a DOSZ, its `.pure.zip` file will be renamed with the given filename. This can be used in multiple DOSZs to force them to share their config and save data in the same `.pure.zip`.
- For example, the Quest for Glory series can import saves from the previous game, so placing `Quest for Glory Series.savename` in each DOSZ allows this to be supported. Several RPG series like Wizardry, Ultima, and Dungeons & Dragons have games with this feature, allowing you to import your previous characters.
- This can also be done with parent and child DOSZs if you want them to share their config and saves. Otherwise each child will have its own config, which might be undesirable for a game with many mods.
- Files in DOSZs with shared saves may need to be in folders instead of at the root to prevent conflicts, depending on how it's being used. Some games rely on rigid folder locations to import saves, or some might be flexible and give you a file picker interface.
- Since it's an empty 0 byte file, the `.savename` file will automatically be generated by DoDAT and RomVault.
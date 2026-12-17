## The file formats and the emulator

- The main file format for a DOS game is `.dosz`. This is a type of ZIP file that contains all of a DOS game's files, allowing a singular file to be easily loaded in an emulator. This gives a similar experience to other systems like NES and SNES where a single `.nes` or `.sfc` file is loaded.
- A secondary file format is `.dosc`. This is also a type of ZIP file, and it contains additional configuration for a game. When a DOSZ and a DOSC are in the same folder and have the same filename, the DOSC will automatically be loaded along with the DOSZ. For RA purposes, this will always be done, and both the DOSZ and DOSC affect the RA hash.

![DOSZ and DOSC files](https://i.imgur.com/Khvf8Cj.png)

- The emulator used for DOS is the DOSBox Pure core in RetroArch and RALibretro.

## How do you get a DOSZ?

- A type of text file called a DAT file is used to document all of a DOS game's files. A program called DoDAT can then load the DAT file along with your version of the game and build your files into the DOSZ if they match the files described in the DAT file.

![DAT file](https://i.imgur.com/QnCSniG.png)

- The PureDOS project is used to document DAT files for the DOS games that will be used for RA. Think of it as a counterpart to what No-Intro and Redump do for other systems.

## Browsing the DAT files

- Use the PureDOS DAT Viewer to search for a game: https://puredos.github.io/dat/
- You'll first see a variety of information about the game, including the title, year of release, and developer or publisher. For example: https://puredos.github.io/dat/?/King%27s+Quest+V+-+Absence+Makes+the+Heart+Go+Yonder!+(1990)+(Sierra+On-Line)

![PureDOS DAT Viewer](https://i.imgur.com/LQWnMRm.png)

- The description often tells you whether a floppy disk or CD-ROM was used to install the game. Below the description, there are links to sources of metadata such as Redump, The Good Old Days (TGOD), or Total DOS Collection (TDC) which correspond with the floppy disks or CD-ROMs. You can use this to make sure your own media matches beforehand. Sometimes other versions will match as well, but unfortunately it isn't always possible to make every version out there compatible.
- The description also often tells you if DoDAT can build the game directly from the disc image. DoDAT is capable of looking inside ZIP, IMG, ISO, and CUE/BIN files and extracting matching files automatically. But sometimes it isn't possible, and the game needs to be manually installed in DOSBox. In these cases, the description may have further installation instructions.
- In addition to media metadata sources, the links below the description can also lead to required patches or freeware games.

## Saving a DAT file

- To copy an individual game's DAT in XML format, you can click the button to the right of the game title at the top of the page.

![Copy XML DAT button](https://i.imgur.com/aB3krOJ.png)

- If you want, you can then paste the data in a text editor and save it as an `.xml` file. However, DoDAT can also input the DAT directly from your clipboard without saving it first.

![DAT file in Notepad](https://i.imgur.com/dXvGXgK.png)

## The complete DAT files

- Instead of using an individual game's DAT, you can also get the complete DAT files from the PureDOS project page on GitHub: https://github.com/PureDOS/DAT

![PureDOS project page](https://i.imgur.com/ZAHI3kd.png)

- `PureDOSDAT.xml` is the main DAT, but games can be categorized as Freeware, Mods, or Adult and split into those files instead. The Variants files include Digital variants (e.g. GOG or Steam versions that don't quite match the main version), Install variants (the IMG, ISO, and CUE/BIN files used to install the games), Language variants, and other alternate versions in Misc.
- Games can also be split into the "unverified" folder until they're eventually verified and moved into the main section.
- After clicking on a DAT file, click "View raw" or the Raw button in the top right and save the page.

![DAT file download](https://i.imgur.com/2epI8sD.png)

## Installing a game

- If DoDAT cannot directly build the game from the disc image, and you have it in IMG, ISO, or CUE/BIN format, place it in a ZIP file and change the extension to DOSZ.
- Open the DOSZ in DOSBox Pure to view the file list.

![DOSBox Pure file list](https://i.imgur.com/Bhq8tkl.png)

- Run the installer, which could be called `D:\INSTALL.EXE`, `D:\INSTALL.BAT`, `D:\SETUP.BAT`, or something similar (in this image, it's `D:\DOS\INSTALL.EXE`). Follow the instructions to install the game.
- If it's a floppy disk, the path will say `A:\` instead. `D:\` is used by CDs.
- After installing it, the files will appear in `RetroArch\saves` or `RALibretro\Saves`, within a ZIP with a `.pure.zip` extension. (This folder usually contains save data for the games, but all modified files from an installation will also go here)

![.pure.zip files](https://i.imgur.com/LLQqned.png)

## Building a DOSZ

- Get DoDAT from here: https://codeberg.org/schelling/DoDAT
- Place your DAT files and game files in its folder. If the game's description said DoDAT can build it directly from the disc image, you only need the IMG, ISO, or CUE/BIN file; if it said it cannot, you need the installed files from the `.pure.zip` file - or both. Then run the program. If you copied the DAT for an individual game, you can load it directly from your clipboard.

![DoDAT](https://i.imgur.com/zA0ZqUg.png)

- If you want to use a complete DAT file instead of just one individual game, you can open it and choose a game from the list. You will see all of its metadata displayed, including comments, links, and file list. Click build when you're ready.

![DoDAT game list](https://i.imgur.com/TKViPzW.png)

- If all your game files matched, it should create the DOSZ in the same folder. If not, you can see errors in the file list. Use the colored filter buttons to highlight the issues. This could mean the game needs to be installed to get some files that don't directly exist on the disc - or your version simply doesn't match with the one that was used.

![DoDAT file list errors](https://i.imgur.com/Q76ycsr.png)

## Downloading a DOSC

- On a game page in the PureDOS DAT Viewer, scroll down past the DOSZ File List (or collapse it) to find the DOSC section. Click the button in the top right to download it.

![DOSC download](https://i.imgur.com/F8bm1j3.png)

- You can now place the DOSC and DOSZ in the same folder, and run the DOSZ in DOSBox Pure to play the game!
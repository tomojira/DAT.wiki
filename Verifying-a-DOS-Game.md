## Introduction

- When DOS games are submitted to the PureDOS project, they are first added into the "unverified" section. There is then a second step where someone else double-checks and verifies the game, moving it into the base/verified section.
- Verification involves working through a series of questions that essentially acts as a checklist for PureDOS features that may be expected to be used. The template for this checklist is given when opening a pull request.
- Games that were added early in the project history may be lacking features that were added or decided to be standard later, and may require more changes as part of the verification process. But in other cases, no real changes may be needed once everything is confirmed, and the game can simply be moved from the unverified section to the verified section.
- Refer to the PureDOS Overview for more explanation of all the concepts needed here: https://github.com/tomojira/DAT/wiki/PureDOS-Overview

## Verification template

- This section shows the verification template beforehand, so you know what to look for. You can keep a copy of the empty template and fill it in as you verify, then paste it over the template when you make the PR.
- In the Comment section at the bottom, it's recommended to include a summary of changes that were made, allowing a quick view of the updates without all the other parts in the checklist that didn't involve changes. You can also mention other potential updates that aren't part of the checklist, such as editing the comments and links, or fixing the year of release or game title.
- Looking up the game's original PR is recommended to find explanations of why things were done in a certain way. Some early games might not have links or mention the installation media in their XML data.

```
## Verifying Game (Year) (Developer)

### Checklist

**Have adequate installation instructions been provided to match any config files in the DOSZ?**


**Have any official patches been applied, if necessary?**


**Is the game data in the root of the ZIP (unless game does not work that way)?**


**Is the entry in the right variant file (i.e. Freeware)?**


**Have digital versions (Steam, GOG) been checked for matching?**


**Can the game benefit from using embedded data or embedded patches in the datfile?**


**Can DoDAT build the game from the install media?**


**If the game requires a yml in the DOSZ, has it been added to the yml folder in the repo?**


**Are there .PIF or .ICO or Win32 .EXE files that could be excluded?**


**Do the file timestamps match the installation media?**


**Does the DOSZ run standalone?**


**For CD games, can the game be set up to run without a CD mounted?**


**For games which include CD images, is there a smaller installation variant that offers the same features but needs less files?**


**Can the game benefit from using CHDtoOGG?**


**Is the game creating a swap file in the .pure.zip that could be avoided by increasing memory size? Or is it creating other bloated files that could be prevented by adding them in the DOSZ?**


**Does the DOSC contain problematic data (i.e. copyright issue)?**


**Does the DOSC have copy protection removed, if possible?**


**Is the game running at the correct speed? Is CPU year specified?**


**Is the DOSC auto-running and skipping past any obstructions? Does it use WAITMODECHANGE if possible?**


**Does the game have MT-32 support? If so, is it correctly using MT-32 (old) or CM-32L (new), going by the Vogons Wiki?**


**Does the game have General MIDI support?**


**Is the game set up to run with the best quality graphics options by default?**


**For certain old games only - are the graphics/audio improved by specifying video_card: pcjr, tandy, or generic_cga?**


**Does the game have a mouse cursor that benefits from enabling input_directmouse?**


**Does a game with separate episodes/executables have the options named and ordered properly in the DOSZ? Do they use the run_utility feature?**


**Does the game share saves with a sequel, expansion, etc? If so, is it updated to use the .savename feature?**


### Comment

```

## Typical changes needed

- Games that were added early may be using `(WAIT:X)` instead of `(WAITMODECHANGE)` (though some use it intentionally if the latter doesn't work), since that feature was added later. Early games may also be missing `cpu_year` or `cpu_max_year`, since always including it wasn't a standard yet, or they might be missing MT-32 or General MIDI options.
- `input_directmouse: true` is a more recent feature, so many games may be missing it. But remember it needs to be tested - it doesn't work with every game.
- Adding embedded data to config files or variable BAT files in the DOSZ is another relatively common change.
- If DoDAT can or cannot build the game directly from the disc image, that can often be added to the game's comment.
- Parts of the checklist that are niche or rarely need changes: applying official patches (usually already done), moving files to the root of the DOSZ (usually there's a reason if they're in a folder - check the game's original PR for explanations), moving to Freeware or other DATs, adding a YML file to the folder in the repo, removing Windows files, dealing with swap files or file bloat in the `.pure.zip`, copyright or problematic data in the DOSC, best quality graphics options (usually just for later 3D games), Tandy/PCjr/CGA composite settings (limited to older games), options for separate episodes/executables and `run_utility`, the `.savename` feature.

## Opening a pull request

- You must have a GitHub account and some familiarity with how to use it. It's recommended that you enable "Keep my email addresses private" here: https://github.com/settings/emails - otherwise your personal email address may be exposed when using certain Git tools.
- Create a fork of the PureDOS DAT repository: https://github.com/PureDOS/DAT
- Create a new branch for the game you're verifying.
- Apply your changes (if any) to the game's XML data and DOSC, then commit the changes.
- Move the game's XML data and DOSC from the unverified section to the base/verified section. You can do this in a second commit if you want it to be easier to compare the changes in the first commit. Or if no changes were needed, this is the only step.
- Open a pull request in the upstream PureDOS DAT repository and choose the verification template when prompted to.
# PyroCraft Lite

An unofficial fix for **PyroCraft — Fireworks & Explosives**
(by SmartStreamLabs, Minecraft 1.21.1, NeoForge, v2.119.6).

## Tested on
- **Windows:** Fix_PyroCraft.bat, Windows PC, CurseForge app, Minecraft 1.21.1, NeoForge. The game starts with no hang.
- **Linux:** pyrocraft-lite-linux-64.sh, Debian, Prism Launcher, Minecraft 1.21.1, NeoForge, AMD RX 6900 XT. The game starts with no "Unable to fit" errors.

Each script has been verified on one Windows and one Linux PC. If it fails on yours, please open an issue with your OS, launcher and `latest.log`.

## The problem
PyroCraft ships many 1024x1024 and 2048x2048 block textures. Together they push the
game's block texture atlas to 32768x16384, which is more than GPUs with a
16384x16384 texture limit can handle (for example the AMD RX 6900 XT). The log fills
with "Unable to fit" errors and the game hangs on startup.

## The fix
These scripts scale oversized block textures down to a maximum of 512px, keeping the
aspect ratio. Everything else in the mod is left as it was. Animated textures are skipped.

| Platform | File | Needs |
|----------|------|-------|
| Windows 10/11 | `Fix_PyroCraft.bat` | Nothing (uses built-in PowerShell) |
| Linux | `pyrocraft-lite-linux-64.sh` | bash, ImageMagick, zip, unzip |

## Important
This repository contains **no PyroCraft files**. PyroCraft is All Rights Reserved, so you
download the original jar from its official CurseForge page and the scripts patch your own
copy. This project is not affiliated with or endorsed by the PyroCraft author.

## Install

### Windows (CurseForge app)
1. Make sure PyroCraft 2.119.6 for 1.21.1 NeoForge is installed in your profile.
2. In the CurseForge app, open your profile, click the three dots, then **Open Folder**.
3. Open the `mods` folder and drop `Fix_PyroCraft.bat` into it.
4. Double-click it. If Windows warns you, choose **More info**, then **Run anyway**.
5. Wait for "ALL DONE", then launch the game.

Your original jar is moved to `pyrocraft-original-backup` next to the `mods` folder.

### Linux
    sudo apt install imagemagick zip unzip
    chmod +x pyrocraft-lite-linux-64.sh
    ./pyrocraft-lite-linux-64.sh /path/to/original.jar /path/to/pyrocraft-lite.jar

Put the new jar in your `mods` folder. Keep only one PyroCraft jar there.

## Check it worked
The game should reach the main menu. In `latest.log`, this should print 0:

    grep -c "Unable to fit" latest.log

## Known limitations
- Not every block and item has been checked in-game. Please open an issue for any texture that looks stretched, missing or garbled.
- A CurseForge update or repair can bring back the original jar. Run the script again if the game hangs.
- GPUs with an even lower texture limit may need a smaller size.
- The Windows and Linux scripts resize with different filters, so their output images aren't pixel-identical.

## Tested on
Debian, Prism Launcher, Minecraft 1.21.1, NeoForge, AMD RX 6900 XT. The Windows script
worked on a second PC through the CurseForge app.

## Licence
Scripts and docs: MIT (see `LICENSE`). PyroCraft belongs to its author.

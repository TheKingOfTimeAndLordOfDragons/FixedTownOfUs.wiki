## Requirements
- Among Us
- Steam or Epic Games

## Windows Installation Steam
1. [Download](#releases) the Fixed Town Of Us version corresponding to the installed Among Us version.
2. Go to your Steam library.
3. Right-click Among Us > click `Manage` > click `Browse local files`.
4. In the File Explorer, delete the entire `Among Us` folder.
5. Go back to your Steam library.
6. Right-Click Among Us > click `Properties...` > click `LOCAL FILES`.
7. Click on `VERIFY INTEGRITY OF GAME FILES...`.
8. Wait for Steam to download a clean version of Among Us.
9. Duplicate the new Among Us Folder.
10. Rename it to `Among Us - FTOU`.
11. Double-click on the zip file you downloaded.
12. Drag all the files from the zip file in the new FTOU folder.
13. Finally, launch `Among Us.exe` from that folder.

A first launch may take up to 5 minutes, so be patient if it doesn't launch immediately.

If the mod does not work and the version of Among Us that you see in the main menu, under the town of us logo or bottom left, does not correspond to the version indicated in the [releases table](#releases) above please do the following to get the correct version:
1. Go to Among Us in your Steam library
2. Click the gears icon or right click among us and then go into properties
3. Go to betas and select "public-previous" in the drop box
4. Reinstall the game and redo the mod installation, recreate your copy of the game if necessary

## Windows Installation Epic
1. [Download](#releases) the Fixed Town Of Us version corresponding to the installed Among Us version.
2. Go to your Epic Games library.
3. Find Among Us and click on the 3 dots `...` > click `Uninstall`.
4. Confirm you want to Uninstall Among Us.
5. In the Epic library, click on Among Us to install.
6. Copy the Folder Path.
7. Uncheck Auto-Update.
8. Click on Install.
9. Click Yes on the Windows popup.
10. Paste the folder path in Windows search bar.
11. Click on Enter.
12. Copy or move the contents of the Fixed Town Of Us zip file into the AmongUs folder.
13. Finally, launch Among Us from Epic Games library.

A first launch may take up to 5 minutes, so be patient if it doesn't launch immediately.

If the mod does not work and the version of Among Us that you see in the main menu, under the town of us logo or bottom left, does not correspond to the version indicated in the [releases table](#releases) above please do the following to get the correct version:
1. Download the latest downgrade script(DowngradeEpic.ps1) [here](https://github.com/whichtwix/EpicGamesDowngrader/releases/latest).
2. Right click the file and click "run with powershell". If it does not open or instantly closes do the following:
    - search powershell in your windows search bar and open it <br>
    - navigate to the folder the script is in, by doing for example ```cd downloads``` or ```cd desktop``` <br>
    - write ```Set-ExecutionPolicy Unrestricted -Scope Process``` and click enter <br>
    - write ```./DowngradeEpic.ps1``` and click enter <br>
3. Click the y key the couple times it prompts, and look above the prompt at the 'install path' to see where among us is getting installed.
4. After its finished reinstall the mod to that path
5. Open the game using a .cmd file that gets created in the same folder the script is, it will have the version of among us in its name. Do not use the epic launcher.

If there any problems with the script please check the [faq](https://github.com/whichtwix/EpicGamesDowngrader/tree/main#common-issues), and make contact in a issue [here](https://github.com/whichtwix/EpicGamesDowngrader/issues/new).

## Linux Instalation
1. Install Among Us via Steam.
2. Download the latest version of Fixed Town Of Us.
3. Extract it to `~/.steam/steam/steamapps/common/Among Us`.
4. Enable `winhttp.dll` via the proton winecfg (https://docs.bepinex.dev/articles/advanced/steam_interop.html#open-winecfg-for-the-target-game).
5. Launch the game via Steam
### Epic Launcher is not installed

If you see that message, then you chose game from wrong library (correctly should be written Legendary in it, not Epic alone).


### Legendary Launcher is not installed

If you see that message, then you need to check if [Legendary binary](https://github.com/hawkeye116477/legendary/releases/latest) is in right place. 
It needs to be:
 * at `C:\Program Files\Legendary` or
 * at `{PlayniteDir}\Legendary` if it's portable Playnite or
 * ~[installed using `pip`](https://github.com/derrod/legendary?tab=readme-ov-file#python-package-any) or~ (**NOT** recommended)
 * at `%LocalAppData%\Programs\heroic\resources\app.asar.unpacked\build\bin\x64\win32` if Heroic (non-portable) is installed or 
 * at place added to PATH environment variable or plugin's settings.

PS: Installing my forked package is now recommended due to support for encrypted tokens (other packages storing login tokens in plain text way, which is less secure) and UAC fixes. In the past `pip` method was the most recommened way due to nice update manager, but since update handling is also in plugin and `pip` package is outdated, then that changed.

### Game doesn't start properly 

Some games might not start properly when option to start game in offline mode is enabled. In that case you can select some game, right click, choose `Modify launch settings` and here uncheck offline mode.

However there are also other games with other problems. 

Some games require admin rights, but these kinds of prompts (UAC) aren't working in legendary, but you can try fixed binary from https://github.com/hawkeye116477/legendary/releases/latest.

In case of problems with Rockstar games, try opening Rockstar Launcher, then sign in and launch game again from Playnite. 

In case of other games, solutions for these can be found at https://github.com/derrod/legendary/wiki/Game-workarounds. If some require changes in config file, then instead of that it's recommended to select some game, right click, choose Legendary Launcher settings and here make required changes.


### Changing only specific games to run without Legendary client

You can set only specific games to run directly without Legendary client. To do so:

- Edit then game and go to "Actions" tab
- Uncheck "Managed by library plugin" option
- Set play action to "Executable" type
- Change "Path" variable to game's executable path

### Some installed games not detected as installed

Reinstall affected games to fix the issues. Usually happens when Legendary's config files are damaged or when user tries to move games manually between disk drives.


### Games installed by Epic launcher not detected as installed

You should remove all games from list for Legendary if you already imported them, then install Epic Store library integration plugin, connect account, import games and then go back to Legendary plugin settings, select `Migrate all games from Epic plugin` and follow instructions. When this process will complete, you can uninstall Epic plugin.


### DLCs not importing/displaying

You can install or uninstall DLCs if you select base game, then right click and choose `Manage DLCs`.

Be aware that if you recently claimed/purchased some DLC, then you need to wait 1 week or clear plugin's cache (Advanced tab at plugin's settings) to make it appear at list.

### EA games not importing

Games by EA require EA app for installation and launching, so Legendary plugin intentionally doesn't import them to prevent duplicates. 
If you want to play them:
1) Go to `Plugin settings => Additional services`, then click proper button to activate games and follow instructions. 
2) Download and install [CustomLegendaryEpicUriHandler](https://github.com/hawkeye116477/CustomLegendaryEpicUriHandler/releases/latest) (I recommend to put its folder in same path as Legendary). 
3) Use EA app integration plugin to import these games.

### Ubisoft games not importing

Games by Ubisoft require Ubisoft Connect to launch, so Legendary plugin intentionally doesn't import them by default to prevent duplicates. 
You can change that in Plugin settings, but not all of them can be installed with Legendary and some may need updates provided only through Ubisoft Connect, so instead of that it's recommended to go to `Plugin settings => Additional services`, then click proper button to activate games and follow instructions. And when you have done it, then you can use Ubisoft integration plugin to import these games.


### Epic overlay not working

Not all games might support overlay. However in some cases additional tools like **Special K** could cause problems.
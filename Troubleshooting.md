### Game doesn't start properly 

Some games might not start properly when option to start game in offline mode is enabled.

In that case you can exclude specific games in settings.

### Changing only specific games to run without legendary client

You can set only specific games to run directly without legendary client. To do so:

- Edit then game and go to "Actions" tab
- Uncheck "Managed by library plugin" option
- Set play action to "Executable" type
- Change "Path" variable to game's executable path

### Some installed games not detected as installed

Reinstall affected games to fix the issues. Usually happens when Epic's config files are damaged or when user tries to move games manually between disk drives and incorrectly mods files in `c:\ProgramData\Epic\EpicGamesLauncher\Data\Manifests\`, which Epic plugin uses to detect which and where games are installed.

### EA games not importing

Games by EA require EA app to launch, so legendary plugin intentionally doesn't import them to prevent duplicates. Use EA app integration plugin to import these games.

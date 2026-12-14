For setting custom Legendary launcher config path you can use following variables:
* `{PlayniteDir}` - Playnite path (might be removed after update, so not recommended to use)
* `{PluginDataDir}` - Plugin data dir path

Please keep in mind that variables are incompatible with [CustomLegendaryEpicUriHandler](https://github.com/hawkeye116477/CustomLegendaryEpicUriHandler), so if you want to use it, then you need to provide direct path.

By default if Legendary launcher config path wasn't never created, then `User/.config/legendary` (in portable mode it's `LauncherPath/legendaryConfig` or `{PluginDataDir}/legendaryConfig`) is used, unless `LEGENDARY_CONFIG_PATH` environment variable is set. In other cases, Legendary's or Heroic's default paths might be used. Anyway, you can check currently used config path at Troubleshooting Info tab at plugin settings.
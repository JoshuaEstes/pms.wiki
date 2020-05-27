* `$PMS_THEME.theme.sh` default and should always exist
* `$PMS_THEME.theme.$PMS_SHELL` defines shell specific options

# Loading Themes Order
Will load themes from `$PMS_LOCAL` before `$PMS`
1. Load `$PMS_THEME.theme.sh`
2. Load `$PMS_THEME.theme.$PMS_SHELL`

NOTE: If neither theme file could be loaded, the `default` theme will be loaded based on the `$PMS_SHELL`
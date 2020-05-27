Files & Directories in a plugin's directory
NOTE: $PMS_PLUGIN = name of plugin, ex "vim"; $PMS_SHELL = shell being used, ex "bash", "zsh", etc.
* `bin/` Included if the plugin has any binaries or scripts included
* `docs/` If you want to include any documentation for the plugin. User Documentation is required, Developer Documentation should be included in code
* `$PMS_PLUGIN.plugin.sh` contains general shell code
* `$PMS_PLUGIN.plugin.$PMS_SHELL` will contain specific code for the shell being used
* `env` has environmental variables that this plugin uses
* `aliases.sh` contains generic shell aliases
* `aliases.$PMS_SHELL` will contain specific shell aliases
* `completions.sh` contains generic shell completions
* `completions.$PMS_SHELL` has specific shell completions
* `install.sh` runs when a plugin is enabled using the PMS Manager
* `uninstall.sh` runs when a plugin is disabled using the PMS Manager
* `update.sh` runs when a user updates a plugin using the PMS Manager or when a user upgrades PMS

NOTES:
* User Documentation will go in the `docs/` directory in the project's root directory
* Developer Documentation should go in the code and can be included in `docs/` or the plugin's `docs/` directory

# Loading
When a user opens a new session, it will load all the plugins and plugin files will be loaded in the following order:
1. `$PMS_PLUGIN.plugin.sh`
2. `$PMS_PLUGIN.plugin.$PMS_SHELL`

# Enabled via PMS Manager
When a user runs `pms plugin enable $PMS_PLUGIN`, files will be loaded in this order:
1. `install.sh`
2. `$PMS_PLUGIN.plugin.sh`
3. `$PMS_PLUGIN.plugin.$PMS_SHELL`

# Disabled via PMS Manager
When a user runs `pms plugin disable $PMS_PLUGIN`, files will be loaded in this order:
1. `uninstall.sh`

# Updated via PMS Manager
When a user runs `pms plugin update $PMS_PLUGIN` OR `pms upgrade`, files will be loaded in this order:
1. `update.sh`
2. `$PMS_PLUGIN.plugin.sh`
3. `$PMS_PLUGIN.plugin.$PMS_SHELL`
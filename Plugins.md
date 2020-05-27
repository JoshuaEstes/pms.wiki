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
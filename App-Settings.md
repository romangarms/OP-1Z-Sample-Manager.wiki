# Utility Settings
![Utility settings screenshot](https://github.com/user-attachments/assets/fed014c9-1f2b-4138-9aa6-1aef3944e61c)


## Working directory

All of your converted samples and backups are stored in your working directory. By default, the working directory is in your Documents folder and is called `OP-1Z-Sample-Manager`. You can change this in settings.

## Developer Mode
Developer mode is (as you may have guessed) for developers. 

### Setting device mount paths
You can override the device USB detection and select a directory for your OP-1 or OP-Z in this mode. This is useful for selecting the template folders for both devices in the repo.

If you are working on this project, it may be useful to "fake" a device by selecting the template directories. 

### Setting logger verbosity level
This is a deprecated setting, and will be removed in a future release.

## Advanced settings

There are a few settings that we have not added to the settings menu as we do not forsee them being used frequently, or they are likely to trip the average user up.

These need to be manually added / configured in the `op-1z_sm_config.json` which can be opened from the config settings page with the `Open Config in Editor` Button on the Utility Settings page.

### Update Checker Settings
**UPDATE_CHECKER_DISABLED**
```json
"UPDATE_CHECKER_DISABLED": true
```
This completely disables the update checker on the python side. 
It will not attempt to reach out to github, and will not display a popup.

**UPDATE_NOTICE_COOLDOWN_SECONDS**
```json
"UPDATE_NOTICE_COOLDOWN_SECONDS" : 3600
```
By setting this to a number in the config, you change how often the update checker will attempt to see if there is a new version avalible.
The default value is one hour or 3600 seconds.

### Auto Migrator Settings
Settings for the automatic version migrator.
**SKIP_MIGRATIONS_ON_STARTUP**
```json
"SKIP_MIGRATIONS_ON_STARTUP" : true
```
By setting this to true the system will not auto upgrade, and the entire migration system will be skipped.
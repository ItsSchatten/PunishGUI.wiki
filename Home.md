# PunishGui Wiki Home

This is the Wiki for the plugin PunishGUI.

Below are the permissions of the plugin, the commands of the plugin, and configuration file things, with examples.

***

## Permissions
![](https://raw.githubusercontent.com/ItsSchatten/itsschatten.github.io/master/images/Permissions.png?token=AOxWRdFCm8aBktGxLD6NfL85svZNlO-Bks5clC1NwA%3D%3D)

***
## Commands

_All commands support tab completion._

**/punish <player> [reason]** | The main command that all staff members should have access to. The reasons can be defined in the command, otherwise we will use the default message in the settings.yml.
_Staff members need the permission of punishgui.use to be able to access this command._

**/punishgui <version|ver|reload|rl> [settings|messages|inventory]** | The command for the administrators that are configuring the files.
* **version or ver** Gets the version of the plugin.
* **reload or rl** If no arguments are applied after it, it will reload all config files.
  * You can add `settings, messages, or inventory` as the second argument to reload the specified file.

***
## Configuration Files

_Below are all the default file, with added comments to explain how things work._

### Settings.yml

### Messages.yml

### Inventory.yml
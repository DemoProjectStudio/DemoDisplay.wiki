# 1. Introduction

DemoDisplay is a Minecraft plugin that allows players to display floating items on blocks. Items can be set to rotate and appear at a specific height. This plugin enhances the visual experience and allows for custom interactions.

# 2. Installation

System Requirements:
Spigot or Bukkit compatible with Minecraft version.
Java 8 or higher.

How to Download and Install
Download the plugin .jar file.
Place the file in the plugins folder of your server.
Restart the server.

Initial Setup
The config.yml file will be automatically generated on first run.

# 3. Commands

| Command             | Description                                    | Required Permissions           |
|---------------------|------------------------------------------------|-------------------------------|
| `/dd select`        | Selects the target block.                      | `demodisplay.interact`       |
| `/dd spin [on off]` | Enables or disables the spinning of items.     | `demodisplay.use`            |
| `/dd up <value>`    | Adjusts the height of the floating items.      | `demodisplay.use`            |
| `/dd confirm`       | Confirms the item in hand as a floating item.  | `demodisplay.use`            |
| `/dd reload`        | Reloads the plugin configuration.              | `demodisplay.use`            |
| `/dd delete`        | Removes the block and the floating item.       | `demodisplay.use`            |

# 4. Using the Plugin

Use the /dd select command to select a block.
Place an item in your hand and use the /dd confirm command to display it floating.
Adjust the height and rotation using the /dd up <value> and /dd spin [on|off] commands.


[VIDEO TUTORIAL](https://youtu.be/pAFwoCYw-44)

# Base Plugin
The Base plugin provides some very basic commands to the server.

## Commands
### !core
**DESC:** Provides the player with a ship core, a power reactor, and two thrusters

### !help <topic>
**DESC:** Prints out help information on all loaded plugins. It does this by reading the help.txt file in every plugin's directory. You can also select a topic if other plugins offer other topics to get help on.

**INPUT1:** topic to get info on

### !limits
**DESC:** Prints out the contents of the limits.txt file either located in the /var/starmade/stard/plugins/Base/limits.txt or in /var/starmade/StarMade/limits.txt. This is intended to give the player information on the block limits for the server

### !motd
**DESC:** Prints out the server's motd for the player in question (it's the starmade motd if one is set)

### !plugin
**DESC:** Allows for the loading and unloading of plugins. `!plugin list` will show the loaded and unloaded plugins. !plugin load `<plugin name>` allows the loading of a plugin. `!plugin unload <plugin name>` will unload a given plugin.

### !rules
**DESC:** Prints out the contents of the rules.txt file either located in the /var/starmade/stard/plugins/Base/rules.txt or in /var/starmade/StarMade/rules.txt. This is intended to give the player information on the rules of the server

### !shipcore
**DESC:** Does the same thing as !core

### !stard
**DESC:** Allows an admin to restart the stard backend (!stard restart), as well as check on the status of the stard deamons(!stard status).

### !stuck
**DESC:** Only works in astronaut mode. Will teleport the player 1 sector away, and give them a ship core, a power reactor, and two thrusters.

## ServerEvents
### playerLogin, playerSpawn
**DESC:** These two work together to provide a welcome message to players that join the server. This only does something is welcome.txt exists at /var/starmade/StarMade/welcome.txt or /var/starmade/stard/plugins/base/welcome.txt. The contents of the file are displayed at player spawn after the login.




------
The makers of stard are completely unrelated to the owners of StarMade. This is not an official product of StarMade.
StarMade™ is a registered trademark of Schine GmbH
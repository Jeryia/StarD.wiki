# StarD Administrator's Guide

This guide is intended to provide information on the general configuration of stard, and actions that the admin may wish to perform.
This guide expects that StarD is installed and functional. If this is not the case, please see the [[Installation Guide|Installation]].

## Initial Configuration
The initial configuration of the StarD will have no plugins loaded, and is largely just a fancy launcher for the starmade server. So there are no active commands loaded on the server, nothing in-game will be noticeable except that if you type !whatever it will tell you the command doesn't exist. If this is all you want, you're done!

## Daemon Configuration
The daemon configuration file is located in /etc/sysconfig/stard or /etc/defaults/stard depending in your distro. The purpose of this file is to allow a method to configure how stard and starmade are started when you run the command service stard start (or restart). The file should look something like this:

```
#### stard 
# Deamon configuration for the root level scripts.

# primary directory that starmade will function out of. (Don't mess with this unless you know what you're doing!)
baseDir="/var/starmade"

# command that will be used to execute starmade
EXEC="/usr/bin/java -Xms128m -Xmx4096m -jar StarMade.jar -server"

# user to run stard as (Don't mess with this unless you know what you're doing!)
USER="starmade"

# group to run stard as (Don't mess with this unless you know what you're doing!)
GROUP="starmade"

# Amount of warning to give users before the server shuts down or restarts
SHUTDOWN_TIME="10"

# Directory to run stard out of (Don't mess with this unless you know what you're doing!)
SERVER_DIR="$baseDir/StarMade"

# Location to backup the server area to (Don't mess with this unless you know what you're doing!)
BACKUP_DIR="$baseDir/StarMade-backup"

# If set to 1, server will automatically restart on crash
AUTO_RESTART=0

# Hybridize (Don't mess with this unless you know what you're doing!)
HYBRIDIZE=0
```
Largely the items should be self explanatory. Note that the EXEC command can be used to set the amount of memory the starmade daemon has available.
```
EXEC="/usr/bin/java -Xms128m -Xmx4096m -jar StarMade.jar -server"
```
This means, start the starmade server with 1GB(1024m) of memory, and allow it to grow up to 4GB(4096m).


## StarD Configuration
The main StarD configuration file is located in /var/starmade/stard/stard.cfg. This file controls how to it talks to starmade. Most of what's in there you shouldn't mess with, however, it does control what plugins to load.

## Installing a Plugin
1. Locate the plugin to be installed.
2. Be sure to unzip or otherwise decompress the plugin (The plugin is a directory).
3. Place the Plugin in /var/starmade/stard/plugins.disabled/.
#### NOTE: Once a plugin is installed, it won't be used until it's loaded, see below for instructions on how to load a plugin

## Loading A Plugin
1. To load a plugin it must first be installed (see the install section). If you are unsure if the plugin in installed run the !plugin list command in game. If it's installed it should show up in either the active or disabled plugins list.

2. To load a plugin simply type the command !plugin load <plugin name>. So If you wanted to load the Bank Plugin, simply type the following:
```
!plugin load Bank
```
## Unloading a Plugin
1. Simply type !plugin unload <plugin name> in game to unload the plugin. For example if you want to unload the Bank Plugin type the following:
```
!plugin unload Bank
```


## Logging
All logs are stored in /var/starmade/stard/log/ for the main daemons, and /var/starmade/stard/log/plugins for all plugins. Note that the logs rotate each time the server restarts.
### log files
* stard-launcher.out - A log of the launcher. Generally doesn't say much, but can be helpful if the server won't start.
* stard-multiplexer.log - Basically logs all actions sent to the plugins. If the multiplexer isn't running, your plugins won't be able to do anything.




------
The makers of stard are completely unrelated to the owners of StarMade. This is not an official product of StarMade.
StarMade™ is a registered trademark of Schine GmbH
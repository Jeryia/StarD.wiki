# StarD

## Description
StarD is a server side wrapper for the starmade server. This is intended to offer a plugin based method for loading server side tools. 

#### Features
* Includes init script for running starmade with StarD
* Offers auto-restart functionality to deal with server crashes
* Server side only plugins (all players need to do is login to get the plugin functionality)
* Runs as a normal user (by default), thus is not as much of a security threat as some similar tools may be.

#### Limitations
StarD does not actually modify starmade in any way, it uses server commands to enact changes on the starmade server, and reads in server logs to determine when to trigger things. This has the advantage of not needing to be updated every time starmade is. However, it also means that it's ability to effect the starmade server is limited to those commands.

## Documentation
### StarD
* [[How to Install|Installation]]
* [[Administrator's Guide|AdminGuide]]
* [[Writing Plugins|PluginGuide]]
* [[Plugin Reference Manual|PluginReference]]

### Stock Plugins
Information on the stock plugins that are located in /var/starmade/stard/plugins.sample
* [[Base|plugins/Base]]
* [[Bank|plugins/Bank]]
* [[Bounty|plugins/Bounty]]
* [[ConfigSet|plugins/ConfigSet]]
* [[FreeStuff|plugins/FreeStuff]]
* [[GodlyAdmins|plugins/GodlyAdmins]]
* [[InvisAdmins|plugins/InvisAdmins]]
* [[LastLogin|plugins/LastLogin]]
* [[Marauders|plugins/Marauders]]
* [[Regression|plugins/Regression]]



------
The makers of stard are completely unrelated to the owners of StarMade. This is not an official product of StarMade.
StarMade™ is a registered trademark of Schine GmbH
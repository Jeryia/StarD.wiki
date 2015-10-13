# FreeStuff Plugin
The FreeStuff plugin provides a method to allow players on the server to get certain items for free.

## Commands
### !get <item>
**DESC:** get an item for free. If no item is specified, a list of available items is provided

## Config
freestuff.cfg is the config file to use to determine what items are available for retrieval. It is located at /var/starmade/stard/plugins/FreeStuff/freestuff.cfg.

**Config Example:**
```
# allow player to type !get rocket_launcher and get a rocket launcher.
[rocket_launcher]
    cmd=/give_rocket_launcher_weapon

# Allow player to request a core and get a core
[core]
     itemID=1

# Allow player to request a power reactor, and recieve one
[reactor]
    name=power reactor
```



------
The makers of stard are completely unrelated to the owners of StarMade. This is not an official product of StarMade.
StarMade™ is a registered trademark of Schine GmbH
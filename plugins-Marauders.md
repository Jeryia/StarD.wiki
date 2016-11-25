# Plugin: Marauders
Add pirates that scale with the players' ability to kill them. This does not replace the existing server priates, but adds to them. 

The level of enemies is determined by how successful a player is against them. If a player kills the entire wave sent against them, the player's threat level is increased, causing future attacks to be more powerfull. If the player runs away or is killed by the pirates, their threat is lowered, causing future waves to be less powerful. 



# Configuration
This plugin offers 3 configuration files.
 * mauraders.conf - Determines basic plugin functionality such as how much threat players generate after a victory.
 * waves.conf - Determines what waves are available to be sent against players (from what's in objects.conf). Each wave is assigned a level to determine how if it's suitable to the player's threat.
 * objects.conf - Determines the faction, and blueprint of the attacking objects.
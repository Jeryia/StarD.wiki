# Stard Server Events
This section describes the events that StarD checks for on a given server. If they occur, then stard will launch any executables in the loaded plugin's serverEvents dir that has the corresponding name.

## Event List
* sectorChange - Triggered when a player changes sectors. Called as `./serverEvents/sectorChange <entity> <player> <old_sector> <new_sector>`
* entityDestroyed - Triggered when an entity is removed from the game such as when it finishes overheating. Called as `./serverEvents/entityDestroyed <entity>`
* entityFaction - Triggered when an entity joins a faction. Called as `./serverEvents/entityFaction <entity> <faction_id>`
* entityOverheat - Triggered when an entity starts overheating. Called as `./serverEvents/entityOverheat <entity>`
* entityUnFaction - Triggered when an entity's faction block is removed. Called as `./serverEvents/entityUnFaction <entity>`
* playerUnFaction - Triggered when a player leaves a faction. Called as `./serverEvents/playerUnFaction <player> <faction_id>`
* playerFaction - Triggered when a player joins a faction. Called as `./serverEvents/playerFaction <player> <faction_id>`
* playerDeath - Triggered when a player dies. Called as `./serverEvents/playerDeath <player> <killer>`
* playerLogout - Triggered when a player dies. Called as `./serverEvents/playerLogout <player>.`
* playerLogin - Triggered when a player dies. Called as `./serverEvents/playerLogin <player>. `
* playerSpawn - Triggered when a player dies. Called as `./serverEvents/playerSpawn <player> <account>.`



------
The makers of stard are completely unrelated to the owners of StarMade. This is not an official product of StarMade.
StarMade™ is a registered trademark of Schine GmbH
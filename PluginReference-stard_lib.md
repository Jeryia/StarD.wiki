# StarD Plugin Reference - stard_lib

stard_lib is the primary library for running commands against the starmade server, as well as a few extra things. 

## Functions
#### stard_setup_run_env
**DESC:** Sets up the stard environment for the functions to run in.

**INPUT1:** location of the stard home (generally this is '../..' for plugins)

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

stard_broadcast("Wahoo");
```

#### stard_stdlib_set_debug
**DESC:** Set the debug level for this library

**INPUT1:** level to set debugging. (1 will print out inputs and outputs to all functions except stard_cmd, bash_escape_chars, validate_env, and starmade_escape_chars). Setting this to 2 will get you all functions input and output.

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');
stard_stdlib_set_debug(1);

stard_broadcast("Wahoo");

```

#### stard_read_config
**DESC:** Used to read ini type config files

**INPUT1:** location of config file

**OUTPUT:** 2d hash of config file contents



**EXAMPLE:**
```
#!perl
use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

my %config = %{stard_read_config('../../stard.cfg')};

print "Plugins: $config{General}{plugins}\n";
```

#### stard_cmd
**DESC:** Runs a starmade command against the running starmade server. (note that it's recommended that you use one of the below functions instead if available)

**INPUT1:** (string) command to run against the server (should start with a /)

**OUTPUT:** (array) newline delimited array of what the starmade server responded with.


**EXAMPLE:**
```
#!perl
use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

stard_cmd("/pm", "Jeryia", "hello");

```

#### stard_broadcast
**DESC:** Broadcast a server message to all players on the starmade server.

**INPUT1:** message to broadcast

**OUTPUT:** 1 if successful, 0 is not

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

stard_broadcast("Hello Everyone!");
```

#### stard_pm
**DESC:** send a private message to a player

**INPUT1:** player to send message to

**INPUT2:** message to send

**OUTPUT:** 1 if successful, 0 if not


**EXAMPLE:**
```
#!perl
use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

stard_pm("Jeryia", "Hello Jeryia!");
```

#### stard_run_if_admin
**DESC:** If the given player is not an admin, exit and send them a message

**INPUT1:** player name

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

stard_run_if_admin("Jeryia");

stard_broadcast("Jeryia is an admin!");

```

#### stard_is_admin
**DESC:** Check if a given player is an admin (note this only checks the admin.txt file, not the actual starmade server. We try to avoid directly communicating with the starmade server when possible to not interfere with it
s operation.

**INPUT1:** player name

**OUTPUT:** 1 if player is an admin, 0 if not.

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

if(stard_is_admin("Jeryia")) {
    stard_broadcast("Jeryia is an admin!");
}
else {
    stard_broadcast("Jeryia is not an admin!");
}

```

#### stard_admin_list
**DESC:** Get a list of the current admins from the admins.txt file

**OUTPUT:** array of admins.

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

my @admins = @{stard_admin_list()};
stard_broadcast("Admin List: @admins");

```


#### stard_player_list
**DESC:** query the starmade server for all players and information about each one

**OUTPUT:** hash table in the format of %hash{playerName}{somefield} = 'field data'

All fields available and what they are:

Field         What's in it

pos           player position in the sector

control       entity the player is currently controling

faction       faction id of the player's faction

credits       how many credits the player has

account       the starmade account for the player (different from the player's in game name)

sector      The player's current sector (it's a space delimited string)

ip            The player's ip address

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

my %player_list = %{stard_player_list()};

stard_broadcast("Jeryia is at sector: $player_list{Jeryia}{sector}");

```

#### stard_player_info
**DESC:** query the starmade server for all players and information about each one

**INPUT1:** player name

**OUTPUT:** hash table in the format of %hash{playerName}{somefield} = 'field data'

All fields available and what they are:

Field         What's in it

pos           player position in the sector

control       entity the player is currently controling

faction       faction id of the player's faction

credits       how many credits the player has

account       the starmade account for the player (different from the player's in game name)

sector      The player's current sector (it's a space delimited string)

ip            The player's ip address

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

my %player_info = %{stard_player_list("Jeryia")};

stard_broadcast("Jeryia is at sector: $player_info{sector}");

```

#### stard_faction_create
**DESC:** Creates a faction with a given leader

**INPUT1:** faction name

**INPUT2:** the leader of said faction

**OUTPUT:** 1 if successful, 0 if not

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

stard_faction_create("Alpha Squadron", "Jeryia");

```

#### stard_faction_delete
**DESC:** Deletes a given faction

**INPUT1:** faction id

**OUTPUT:** 1 if successful, 0 if not

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

stard_faction_delete(10001);

```

#### stard_faction_list_bid
**DESC:** Get faction data in a hash table using the faction id as the key

**OUTPUT:** hash table in the format of %hash{factionID}{someField} = field data

All fields available and what they are:

Field         What's in it

name          faction name

desc          faction description

size          number of players in said faction

points        number of faction points

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

my %faction_list = %{stard_faction_list_bid()};

stard_broadcast("Faction id 10001 has name: $faction_list{10001}{name}");

```

#### stard_faction_list_bname
**DESC:** Get faction data in a hash table using the faction name as the key. WARNING! the faction name is not necessarily unique, but it can be useful to search by faction name. this function is mostly for convenience, 
use it carefully.

**OUTPUT:** hash table in the format of %hash{factionName}{someField} = field data

All fields available and what they are:

Field         What's in it

id            faction id

desc          faction description

size          number of players in said faction

points        number of faction points

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

my %faction_list = %{stard_faction_list_bname()};

stard_broadcast("Faction Alpha Squadron has id: $faction_list{Alpha Squadron}{id}");

```

#### stard_faction_list_members
**DESC:** Get a list of the players in a given faction

**INPUT1:** faction id

**OUTPUT:** array holding each faction member

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

my @members = @{stard_faction_list_members(10001)};

stard_broadcast("Faction 10001 has members: @members");

```

#### stard_give_credits
**DESC:** Give credits to player (note you can give a negative number to take them away as well.

**INPUT1:** Player name

**INPUT2:** Amount to give the player

**OUTPUT:** 1 is success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

stard_give_credits("Jeryia", 1000000);

```

#### stard_give_item
**DESC:** Give the player specified item (name)

**INPUT1:** Player to give the item to

**INPUT2:** Name of the item to give

**INPUT3:** Amount of item to give

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

stard_give_item("Jeryia", "Thrusters", 1);

```

#### stard_give_item_id
**DESC:** Give the player specified item (name)

**INPUT1:** Player to give the item to

**INPUT2:** Id of the item to give

**INPUT3:** Amount of item to give

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

stard_give_item("Jeryia", 1, 1);

```

#### stard_give_all_items
**DESC:** Give specified player all items (useful for taking away all items ironically)

**INPUT1:** Player to give to

**INPUT2:** Amount to give them

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

stard_give_all_items("Jeryia", -20000);

```

#### stard_despawn_sector
**DESC:** Despawns all entities in the given sector that start with the given name

**INPUT1:** pattern of entity to delete (give it '' if you want everything)

**INPUT2:** mode (used,unused, or all)

**INPUT3:** shipOnly (true or false)

**INPUT4:** sector (space delimited string)

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

stard_despawn_sector('', 'all', 0, '2 2 2');

```


#### stard_despawn_all
**DESC:** Despawns all entities in the given sector that start with the given name

**INPUT1:** pattern of entity to delete (give it '' if you want everything)

**INPUT2:** mode (used,unused, or all)

**INPUT3:** shipOnly (true or false)

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

stard_despawn_all('', 'all', 0);
```

#### stard_spawn_entity
**DESC:** Spawn the given blueprint with the given name

**INPUT1:** Blueprint to use

**INPUT2:** Name to give the entity (careful, this needs to be unique in the game

**INPUT3:** Sector to spawn the entity in (space separated list)

**INPUT4:** Faction id of the faction the entity is to belong to

**INPUT5:** true if ai is to be active, false if not.

**OUTPUT:** 1 if success, 0 if failure.

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

stard_spawn_entity('Isanth-VI', "Doom", '2 2 2', -1, 1);
```

#### stard_spawn_entity_pos
**DESC:** Spawn the given blueprint with the given name

**INPUT1:** Blueprint to use

**INPUT2:** Name to give the entity (careful, this needs to be unique in the game

**INPUT3:** Sector to spawn the entity in (space separated list)

**INPUT4:** POS to spawn the entity in (space separated list)

**INPUT5:** Faction id of the faction the entity is to belong to

**INPUT6:** true if ai is to be active, false if not.

**OUTPUT:** 1 if success, 0 if failure.

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

stard_spawn_entity_pos('Isanth-VI', "Doom", '2 2 2', '100 0 0', -1, 1);
```

#### stard_search 
**DESC:** Locate ships/stations that start with the given pattern

**INPUT1:** pattern

**OUTPUT:** hash of result ships -> sector

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

my %ships = %{stard_spawn_entity_pos()};

stard_broadcast("SHIP   SECTOR");
foreach my $ship (keys %ships) {
     stard_broadcast("$ship: $ships{$ship}");
}
```


#### stard_faction_mod_relations
**DESC:** Set the relations between two factions

**INPUT1:** faction id of first faction

**INPUT2:** faction id of second faction

**INPUT3:** relation (ally,enemy, or neutral)

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

stard_faction_mod_relations(10001, 10002, 'enemy');
```

#### stard_faction_set_all_relations
**DESC:** Set the relations between all factions

**INPUT1:** relation (ally,enemy, or neutral)

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

stard_faction_set_all_relations('neutral');
```

#### stard_faction_add_member
**DESC:** Add a player to a given faction.

**INPUT1:** name of the player to add to the faction

**INPUT2:** faction id of faction to join

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

stard_faction_add_member("Jeryia", 10001);
```

#### stard_faction_del_member
**DESC:** Remove a player from a faction

**INPUT1:** Name of the player to remove from the faction

**INPUT2:** faction id of the faction to remove the player from

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

stard_faction_del_member("Jeryia", 10001);
```

#### stard_change_sector_for
**DESC:** Change the current sector for a player

**INPUT1:** name of the player you want to change the sector of

**INPUT2:** sector to put the player (space delimited list)

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

stard_change_sector_for("Jeryia", '2 2 2');
```

#### stard_sector_chmod
**DESC:** Change the properties of a sector

**INPUT1:** sector to put the player (space delimited list)

**INPUT2:** add/remove

**INPUT3:** setting (peace, protected, noenter, noexit, noindications, nofploss)

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_sector_chmod('2 2 2', 'add', 'protect');
```

#### stard_sector_info
**DESC:** Get a hash of the sector information. Includes entities in the sector

**INPUT1:** sector coords in space seperated list (ie "2 2 2")

**OUTPUT:** hash of sector data format below:

general data (3d hash even though we only need 2d due to limitations of perl

$sector_info{general}{info}{protected}

$sector_info{general}{info}{peace}

entity data comes in this format

$sector_info{entity}{$name}{faction}

$sector_info{entity}{$name}{pos}

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');


my %sector_info = %{stard_sector_info('2 2 2')};

stard_broadcast(":Ships at sector 2 2 2:");
stard_broadcast("Ship    Faction");
foreach my $entity (keys %{$stard_sector_info{entity}}) {
    stard_broadcast("$entity: $stard_sector_info{entity}{$entity}{faction}");
}
```

#### stard_set_spawn_player
**DESC:** Set the player's current position to be that player's spawn sector

**INPUT1:** name of player

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

stard_set_spawn_player("Jeryia");
```

#### stard_read_starmade_server_config
**DESC:** Get the curent starmade config file in hash format

**OUTPUT:** hash of starmade config file

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

my %config = %{stard_read_starmade_server_config()};

stard_broadcast("Server spawn is at $config{DEFAULT_SPAWN_SECTOR_X} $config{DEFAULT_SPAWN_SECTOR_Y} $config{DEFAULT_SPAWN_SECTOR_Z}");

```

#### stard_get_starmade_conf_field
**DESC:** get a specific field from the starmade config file

**INPUT1:** field to grab

**OUTPUT:** value of field

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

my $max_players = stard_get_starmade_conf_field("MAX_CLIENTS");

stard_broadcast("Max players on this server: $max_players");

```

#### stard_get_main_conf_field
**DESC:** get a specific field from the stard.cfg file

**INPUT1:** field to grab

**OUTPUT:** value of field

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

my $plugins = stard_get_main_conf_field("plugins");

stard_broadcast("Loaded plugins: $plugins");

```

#### stard_teleport_to
**DESC:** change the position of the player in a given sector. (Note this does not seem to work in astronaut mode)

**INPUT1:** Player Name

**INPUT2:** coords (space seperated list or floats)

**OUTPUT:** success or failure

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

stard_teleport_to("Jeryia", '3.2 100.3 10');

```

#### stard_loc_distance
**DESC:** Return the distance between two locations (sectors or pos)

**INPUT1:** location 1 (space seperated list)

**INPUT2:** location 2 (space seperated list)

**OUTPUT:** distance between the points (float)

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

my $distance = stard_loc_distance('1 1 1', '2 2 2');

stard_broadcast("sectors '1 1 1' and '2 2 2' are $distance apart");
```

#### stard_location_add
**DESC:** Add two location strings together (sectors or pos).

**INPUT1:** location string (space delimited list)

**INPUT2:** location string (space delimited list)

**OUTPUT:** added location strings (space delimited list)

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

my $sector = stard_location_add('1 1 1', '2 2 2');

stard_broadcast("said sector: $sector");
```

#### stard_last_output
**DESC:** Get the last recorded output from starmade. Useful if you don't know why a command failed

**OUTPUT:** (string) output of last run command

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_lib;
use stard_core;
stard_setup_run_env('../..');

if(!change_sector_for('xyz', '2 2 2')) {
    stard_broadcast("Failed to change sector for 'xyz':");
    stard_broadcast(stard_last_output());
}
```



------
The makers of stard are completely unrelated to the owners of StarMade. This is not an official product of StarMade.
StarMade™ is a registered trademark of Schine GmbH
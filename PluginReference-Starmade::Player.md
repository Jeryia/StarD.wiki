# Starmade Player Lib
Player oriented actions.

## Functions

#### starmade_run_if_admin
**DESC:** If the given player is not an admin, exit and send them a message

**INPUT1:** player name

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Player;
use Starmade::Message;
starmade_setup_lib_env('../..');

starmade_run_if_admin("Jeryia");

starmade_broadcast("Jeryia is an admin!");
```

#### starmade_is_admin
**DESC:** Check if a given player is an admin (note this only checks the admin.txt file, not the actual starmade server. We try to avoid directly communicating with the starmade server when possible to not interfere with it
s operation.

**INPUT1:** player name

**OUTPUT:** 1 if player is an admin, 0 if not.

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Player;
starmade_setup_lib_env('../..');

if(starmade_is_admin("Jeryia")) {
    starmade_broadcast("Jeryia is an admin!");
}
else {
    starmade_broadcast("Jeryia is not an admin!");
}

```

#### starmade_admin_list
**DESC:** Get a list of the current admins from the admins.txt file

**OUTPUT:** array of admins.

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Player;
use Starmade::Message;
starmade_setup_lib_env('../..');

my @admins = @{starmade_admin_list()};
starmade_broadcast("Admin List: @admins");

```

#### starmade_player_list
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

use lib("../../lib/perl");
use Starmade::Player;
starmade_setup_lib_env('../..');

my %player_list = %{starmade_player_list()};

starmade_broadcast("Jeryia is at sector: $player_list{Jeryia}{sector}");

```

#### starmade_player_info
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

use lib("../../lib/perl");
use Starmade::Player;
starmade_setup_lib_env('../..');

my %player_info = %{starmade_player_list("Jeryia")};

starmade_broadcast("Jeryia is at sector: $player_info{sector}");

```

#### starmade_change_sector_for
**DESC:** Change the current sector for a player

**INPUT1:** name of the player you want to change the sector of

**INPUT2:** sector to put the player (space delimited list)

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Player;
starmade_setup_lib_env('../..');

starmade_change_sector_for("Jeryia", '2 2 2');
```

#### starmade_teleport_to
**DESC:** change the position of the player in a given sector. (Note this does not seem to work in astronaut mode)

**INPUT1:** Player Name

**INPUT2:** coords (space seperated list or floats)

**OUTPUT:** success or failure

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Player;
starmade_setup_lib_env('../..');

starmade_teleport_to("Jeryia", '3.2 100.3 10');

```

#### starmade_god_mode
**DESC:** Change the god mode status of a player

**INPUT1:** player name

**INPUT2:** (boolean) true to activate god mode, false to deactivate

**OUTPUT:** (boolean) true if successful

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Player;
starmade_setup_lib_env('../..');

starmade_god_mode("Jeryia", 1);
```

#### starmade_invisibility_mode
**DESC:** Change the invisability mode status of a player

**INPUT1:** player name

**INPUT2:** (boolean) true to activate invisability mode, false to deactivate

**OUTPUT:** (boolean) true if successful

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Player;
starmade_setup_lib_env('../..');

starmade_invisibility_mode("Jeryia", 1);
```

#### starmade_give_credits
**DESC:** Give credits to player (note you can give a negative number to take them away as well.

**INPUT1:** Player name

**INPUT2:** Amount to give the player

**OUTPUT:** 1 is success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Player;
starmade_setup_lib_env('../..');

starmade_give_credits("Jeryia", 1000000);

```

#### starmade_give_item
**DESC:** Give the player specified item (name)

**INPUT1:** Player to give the item to

**INPUT2:** Name of the item to give

**INPUT3:** Amount of item to give

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Player;
starmade_setup_lib_env('../..');

starmade_give_item("Jeryia", "Thrusters", 1);

```

#### starmade_give_metaitem
**DESC:** Give the player specified metaitem (name)

**INPUT1:** Player to give the item to

**INPUT2:** Name of the item to give

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Player;
starmade_setup_lib_env('../..');

starmade_give_metaitem("Jeryia", "build_prohibiter");

```

#### starmade_give_item_id
**DESC:** Give the player specified item (id)

**INPUT1:** Player to give the item to

**INPUT2:** id of the item to give

**INPUT3:** Amount of item to give

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Player;
starmade_setup_lib_env('../..');

starmade_give_item_id("Jeryia", 62, 1);

```

#### starmade_give_all_items
**DESC:** Give specified player all items (useful for taking away all items ironically)

**INPUT1:** Player to give to

**INPUT2:** Amount to give them

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Player;
starmade_setup_lib_env('../..');

starmade_give_all_items("Jeryia", -20000);

```

#### starmade_set_spawn_player
**DESC:** Set the player's current position to be that player's spawn sector

**INPUT1:** name of player

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Player;
starmade_setup_lib_env('../..');

starmade_set_spawn_player("Jeryia");
```

------
The makers of stard are completely unrelated to the owners of StarMade. This is not an official product of StarMade.
StarMade™ is a registered trademark of Schine GmbH
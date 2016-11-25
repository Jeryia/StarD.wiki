# Starmade Faction Lib

#### starmade_faction_create
**DESC:** Creates a faction with a given leader

**INPUT1:** faction name

**INPUT2:** the leader of said faction

**OUTPUT:** 1 if successful, 0 if not

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Faction;
starmade_setup_lib_env('../..');

starmade_faction_create("Alpha Squadron", "Jeryia");

```

#### starmade_faction_delete
**DESC:** Deletes a given faction

**INPUT1:** faction id

**OUTPUT:** 1 if successful, 0 if not

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Faction;
starmade_setup_lib_env('../..');

starmade_faction_delete(10001);

```

#### starmade_faction_list_bid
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

use lib("../../lib/perl");
use Starmade::Faction;
starmade_setup_lib_env('../..');

my %faction_list = %{starmade_faction_list_bid()};

starmade_broadcast("Faction id 10001 has name: $faction_list{10001}{name}");

```

#### starmade_faction_list_bname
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

use lib("../../lib/perl");
use Starmade::Faction;
starmade_setup_lib_env('../..');

my %faction_list = %{starmade_faction_list_bname()};

starmade_broadcast("Faction Alpha Squadron has id: $faction_list{Alpha Squadron}{id}");

```

#### starmade_faction_list_members
**DESC:** Get a list of the players in a given faction

**INPUT1:** faction id

**OUTPUT:** array holding each faction member

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Faction;
starmade_setup_lib_env('../..');

my @members = @{starmade_faction_list_members(10001)};

starmade_broadcast("Faction 10001 has members: @members");

```

#### starmade_faction_mod_relations
**DESC:** Set the relations between two factions

**INPUT1:** faction id of first faction

**INPUT2:** faction id of second faction

**INPUT3:** relation (ally,enemy, or neutral)

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Faction;
starmade_setup_lib_env('../..');

starmade_faction_mod_relations(10001, 10002, 'enemy');
```

#### starmade_faction_set_all_relations
**DESC:** Set the relations between all factions

**INPUT1:** relation (ally,enemy, or neutral)

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Faction;
starmade_setup_lib_env('../..');

starmade_faction_set_all_relations('neutral');
```

#### starmade_faction_add_member
**DESC:** Add a player to a given faction.

**INPUT1:** name of the player to add to the faction

**INPUT2:** faction id of faction to join

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Faction;
starmade_setup_lib_env('../..');

starmade_faction_add_member("Jeryia", 10001);
```

#### starmade_faction_del_member
**DESC:** Remove a player from a faction

**INPUT1:** Name of the player to remove from the faction

**INPUT2:** faction id of the faction to remove the player from

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Faction;
starmade_setup_lib_env('../..');

starmade_faction_del_member("Jeryia", 10001);
```
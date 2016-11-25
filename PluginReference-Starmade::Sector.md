# Starmade Sector Lib

## Functions:

#### starmade_sector_chmod
**DESC:** Change the properties of a sector

**INPUT1:** sector to put the player (space delimited list)

**INPUT2:** add/remove

**INPUT3:** setting (peace, protected, noenter, noexit, noindications, nofploss)

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Sector;
starmade_sector_chmod('2 2 2', 'add', 'protect');
```

#### starmade_sector_info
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

use lib("../../lib/perl");
use Starmade::Sector;
starmade_setup_lib_env('../..');


my %sector_info = %{starmade_sector_info('2 2 2')};

starmade_broadcast(":Ships at sector 2 2 2:");
starmade_broadcast("Ship    Faction");
foreach my $entity (keys %{$starmade_sector_info{entity}}) {
    starmade_broadcast("$entity: $starmade_sector_info{entity}{$entity}{faction}");
}
```

#### starmade_get_spawn_sector
**DESC:** gets the current player spawn sector

**OUTPUT:** player spawn sector in space seperated list

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Sector;
use Starmade::Message;
starmade_setup_run_env('../..');

starmade_broadcast("Spawn is at " . starmade_get_spawn_sector());
```

#### starmade_despawn_sector
**DESC:** Despawns all entities in the given sector that start with the given name

**INPUT1:** pattern of entity to delete (give it '' if you want everything)

**INPUT2:** mode (used,unused, or all)

**INPUT3:** shipOnly (true or false)

**INPUT4:** sector (space delimited string)

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Sector;
starmade_setup_lib_env('../..');

starmade_despawn_sector('', 'all', 0, '2 2 2');

```

#### starmade_despawn_all
**DESC:** Despawns all entities in the given sector that start with the given name

**INPUT1:** pattern of entity to delete (give it '' if you want everything)

**INPUT2:** mode (used,unused, or all)

**INPUT3:** shipOnly (true or false)

**OUTPUT:** 1 if success, 0 if failure

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Sector;
starmade_setup_lib_env('../..');

starmade_despawn_all('', 'all', 0);
```

#### starmade_spawn_entity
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

use lib("../../lib/perl");
use starmade_lib;
starmade_setup_lib_env('../..');

starmade_spawn_entity('Isanth-VI', "Doom", '2 2 2', -1, 1);
```

#### starmade_spawn_entity_pos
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

use lib("../../lib/perl");
use Starmade::Sector;
starmade_setup_run_env('../..');

starmade_spawn_entity_pos('Isanth-VI', "Doom", '2 2 2', '100 0 0', -1, 1);
```

------
The makers of stard are completely unrelated to the owners of StarMade. This is not an official product of StarMade.
StarMade™ is a registered trademark of Schine GmbH
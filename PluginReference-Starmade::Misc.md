# Starmade Misc Lib
Functions that don't really fit in any other category.

## Functions

#### starmade_search 
**DESC:** Locate ships/stations that start with the given pattern

**INPUT1:** pattern

**OUTPUT:** hash of result ships -> sector

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Misc;
use Starmade::Message;
starmade_setup_lib_env('../..');

my %ships = %{starmade_search('')};

starmade_broadcast("SHIP   SECTOR");
foreach my $ship (keys %ships) {
     starmade_broadcast("$ship: $ships{$ship}");
}
```

#### starmade_loc_distance
**DESC:** Return the distance between two locations (sectors or pos)

**INPUT1:** location 1 (space seperated list)

**INPUT2:** location 2 (space seperated list)

**OUTPUT:** distance between the points (float)

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Misc;
use Starmade::Message;
starmade_setup_lib_env('../..');

my $distance = starmade_loc_distance('1 1 1', '2 2 2');

starmade_broadcast("sectors '1 1 1' and '2 2 2' are $distance apart");
```

#### starmade_location_add
**DESC:** Add two location strings together (sectors or pos).

**INPUT1:** location string (space delimited list)

**INPUT2:** location string (space delimited list)

**OUTPUT:** added location strings (space delimited list)

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Misc;
use Starmade::Message;
starmade_setup_lib_env('../..');

my $sector = starmade_location_add('1 1 1', '2 2 2');

starmade_broadcast("said sector: $sector");
```

------
The makers of stard are completely unrelated to the owners of StarMade. This is not an official product of StarMade.
StarMade™ is a registered trademark of Schine GmbH
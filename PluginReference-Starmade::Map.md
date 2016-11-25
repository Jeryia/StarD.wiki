# Starmade Map Lib

This provides a standardized method to place objects on a starmade map

## Functions
#### starmade_clean_map_area
**DESC:** cleans up the locations on the map

**INPUT1:** map config (hash)

**INPUT2:** cleaning level ("full" delete everything in the sector, "selective" delete only map entities)

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Stard::Base;
use Starmade::Map;

my $map = "./Maps/test.map";

my %map_config = %{stard_read_config($map)};

starmade_clean_map_area(\%map_config, 'full');
```

#### starmade_setup_map
**DESC:** Create whatever objects are needed by the given map

**INPUT1:** map config (hash)

**OUTPUT:** (boolean) true if successfull false if not.

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Stard::Base;
use Starmade::Map;

my $map = "./Maps/test.map";

my %map_config = %{stard_read_config($map)};

starmade_setup_map(\%map_config);

```


------
The makers of stard are completely unrelated to the owners of StarMade. This is not an official product of StarMade.
StarMade™ is a registered trademark of Schine GmbH

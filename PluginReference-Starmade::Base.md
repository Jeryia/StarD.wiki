# Starmade::Base
This library is the core of the starmade commands library. Every library labeled starmade requires this one (though they will call this library themselves).

## Functions

#### starmade_setup_lib_env
**DESC:** setup up basic variables for the stard library. This tells the library where stard's home folder is (by default /var/starmade/stard) but we can't be sure so anyone who calls this library needs to tell it where stard is located.
**INPUT1:** location of stard home
**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
# we don't need to include the Base lib to use this function since we have already included Starmade::Message. starmade_setup_lib_env is the only function that allows for this.
#use Starmade::Base;
use Starmade::Message;
starmade_setup_lib_env('../..');

starmade_broadcast("Wahoo");
```



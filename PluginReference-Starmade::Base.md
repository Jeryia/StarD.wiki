# Starmade Base Lib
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

#### starmade_stdlib_set_debug
**DESC:** Set the debug level for this library

**INPUT1:** level to set debugging. (1 will print out inputs and outputs to all functions except starmade_cmd, bash_escape_chars, validate_env, and starmade_escape_chars). Setting this to 2 will get you all functions input and output.

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Base;
use Starmade::Message;
starmade_setup_lib_env('../..');

starmade_stdlib_set_debug(2);
starmade_broadcast("Wahoo");

```

#### starmade_if_debug
**DESC:** Prints out the message if the debug_level is high enough to STDOUT (Generally goes to the command log)

**INPUT1:** debug level of message

**INPUT2:** message

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Base;
use Starmade::Message;
starmade_setup_lib_env('../..');



starmade_stdlib_set_debug(0);
starmade_if_debug(2, "message not displayed");

starmade_stdlib_set_debug(3);
starmade_if_debug(2, "message displayed");


```

#### starmade_cmd
**DESC:** Runs a starmade command against the running starmade server. (note that it's recommended that you use one of the functions available instead if available)

**INPUT1:** (string) command to run against the server (should start with a /)

**OUTPUT:** (array) newline delimited array of what the starmade server responded with.


**EXAMPLE:**
```
#!perl
use lib("../../lib/perl");
use Starmade::Base;
stard_setup_run_env('../..');

starmade_cmd("/pm", "Jeryia", "hello");

```

#### get_server_home
**DESC:** Get the location of the starmade directory.

**Output:** path to starmade server


**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Base;
use Starmade::Message;
starmade_setup_lib_env('../..');

my $starmade_server = get_server_home();
starmade_broadcast("The starmade server is located at $starmade_server!");

```

#### starmade_read_server_config
**DESC:** Get the curent starmade server config file in hash format

**OUTPUT:** Hash of config file contents

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Base;
use Starmade::Message;
starmade_setup_lib_env('../..');

my %starmade_config = starmade_read_server_config();
starmade_broadcast("The server speed limit is: $starmade_config{THRUST_SPEED_LIMIT}!");

```

#### get_starmade_conf_field
**DESC:** Get a specific field from StarMade's server.cfg file
**INPUT1:** field to grab
**OUTPUT:** value of field
**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Base;
use Starmade::Message;
starmade_setup_lib_env('../..');

my %starmade_config = starmade_read_server_config();
starmade_broadcast("The server speed limit is: " . get_starmade_conf_field('THRUST_SPEED_LIMIT'));

```
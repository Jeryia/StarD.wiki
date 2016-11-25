# Stard Base Lib

## Functions

#### stard_setup_lib_env
**DESC:** setup up basic variables for the stard core library. This tells the library where stard's home  folder is (by default /var/starmade/stard but we can't be sure so anyone who calls this  library needs to tell it where stard is located.

**INPUT1:** location of stard home

**EXAMPLE:**
```
#!perl
use lib("../../lib/perl");
use Stard::Base;

stard_setup_lib_env('../..');
```

#### stard_if_debug
**DESC:** prints out the message if the debug_level is high enough.

**INPUT1:** debug level of message

**INPUT2:** message

**EXAMPLE:**
```
#!perl
use lib("../../lib/perl");
use Stard::Base;


stard_set_debug(0);
stard_if_debug(2, "not displayed");

stard_set_debug(2);
stard_if_debug(2, "displayed");


```

#### stard_read_config
**DESC:** Used to read ini type config files

**INPUT1:** location of config file

**OUTPUT:** 2d hash of config file contents



**EXAMPLE:**
```
#!perl
use lib("../../lib/perl");
use Starmade::Base;
stard_setup_run_env('../..');

my %config = %{stard_read_config('../../stard.cfg')};

print "Plugins: $config{General}{plugins}\n";
```

#### get_stard_conf_field
**DESC:** get a specific field from the stard config file

**INPUT1:** field to grab

**INPUT2:** topic (General if not given)

**OUTPUT:** value of field

**EXAMPLE:**
```
#!perl
use lib("../../lib/perl");
use Starmade::Base;
stard_setup_run_env('../..');

get_stard_conf_field('stard_connect_cmd');
```

#### get_stard_home
**DESC:** Get the stard home directory (on a standard install it's in /var/starmade/stard/)

**Output:** Path to the stard home

**EXAMPLE:**
```
#!perl
use lib("../../lib/perl");
use Starmade::Base;
stard_setup_run_env('../..');

my $stard_home = get_stard_home();
```

#### get_stard_plugins_dir
**DESC:** Get the path to the stard plugins directory (a standard install will have it in /var/starmade/stard/plugins)

**OUTPUT:** Path to the stard home

**EXAMPLE:**
```
#!perl
use lib("../../lib/perl");
use Starmade::Base;
stard_setup_run_env('../..');

my $stard_plugin_dir = get_stard_plugins_dir();
```

#### get_stard_plugins_log
**DESC:** Get the stard plugin log path

**OUTPUT:** path to the stard home

**EXAMPLE:**
```
#!perl
use lib("../../lib/perl");
use Starmade::Base;
stard_setup_run_env('../..');

my $stard_plugin_log = get_stard_plugins_log();
```
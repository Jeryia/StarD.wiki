# StarD Plugin Reference - stard_core

The stard_core library provides internal functionality to StarD itself. Generally speaking, unless you want to do something really crazy, you shouldn't need to use this library for plugins.

## Functions
#### setup_core_env
**DESC:** This function must be called before any others in the stard_core library. This sets up the stard_core environment so that the functions can perform their functions.

**INPUT1:** Location of the stard installation (generally called as ../.. from plugins)

**EXAMPLE:**
```
#!perl

#Setup core environment
use lib("../../lib");
use stard_lib;
use stard_core;
setup_core_env("../..");

my @plugins = @{get_active_plugin_list()};

print "Active Plugins: @plugins\n";
```

#### get_active_plugin_list
**DESC:** Retrieves a list of plugins configured to be used. Does not check if the plugins are valid.

**INPUT1:** none

**OUTPUT:** list of active plugins

**EXAMPLE:**
```
#!perl

#Setup core environment
use lib("../../lib");
use stard_lib;
use stard_core;
setup_core_env("../..");

my @plugins = @{get_active_plugin_list()};

print "Active Plugins: @plugins\n";
```

#### validate_plugins
**DESC:** Check all loaded plugins to see if they can be loaded, complain to standard out if not.

**INPUT1:** none

**EXAMPLE:**
```
#!perl

#Setup core environment
use lib("../../lib");
use stard_lib;
use stard_core;
setup_core_env("../..");

validate_plugins();
```

#### plugin_server_event
**DESC:** This is called to launch the server events used by plugins.

**INPUT1:** Server event to call (see [[Server Events Reference|PluginReference/serverEvents]])

**INPUT2-***: Remaining inputs are the arguments to the given server event being called.

**EXAMPLE:**
```
#!perl

#Setup core environment
use lib("../../lib");
use stard_lib;
use stard_core;
setup_core_env("../..");

plugin_server_event("playerDeath", "Jeryia", '');
```

#### plugin_command
**DESC:** Launches a specific command as though a player had run it by typing !<command>.

**INPUT1:** Plugin command to run

**INPUT2:** Player that ran the command

**INPUT3-***: command arguments

**EXAMPLE:**
```
#!perl

#Setup core environment
use lib("../../lib");
use stard_lib;
use stard_core;
setup_core_env("../..");

plugin_command("help", "Jeryia");
```

#### server_messages
**DESC:** Takes in raw server logs and determines if they match a specific serverEvent. If so, that serverEvent is launched.

**INPUT1:** message

**EXAMPLE:**
```
#!perl

#Setup core environment
use lib("../../lib");
use stard_lib;
use stard_core;
setup_core_env("../..");

server_messages("[SERVER][SPAWN] SPAWNING NEW CHARACTER FOR PlS[Jeryia [Jeryia]*; id(3)(2)f(0)]");
```

#### chat_messages
**DESC:** Takes in raw chat messages from the server and determines if they are a command. If they are, launch it.

**INPUT1:** message

**EXAMPLE:**
```
#!perl

#Setup core environment
use lib("../../lib");
use stard_lib;
use stard_core;
setup_core_env("../..");

chat_messages("[CHANNELROUTER] RECEIVED MESSAGE ON Server(0): [CHAT][sender=Jeryia][receiverType [message=hi guys]");
```



------
The makers of stard are completely unrelated to the owners of StarMade. This is not an official product of StarMade.
StarMade™ is a registered trademark of Schine GmbH
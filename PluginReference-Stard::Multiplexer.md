# Stard Multiplexer Lib

## Function
#### plugin_server_event
**DESC:** This is called to launch the server events used by plugins.

**INPUT1:** Server event to call (see [[Server Events Reference|PluginReference/serverEvents]])

**INPUT2-***: Remaining inputs are the arguments to the given server event being called.

**EXAMPLE:**
```
#!perl

#Setup core environment
use lib("../../lib/perl");
use Stard::Multiplexer;
stard_setup_lib_env('../..');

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
use lib("../../lib/perl");
use Stard::Multiplexer;
stard_setup_lib_env('../..');

plugin_command("help", "Jeryia");
```

#### server_messages
**DESC:** Takes in raw server logs and determines if they match a specific serverEvent. If so, that serverEvent is launched.

**INPUT1:** message

**EXAMPLE:**
```
#!perl

#Setup core environment
use lib("../../lib/perl");
use Stard::Multiplexer;
stard_setup_lib_env('../..');

server_messages("[SERVER][SPAWN] SPAWNING NEW CHARACTER FOR PlS[Jeryia [Jeryia]*; id(3)(2)f(0)]");
```

#### chat_messages
**DESC:** Takes in raw chat messages from the server and determines if they are a command. If they are, launch it.

**INPUT1:** message

**EXAMPLE:**
```
#!perl

#Setup core environment
use lib("../../lib/perl");
use Stard::Multiplexer;
stard_setup_lib_env('../..');

chat_messages("[CHANNELROUTER] RECEIVED MESSAGE ON Server(0): [CHAT][sender=Jeryia][receiverType [message=hi guys]");
```
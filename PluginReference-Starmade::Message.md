# Starmade Message Lib
Provides mechanisms for messaging the players on the server.

## Functions
#### starmade_broadcast
**DESC:** Broadcast a server message to all players on the starmade server.

**INPUT1:** message to broadcast

**OUTPUT:** 1 if successful, 0 is not

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Message;
starmade_setup_lib_env('../..');

starmade_broadcast("Hello Everyone!");
```

#### starmade_pm
**DESC:** send a private message to a player

**INPUT1:** player to send message to

**INPUT2:** message to send

**OUTPUT:** 1 if successful, 0 if not


**EXAMPLE:**
```
#!perl
use lib("../../lib/perl");
use Starmade::Message;
starmade_setup_lib_env('../..');

starmade_pm("Jeryia", "Hello Jeryia!");
```

#### starmade_countdown
**DESC:** start a countdown timer on the server

**INPUT1:** duration (seconds)

**INPUT2:** message

**EXAMPLE:**
```
#!perl
use lib("../../lib/perl");
use Starmade::Message;
starmade_setup_lib_env('../..');

starmade_countdown(120, "Test 2 minute countdown");
```

------
The makers of stard are completely unrelated to the owners of StarMade. This is not an official product of StarMade.
StarMade™ is a registered trademark of Schine GmbH
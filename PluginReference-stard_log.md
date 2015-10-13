# StarD Plugin Reference - stard_log

This provides a standardized logging format for whatever wants to use it.

## Functions
#### set_loglevel
**DESC:** Set the logging level to trigger on

**INPUT1:** level to set logging

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_log;
use stard_core;

set_loglevel(2);
```

#### stdout_log 
**DESC:** log message to STDOUT appending date and time

**INPUT1:** messages to log

**INPUT2:** level of priority for the message

**EXAMPLE:**
```
#!perl

use lib("../../lib");
use stard_log;
use stard_core;
set_loglevel(5);

stdout_log("OMG! This program started!", 2);
```

#### gen_logmessage 
**DESC:** Generate the text for a log message and return it

**INPUT1:** message

**OUTPUT:** log text

**EXAMPLE:**
```
#!perl
use lib("../../lib");
use stard_log;
use stard_core;

print gen_logmessage("test message");
```



------
The makers of stard are completely unrelated to the owners of StarMade. This is not an official product of StarMade.
StarMade™ is a registered trademark of Schine GmbH
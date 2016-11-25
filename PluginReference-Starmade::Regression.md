# Starmade Regression Lib
Regression testing functions for regression testing plugins.
## Functions
#### test_result
**DESC:** Process the result of the test and report on it. Also wait .25 seconds to not slam the starmade server.

**INPUT1:** test being run

**INPUT2:** (boolean) 0 if failure, nonzero if success

**INPUT3:** Optional message to include with failure results

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Regression;
use Starmade::Player;
starmade_setup_lib_env('../..');

test_result("testname - something", starmade_god_mode('Jeryia', 1));
```

#### test_command
**DESC:** Launches a cammand withing the plugin's directory. Note this is intended only for testing as it will only Launch tests for the current plugin

**INPUT1:** command name

**INPUT2-*:** args

**OUTPUT:** return code

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Regression;

starmade_setup_lib_env('../..');

# launch the test command (needs to exist for the launching plugin
test_result("test");
```

#### test_event
**DESC:** Launches a server event withing the plugin's directory. Note this is intended only for testing as it will only Launch tests for the current plugin

**INPUT1:** command name

**INPUT2-*:** args

**OUTPUT:** return code

**EXAMPLE:**
```
#!perl

use lib("../../lib/perl");
use Starmade::Regression;

starmade_setup_lib_env('../..');

# launch the entityOverheat event (needs to exist for the launching plugin)
test_event("entityOverheat", "myship_123");
```

------
The makers of stard are completely unrelated to the owners of StarMade. This is not an official product of StarMade.
StarMade™ is a registered trademark of Schine GmbH
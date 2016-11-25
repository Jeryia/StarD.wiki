# Stard Plugin Lib

#### get_active_plugin_list
**DESC:** Lists the active plugins

**OUTPUT:** array of active plugins

**EXAMPLE:**
```
#!perl

#Setup core environment
use lib("../../lib/perl");
use Stard::Plugin;
setup_core_env("../..");

my @plugins = get_active_plugin_list();
```

#### validate_plugins
**DESC:** Check plugins to see if they look valid

**EXAMPLE:**
```
#!perl

#Setup core environment
use lib("../../lib/perl");
use Stard::Plugin;
setup_core_env("../..");

validate_plugins();
```


# Stard Log

## Function

#### set_loglevel
**DESC:** Set the logging level to trigger on

**INPUT1:** level to set logging

**EXAMPLE:**
```
#!perl
use lib("../../lib/perl");
use Stard::Base;

set_loglevel(2);
```

#### stdout_log
**DESC:** log message to STDOUT appending date and time

**INPUT1:** messages to log

**INPUT2:** level of priority for the message

**EXAMPLE:**
```
#!perl
use lib("../../lib/perl");
use Stard::Base;

set_loglevel(0);
stdout_log('not displayed', 2);

set_loglevel(2);
stdout_log('displayed', 2);
```

#### gen_logmessage
**DESC:** Generate the text for a log message and return it

**INPUT1:** message

**OUTPUT:** log text

**EXAMPLE:**
```
#!perl
use lib("../../lib");
use Starmade::Base;

my $log_message = gen_logmessage('test');
```
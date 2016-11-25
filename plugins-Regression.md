# Plugin: Regression

This plugin is for regression testing of Stard, and it's libraries as well as some of the plugins themselves.
It is generally not recommended to load this plugin on an active server as it may destroy objects.

# Commands

!regression <test> - if run without a test, this will run the entire regression suite. Available tests are as follows:
 * core - Test core Stard functionality, such as chat commands, and serverEvents
 * general - Testing of library functionality that a large portion of plugins depend upon to work
 * player - Testing of the player oriented library functionality.
 * faction  - Testing of the faction oriented library functionality.
 * sector - Testing of the sector oriented library functionality
 * map - Testing of the stard mapping functions for placing and removing things at scale.
 * plugin - Test all loaded plugins with a configured .regression file.
 * multiplexer - Tests the Multiplexer library's ability to interpret the starmade log.
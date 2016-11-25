# Writing a StarD plugin
This purpose of this tutorial is to build a plugin for stard. 

Requirements:
- A basic understanding of perl (This tutorial will use perl to write the plugin, though you can use other languages to write plugins if you wish)
- StarD installed and functional
- A basic understanding of the Unix command line



## Getting Started

In order to get started, you will need to be on the server running StarD, and have some form of editor available to you such as vim, nano, gedit, etc.

The main concept that you must understand to write a plugin is the plugin directory (some may think of this as a folder). To start making a plugin, create a directory with the name of the plugin you want to make. For the purpose of this exercise we'll use the name MyPlugin.

With the creation of that directory, you have a plugin. If you were to place that directory in the stard plugins directory, stard would happily load it. However, your plugin doesn't do anything, as you haven't written anything in it yet.

Move the directory you created to the plugins folder for stard, by default this is located in /var/starmade/stard/plugins. In our example this would be: mv MyPlugin /var/starmade/stard/plugins/.


## Creating a Server Command

A server command is an action that is performed when a starmade player types !name and expects something to happen. So when someone types !pay yeller 10, pay is the command that is to be executed, and yeller and 10 are it's arguments.

Before you make your own command, you need to add a commands directory inside your plugin's directory. Create a directory in your plugin's directory named commands. So you should now have a directory structure that looks like this: /var/starmade/stard/plugins/MyPlugin/commands.

Let's create the command !hello that will broadcast a message out to the server. Open your favourite editor, and create a file named hello in the commands directory you just created.
```
#!perl

# Load stard library
use lib("../../lib/perl");
use Starmade::Message;

# Tell stard where it's home is
starmade_setup_lib_env("../..");

# broadcast the message Hello World to all players on the server
starmade_broadcast("Hello World");

```

Run the command chmod 755 against the file you just created. Now load up starmade and connect to your server. Type !hello, and you should see the server respond to all players "Hello World". 

Now let me explain what each of those lines do:
```
use lib("../../lib/perl");
use Starmade::Message;
```

This loads the main starmade library for sending messages to the player, it's called the way it is as stard always launches a command with it's current directory as the plugin's home directory. So when it calls hello, it changes the directory to /var/starmade/stard/plugins/MyPlugin and executes ./commands/hello
```
starmade_setup_lib_env("../..");
```

This is executed to tell the stard commands where the main directory is for stard. This is so it knows where to find it's configuration file, and other commands.
```
starmade_broadcast("Hello World");
```

This is calling a function in the stard library (Starmade::Message) that talks to starmade and broadcasts a message to all players. In this case, "Hello World".


It's important to note that each command will get the player that called it as the first argument, and then whatever the player types as the other arguments. So let's create a command that uses arguments. Create the file in the commands directory called !give_credits

```
#!perl

# Load stard library
use lib("../../lib/perl");
use Starmade::Message;
use Starmade::Player;

# Tell stard where it's home is
starmade_setup_lib_env("../..");

# The first argument is the player that called the command
my $player = $ARGV[0];
# The second argument is the player to give the credits to
my $recipient = $ARGV[1];
# The third argument is the amount to give the recipient.
my $amount = $ARGS[2];

starmade_give_credits($recipient, $amount);
starmade_pm($recipient, "$player has given you $amount credits!");

```

Now open up starmade and connect to your server again, and type the command !give_credits \<player name\> 10000000. That player should get 1000000 credits and a message on who gave it to them. Note that this creates credits out of thin air, and does not subtract from the credits you have. 

You should now have the basics for making in game commands with StarD. You can see what other functions to call other than the few listed here in the [[PluginReference]] section.


## Creating a Server Event

Server events are events that are not triggered by player chat, but by other actions such as a player logging in, or a player death. For this we will create an event that lets the server know when someone logs in.

First we need to create the directory serverEvents in our plugin's directory. It should look like /var/starmade/stard/plugins/MyPlugin/serverEvents. In that directory, create a file named playerSpawn and give it the following contents:

```
#!perl

# Load stard library
use lib("../../lib/perl");
use Starmade::Message;

# Tell stard where it's home is
starmade_setup_lib_env("../..");

my $player = $ARGV[0];

starmade_broadcast("$player has Spawned!");

```

Run the command `chmod 755 playerSpawn` against the file you created. Then, try logging into your server, and see the spawn message when you spawn.

You can see a list of possible serverEvents in the [[PluginReference]] section.


## Creating a Daemon

A plugin's daemon is a process that runs in the background and performs some actions. An example of a use for a daemon: if you want to give all online players 3000 credits every 30 seconds, a daemon would be best for that kind of activity.

To create a daemon, simply create a file named daemon in your plugin's directory. Each plugin can only have one daemon for the sake of simplicity. For this exercise we'll create a daemon that gives all players on the server credits every 30 seconds (like our example above). Open a new file called daemon in your plugin's directory and put the following code in it:

```
#!perl

# Load stard library
use lib("../../lib/perl");
use Starmade::Player;

# Tell stard where it's home is
starmade_setup_lib_env("../..");

while ( 1 == 1 ) {
	my %player_list = %{starmade_player_list()};
	my @players = keys %player_list;

	foreach my $player, (@players) {
		starmade_give_credits($player, 10000);
	}
	sleep 30;
}

```

Run the same chmod on the daemon file `chmod 755 daemon`. For this change you will need to restart stard, as it only launches daemons when it starts, this can be done with the `service stard restart` command as root or ingame as an admin with the command `!stard restart`.

If you login you should notice that you are receiving credits every 30 seconds.

## Creating a Prerun script
A prerun script is a script that runs before starmade itself is started. In fact stard will wait to start starmade until all of the plugin prerun scripts are finished, so make sure it runs quickly, and use them sparingly. To have a prerun script in your plugin simply create a file named prerun in your plugin folder and set it's permissions with `chmod 755 prerun`. 

The same concepts for writing a prerun script as the other pieces apply. Generally use of a the starmade libraries are not needed in a prerun script as you cannot talk to the daemon, so I do not load them below. Here's an example prerun script:
```
#!perl

mkdir('./data');

```
All this script does is create the data directory in the plugin's space.




## Tips for writing plugins

* You may have noticed the #!perl at the beginning of each of the scripts we created. This is a feature of stard. This is used so that you don't need to know the location of the perl binary on the server the plugin is running on. If you use a #!perl stard will see this and and will use whatever perl it knows about to launch the script. This is to increase the the cross compatibility of the script, so that it does not need perl to be in a specific location. This is also provided for python and bash.

* You can use other languages to write plugins. Perl is the only one that currently supports a library of functions, however, you can still can run starmade commands with the /var/starmade/stard/bin/stard_cmd executable. Simply make a system call with the command as the argument. Any linux executable can be used with starmade, however, do be careful about the language you use as some languages such as bash are vulnerable to injection attacks.

* If you place a help.txt file in your plugin's directory the !help function within the Base plugin will read it and output it when printing out the help message. You can also create !help topics by creating help_\<topic\>.txt files in your plugins main directory (those get called when you type !help \<topic\>).

* To see what functions are available in the stard_lib and other useful information, see the [[PluginReference]] section

* There are several plugins located in /var/starmade/stard/plugins/ and /var/starmade/stard/plugins.disabled/ if you need examples.



------
The makers of stard are completely unrelated to the owners of StarMade. This is not an official product of StarMade.
StarMade™ is a registered trademark of Schine GmbH
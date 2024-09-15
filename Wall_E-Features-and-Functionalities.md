  - [Misc Functionalities](#misc-functionalities)
    - [Bot Channel Manager](#bot-channel-manager)
    - [Why no Staging Guild?](#why-no-staging-guild)
    - [How Help Messages are Deleted](#how-help-messages-are-deleted)
    - [How Logging is Done](#how-logging-is-done)
      - [logger Setup](#logger-setup)
      - [How Log file contents are uploaded to discord](#how-log-file-contents-are-uploaded-to-discord)
    - [How Errors are handled](#how-errors-are-handled)
      - [How Errors in Command are Handled](#how-errors-in-command-are-handled)
      - [How Errors are Reported on Github](#how-errors-are-reported-on-github)
      - [How `_warn` and `_error` channels can be cleared](#how-_warn-and-_error-channels-can-be-cleared)
    - [Config Variables](#config-variables)
      - [What is `WallEConfig`?](#what-is-walleconfig)
      - [Where/how is `WallEConfig` used?](#wherehow-is-walleconfig-used)
      - [How does `WallEConfig` set the variables?](#how-does-walleconfig-set-the-variables)
        - [How the environment variable get set?](#how-the-environment-variable-get-set)
    - [Helper Commands/Classes](#helper-commandsclasses)
      - [How/Why Embed Creation is Standardized](#howwhy-embed-creation-is-standardized)
      - [Pagination](#pagination)
      - [Custom Send Function](#custom-send-function)
      - [Why a custom bot class is implemented](#why-a-custom-bot-class-is-implemented)
  - [Commands](#commands)
    - [Administration Commands](#administration-commands)
      - [Features](#features)
        - [Command Statistics](#command-statistics)
        - [Dev Tools for Local Guild](#dev-tools-for-local-guild)
        - [Extension/Cog Loading](#extensioncog-loading)
      - [Other Commands](#other-commands)
        - [announce](#announce)
        - [sync](#sync)
    - [Ban Features and Commands](#ban-features-and-commands)
      - [Why is there a WALL_E ban system?](#why-is-there-a-wall_e-ban-system)
      - [How bans are recorded](#how-bans-are-recorded)
      - [Loading the ban list](#loading-the-ban-list)
      - [Prevent returning banned members from joining](#prevent-returning-banned-members-from-joining)
      - [Converting discord ban to WALL_E ban](#converting-discord-ban-to-wall_e-ban)
      - [Deleting the messages from a banned user](#deleting-the-messages-from-a-banned-user)
      - [How auto-complete shows the banned users](#how-auto-complete-shows-the-banned-users)
      - [How a user is unbanned](#how-a-user-is-unbanned)
    - [Health Check Commands](#health-check-commands)
    - [Help Command](#help-command)
      - [Why are the help command embed messages being saved to the DB?](#why-are-the-help-command-embed-messages-being-saved-to-the-db)
    - [Here Command](#here-command)
    - [Leveling](#leveling)
      - [Data Management](#data-management)
        - [Level](#level)
        - [User Point](#userpoint)
          - [User Image](#user-image)
      - [Data Initialization](#data-initialization)
        - [Level Data](#level-data)
          - [Fresh DB](#fresh-db)
          - [An Existing DB](#an-existing-db)
        - [User Data](#user-data)
          - [Fresh DB](#fresh-db-1)
          - [An Existing DB](#an-existing-db-1)
      - [Listeners](#listeners)
        - [When message is sent on the guild](#when-message-is-sent-on-the-guild)
        - [When user re-joins the guild](#when-user-re-joins-the-guild)
        - [Verification of Discord XP Level Roles](#verification-of-discord-xp-level-roles)
        - [Data Refreshers](#data-refreshers)
          - [Actives](#actives)
          - [Lurkers](#lurkers)
            - [Bucket Numbers](#bucket-numbers)
      - [Commands](#commands-1)
        - [set_level_name](#set_level_name)
        - [remove_level_name](#remove_level_name)
        - [rank](#rank)
        - [levels](#levels)
        - [ranks](#ranks)
        - [hide_xp](#hide_xp)
        - [show_xp](#show_xp)
    - [Misc Commands](#misc-commands)
    - [Moderation Commands](#moderation-commands)
    - [Reminder Commands](#reminder-commands)
    - [Role Commands](#role-commands)
      - [Why do functions like `send_message_to_user_or_bot_channel` exist?](#why-do-functions-like-send_message_to_user_or_bot_channel-exist)
      - [Auto-complete menu creation](#auto-complete-menu-creation)
        - [Listeners](#listeners-1)
          - [Listen for change to role memberships](#listen-for-change-to-role-memberships)
          - [Listen for change to roles themselves](#listen-for-change-to-roles-themselves)
    - [SFU Commands](#sfu-commands)


# Misc Functionalities

## Bot Channel Manager

There are 2 types of text channels that the bot keeps track of/interacts with:
 1. Log Channels
 1. Functionality Channels [for lack of a better word]

The logs channels are the ones under the category `WALL-E LOGS` on the CSSS Discord Guild. these are created by the [`create_or_get_channel_id_for_service`](https://github.com/CSSS/wall_e/blob/adf353123ae4ab5127d017702579962fe1e4c3c2/wall_e/utilities/bot_channel_manager.py#L117)

Functionality Channels are ones that are used for any other reason, from creating the channel where reminders are sent to channels where role-commands are limited to, etc. These are created by the [`create_or_get_channel_id`](https://github.com/CSSS/wall_e/blob/adf353123ae4ab5127d017702579962fe1e4c3c2/wall_e/utilities/bot_channel_manager.py#L192)


The major difference between those 2 functions are just that the log channels are created under the `WALL-E LOGS` category while the functional category creates the channel with no logic for where to place it. It is up to the moderator of the guild to place the functional channels bot channels in the correct place.


## Why no Staging Guild?
https://github.com/CSSS/wall_e/blob/adf353123ae4ab5127d017702579962fe1e4c3c2/wall_e/utilities/wall_e_bot.py#L66-L72

## How Help Messages are Deleted
As you may have noticed, help messages auto-delete after a period of time. I implemented this auto-delete as there's really no reason for them to stick around after the user has learnt what they need to learn and pollute the channel.

There were 2 ways to implement the auto-delete.
 1. use the python `sleep` command to wait a period of time and then delete within the same function that sends off the help message. This would have been done right after the function that returns the `msg` variable in pieces of [code like this](https://github.com/CSSS/wall_e/blob/adf353123ae4ab5127d017702579962fe1e4c3c2/wall_e/extensions/help_commands.py#L49-L56) [there are multiple instances of that kind of logic in that file]. It would have replaced the code that starts with `await HelpMessage.insert_record(`. There is one problem with this approach however, and that is that if someone called the help command and then before the delete kicks in, if WALL_E is restarted for any reason, then the help message will be left behind and someone has to manually go in there and delete it. To address this problem, I went with option 2.
 1. A way to address being able to delete an existing help message even after a restart is to persist the details of the help message. And this is where the database comes in. As you can see from the code block [here](https://github.com/CSSS/wall_e/blob/adf353123ae4ab5127d017702579962fe1e4c3c2/wall_e/extensions/help_commands.py#L49-L56), I save the necessary details about the help message to the database. The `message_id` and `channel_id` are necessary for actually deleting the message. `time_created` is necessary to know when to delete the message. `channel_name` is really just in case debugging was ever needed.  
  
**How does the help message actually get deleted?**  

discord.py thankfully has a mechanism perfectly suited for this kind of background task, called appropriately [`tasks`](https://discordpy.readthedocs.io/en/stable/ext/tasks/index.html). I started the task [here](https://github.com/CSSS/wall_e/blob/adf353123ae4ab5127d017702579962fe1e4c3c2/wall_e/utilities/wall_e_bot.py#L52) and the task that does the deletion is [here](https://github.com/CSSS/wall_e/blob/master/wall_e/overriden_coroutines/delete_help_messages.py)


## How Logging is Done

### logger Setup
Every cog class makes the [`following calls`](https://github.com/CSSS/wall_e/blob/adf353123ae4ab5127d017702579962fe1e4c3c2/wall_e/extensions/misc.py#L40-L44) to [`setup_logger.py`](https://github.com/CSSS/wall_e/blob/adf353123ae4ab5127d017702579962fe1e4c3c2/wall_e/utilities/setup_logger.py) which does the logging setup.

There are 2 functions that sets up the logging:
 1. `sys`'s redirector setup function `_setup_sys_logger`: since Python has a great feature where you can pretty easily direct even python errors to a logger, I have a function that does that setup early in [`global_vars.py`](https://github.com/CSSS/wall_e/blob/adf353123ae4ab5127d017702579962fe1e4c3c2/wall_e/utilities/global_vars.py#L16) so that any errors will be caught by the logger as early as possible.
 1. service's logger setup function `_setup_logger`: each cog class [amongst other places] initializes their [`logger in their constructor`](https://github.com/CSSS/wall_e/blob/adf353123ae4ab5127d017702579962fe1e4c3c2/wall_e/extensions/misc.py#L40-L44). Anything that goes into the service logger will also get caught by the `sys` logger. So `sys` logger will for the most part capture logs that have already been printed by a service logger. except in the case of python exception/errors, those will always only be caught by `sys` logger. The only error caught by a service's logger is things the developer purposefully logged at the error level, like [this](https://github.com/CSSS/wall_e/blob/adf353123ae4ab5127d017702579962fe1e4c3c2/wall_e/extensions/misc.py#L282)


### How Log file contents are uploaded to discord
First off, **why** are log files uploaded to discord?  
cause it's easy to look at them quickly by opening discord then it is by sshing into the wall_e server.

Taking, `Misc` by example, the [`upload_` functions](https://github.com/CSSS/wall_e/blob/adf353123ae4ab5127d017702579962fe1e4c3c2/wall_e/extensions/misc.py#L56-L80) calls `start_file_uploading` which calls a bunch of functions, one of them being making a [background `task`](https://github.com/CSSS/wall_e/blob/adf353123ae4ab5127d017702579962fe1e4c3c2/wall_e/utilities/file_uploading.py#L27-L31) for [`log_channel.py`](https://github.com/CSSS/wall_e/blob/adf353123ae4ab5127d017702579962fe1e4c3c2/wall_e/utilities/log_channel.py), what this does it just continuously read the log file created by the logger object and anytime there is any new lines in the file, they will be read and then written to the correct text channel.




## How Errors are handled

### How Errors in Command are Handled
What happens if the discord.py library experiences an error?  
the default error handlers are [overwritten](https://github.com/CSSS/wall_e/blob/adf353123ae4ab5127d017702579962fe1e4c3c2/wall_e/utilities/wall_e_bot.py#L49-L50) with the error handlers in [`error_handlers.py`](https://github.com/CSSS/wall_e/blob/master/wall_e/overriden_coroutines/error_handlers.py).

This gives us the option to handle some errors more gracefully, like send the user a message back on discord with details of the error so they know how to correctly call a command or allows us to just [log](https://github.com/CSSS/wall_e/blob/adf353123ae4ab5127d017702579962fe1e4c3c2/wall_e/overriden_coroutines/error_handlers.py#L115-L117) the error and move on. Or if all else fails and an unexpected and unknown exception is encountered, then the full [stack-trace is printed](https://github.com/CSSS/wall_e/blob/adf353123ae4ab5127d017702579962fe1e4c3c2/wall_e/overriden_coroutines/error_handlers.py#L169-L183)

### How Errors are Reported on Github
In addition to uploading errors to discord, I also had the bot create [issues on the WALL_E GitHub repo](https://github.com/CSSS/wall_e/issues). why?
 1. better error tracking
 1. I personally go to discord maybe once a week and if it's only reported there, I'd be rather late in fixing it.

How does it work?

the same [`upload_` functions](https://github.com/CSSS/wall_e/blob/adf353123ae4ab5127d017702579962fe1e4c3c2/wall_e/extensions/misc.py#L56-L80) also [creates a task](https://github.com/CSSS/wall_e/blob/adf353123ae4ab5127d017702579962fe1e4c3c2/wall_e/utilities/file_uploading.py#L32-L34) for each log file for each cog. 

the [`error_reporter.py`](https://github.com/CSSS/wall_e/blob/56be95e4bc0d31549d0b8619c9f678a6862e7f3f/wall_e/utilities/error_reporter.py) will run just on the debug file and through [some logic](https://github.com/CSSS/wall_e/blob/56be95e4bc0d31549d0b8619c9f678a6862e7f3f/wall_e/utilities/error_reporter.py#L27-L50) I had to play around with, where I tried my best to ensure that a stack-trace for a particular error get [reported to github](https://github.com/CSSS/wall_e/blob/adf353123ae4ab5127d017702579962fe1e4c3c2/wall_e/utilities/create_github_issue.py) issue only once.


### How `_warn` and `_error` channels can be cleared
What needs to happen after an issue the bot experienced has been fixed?  
 1. the GitHub issue needs to be [closed](https://github.com/CSSS/wall_e/issues/646)
 1. the text channels need to be cleared.

If you want to clear a `_warn` or `_error` channel, you can do that with emoji reactions.

if you want to delete all the messages in the channel, you can just emoji react with `:arrow_up:` and that will trigger the [`reaction_detected`](https://github.com/CSSS/wall_e/blob/adf353123ae4ab5127d017702579962fe1e4c3c2/wall_e/overriden_coroutines/detect_reactions.py#L65C11-L65C28) function that was registered [here](https://github.com/CSSS/wall_e/blob/adf353123ae4ab5127d017702579962fe1e4c3c2/wall_e/utilities/wall_e_bot.py#L51) to happen whenever an emoji reaction is detected to a message.

![the up arrow reaction](https://raw.githubusercontent.com/CSSS/wall_e/master/.documentation_pictures/working_on_bot/up_arrow.png)
If the up arrow is detected, that function will delete all the messages in the channel that the up arrow was detected, starting from the message that was reacted to and up in the conversation history. Any messages after the message with the reaction will be left.

**However**, if you want to delete a stack-trace but not the ones above it, you need to first react to the top-most message to delete with the `:arrow_down:` emoji before using the `:arrow_up:`

![the down arrow reaction](https://raw.githubusercontent.com/CSSS/wall_e/master/.documentation_pictures/working_on_bot/down_arrow.png)

## Config Variables

Like any respectable code-base, WALL_E has a need for config variables that dictate anything from the names of the channels to use for certain purposes to the database connection.

You can see the list of config variables that WALL_E pulls in the [local.ini](https://github.com/CSSS/wall_e/blob/56be95e4bc0d31549d0b8619c9f678a6862e7f3f/wall_e/utilities/config/local.ini)

the WALL_e code-base configuration variable setup is configured to use the following concepts:

 1. [INI file](https://en.wikipedia.org/wiki/INI_file)
 1. [Environment variable](https://en.wikipedia.org/wiki/Environment_variable)
    1. [.env file](https://medium.com/@michaeldipasquale313/using-env-files-what-they-are-and-when-to-use-them-4f4812c5732f)
 1. [configparser](https://docs.python.org/3/library/configparser.html)

### What is `WallEConfig`?

the [class](https://github.com/CSSS/wall_e/blob/3fefbff2db5301cf1a95a946543aae6a610b800c/wall_e/utilities/config/config.py) that handles the setup and initialization of the configuration variables that WALL_E needs.

### Where/how is `WallEConfig` used?

The first piece of logic that uses the `WallEConfig` logic is actually the script that [sets up the Django connection](https://github.com/CSSS/wall_e/blob/42f5332444785fe5c95acea006d7b3208cabe1e5/wall_e/django_settings.py#L6). It needs the environment variable to get the necessary credentials for setting up a connection to the database.

Right after the Django connection is established, then WALL_e [itself](https://github.com/CSSS/wall_e/blob/42f5332444785fe5c95acea006d7b3208cabe1e5/wall_e/utilities/global_vars.py#L14) uses the `WallEConfig` logic. That `wall_e_config` is used in multiple files and classes as it's the entry-point to getting the value of a config variables from inside the code.

### How does `WallEConfig` set the variables?

There is some complexity here that I will attempt to break down.

The first thing that `WallEConfig` does is to read in the specified [ini](https://github.com/CSSS/wall_e/blob/3fefbff2db5301cf1a95a946543aae6a610b800c/wall_e/utilities/config/config.py#L15-L22) file that it will use to create the general structure of the config object `self.config`.

Then it will [iterate](https://github.com/CSSS/wall_e/blob/3fefbff2db5301cf1a95a946543aae6a610b800c/wall_e/utilities/config/config.py#L24-L28) through each `key`/`value` in `self.config`.

If any of the values it read from the `.ini` have a corresponding environment entry, the `.ini` value will be replaced with the environment entry.

#### How the environment variable get set?
As you may notice, [local.ini](https://github.com/CSSS/wall_e/blob/56be95e4bc0d31549d0b8619c9f678a6862e7f3f/wall_e/utilities/config/local.ini) contains no actual values.

This is because I wanted the `.local.ini` to be a representative only of the possible variables that WALL_E will read. Not an indicator of the values themselves. This was done for a two-fold reason:

 1. I found myself often changing the values of certain variables that WALL_E would need to read via configuration and given that `local.ini` is a file in the repo, I didn't like have to constantly mess with git as I changed the values
 1. I wanted to give fellow developers the freedom to set the variables to whatever they wanted and not have to be defaulted to the values I prefer.

As such, how the values are read is:
 1. an `.env` file is created by the [.run_walle.py](https://github.com/CSSS/wall_e/blob/f16e8c0993fc5620dd863a2acc39ec7f9f6c9c2e/.run_walle.py#L427-L445) at the [following location](https://github.com/CSSS/wall_e/blob/f16e8c0993fc5620dd863a2acc39ec7f9f6c9c2e/.run_walle.py#L11) with the necessary variables
 1. Then when running WALL_E in PyCharm, I have setup my Run Configuration to set the environment variables using that file.![pulling env variables from Run Configurations](https://raw.githubusercontent.com/CSSS/wall_e/master/.documentation_pictures/working_on_bot/specify_env_in_pycharm.png)

## Helper Commands/Classes

### How/Why Embed Creation is Standardized
As you can see [here](https://discord.com/developers/docs/resources/message#embed-object-embed-limits), the embed objects on discord have limits to how many characters each field can take. As well as the number of fields that an embed can contain.

Having people make their own embeds in the code and send it obviously can be done, but given that embeds are commonly created with dynamic strings where the content is determined at run-time, there is not often a guarantee that the limitations won't be exceeded. And if limitations are exceeded, what happens is the bot does not respond to the command and instead throws out a stack trace error and the user will most likely not know what happened as it's not intuitive for most of the CSSS Discord Guild users to know to check the logs if the bot acts weird.

So the best way to handle this kind of situation imo was to setup a centralized helper method for creating embeds that will check each given input to make sure it fits within the limits set by discord, and if not, instead of a completed embed being returned, `False` is returned and the it's on the developer of the particular logic being implemented to decide what to do if what they are using to create an embed exceeds the limits.

As you can see here:
https://github.com/CSSS/wall_e/blob/125a6aea87fed3afccaabda1b910a94ff279a3db/wall_e/extensions/reminders.py#L151-L174


### Pagination

A very basic functionality of the bot is just the ability to paginate. the way that navigation works is that the bot adds certain reactions to an embed message in order to provide navigation, specifically, the forward [⏩], backward [⏪] or done [✅] emoji. Then when someone clicks on one of the emojis, there is a loop running that will detect that reaction and change the page variables [`prev_page` and `current_page` ] accordingly: https://github.com/CSSS/wall_e/blob/125a6aea87fed3afccaabda1b910a94ff279a3db/wall_e/utilities/paginate.py#L100-L141

We used to use a pagination helper function that did just pagination of a text message and nothing special, the [`paginate`](https://github.com/CSSS/wall_e/blob/125a6aea87fed3afccaabda1b910a94ff279a3db/wall_e/utilities/paginate.py#L148) function. However that was last used back when the `role` and `Role` commands used it [they now use the embed paginator too]. Now the pagination function use exclusively is the [`paginate_embed`](https://github.com/CSSS/wall_e/blob/125a6aea87fed3afccaabda1b910a94ff279a3db/wall_e/utilities/paginate.py#L12) function which is capable of paginating through embed messages as the name suggests.


### Custom Send Function

Given that the bot sometimes sends message that can be long in length and therefore will hit the limitation of <2000 characters, there was a need for a function that can take in the desired attributes of a message [`content`, `tts`, `embed`, `file`, etc] and be capable of automatically breaking down the `contents` into multiple messages that are each 2000 characters in length at max.

This was particularly useful for the `.exc` command that admins can run, as `ls -l` can have a very big output.

### Why a custom bot class is implemented

As you may have noticed if you have looked online for examples of discord bots and also when trying to troubleshoot an issue, that the most common way to initialize a `bot` object is by doing 
```python
bot = commands.Bot(command_prefix='.', intents=intents, help_command=EmbedHelpCommand())
```

but we have a custom python class called [`WalleBot`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/utilities/wall_e_bot.py#L32) that we initialize instead with
```python
bot = WalleBot()
```
[`global_vars.py`](https://github.com/CSSS/wall_e/blob/master/wall_e/utilities/global_vars.py#L42)

First things first, what is going on with `WalleBot` it's relationship with `commands.Bot` is something called inheritance, [this video](https://www.youtube.com/watch?v=RSl87lqOXDE) is a good introduction to that concept [feel free to look for more videos if you need help understanding]

So, why I implemented a custom bot subclass? the bot class itself is the basic essentials that a discord bot needs to be able to initialize and connect to the discord API.

**However**, our bot has several things it needs on top of that, from a custom initialization code [for setting the `BotChannelManager` to the `command_prefix` to the `help_command`] to updating the `run` command so that the custom `log_handler` is automatically specified, to all the custom listeners that are added in the `setup_hook`.

Basically, there are several custom configurations that the CSSS Discord Guild Bot need to function correctly and therefore making it appropriate to create a custom bot to setup those custom initializations while setting up the general connection to discord's API.

To see a more clear representation of the benefits of the custom class, take a look at the `setup` function in each of the [`extensions`](https://github.com/CSSS/wall_e/tree/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions) folders. As you may notice, each cog is available only on the CSSS discord guild [and not as a global command] despite the fact that when doing `bot.add_cog`, we are not specifying any discord guild and that usually leads to the commands being global commands.

This is because in [`wall_e_bot.py`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/utilities/wall_e_bot.py#L95-L105), we are overriding the `Bot.add_cog` method to ensure that the guild  object is specified before calling the `Bot.add_cog` method that is being overridden [aka the superclass]. This way we are ensuring that regardless of whether or not the developer of an extension remembered to include the `guild` in the call to `add_cog`, that parameter will still be used in the call to `Bot.add_cog`.

This centralization of code logic is a benefit of the custom `WalleBot` class.


## Commands
### [Administration Commands](https://github.com/CSSS/wall_e/wiki/Administration-Commands)
#### Features
##### Command Statistics
allows the `Bot_manager` to be able to create a graph that can help illustrate certain details about the usage of the commands.
  * Collecting stats: the [`save_command_stat`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/administration.py#L54-L64) is called by [`save_command_stats`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/administration.py#L42-L51) [when it's a text command] or [`on_app_command_completion`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/administration.py#L29-L39) [when it's a slash command] in order to save an entry to `CommandStat` with the details needed to visualize the data.
  * Generate graphs: [`this code`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/administration.py#L406-L534) is responsible for reading the results from the database and using `matplotlib.pyplot` and `numpy` to generate the graph that is saved as an image and then send to discord via an attachment to a message.
##### Dev Tools for Local Guild
  * Deleting Log Channels: implemented with [`delete_log_channels`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/administration.py#L146-L169). it's an easy way to delete all the log channels that the bot created so it can run once your dev work is over to clean up your guild.
  * Purge Messages in Channel: implemented with [`purge_messages`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/administration.py#L171-L218). An easy way to delete the last X messages from a channel if you want to delete messages you used to test the bot in a local guild.
##### Extension/Cog Loading
* `load`/`unload`/`reload` commands: not used much due to our C.I. where we re-deploy wall_e every time a change has been made. Nevertheless, we have [`load`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/administration.py#L220-L246), [`unload`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/administration.py#L248-L270), [`reload`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/administration.py#L272-L298) commands that allow us to as the name suggest, `load`, `unload`, and `reload` a cog/extension. To note however, that if you load or reload a cog **after** the bot has already started and  connected to the discord gateway, any commands that listen for the `on_ready` signal to setup stuff like channels needed for a certain cog will not run cause `on_ready` is a signal received by the bot only on **initial bot connection** and not **cog loading**.
  * How the loaded extensions are retrieved from the autocomplete functions and provided to the `load`/`unload`/`reload` functions: [`wall_e/utilities/autocomplete/extensions_load_choices.py`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/utilities/autocomplete/extensions_load_choices.py)

#### Other Commands
##### announce
[a command](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/administration.py#L343-L367) that allows the `Bot_manager` to announce a new feature on the announcement channel via the bot.
##### sync
[a sync command](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/administration.py#L320-L341) that allows the re-syncing of the [bot tree](https://github.com/CSSS/wall_e/wiki/Discord.py-Features-and-Functionalities#slash-commands)

### [Ban Features and Commands](https://github.com/CSSS/wall_e/wiki/Ban-Features-and-Commands)

#### Why is there a WALL_E ban system?
Because discord, in their infinite wisedom [🙄] decided that a discord ban **has** to also ban the I.P associated with the user being banned. This does not work for us because the students on rez all share the same public IP cause that's how [NAT](https://en.wikipedia.org/wiki/Network_address_translation) works so we had to implement a custom ban so that we have a way to ban just that user and not take any action against their I.P.

#### How bans are recorded
bans are recorded in 2 ways:
1. all bans are saved in the database for ensuring persistence via the long-term storage even after WALL_e is restarted.
1. `ban_list` is a dictionary that provides a faster way to access the list. It's basically the cache of the list of banned users in the database.


`ban_list` is used:
 1. to check if a user is banned in places like when someone attempts to join the guild or if a Moderator accidentally does a discord ban or when a user is being banned or unbanned to ensure a valid user is specified.
 1. Also used when getting the list of banned users for the [auto-complete menu](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/utilities/autocomplete/banned_users_choices.py#L23)
 1. It's finally also used to not start assigning the XP roles to a user [when they join](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/leveling.py#L419-L421) if they are about to be kicked out anyways

#### Loading the ban list
the ban list is loaded in the `on_ready` function `load` at the [last line](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/ban.py#L90C40-L90C67) as a dictionary where the [`get_all_active_ban_user_ids`](https://github.com/CSSS/wall_e_models/blob/3e9cbbe507299bd06dae1356111350b6d52487bd/wall_e_models/models.py#L61-L68) function uses the `user_id` as the key and the value is the `username`.

The value is only needed for the [auto-complete menu used by the `bans` command](#how-auto-complete-shows-the-banned-users).

#### Prevent returning banned members from joining
there is a [`watchdog`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/ban.py#L94-L127) function that is called whenever the bot detects a signal that is sent when a member joins the guild that makes sure that if the "new" member is just a banned member, then they are kicked.

#### Converting discord ban to WALL_E ban
When the WALL_e ban mechanism was created, there was **a lot** of discord bans so there was a need to automate the migration. hence the [`convertbans`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/ban.py#L562-L646) command was born. And it's also a command that is not really useful after the initial transfer is complete but no reason to delete it 🤷🏿‍♀️ 

After the `convertbans` is run, the discord ban still exists.  
Which is why, if you want to wipe the discord ban completely, you need to also run [`purgebans`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/ban.py#L648-L680) to complete the migration.

#### Deleting the messages from a banned user
If a user that is banned was being particularly inflammatory, there might be a need to ~censor~ their words to hide what happened.

In addition, depending on how long they were being inflammatory before a Moderator stepped in, there might be quite alot of message to delete.

Which means there were 2 ways to go about that:
1. have all the messages be deleted as part of the `ban` command which means the `ban` command might take a while to complete
2. have the `ban` command mark the user as being banned and store the necessary details to purge their messages at a later time

I went the second route just cause there have been times when the bot might take a few more seconds than usual to respond to a ban message, causing an impatient Moderator to call the `ban` command more than once on the same user which can cause issues with the banning system.

[This piece of logic](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/ban.py#L424-L428) records the fact the the user is banned and records how many of the messages to delete  
[This piece of logic](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/ban.py#L683-L748), every 20 seconds, gets a list of all banned users whose messages have not yet been purged and goes through all their messages and removes any and all that were sent in any channel over the given window of `purge_window_days` 

#### How auto-complete shows the banned users
[the auto-complete menu](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/ban.py#L507C45-L507C61) calls the [`get_banned_users`](https://github.com/CSSS/wall_e/blob/master/wall_e/utilities/autocomplete/banned_users_choices.py) command which [creates the `banned_users` list using the `ban_list`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/utilities/autocomplete/banned_users_choices.py#L21-L25)

#### How a user is unbanned
What differentiates a banned from an unbanned user is that an banned user [has `None` for the `unban_date`](https://github.com/CSSS/wall_e_models/blob/3e9cbbe507299bd06dae1356111350b6d52487bd/wall_e_models/models.py#L99). So once a user is unbanned, their ban is removed by setting the `unban_date` rather then removing all record of their ban.


### Health Check Commands
It's common for any system to have ways to verify it's online status, just as a way to interact with a system and see if it can respond to simple user interactions in the event that other commands are being problematic and a person can see if the entire system is having issues or just those particular bits of code.

The two health checks we implemented is [`/ping`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/health_checks.py#L55-L66) and [`/echo`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/health_checks.py#L68-L79)

You can play around with them to see how they work, very simple.

### Help Command
We used to have a help command that @modernNeo had personally [badly] implemented before that was scrapped and I updated the code to just utilize the default built-in [HelpCommand](https://discordpy.readthedocs.io/en/stable/ext/commands/api.html?highlight=defaulthelpcommand#help-commands) and build on top of it.

The functionality I built on top of it is:
 1. [Overall Help Command](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/help_commands.py#L14-L56): `.help`
 1. [when the help command is called on specific Cog](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/help_commands.py#L58-L71): `.help Leveling`
 1. [when the help command is called for a specific command](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/help_commands.py#L73-L86): `.help show_xp`
 1. [and the function that is called and sent off when an error is encountered with the help command](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/help_commands.py#L88-L100)

#### Why are the help command embed messages being saved to the DB?
As you can see in the last line of every command I reference above, I am saving information about the embed message that is sent [to the database](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/help_commands.py#L51-L56). You can find out why [here](#how-help-messages-are-deleted).


### Here Command
Explanation for why this command exists [here](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/here.py#L1-L3)


### Leveling

the CSSS Discord Guild used to have the MEE6 bot and was very much into its [Leaderboard component](https://wiki.mee6.xyz/en/features/leaderboard).

However, there was a common desire to get rid of MEE6 and bring that functionality to WALL_E.

This required the following logic:

#### Data Management
there are 2 different kinds of data that WALL_E keeps track of for the Leveling Cog.
##### Level
* [the level number](https://github.com/CSSS/wall_e_models/blob/3e9cbbe507299bd06dae1356111350b6d52487bd/wall_e_models/models.py#L569-L571)
* [total number of points required to reach the level](https://github.com/CSSS/wall_e_models/blob/3e9cbbe507299bd06dae1356111350b6d52487bd/wall_e_models/models.py#L572-L574)
* [the number of points needed to progress from the current level to the next level](https://github.com/CSSS/wall_e_models/blob/3e9cbbe507299bd06dae1356111350b6d52487bd/wall_e_models/models.py#L576C5-L578)
* [the ID and name of the discord role associated with the XP level to assign to users at that XP level](https://github.com/CSSS/wall_e_models/blob/3e9cbbe507299bd06dae1356111350b6d52487bd/wall_e_models/models.py#L580-L588)
##### UserPoint
the details for each user and how many points they have
* [attributes containing user information](https://github.com/CSSS/wall_e_models/blob/3e9cbbe507299bd06dae1356111350b6d52487bd/wall_e_models/models.py#L227-L244)
* [the number of overall points and level specific points](https://github.com/CSSS/wall_e_models/blob/3e9cbbe507299bd06dae1356111350b6d52487bd/wall_e_models/models.py#L254-L259)
* [the number of messages the user has sent that have counted towards their points](https://github.com/CSSS/wall_e_models/blob/3e9cbbe507299bd06dae1356111350b6d52487bd/wall_e_models/models.py#L260-L262)
* [the last time a message from the user gained a point](https://github.com/CSSS/wall_e_models/blob/3e9cbbe507299bd06dae1356111350b6d52487bd/wall_e_models/models.py#L263-L265)
* [the user's current level](https://github.com/CSSS/wall_e_models/blob/3e9cbbe507299bd06dae1356111350b6d52487bd/wall_e_models/models.py#L266-L268)
* [whether or not to show the user's points publicly](https://github.com/CSSS/wall_e_models/blob/3e9cbbe507299bd06dae1356111350b6d52487bd/wall_e_models/models.py#L269-L271)
* [the number of times an attempt has been made to update a user's details](https://github.com/CSSS/wall_e_models/blob/3e9cbbe507299bd06dae1356111350b6d52487bd/wall_e_models/models.py#L272-L275)

###### User Image
When designing the XP leveling system, there was a need for a place to store the user avatar image. This is because I wanted to allow for the website to always have an avatar image, even for a user that has deleted their account.
I decided that the best place to store the images that makes the most sense is right on discord itself. This is the reason for the function [`get_leveling_avatar_channel`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/leveling.py#L146-L168).

So once the user's avatar image get upload to that channel, I store 2 details about the message
1. [the URL for the image attached to the message](https://github.com/CSSS/wall_e_models/blob/3e9cbbe507299bd06dae1356111350b6d52487bd/wall_e_models/models.py#L245-L249)
2. [the ID for the message that contains the message](https://github.com/CSSS/wall_e_models/blob/3e9cbbe507299bd06dae1356111350b6d52487bd/wall_e_models/models.py#L250-L253): this is recorded so that if a user updates their avatar image, the current message can be deleted and be replaced by the new message with the new image.

Given all that, the data that is needed is stored in 2 places: the database and the cache

#### Data Initialization
##### Level Data
###### Fresh DB
When someone is spinning up WALL_E on their own discord guild, the system needs to be able to import the level data into both the cache and database [assuming it's a fresh DB], which is the purpose of [this conditional](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/leveling.py#L108-L119).

Although if you setup your WALL_E instance using the [run_walle.sh](https://github.com/CSSS/wall_e/blob/master/run_walle.sh), then that script [automatically loads the Levels into the database](https://github.com/CSSS/wall_e/blob/master/run_walle.sh#L78) so most times, the [existing DB](#an-existing-db) section is what will be executed.

###### An Existing DB
if the DB is already up and has the necessary XP levels, then the code has to load the levels into the cache, which is the purpose of [this conditional](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/leveling.py#L104-L106)

##### User Data
###### Fresh DB
when spinning up WALL_E, the [run_walle.sh](https://github.com/CSSS/wall_e/blob/master/run_walle.sh) script also [loads the user points](https://github.com/CSSS/wall_e/blob/master/run_walle.sh#L81) into the database.
And the cache is populated [here](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/leveling.py#L121)

###### An Existing DB
Again, the cache is populated [here](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/leveling.py#L121)


#### Listeners
##### When message is sent on the guild
[on_message](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/leveling.py#L170-L221) listens for each message that is sent on the guild and does the necessary logic for bumping a user's info/points if necessary.

##### When user re-joins the guild
Since a user discord roles get reset when they leave and then join the guild again, the function [`assign_roles_and_member_join`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/leveling.py#L408-L470) ensures that [if it is a valid user], it gives them the discord roles that map to their XP levels again

##### Verification of Discord XP Level Roles
everyday at around 5 am, there is a recurring task that ensures each level with a name exists and is updated with a new name [if need be] and has the right users has the right users: https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/leveling.py#L223-L275

##### Data Refreshers
Any discord guild has 2 kinds of users: lurkers and actives.

###### Actives
I wanted to be able to never miss any recent updates for a user [name, nickname, avatar image, etc]. Even if I make a push to WALL_E and therefore the bot goes down for about 3-4 minutes. Hence [`wall_e_member_update_listener`](https://github.com/CSSS/wall_e_member_update_listener) was born which is always connected and records each user that has updated their info as needing to have their info in the database updated.

Once `wall_e_member_update_listener` marks a user as needing an update, [`process_leveling_profile_data_for_active_users`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/leveling.py#L571-L597), will get the list of users that need to be update and updates them.

###### Lurkers

On the rare off-chance that either the update for an active was missed *or* a lurker had their info updated, I also implement a function that runs in the background [[`process_leveling_profile_data_for_lurkers`]](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/leveling.py#L472-L514). Since it had to make sure all users get their profile checked on a consistent basis outside of the active schedule, I decided that I would need to determine how many users to update in an hour since it'd be a terrible idea to update all 7000+ users in one go.

###### Bucket Numbers

So instead of updating all 7000+ users in one go, I had to find a way to divide them into smaller update groups. and since the CDN links [the link to the user avatar images that are stored on discord] expire every 2 weeks, I had to make sure that all users have their avatar image link updated every-time the current CDN link expires. and since I wanted to do the update once an hour, that means doing an update once every 14 * 24 == 336  hours. which means 336 buckets.

So if a new user appear in the DB without a bucket_number, [this function](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/leveling.py#L516-L569) determine which bucket number currently has the lowest number of users and assigns that bucket number to the user.

With that bucket_number set, [`process_leveling_profile_data_for_lurkers`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/leveling.py#L472-L514) get the latest bucket_number via [`ProfileBucketInProgress`](https://github.com/CSSS/wall_e_models/blob/3e9cbbe507299bd06dae1356111350b6d52487bd/wall_e_models/models.py#L202-L223), uses that to get the next batch of users to update and iterate through them to see if any of them need an update.

#### Commands
##### set_level_name
set the name for the role associated with the specified XP level or create a role with the specified name for the specified XP level
##### remove_level_name
Removes the role associated with the specified XP level
##### rank
Get the calling user's rank or another user's rank, if that user has not hidden their rank.
##### levels
Lists the XP levels and their associated discord role [if any] for the `Moderators` and `Minions` of the guild
##### ranks
Show the leaderboard via a paginated embed message

##### hide_xp
Allows a user to hide their level from both the `.ranks` as well as when `.rank` is called on them by another user

##### show_xp
Allows a user to make their level publicly available for both the `.ranks` as well as when `.rank` is called called on them by another user.


### Misc Commands
Nothing particularly special about this cog. Just a smattering of miscellaneous commands that the CSSS Discord Guild happens to find useful.

If you want to know what commands it has, I suggest just doing `.help Misc` on discord to be honest.

### Moderation Commands
Despite it's name of "moderation" command, this cog is only *some* of the commands that moderators have at their disposal, in addition to the above details [ban](#ban-features-and-commands) commands. And unlike the ban cog which takes decisive action against users, all this cog does is effectively just make it easy to post RED-colored embed messages to get the attention of edgey/disruptive users and let them know they are about to be censored.

### Reminder Commands
as the name suggests, this command allows users to store reminders for themselves in the WALL_e database.
To do this it has 4 parts:
* [`remindmein`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/reminders.py#L112-L209): the command that parses a reminder prompt and attempts to save it in the database.
* [`showreminders`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/reminders.py#L211-L263): the command that allows users to see all their current reminders [aka reminders whose deadline has not come yet]
* [`deletereminder`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/reminders.py#L265-L322): command that users can use to delete a reminder they have set.
* [`get_reminders_channel`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/reminders.py#L61-L79): a function that is run when the bot connect to the discord gateway that takes care of getting the channel where all reminders will be sent on.
* [`get_messages`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/reminders.py#L81-L110): the background task that runs every 2 seconds to see if there are any reminders whose time has come to be sent to the reminder channel and be subsequently deleted from the database.'

### Role Commands
As you may have noticed, discord roles are used extensively by the CSSS discord guild, both to get access to things [via roles that begin with a Capital letter] as well as roles that users can assign to themselves [that begin with a lowercase letter] for a variety of reason.

As such, her are the following commands that users can use to interact with the lower-case roles:
* [`newrole`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L192-L234): to create a new lower-case role
* [`deleterole`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L236-L291): to delete an empty role
* [`iam`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L293-L359): to assign oneself to a lower-case role
* [`iamn`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L361-L424): to remove oneself from a lower-case role
* [`whois`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L426-L513): to get a list of folks in a role
* [`roles`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L515-L563): to get a list of assignable [lower-case] roles
* [`Roles`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L565-L610): to get a list of non-self assignable [upper-case] roles
* [`purgeroles`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L612-L699): command executed by users with certain privileges that can delete all empty lower-case roles

#### Why do functions like `send_message_to_user_or_bot_channel` exist?

To provide some context, the rule for the role-related commands has always been to use them only in the channel `bot-commands-and-misc` channel to cut down on the amount of spam-like messages that can pollute the other channels [someone removing 4 roles from themselves is a lot of back and forth and can pollute a channel and is not really relevant to anyone else].

So, one of the biggest complaints in the CSSS discord guild around role management was that at the start of every semester, there would be a big increase in the number of people not following that rule and the moderators had gotten tired of continuously reminding folks about it, essentially putting the guild in a place where the rules are technically not enforced.

As such, I created a PR in [2020](https://github.com/CSSS/wall_e/pull/316) that provided logic that has grown to become the following as of writing this:

When a command wants to reply to a user, the command will almost never directly respond, but will instead use `send_message_to_user_or_bot_channel`

What that function does it to look at the context of the response and determine if the user invoked the command from the `bot-commands-and-misc` channel [in which case, the original message can simply be responded to], or if it came from another channel and the response is marked by the code as needing to be deleted, then the original message is deleted after the user receives a response via the original channel. 

Or if the response is not marked for deletion then the bot will first try to DM the user the response after deleting the invoking message and if that doesn't work [for reasons like maybe the user has disabled DMs] then the message will have the user tag and is sent on `bot-commands-and-misc` channel.

#### Auto-complete menu creation
As you may notice, quite a number of the slash commands for the role cog have an auto-complete menu. That was done to attempt to make it less of a occurrence for users to enter the wrong input into the commands.

However, that also had a certain limitation. The main one being that the function called by the auto-complete mechanism [can take only 3 seconds before a time-out essentially occurs](https://github.com/Rapptz/discord.py/issues/9620)

Which caused competing interests. when someone is calling `/iam`, the preference is for the [auto-complete function](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/utilities/autocomplete/role_commands_choices.py#L21) to interact directly with the `interaction` parameter to be sure that the roles that are being used to populate the menu are the latest.

But if we have *a lot* of roles, that can result in the function taking more then 3 seconds as it has to iterate through all the roles [and the API calls necessary to get them] and convert them to [a list of string](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/utilities/autocomplete/role_commands_choices.py#L17).

So, the object was
1. make sure to be working with the latest list of roles
2. complete the logic in <= 3 seconds.

So to satisfy the second restriction, there is no choice but to loosen the first requirements.

Which is what lead to the creation of the these 2 class variables: [`lowercase_roles` and `roles_with_members`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L25-L26)

And the creation for those variable also lead to the need for a way to regularly update them:

##### Listeners
###### Listen for change to role memberships
 * [`on_raw_member_remove`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L87-L91)
 * [`on_member_update`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L93-L97):
 * [`on_member_ban`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L99-L103)
###### Listen for change to roles themselves
 * [`on_guild_role_create`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L105-L109)
 * [`on_guild_role_delete`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L111-L115)
 * [`on_guild_role_update`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L117-L121)

The above listeners all just set `role_change_detected` which is used by the [`update_roles_cache`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L123-L144) background task that is responsible for updating [`lowercase_roles` and `roles_with_members`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L25-L26)

users also have the ability to manually update the [`lowercase_roles` and `roles_with_members`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L25-L26) with [`sync_roles`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L146-L190) command in the case that there is a role that is not yet appearing in the auto-complete just cause the `update_roles_cache` function has not run yet.

### SFU Commands
Like Misc cog, nothing particularly special about this cog. Just a smattering of miscellaneous commands that the CSSS Discord Guild happens to find useful for interacting with the SFU API.

If you want to know what commands it has, I suggest just doing `.help SFU` on discord to be honest.
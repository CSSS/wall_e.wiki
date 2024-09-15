 - [Features](#features)
   - [Command Statistics](#command-statistics)
   - [Dev Tools for Local Guild](#dev-tools-for-local-guild)
   - [Extension/Cog Loading](#extensioncog-loading)
 - [Other Commands](#other-commands)
   - [announce](#announce)
   - [sync](#sync)

# Features
## Command Statistics
allows the `Bot_manager` to be able to create a graph that can help illustrate certain details about the usage of the commands.
  * Collecting stats: the [`save_command_stat`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/administration.py#L54-L64) is called by [`save_command_stats`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/administration.py#L42-L51) [when it's a text command] or [`on_app_command_completion`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/administration.py#L29-L39) [when it's a slash command] in order to save an entry to `CommandStat` with the details needed to visualize the data.
  * Generate graphs: [`this code`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/administration.py#L406-L534) is responsible for reading the results from the database and using `matplotlib.pyplot` and `numpy` to generate the graph that is saved as an image and then send to discord via an attachment to a message.
## Dev Tools for Local Guild
  * Deleting Log Channels: implemented with [`delete_log_channels`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/administration.py#L146-L169). it's an easy way to delete all the log channels that the bot created so it can run once your dev work is over to clean up your guild.
  * Purge Messages in Channel: implemented with [`purge_messages`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/administration.py#L171-L218). An easy way to delete the last X messages from a channel if you want to delete messages you used to test the bot in a local guild.
## Extension/Cog Loading
* `load`/`unload`/`reload` commands: not used much due to our C.I. where we re-deploy wall_e every time a change has been made. Nevertheless, we have [`load`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/administration.py#L220-L246), [`unload`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/administration.py#L248-L270), [`reload`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/administration.py#L272-L298) commands that allow us to as the name suggest, `load`, `unload`, and `reload` a cog/extension. To note however, that if you load or reload a cog **after** the bot has already started and  connected to the discord gateway, any commands that listen for the `on_ready` signal to setup stuff like channels needed for a certain cog will not run cause `on_ready` is a signal received by the bot only on **initial bot connection** and not **cog loading**.
  * How the loaded extensions are retrieved from the autocomplete functions and provided to the `load`/`unload`/`reload` functions: [`wall_e/utilities/autocomplete/extensions_load_choices.py`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/utilities/autocomplete/extensions_load_choices.py)

# Other Commands
## announce
[a command](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/administration.py#L343-L367) that allows the `Bot_manager` to announce a new feature on the announcement channel via the bot.
## sync
[a sync command](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/administration.py#L320-L341) that allows the re-syncing of the [bot tree](https://github.com/CSSS/wall_e/wiki/Discord.py-Features-and-Functionalities#slash-commands)

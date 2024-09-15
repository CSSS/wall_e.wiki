 - [Why are the help command embed messages being saved to the DB?](#why-are-the-help-command-embed-messages-being-saved-to-the-db)

We used to have a help command that @modernNeo had personally [badly] implemented before that was scrapped and I updated the code to just utilize the default built-in [HelpCommand](https://discordpy.readthedocs.io/en/stable/ext/commands/api.html?highlight=defaulthelpcommand#help-commands) and build on top of it.

The functionality I built on top of it is:
 1. [Overall Help Command](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/help_commands.py#L14-L56): `.help`
 1. [when the help command is called on specific Cog](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/help_commands.py#L58-L71): `.help Leveling`
 1. [when the help command is called for a specific command](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/help_commands.py#L73-L86): `.help show_xp`
 1. [and the function that is called and sent off when an error is encountered with the help command](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/help_commands.py#L88-L100)

# Why are the help command embed messages being saved to the DB?
As you can see in the last line of every command I reference above, I am saving information about the embed message that is sent [to the database](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/help_commands.py#L51-L56). You can find out why [here](#how-help-messages-are-deleted).
Misc Functionalities
* synchronizing to discord bot slash command tree
* How Help Messages are deleted
* Clearing the `_warn` and `_error` channels
* How the error handler works
* How autocomplete functions work
* config/environment variables
* Bot Channel Manager
* How github issues are created when errors are encountered
* How/why embed creation is standardized
* How log files contents are uploaded to the discord log channels
* Pagination
* Send helper function that can be used to send messages that contain contents too big for 1 message
* How logging is setup
* How/why there is a custom Bot class implemented

[Administration Commands](https://github.com/CSSS/wall_e/wiki/Administration-Commands)
* Command Stats
  * Collecting stats
  * Generate graphs
* Dev Tools for Local Guild
  * Deleting Log Channels
  * Purge Messages in Channel
* How the loaded extensions are retrieved from the autocomplete function
* load/unload/reload messages
* announce command

[Ban Features and Commands](https://github.com/CSSS/wall_e/wiki/Ban-Features-and-Commands)
* Loading the ban list
* Ensuring returning banned members are kicked
* Converting a discord ban to wall_e ban
* Clearing messages from banned user
* How the banned users are loaded from the autocomplete function
* commmands: ban, unban, bans, convertban, purgebans

[Health Check Commands](https://github.com/CSSS/wall_e/wiki/Health-Check-Commands)

[Help Command](https://github.com/CSSS/wall_e/wiki/Help-Command)

[Here Command](https://github.com/CSSS/wall_e/wiki/Here-Command)

[Leveling Commands and Features](https://github.com/CSSS/wall_e/wiki/Leveling-Commands-and-Features)
* Inserting PROD levels and user points to database and cache
* Listener to every message to increase user points
* Listener to re-assign Leveling roles to users who re-join
* Recurring Tasks
  * Ensure each level with a name has the right users
  * Check to see if the saved user name, nickname and avatar need to be updated for the leader-board website
  * Check to see if https://github.com/CSSS/wall_e_member_update_listener has marked any users as needing an update


[Misc Commands](https://github.com/CSSS/wall_e/wiki/Misc-Commands)

[Moderation Commands](https://github.com/CSSS/wall_e/wiki/Moderation-Commands)

[Reminder Commands](https://github.com/CSSS/wall_e/wiki/Reminder-Commands)
* Regular polling to see if time has come to surface a reminder

[Role Commands](https://github.com/CSSS/wall_e/wiki/Role-Commands)
* Regular polling to update role cache if change detected to roles
* How assignable roles are loaded for the auto-complete function
* How assigned roles are loaded for the auto-complete function
* How empty roles are loaded for the auto-complete function
* How non-empty roles are loaded for the auto-complete function
* How the commands are limited to just the #bot-commands-and-misc

[SFU Commands](https://github.com/CSSS/wall_e/wiki/SFU-Commands)
Just a note, the documentation on this wiki is not necessarily exhaustive as that would lead to a duplication of documentation as there is plenty of documentation in the code itself. However, the documentation in the code is written for the target user of someone with some familiarity with discord.py and wall_e. This documentation exists to allow someone with little to no experience coding within discord.py to be better able to under the documentation in the code. To bridge the gap between a newbie and someone with reasonable experience with discord.py and wall_e development

Table of Contents
 - [CSSS Discord Bot Accounts](https://github.com/CSSS/wall_e/wiki/CSSS-Discord-Bot-Accounts) [FINISHED]
 - [Setting up to do Discord Bot Development](https://github.com/CSSS/discord-bot-development) [FINISHED]
 - [Setting up local environment for repo](https://github.com/CSSS/wall_e/wiki/Setting-up-local-environment-for-repo) [FINISHED]
 - [Wall_e Discord.py Coding Tips](https://github.com/CSSS/wall_e/wiki/Wall_e-Discord.py-Coding-Tips) [FINISHED]
 - [Things to keep in mind as working on wall_e](https://github.com/CSSS/wall_e/wiki/Things-to-keep-in-mind-as-working-on-wall_e) [FINISHED]
   - [PR Checklist](https://github.com/CSSS/wall_e/wiki/PR-Checklist)
 - [Getting setup to do wall_e development](https://github.com/CSSS/wall_e/wiki/Getting-setup-to-do-wall_e-development)
 - [Becoming a Bot_manager/Bot_dev](https://github.com/CSSS/wall_e/wiki/7.-Becoming-a-Bot_manager-Bot_dev)
 - [Discord.py Features and Functionalities]()
 - [wall_e PROD infrastructure]()
 - [wall_e Features and Functionalities]()
   - [Misc Functionalities]()
     - [Logging and Error Handling]()
     - [discord.py helper commands/classes]()
   - [Commands]()
     - [Administration Commands]()
     - [Ban Features and Commands](#ban-features-and-commands)
     - [Health Check Commands]()
     - [Help Command]()
     - [Here Command]()
     - [Leveling Features and Commands](#leveling-commands-and-features)
     - [Misc Commands]()
     - [Moderation Commands]()
     - [Reminder Commands](#reminder-commands)
     - [Role Commands](#role-commands)
     - [SFU Commands]()
 - [Reporting Issues in wall_e](https://github.com/CSSS/wall_e/wiki/5.-Reporting-Issues)

# Discord.py Features and Functionalities
* synchronizing to discord bot slash command tree
* How Help Messages are deleted
* How autocomplete functions work
* Slash Commands vs Text Commands
* Why no testing guild?

# wall_e Features and Functionalities

## Misc Functionalities
* Bot Channel Manager
### Logging and Error Handling
* How logging is setup
* How log files contents are uploaded to the discord log channels
* Clearing the `_warn` and `_error` channels
* How the error handler works
  * How github issues are created when errors are encountered
* config/environment variables

### discord.py helper commands/classes
* How/why embed creation is standardized
* Pagination
* Send helper function that can be used to send messages that contain contents too big for 1 message
* How/why there is a custom Bot class implemented

## Commands
### [Administration Commands](https://github.com/CSSS/wall_e/wiki/Administration-Commands)
* Command Stats
  * Collecting stats
  * Generate graphs
* Dev Tools for Local Guild
  * Deleting Log Channels
  * Purge Messages in Channel
* How the loaded extensions are retrieved from the autocomplete function
* load/unload/reload messages
* announce command

### [Ban Features and Commands](https://github.com/CSSS/wall_e/wiki/Ban-Features-and-Commands)
* Loading the ban list
* Ensuring returning banned members are kicked
* Converting a discord ban to wall_e ban
* Clearing messages from banned user
* How the banned users are loaded from the autocomplete function
* commmands: ban, unban, bans, convertban, purgebans

### [Health Check Commands](https://github.com/CSSS/wall_e/wiki/Health-Check-Commands)

### [Help Command](https://github.com/CSSS/wall_e/wiki/Help-Command)

### [Here Command](https://github.com/CSSS/wall_e/wiki/Here-Command)

### [Leveling Commands and Features](https://github.com/CSSS/wall_e/wiki/Leveling-Commands-and-Features)
* Inserting PROD levels and user points to database and cache
* Listener to every message to increase user points
* Listener to re-assign Leveling roles to users who re-join
* Recurring Tasks
  * Ensure each level with a name has the right users
  * Check to see if the saved user name, nickname and avatar need to be updated for the leader-board website
  * Check to see if https://github.com/CSSS/wall_e_member_update_listener has marked any users as needing an update

### [Misc Commands](https://github.com/CSSS/wall_e/wiki/Misc-Commands)

### [Moderation Commands](https://github.com/CSSS/wall_e/wiki/Moderation-Commands)

### [Reminder Commands](https://github.com/CSSS/wall_e/wiki/Reminder-Commands)
* Regular polling to see if time has come to surface a reminder

### [Role Commands](https://github.com/CSSS/wall_e/wiki/Role-Commands)
* Regular polling to update role cache if change detected to roles
* How assignable roles are loaded for the auto-complete function
* How assigned roles are loaded for the auto-complete function
* How empty roles are loaded for the auto-complete function
* How non-empty roles are loaded for the auto-complete function
* How the commands are limited to just the #bot-commands-and-misc

### [SFU Commands](https://github.com/CSSS/wall_e/wiki/SFU-Commands)
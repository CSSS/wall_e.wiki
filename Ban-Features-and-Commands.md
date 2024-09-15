 - [Why is there a wall_e ban system?](#why-is-there-a-wall_e-ban-system)
 - [How bans are recorded](#how-bans-are-recorded)
 - [Loading the ban list](#loading-the-ban-list)
 - [Prevent returning banned members from joining](#prevent-returning-banned-members-from-joining)
 - [Converting discord ban to wall_e ban](#converting-discord-ban-to-wall_e-ban)
 - [Deleting the messages from a banned user](#deleting-the-messages-from-a-banned-user)
 - [How auto-complete shows the banned users](#how-auto-complete-shows-the-banned-users)
 - [How a user is unbanned](#how-a-user-is-unbanned)


# Why is there a wall_e ban system?
Because discord, in their infinite wisedom [🙄] decided that a discord ban **has** to also ban the I.P associated with the user being banned. This does not work for us because the students on rez all share the same public IP cause that's how [NAT](https://en.wikipedia.org/wiki/Network_address_translation) works so we had to implement a custom ban so that we have a way to ban just that user and not take any action against their I.P.

# How bans are recorded
bans are recorded in 2 ways:
1. all bans are saved in the database for ensuring persistence via the long-term storage even after wall_e is restarted.
1. `ban_list` is a dictionary that provides a faster way to access the list. It's basically the cache of the list of banned users in the database.


`ban_list` is used:
 1. to check if a user is banned in places like when someone attempts to join the guild or if a Moderator accidentally does a discord ban or when a user is being banned or unbanned to ensure a valid user is specified.
 1. Also used when getting the list of banned users for the [auto-complete menu](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/utilities/autocomplete/banned_users_choices.py#L23)
 1. It's finally also used to not start assigning the XP roles to a user [when they join](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/leveling.py#L419-L421) if they are about to be kicked out anyways

# Loading the ban list
the ban list is loaded in the `on_ready` function `load` at the [last line](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/ban.py#L90C40-L90C67) as a dictionary where the [`get_all_active_ban_user_ids`](https://github.com/CSSS/wall_e_models/blob/3e9cbbe507299bd06dae1356111350b6d52487bd/wall_e_models/models.py#L61-L68) function uses the `user_id` as the key and the value is the `username`.

The value is only needed for the [auto-complete menu used by the `bans` command](#how-auto-complete-shows-the-banned-users).

# Prevent returning banned members from joining
there is a [`watchdog`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/ban.py#L94-L127) function that is called whenever the bot detects a signal that is sent when a member joins the guild that makes sure that if the "new" member is just a banned member, then they are kicked.

# Converting discord ban to wall_e ban
When the wall_e ban mechanism was created, there was **a lot** of discord bans so there was a need to automate the migration. hence the [`convertbans`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/ban.py#L562-L646) command was born. And it's also a command that is not really useful after the initial transfer is complete but no reason to delete it 🤷🏿‍♀️ 

After the `convertbans` is run, the discord ban still exists.  
Which is why, if you want to wipe the discord ban completely, you need to also run [`purgebans`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/ban.py#L648-L680) to complete the migration.

# Deleting the messages from a banned user
If a user that is banned was being particularly inflammatory, there might be a need to ~censor~ their words to hide what happened.

In addition, depending on how long they were being inflammatory before a Moderator stepped in, there might be quite alot of message to delete.

Which means there were 2 ways to go about that:
1. have all the messages be deleted as part of the `ban` command which means the `ban` command might take a while to complete
2. have the `ban` command mark the user as being banned and store the necessary details to purge their messages at a later time

I went the second route just cause there have been times when the bot might take a few more seconds than usual to respond to a ban message, causing an impatient Moderator to call the `ban` command more than once on the same user which can cause issues with the banning system.

[This piece of logic](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/ban.py#L424-L428) records the fact the the user is banned and records how many of the messages to delete  
[This piece of logic](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/ban.py#L683-L748), every 20 seconds, gets a list of all banned users whose messages have not yet been purged and goes through all their messages and removes any and all that were sent in any channel over the given window of `purge_window_days` 

# How auto-complete shows the banned users
[the auto-complete menu](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/ban.py#L507C45-L507C61) calls the [`get_banned_users`](https://github.com/CSSS/wall_e/blob/master/wall_e/utilities/autocomplete/banned_users_choices.py) command which [creates the `banned_users` list using the `ban_list`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/utilities/autocomplete/banned_users_choices.py#L21-L25)

# How a user is unbanned
What differentiates a banned from an unbanned user is that an banned user [has `None` for the `unban_date`](https://github.com/CSSS/wall_e_models/blob/3e9cbbe507299bd06dae1356111350b6d52487bd/wall_e_models/models.py#L99). So once a user is unbanned, their ban is removed by setting the `unban_date` rather then removing all record of their ban.


 - [Why do functions like `send_message_to_user_or_bot_channel` exist?](#why-do-functions-like-send_message_to_user_or_bot_channel-exist)
 - [Auto-complete menu creation](#auto-complete-menu-creation)
   - [Listeners](#listeners-1)
     - [Listen for change to role memberships](#listen-for-change-to-role-memberships)
     - [Listen for change to roles themselves](#listen-for-change-to-roles-themselves)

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

# Why do functions like `send_message_to_user_or_bot_channel` exist?

To provide some context, the rule for the role-related commands has always been to use them only in the channel `bot-commands-and-misc` channel to cut down on the amount of spam-like messages that can pollute the other channels [someone removing 4 roles from themselves is a lot of back and forth and can pollute a channel and is not really relevant to anyone else].

So, one of the biggest complaints in the CSSS discord guild around role management was that at the start of every semester, there would be a big increase in the number of people not following that rule and the moderators had gotten tired of continuously reminding folks about it, essentially putting the guild in a place where the rules are technically not enforced.

As such, I created a PR in [2020](https://github.com/CSSS/wall_e/pull/316) that provided logic that has grown to become the following as of writing this:

When a command wants to reply to a user, the command will almost never directly respond, but will instead use `send_message_to_user_or_bot_channel`

What that function does it to look at the context of the response and determine if the user invoked the command from the `bot-commands-and-misc` channel [in which case, the original message can simply be responded to], or if it came from another channel and the response is marked by the code as needing to be deleted, then the original message is deleted after the user receives a response via the original channel. 

Or if the response is not marked for deletion then the bot will first try to DM the user the response after deleting the invoking message and if that doesn't work [for reasons like maybe the user has disabled DMs] then the message will have the user tag and is sent on `bot-commands-and-misc` channel.

# Auto-complete menu creation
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

## Listeners
### Listen for change to role memberships
 * [`on_raw_member_remove`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L87-L91)
 * [`on_member_update`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L93-L97):
 * [`on_member_ban`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L99-L103)
### Listen for change to roles themselves
 * [`on_guild_role_create`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L105-L109)
 * [`on_guild_role_delete`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L111-L115)
 * [`on_guild_role_update`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L117-L121)

The above listeners all just set `role_change_detected` which is used by the [`update_roles_cache`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L123-L144) background task that is responsible for updating [`lowercase_roles` and `roles_with_members`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L25-L26)

users also have the ability to manually update the [`lowercase_roles` and `roles_with_members`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L25-L26) with [`sync_roles`](https://github.com/CSSS/wall_e/blob/af6cb0365c98ab31ff4dfbee3b9f0a5fb6d4525f/wall_e/extensions/role_commands.py#L146-L190) command in the case that there is a role that is not yet appearing in the auto-complete just cause the `update_roles_cache` function has not run yet.
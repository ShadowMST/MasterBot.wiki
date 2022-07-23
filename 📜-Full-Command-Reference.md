This is a summary of all of Vortex's commands. Arguments surrounded by ! are required.

📜 General Commands
!about
Shows information about the bot, including its version number, some features, and a few statistics.

!invite
Provides Vortex's invite link. If you are having trouble inviting Vortex, make sure you are correctly logged in at https://discordapp.com/login

!ping
Checks Vortex's latency.

!roleinfo <role>
Shows information about a role.

!serverinfo
Shows information about the server this command is used in.

!userinfo [user]
Shows information about the provided user, or yourself if you don't include any arguments.

📜 Moderation Commands
These commands can be run if a user's native Discord permissions would allow using the command, or if they have the designated mod role (see the Settings commands below).

!kick <@users or user IDs...> [reason]
Kicks all of the provided users (or user IDs). If a reason is included, that reason is used in the audit log and moderation log.

!ban <@users or user IDs...> [time] [reason]
Bans all of the provided users (or user IDs). If a length of time is included, the users will be unbanned after the provided time. If a reason is included, that reason is used in the audit log and moderation log.

!softban <@users or user IDs...> [reason]
Bans and then immediately unbans all the provided users. This is useful to simultaneously kick a user and clean all of their recent messages. If a reason is included, that reason is used in the audit log and moderation log.

!silentban <@users or user IDs...> [time] [reason]
Identical to >>ban, but no messages will be deleted

!unban <@users or user IDs...> [reason]
Unbans users.

!clean <parameters>
Cleans all messages in the current channel matching the given parameters. See [Cleaning Messages](https://github.com/jagrosh/Vortex/wiki/Cleaning-Messages) for more detailed information about this command.

!voicekick <@users or user IDs...>
Creates a temporary voice channel, moves the provided users into it, and then deletes the channel, effectively kicking them from voice.

!voicemove [channel]

📜 Music Commands

!join
Makes the bot join the voice channel in which the author is present.

!play [url]
Makes the bot play the music.

!pause
Makes the bot pause the music.

!resume
Makes the bot resume the paused music.

!disconnect
Makes the bot leave the voice channel in which the author is present.

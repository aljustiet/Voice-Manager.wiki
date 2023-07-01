### Generic Discord permissions
All host permissions and commands work only in their room. 
If `moderate` permission is enabled, bot will give hosts "Move Members" Discord permission. This will allow them to kick people by rightclicking them and selecting "Disconnect".
If `manage` permission is enabled, bot will give hosts "Manage Channels" Discord permission. This will allow them to change channel name, capacity and bitrate by rightclicking on a channel and selecting "Edit Channel". Also, they will be able to delete their room prematurely by rightclicking on a channel and selecting "Delete Channel".

### Room commands
Most commands can only be executed by the room host. Here are some exceptions:
* `/room view` - shows reservations, blocklist, muted and a list of available commands
* `/room invite` - creates an invite to the room and responds to a message with it. If you ping other users in this message, bot will send invites to them directly. If you're a room host, this will also add pinged users to reservations
* `/room host` - responds with the name of current room host. If used by host - transfers host privileges to selected user

Host commands list:
* `/room rename` - requires `rename` or `manage` permission, allows to change room name. This action is currently heavily ratelimited by Discord, so you won't be able to use it more than 2 times per 10 minutes. Users changing channel name manually is not ratelimited
* `/room resize` - requires `resize` or `manage` permission, allows to change room capacity
* `/room bitrate` - requires `bitrate` or `manage` permission, allows to change room bitrate. Respects server boost status
* `/room mute/unmute` - requires `mute` or `moderate` permission, restricts other users from speaking. Due to some limitations of Discord, muted user may be removed from the channel
* `/room blocklist add/remove/clear` - requires `moderate` permission, restricts other users from entering the channel
* `/room reservations add/remove/clear` - requires `moderate` permission. This command works only with rooms that have set capacity - bot will block channel entry for non-reserved users to ensure that reserved users can join
* `/room reservations lock` - requires `moderate` permission, restricts entry for everyone but the users in the room
* `/room kick` - requires `moderate` permission, kicks users from your room. In of itself, this doesn't prevent that same user from re-entering the room

### Chat commands
Chat commands will only work if your room has companion chat. All chat commands are exclusive for host, except one:
`/chat view` - show users who can see the chat, who is restricted from seeing the chat, muted users and available commands

Host commands list:
* `/chat rename` - requires `rename` or `manage` permission, changes chat name. This action is currently heavily ratelimited by Discord, so you won't be able to use it more than 2 times per 10 minutes. Users changing channel name manually is not ratelimited
* `/chat hide` - requires `moderate` permission, restricts users from seeing the chat regardless of whether or not they are in the room
* `/chat show` - requires `moderate` permission, allows users to see the chat regardless of whether or not they are in the room. Ability to see the chat disappears once person enters end leaves the room
* `/chat mute/unmute` - requires `mute` or `moderate` permission, restricts users from typing in the chat
* `/chat clear` - require `manage` permission, clears all messages in the chat. If number of messages is specified - deletes that amount. This will not delete the bot greeting message if it's present.